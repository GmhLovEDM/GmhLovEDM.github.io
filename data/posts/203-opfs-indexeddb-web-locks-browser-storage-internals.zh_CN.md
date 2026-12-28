---
title: "深入浏览器存储与 Local-First 架构：OPFS SyncAccessHandle、IndexedDB 事务、Web Locks 与存储驱逐机制"
tag: javascript
description: "现代浏览器如何为 Local-First Web 应用持久化大规模客户端数据：为何 localStorage 会阻塞主线程；Origin Private File System（OPFS）内部机制、createWritable() 的交换文件原子提交与仅限 Dedicated Worker 的同步 createSyncAccessHandle() 如何支撑 SQLite-Wasm 与随机字节 I/O；三种文件锁模式（readwrite、read-only、readwrite-unsafe）；IndexedDB ACID 事务、微任务自动提交陷阱与 durability 的 relaxed/strict 取舍；基于 Web Locks API 与 BroadcastChannel 的多标签页单写者选主架构；Chrome、Firefox 与 Safari 的配额与驱逐策略；以及存储选型矩阵与生产清单"
date: "2026-12-28T13:33:16.655Z"
---

## 目标

现代 Local-First（本地优先）Web 应用早已超越了“存几条 JSON 配置”的阶段。浏览器端设计工具、离线协作文档、本地数据分析引擎（SQLite-Wasm / DuckDB-Wasm）、音视频剪辑器以及端侧 AI 权重缓存，动辄需要在用户设备上稳定读写数百 MB 乃至数 GB 的结构化数据与二进制文件。

进入这个量级后，如果仍把浏览器存储当成黑盒键值仓库，生产环境很快会冒出一连串隐蔽故障：

- 在主线程同步读写或跨线程结构化克隆大对象，直接拖垮交互响应（INP）。
- 在 IndexedDB 事务里 `await` 了一次网络请求，代码随即抛出 `TransactionInactiveError`。
- 用户多开了一个标签页，两个页面同时挂载同一个基于 OPFS 的 SQLite 数据库，第二个页面直接报 `NoModificationAllowedError`。
- 磁盘承压或触发 Safari 7 天无交互脚本存储清理策略，本地数据在毫无提示的情况下被整站驱逐。

本文从浏览器存储栈底层机制出发，系统拆解 OPFS、IndexedDB、Cache API 与 Web Locks 的工作原理、并发与驱逐语义以及工程选型策略。它与此前关于 [Service Worker 生命周期与缓存策略](/blog/177-service-worker-lifecycle-caching-strategies/zh_CN)、[跨源隔离与 SharedArrayBuffer](/blog/182-cross-origin-isolation-coop-coep-sharedarraybuffer/zh_CN) 以及 [CRDT 无冲突复制数据类型](/blog/158-crdt-conflict-free-replicated-data-types/zh_CN) 的文章相互呼应。

---

## 1. 浏览器存储栈全景：为何 `localStorage` 无法扩展

现代浏览器按**源（Origin：协议 + 主机 + 端口，第三方 iframe 中还会进一步分区隔离）**提供四种主要的持久化存储 API：

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                          浏览器同源存储栈                               │
├──────────────────┬───────────────────┬──────────────────┬───────────────┤
│   Web Storage    │     Cache API     │    IndexedDB     │     OPFS      │
│  (localStorage)  │ (Request/Response)│   (对象仓库)     │ (源私有文件)  │
├──────────────────┼───────────────────┼──────────────────┼───────────────┤
│ 同步、UTF-16     │ 异步、流式 HTTP   │ 异步、ACID 事务  │ 异步交换文件  │
│ 字符串、~5 MiB   │ 负载、不可变资源  │ B-tree 索引      │ 或 Worker 同步│
│ 仅限主线程       │ 适合静态/模型分片 │ 结构化克隆开销   │ 随机字节 I/O  │
└──────────────────┴───────────────────┴──────────────────┴───────────────┘
                              │
                              ▼
              Browser Storage Manager（按源配额管理与 LRU 驱逐）
```

### 为什么 `localStorage` 很快遇到瓶颈

`localStorage` 是完全同步的 API，且只能在主线程访问（Web Worker 与 Service Worker 均不可用）。每次 `getItem` / `setItem` 都会在主线程阻塞 JS 执行与页面渲染，容量上限通常为单源 **5 MiB**（加上 `sessionStorage` 的 **5 MiB**，合计 10 MiB），且只能存储 UTF-16 字符串。存取复杂对象必然伴随主线程上的全量 `JSON.stringify` / `JSON.parse`，对交互延迟杀伤极大。

`localStorage` 仅适合主题偏好、侧边栏折叠状态这类极小的扁平标志位；凡是涉及大对象、二进制数据、索引查询或 Worker 后台读写，都必须转向 Cache API、IndexedDB 或 OPFS。

---

## 2. Origin Private File System（OPFS）内部机制

**Origin Private File System（OPFS，源私有文件系统）** 是 WHATWG File System 标准定义的沙箱化虚拟文件系统。与面向用户本地目录的 File System Access API（`showOpenFilePicker()` 等）不同，OPFS 对用户操作系统文件管理器不可见，且**无需弹出权限授权弹窗**。

通过 `navigator.storage.getDirectory()` 即可获取当前源的根目录句柄 `FileSystemDirectoryHandle`：

```ts
const root = await navigator.storage.getDirectory();
const dbDir = await root.getDirectoryHandle("app-db", { create: true });
const fileHandle = await dbDir.getFileHandle("workspace.bin", { create: true });
```

在底层实现上，OPFS 提供了两条性能特征与一致性语义截然不同的写入路径。

### 2.1 异步路径：`createWritable()` 与交换文件原子提交

无论在主线程还是 Worker 中，调用 `fileHandle.createWritable()` 都会返回一个 `FileSystemWritableFileStream`。浏览器并不会原地覆盖目标文件，而是先写入一个临时**交换文件（swap file）**，直到 `writable.close()` 执行成功时才原子替换目标文件：

```ts
async function saveSnapshotAtomically(
  dir: FileSystemDirectoryHandle,
  name: string,
  payload: Uint8Array
): Promise<void> {
  const handle = await dir.getFileHandle(name, { create: true });
  const writable = await handle.createWritable();
  try {
    await writable.write(payload);
    await writable.close(); // 原子替换目标文件
  } catch (err) {
    await writable.abort(); // 丢弃交换文件，原文件完好无损
    throw err;
  }
}
```

**取舍分析：** 交换文件机制天然保证了整文件更新的崩溃一致性——写入中途标签页崩溃绝不会留下写了一半的损坏快照。但如果传入 `{ keepExistingData: true }` 只为修改一个 200 MiB 数据库文件中的 4 KiB 数据页，浏览器往往需要先将整份 200 MiB 文件复制到交换文件。因此 `createWritable()` 不适合高频随机偏移写入。

### 2.2 同步 Worker 路径：`createSyncAccessHandle()`

为了满足 SQLite 4 KiB 页读写、DuckDB-Wasm、音视频帧编辑等高频随机字节 I/O 场景，OPFS 提供了 `fileHandle.createSyncAccessHandle()`——该接口**仅限 Dedicated Web Worker 内调用**（主线程与 SharedWorker 均不可用）。

获取 `FileSystemSyncAccessHandle` 后，Worker 可以直接调用类似 POSIX 的同步原地文件方法：

- `read(buffer, { at })` 与 `write(buffer, { at })`
- `truncate(newSize)`
- `getSize()`
- `flush()`（将缓冲写入刷盘）
- `close()`（释放文件锁）

这些调用在 Worker 进程内直接作用于底层文件描述符，省去了每次系统调用的异步 Promise 分配、跨进程 IPC 往返以及交换文件全量拷贝开销。对于经由 Emscripten 或 Rust `wasm32` 编译的 WebAssembly 模块，这种同步随机偏移接口几乎可以 1:1 映射到 POSIX `pread` / `pwrite`。

```ts
// 运行在 Dedicated Web Worker 中
async function writePageInWorker(
  fileName: string,
  pageOffset: number,
  pageBytes: Uint8Array
): Promise<number> {
  const root = await navigator.storage.getDirectory();
  const handle = await root.getFileHandle(fileName, { create: true });
  const accessHandle = await handle.createSyncAccessHandle({ mode: "readwrite" });

  try {
    const written = accessHandle.write(pageBytes, { at: pageOffset });
    accessHandle.flush();
    return written;
  } finally {
    // 务必在 finally 中关闭，否则文件锁会一直占用到 Worker 终止
    accessHandle.close();
  }
}
```

### 2.3 `createSyncAccessHandle()` 的三种锁定模式

创建 `FileSystemSyncAccessHandle` 时会对底层 OPFS 文件加锁。根据 File System 规范与 MDN 文档，`createSyncAccessHandle(options)` 支持三种 `mode`：

1. **`"readwrite"`（默认值）：** 排他锁。同一时间只允许存在一个同步句柄；第二个打开请求会直接抛出 `NoModificationAllowedError`。
2. **`"read-only"`：** 共享读锁。多个 Worker 或标签页可同时以只读模式打开文件，调用 `read()`、`getSize()` 与 `close()`。
3. **`"readwrite-unsafe"`：** 非排他读写模式。允许多个句柄同时读写同一文件，浏览器不再强制互斥，需由上层应用（例如自定义 VFS 的外部协调逻辑）自行避免撕裂写。

这一锁机制也直接解释了 SQLite-Wasm 社区两种主流 OPFS VFS 的设计分化：

- **标准 `opfs` VFS：** 借助 `SharedArrayBuffer` + `Atomics.wait` 与异步代理 Worker 桥接 SQLite 的同步 I/O，因此强依赖跨源隔离响应头（COOP/COEP）。
- **`opfs-sahpool`（SyncAccessHandle Pool）VFS：** 在 Dedicated Worker 中预先打开一组不透明 OPFS 文件的 `FileSystemSyncAccessHandle` 池，**无需 COOP/COEP 响应头**即可获得接近原生磁盘的随机 I/O 吞吐；代价是文件句柄被单实例独占，多标签页无法直接同时挂载同一存储池，必须引入跨标签页协调。

---

## 3. IndexedDB 内部机制：ACID 事务与常见陷阱

如果说 OPFS 擅长字节流与嵌入式数据库，那么 **IndexedDB** 则是浏览器原生的事务型索引文档库。Chromium 底层长期使用 LevelDB（并逐步向 SQLite 演进），Firefox 与 Safari 则底层直接采用 SQLite。

IndexedDB 的核心能力包括：

- **ACID 事务：** 支持跨多个对象仓库的 `"readonly"` 与 `"readwrite"` 事务。
- **有序 B-tree 索引：** 支持区间查询（`IDBKeyRange.bound`）、复合键（`[tenantId, updatedAt]`）与数组多值索引（`multiEntry`）。
- **原生二进制存储：** 直接存入 `Blob`、`File`、`ArrayBuffer`，避免 base64 体积膨胀。

### 3.1 微任务自动提交陷阱

IndexedDB 在实际工程中最容易踩的坑是**事务自动提交（auto-commit）**规则：IndexedDB 不要求手动提交，只要控制权回到事件循环且该事务上**没有任何待完成的 IDB 请求**，浏览器就会立刻自动提交事务。

一旦你在打开的事务中 `await` 了任何非 IndexedDB 的异步操作（例如 `fetch()`、`crypto.subtle.digest()` 或 `setTimeout()`），微任务队列排空时事务便已提交，随后再调用 `store.put()` 就会抛出 `TransactionInactiveError`：

```ts
// 错误写法：await fetch() 会让 IDB 事务自动提交
async function syncBroken(db: IDBDatabase, id: string): Promise<void> {
  const tx = db.transaction("records", "readwrite");
  const store = tx.objectStore("records");
  const existing = await reqToPromise(store.get(id));

  // 此时事件循环中无待决 IDB 请求 -> 事务在此自动提交！
  const remote = await fetch(`/api/records/${id}`).then((r) => r.json());

  // 抛出 TransactionInactiveError
  store.put({ ...existing, ...remote });
}

// 正确写法：先完成网络或耗时计算，再开启短事务写入
async function syncFixed(db: IDBDatabase, id: string): Promise<void> {
  const readTx = db.transaction("records", "readonly");
  const existing = await reqToPromise(readTx.objectStore("records").get(id));

  const remote = await fetch(`/api/records/${id}`).then((r) => r.json());

  const writeTx = db.transaction("records", "readwrite", { durability: "relaxed" });
  const store = writeTx.objectStore("records");
  store.put({ ...existing, ...remote });
  await txDone(writeTx);
}
```

### 3.2 事务持久性级别：`"strict"` 与 `"relaxed"`

`db.transaction(stores, mode, { durability })` 允许按场景权衡刷盘开销：

- **`"strict"`：** 必须等待操作系统完成物理刷盘（`fsync`）后才触发 `complete` 事件。适合不可替代的用户创作数据，但在连续执行大量小事务时延迟显著。
- **`"relaxed"`：** 数据进入操作系统页缓存即触发 `complete`。对于可从服务端重建的派生缓存、离线索引或全量同步导入，`"relaxed"` 能带来数量级的吞吐提升。

### 3.3 批处理与结构化克隆开销

每次 `store.put(value)` 都会经过**结构化克隆算法（Structured Clone）**跨越渲染进程与存储后端边界。将 10,000 条记录拆成 10,000 个独立事务写入，性能会比合并在**单个** `readwrite` 事务中慢上几个数量级；读取区间数据时，优先使用 `store.getAll(range, count)` 也比逐条推进 `IDBCursor` 少得多事件派发开销。

---

## 4. 跨标签页并发：Web Locks API 与单写者协调架构

Local-First 应用绕不开**多标签页并发**问题：用户随时会在同一个源下打开多个标签页。

- 如果多个标签页各自跑 IndexedDB 同步循环，很容易竞争同步游标、重复提交变更。
- 如果多个标签页各自启动 Dedicated Worker 对同一份 OPFS SQLite 文件调用 `createSyncAccessHandle()`，第二个标签页会立刻因排他锁失败而抛出 `NoModificationAllowedError`。

**Web Locks API**（`navigator.locks`）在浏览器引擎层提供了可靠的同源互斥原语：

- 支持 `"exclusive"`（排他写锁）与 `"shared"`（共享读锁）。
- 锁的持有期严格绑定回调函数返回的 Promise 生命周期。
- **崩溃安全：** 持有锁的标签页一旦关闭、跳转或进程崩溃，浏览器会自动释放锁并唤醒等待队列中的下一个标签页，彻底消除用 `localStorage` 时间戳心跳模拟锁带来的“死锁残留”问题。

### 工程模式：单写者选主 + `BroadcastChannel` RPC

针对 OPFS + SQLite-Wasm（或任何单写者本地存储引擎），业界经过验证的稳健方案是 **Web Locks 选主 + `BroadcastChannel` 跨标签页代理**：

```ts
// leader-election.ts
const LOCK_NAME = "app-storage-writer";
const channel = new BroadcastChannel("app-storage-rpc");

export function startStorageLeaderLoop(
  onBecomeLeader: () => Promise<void>
): void {
  // 排队竞争排他锁，同一时刻仅有一个标签页进入回调
  navigator.locks.request(LOCK_NAME, { mode: "exclusive" }, async () => {
    // 当前标签页成为唯一写者，可安全打开 OPFS SyncAccessHandle
    await onBecomeLeader();

    // 持续持有锁直到标签页卸载或主动让权
    await new Promise<void>((resolve) => {
      window.addEventListener("pagehide", () => resolve(), { once: true });
    });
  });
}

// 从标签页非阻塞探测当前是否已有主节点
export async function hasActiveLeader(): Promise<boolean> {
  return navigator.locks.request(
    LOCK_NAME,
    { mode: "exclusive", ifAvailable: true },
    (lock) => lock === null
  );
}
```

运行流程如下：

1. **标签页 A** 最先打开，拿到 `"app-storage-writer"` 排他锁，启动 Dedicated Worker 打开 OPFS `SyncAccessHandle`，并在 `BroadcastChannel` 上监听查询与写入请求。
2. **标签页 B** 随后打开，在 `navigator.locks.request` 上排队进入从节点模式，将 SQL 查询或变更通过 `BroadcastChannel` 转发给标签页 A 执行。
3. 当用户关闭 **标签页 A** 时，浏览器立即释放排他锁；**标签页 B** 的锁回调自动恢复执行，平滑接管 OPFS 句柄并在通道内广播新主节点就绪，整个过程不会触发 `NoModificationAllowedError`。

> **说明：** 虽然桌面端 Chrome/Firefox 也支持用 `SharedWorker` 收敛多标签页逻辑，但考虑到移动端 WebView 与 Safari 的兼容性差异，以及 `createSyncAccessHandle()` 仅限 **Dedicated Worker** 的规范限制，`Web Locks + Dedicated Worker + BroadcastChannel` 是目前可移植性最强的架构。

---

## 5. 存储配额、持久化与驱逐策略（`StorageManager`）

浏览器存储空间由 **StorageManager**（`navigator.storage`）按源统一管控。忽视配额计算与驱逐规则，往往会在用户设备磁盘吃紧时引发难以复现的数据丢失。

### 5.1 Best-Effort 与 Persistent 存储模式

默认情况下，每个源都处于 **best-effort（尽力而为）** 模式：无需弹窗即可写入，但当设备磁盘紧张时，浏览器会按 LRU（最近最少使用）策略静默清理整个源的数据。

值得注意的是，驱逐是**按源（或按存储桶）原子执行**的：浏览器会一并清除该源下的 IndexedDB、OPFS 与 Cache API 数据，而不会随机删除 OPFS 里的某个单独文件，从而避免跨存储撕裂。

如果应用承载了不可轻易丢失的本地数据，应当主动申请 **persistent（持久化）** 存储：

```ts
async function ensurePersistenceAndInspectQuota(): Promise<void> {
  if (!navigator.storage?.estimate) return;

  const alreadyPersisted = await navigator.storage.persisted();
  if (!alreadyPersisted && navigator.storage.persist) {
    const granted = await navigator.storage.persist();
    console.info("Persistent storage granted:", granted);
  }

  const { usage = 0, quota = 0 } = await navigator.storage.estimate();
  const percent = quota > 0 ? ((usage / quota) * 100).toFixed(2) : "0";
  console.info(`Storage usage: ${(usage / 1e6).toFixed(1)} MB / ${(quota / 1e6).toFixed(1)} MB (${percent}%)`);
}
```

各浏览器对 `persist()` 的授权策略不同：Chrome 基于站点参与度启发式规则（书签、已安装 PWA、通知权限、访问频率等）静默判定，Firefox 会弹出用户确认框，Safari 则强关联用户交互与是否添加到主屏幕。

### 5.2 主流浏览器引擎的配额与驱逐差异

根据 MDN 的 Storage Quotas and Eviction Criteria 文档，三大引擎的策略差异显著：

| 浏览器引擎 | 单源配额（Best-Effort） | Persistent 配额与特殊限制 |
| --- | --- | --- |
| **Chrome / Edge（Chromium）** | 最高 **总磁盘容量的 60%** | 同样为 60% 上限；获批持久化后免受自动 LRU 驱逐 |
| **Firefox** | **总磁盘容量的 10%** 与 **10 GiB** 中的较小值（同站点多源共享 10 GiB 组上限） | 最高 **总磁盘容量的 50%**（封顶 **8 TiB**），且不受 10 GiB 组上限约束 |
| **Safari / WebKit（macOS 14+ / iOS 17+）** | 浏览器应用及主屏幕/程序坞 Web App 约 **总磁盘容量的 60%**；内嵌 `WKWebView` 约 **15%** | 全站总占用上限为 **80%**（浏览器）/ **20%**（内嵌）；跨源 iframe 约为父级 1/10。**ITP 7 天清理策略：** 未添加到主屏幕的站点若连续 7 天无用户交互，脚本可写存储（IndexedDB、OPFS、Cache API、`localStorage`）可能被自动清除 |

生产环境中还有两个极易忽略的细节：

1. **配额按总磁盘容量而非当前剩余空间计算**（用于防止通过配额探测用户磁盘指纹）。因此即使 `navigator.storage.estimate()` 返回了 400 GiB 配额，只要物理磁盘空间不足，写入时依然可能抛出 `QuotaExceededError`。
2. **隐私/无痕模式**下配额会大幅收紧，部分浏览器还会限制 OPFS 或在会话关闭时立即清空数据，初始化阶段务必做好能力检测与异常兜底。

---

## 6. 浏览器存储方案对比与选型矩阵

| 维度 | `localStorage` | Cache API | IndexedDB | OPFS（`createWritable`） | OPFS（`SyncAccessHandle` + SQLite-Wasm） |
| --- | --- | --- | --- | --- | --- |
| **API 模型** | 同步键值（UTF-16 字符串） | 异步 HTTP `Request`/`Response` | 异步 ACID 对象仓库 | 异步虚拟文件（交换文件提交） | Dedicated Worker 同步原地字节 I/O |
| **主线程安全性** | 阻塞主线程 | 不阻塞 | 不阻塞（注意结构化克隆） | 不阻塞 | 仅限 Dedicated Worker（零主线程 I/O） |
| **随机字节读写** | 不支持 | 不支持（整份响应替换） | 不支持（整值替换） | 较差（`keepExistingData` 需拷贝） | 极佳（按字节偏移 `read`/`write`） |
| **查询与索引** | 全量键扫描 | 按 URL / 请求头匹配 | 内置 B-tree 与复合索引 | 手动按路径管理 | 完整 SQL、FTS5、JSONB、联表与事务 |
| **多标签页并发** | 后写覆盖 + `storage` 事件 | 原生异步并发 | 跨标签页 ACID 事务 | 最后关闭者覆盖 | 默认排他锁，需配合 Web Locks 协调 |
| **最佳适用场景** | 极小 UI 偏好（<100 KiB） | 静态资源、接口缓存、模型分片 | 离线业务数据、同步队列、结构化大对象 | 原子二进制快照、项目导出文件 | Local-First SQLite/DuckDB、媒体与设计工具 |

### 工程选型经验法则

- **不可变静态资源、大体积只读模型权重** -> 选 **Cache API**，可与 `fetch` 和 Service Worker 无缝流式衔接。
- **结构化业务数据、离线变更队列、无需引入 Wasm 的多标签页读写** -> 选 **IndexedDB**，配合短事务与按需 `durability: "relaxed"`。
- **整文件原子快照、防崩溃二进制导出** -> 选 **OPFS `createWritable()`**。
- **高频随机页写入、复杂本地 SQL/全文检索、超大型二进制文档** -> 选 **Dedicated Worker 中的 OPFS `createSyncAccessHandle()` + Web Locks 单写者选主**。

---

## 7. 生产实践清单

1. **始终在 `finally` 中关闭 `SyncAccessHandle`** 并在关键持久点调用 `flush()`；遗漏 `close()` 会让文件锁持续挂起直到 Worker 退出。
2. **用 `navigator.locks` 管理多标签页 OPFS 所有权**，从标签页通过 `BroadcastChannel` 转发请求，确保主标签页关闭时平滑故障转移。
3. **保持 IndexedDB 事务短小纯粹**：严禁在事务回调内 `await` `fetch()`、定时器或其他非 IDB 异步逻辑，避免触发自动提交与 `TransactionInactiveError`。
4. **按数据价值区分 `durability`**：可重建缓存与批量同步导入使用 `"relaxed"`，用户不可替代的本地创作使用 `"strict"`。
5. **尽早调用 `navigator.storage.persist()`**，并在 Safari / iOS 环境下对未安装到主屏幕的 Local-First 应用给出云同步提示，防范 7 天 ITP 清理。
6. **显式捕获并恢复 `QuotaExceededError`**：不要把 `storage.estimate().quota` 当成真实可用磁盘空间，优先清理可重建的 Cache API 分片再保用户核心库。
7. **为受限环境准备降级路径**：在无痕模式、内嵌 WebView 或不支持 `createSyncAccessHandle` 的环境中，优雅降级至 IndexedDB 或内存态并清晰告知用户。

---

## 参考资料

- [MDN: Origin private file system (OPFS)](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system)
- [MDN: FileSystemFileHandle.createSyncAccessHandle()](https://developer.mozilla.org/en-US/docs/Web/API/FileSystemFileHandle/createSyncAccessHandle)
- [MDN: Storage quotas and eviction criteria](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)
- [MDN: Web Locks API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Locks_API)
- [WHATWG File System Living Standard](https://fs.spec.whatwg.org/)
- [WHATWG Storage Living Standard](https://storage.spec.whatwg.org/)
- [SQLite Wasm: Persistent Storage Options (OPFS & SAHPool VFS)](https://sqlite.org/wasm/doc/trunk/persistence.md)
