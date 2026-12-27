---
title: "深入 OverlayFS 与容器存储：联合挂载、Copy-Up、Whiteout、页缓存共享、Inode 语义与临时存储"
tag: devops
description: "Linux OverlayFS 在 containerd 与 Kubernetes 之下如何真正驱动容器文件系统：lowerdir、upperdir、workdir 以及为何原子 rename 要求同一底层文件系统；文件级 copy-up、为什么 chmod -R 会让镜像层膨胀以及 metacopy 如何延迟数据拷贝；0/0 字符设备 whiteout、opaque 目录、redirect_dir 与硬链接 index 语义；容器如何通过相同下层 inode 共享 Linux 页缓存以及 copy-up 如何打破共享；xino inode 编号、已打开文件描述符分叉与 volatile 挂载；containerd snapshotter、Kubernetes 临时存储驱逐与 XFS 项目配额；对比 OverlayFS、EROFS、composefs、ZFS/Btrfs 与 DeviceMapper；以及 ENOSPC 排查与生产实践清单"
date: "2026-12-27T12:31:15.890Z"
---

## 目标

每个容器看起来都拥有独立的根文件系统，但单台 Linux 节点却可以在不到一秒内基于 GB 级镜像拉起上百个容器，而无需复制数 GB 的磁盘块。支撑这一错觉的核心机制是 **OverlayFS**——Linux 内核原生的联合文件系统，也是 containerd、CRI-O 与 Docker（`overlay2`）的默认存储后端。

正因为 OverlayFS 对外呈现标准的 POSIX 目录树，工程实践中很容易误以为它的行为与 ext4 或 XFS 完全一致。到了生产环境，差异往往会以令人意外的方式暴露出来：

- 在 `Dockerfile` 或启动脚本里对大目录执行一次 `chown -R` 或 `chmod -R`，镜像体积瞬间翻倍、容器启动明显卡顿。
- 向基础镜像中一个 500 MiB 文件追加 1 个字节，却触发了意料之外的 I/O 停顿。
- `df -h` 明明显示还有几十 GB 可用空间，Pod 却不断报 `ENOSPC`。
- 重命名来自基础镜像的目录时，系统调用直接返回 `EXDEV`（Invalid cross-device link）。
- 两个进程同时读写同一路径，首次写入后读者看到的竟仍是旧内容。

本文从 Linux VFS 内部机制出发，完整拆解 OverlayFS 的挂载结构、copy-up 与删除语义、页缓存与 inode 特性、containerd 与 Kubernetes 的集成方式、与块级 CoW 及 EROFS/composefs 的方案对比，以及生产故障排查与最佳实践清单。

---

## 1. 联合挂载架构：`lowerdir`、`upperdir`、`workdir` 与 `merged`

OverlayFS 并不直接管理磁盘块，它是一个位于 Linux 虚拟文件系统（VFS）层的**可堆叠文件系统（stackable filesystem）**，负责将一个或多个底层文件系统（常见为 ext4 或 XFS）上的目录合并为单一视图。

一次标准的 OverlayFS 挂载包含四个路径：

```bash
mount -t overlay overlay \
  -o lowerdir=/layers/layer2:/layers/layer1:/layers/base,upperdir=/containers/c1/upper,workdir=/containers/c1/work \
  /containers/c1/merged
```

| 组成 | 可写性 | 作用 |
|---|---|---|
| **`lowerdir`** | 只读 | 以冒号分隔的一个或多个目录，对应镜像各层。优先级**从左到右递减**：`layer2` 覆盖 `layer1`，`layer1` 覆盖 `base`。Linux 支持堆叠多层（容器运行时常见上限为 128 层）。 |
| **`upperdir`** | 可读写 | 唯一的可写层，存放运行期容器创建、修改或删除的所有文件记录。 |
| **`workdir`** | 内核内部使用（可读写） | 必须是一个空目录，且与 `upperdir` 位于**同一个底层文件系统**。内核在 copy-up 时先在此暂存文件，再原子移动到 `upperdir`。 |
| **`merged`** | 统一挂载点 | 暴露给容器作为根文件系统（`/`）的合并视图。 |

### VFS 路径查找顺序

当容器内进程解析 `/etc/app/config.yaml` 时，OverlayFS 会自顶向下遍历各层：

```
容器进程：open("/etc/app/config.yaml", O_RDONLY)
        |
        v
  [ merged 合并视图 ]
        |
        +--> 1. 检查 upperdir/etc/app/config.yaml
        |        - 存在普通文件？   -> 直接打开上层 inode
        |        - 存在 whiteout？ -> 返回 ENOENT（终止查找）
        |        - 不存在？        -> 继续向下查找
        v
        +--> 2. 检查 lowerdir[0] (/layers/layer2/etc/app/config.yaml)
        |        - 存在普通文件？   -> 直接打开下层 inode
        |        - 存在 whiteout？ -> 返回 ENOENT（终止查找）
        |        - 父目录为 opaque？-> 终止查找
        v
        +--> 3. 检查 lowerdir[1] ... lowerdir[N]
                 - 首次命中即返回；全部未命中则返回 ENOENT
```

目录在各层之间是**合并**的：列举 `/etc/app` 会合并 `upperdir` 与所有 `lowerdir` 中的目录项（按名称去重、过滤 whiteout，并在遇到 opaque 目录时截断）。普通文件则**不会合并**：最高层中的同名文件会完全遮蔽所有下层同名文件。

### 为什么 `workdir` 必须与 `upperdir` 同属一个底层文件系统

在执行 copy-up（第 2 节）时，OverlayFS 先把下层文件拷贝到 `workdir`，复制其权限、属主、时间戳与扩展属性，必要时执行 `fsync`，最后通过同一文件系统内的 `rename(2)` 将其移入 `upperdir`。同一文件系统内的 `rename(2)` 是原子的，即便此时发生断电或内核崩溃，`upperdir` 中也不会出现只写了一半的残缺文件。若 `workdir` 与 `upperdir` 位于不同挂载点，`rename(2)` 会因 `EXDEV` 失败，因此内核在挂载阶段就会直接拒绝跨文件系统的 `upperdir`/`workdir` 组合。

### 底层文件系统的 `d_type` 要求

OverlayFS 在 `readdir` / `getdents64` 阶段依赖目录项里的 `d_type` 字段来识别 whiteout 字符设备和目录，避免对每个条目额外调用 `stat`。ext4 默认开启 `filetype`；而在 XFS 上，较老的格式化工具曾默认使用 `ftype=0`，会导致 whiteout 检测失效甚至挂载失败。在 XFS 节点上应始终确认 `ftype=1`：

```bash
xfs_info /var/lib/containerd | grep ftype
# 期望输出：naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
```

---

## 2. 读写路径与 Copy-Up 机制

理解 OverlayFS 性能特征的关键只有一句话：**OverlayFS 执行的是文件级写时复制（file-level CoW），而不是块级写时复制（block-level CoW）。**

### 读路径：零拷贝

以 `O_RDONLY` 打开仅存在于 `lowerdir` 中的文件时，内核不会复制任何数据。OverlayFS 直接定位到下层 dentry，返回一个直接指向下层 inode 的文件对象。后续 `read(2)` 与 `mmap(2)` 均以底层文件系统原生速度执行，没有额外数据拷贝。

### 写路径：整文件 Copy-Up

一旦进程以 `O_WRONLY`、`O_RDWR` 或 `O_APPEND` 打开下层文件，或者通过 `chmod`、`chown`、`utimensat`、`setxattr`、`truncate` 修改其元数据，内核会在该系统调用返回之前同步触发 **copy-up**：

1. **创建祖先目录链**：确保目标路径的所有父目录都已在 `upperdir` 中创建。
2. **在 `workdir` 中暂存**：在 `workdir` 内新建临时文件，将下层文件的**全部内容**完整拷贝进来，并复制属主、权限位、时间戳与扩展属性。
3. **原子切换**：将暂存文件从 `workdir` 原子 `rename(2)` 到 `upperdir` 的最终路径。
4. **执行原操作**：上述步骤完成后，最初的 `open`、`write` 或 `chmod` 才会作用于新的上层 inode。

copy-up 的开销与**文件总大小**成正比，而与本次修改的字节数无关。向位于下层的 1 GiB 日志文件或 SQLite 数据库追加 20 字节，在 `open()` 阶段就会同步把整整 1 GiB 拷贝到 `upperdir`。文件一旦进入 `upperdir`，后续所有写入都会直接命中上层 inode，不再重复触发 copy-up。

### 为什么 `chmod -R` 和 `chown -R` 会让镜像膨胀并拖慢启动

一个非常常见的反模式是这样写 `Dockerfile`：

```dockerfile
FROM node:22-slim
COPY --from=builder /app /app
RUN chown -R 1000:1000 /app
```

由于 `COPY` 与 `RUN` 分别生成独立的镜像层，执行 `RUN chown -R` 时 `/app` 下的所有文件都处于只读下层。在未启用元数据 copy-up 的环境下，`chown` 为了修改 UID/GID，不得不把 `/app` 里的每一个文件完整拷贝进新层——直接令镜像磁盘占用与拉取流量翻倍。

在 `Dockerfile` 中应在拷贝阶段直接指定属主，彻底避免 copy-up：

```dockerfile
COPY --chown=1000:1000 --from=builder /app /app
```

### 仅元数据 Copy-Up（`metacopy=on`）

Linux 4.19 引入了 `metacopy=on` 挂载选项（现代 containerd 在内核支持时默认启用）：

- 仅修改元数据的操作（`chmod`、`chown`、`utimensat`、`setxattr`）只在 `upperdir` 中创建一个**空文件**记录新元数据，并附上扩展属性 `trusted.overlay.metacopy`（以及指向下层文件的 `trusted.overlay.origin`）。
- 读取该文件时，元数据取自 `upperdir`，数据块仍直接读取 `lowerdir`。
- 只有当文件真正以写数据方式打开时，才会触发完整的数据 copy-up。

`metacopy=on` 的取舍：

- **优势**：在大目录树上执行 `chown -R` / `chmod -R` 几乎瞬时完成，且几乎不消耗 `upperdir` 空间。
- **限制**：与 NFS 导出（`nfs_export=on`）不兼容；此外，直接遍历 `upperdir` 打包镜像层的旧工具若不感知 `metacopy`，会误把空上层文件打包成 0 字节普通文件。

### 动手观察 Copy-Up 行为

在任意 Linux 主机上都可以直接复现 OverlayFS 的 copy-up 与 inode 变化：

```bash
mkdir -p /tmp/ovl/{lower,upper,work,merged}
dd if=/dev/zero of=/tmp/ovl/lower/blob.bin bs=1M count=10 status=none

mount -t overlay overlay \
  -o lowerdir=/tmp/ovl/lower,upperdir=/tmp/ovl/upper,workdir=/tmp/ovl/work \
  /tmp/ovl/merged

# 写入前：upper 为空，merged 指向下层 inode
stat -c "ino=%i size=%s" /tmp/ovl/merged/blob.bin
ls -la /tmp/ovl/upper

# 追加 1 字节 -> 触发完整的 10 MiB copy-up
printf "x" >> /tmp/ovl/merged/blob.bin

# 写入后：upper 中出现完整的 10 MiB + 1 字节副本
du -sh /tmp/ovl/upper/blob.bin
stat -c "ino=%i size=%s" /tmp/ovl/merged/blob.bin
```

---

## 3. 删除、重命名、Whiteout 与 Opaque 目录

因为 `lowerdir` 严格只读，OverlayFS 无法真正 unlink 下层文件，只能通过在 `upperdir` 中写入特殊标记来表达“已删除”。

### Whiteout：主次设备号为 `0/0` 的字符设备

当容器删除下层存在的 `/etc/app/legacy.conf` 时，OverlayFS 会在 `upperdir/etc/app/legacy.conf` 创建一个 **whiteout**——主设备号为 `0`、次设备号为 `0` 的字符设备（`mknod c 0 0`）：

```bash
ls -l /tmp/ovl/upper/legacy.conf
# c--------- 1 root root 0, 0 Dec 27 12:00 /tmp/ovl/upper/legacy.conf
```

VFS 查找路径时一旦遇到 `0/0` 字符设备，就会遮蔽所有下层同名条目并直接返回 `ENOENT`。

注意区分 **OverlayFS 磁盘上的 whiteout** 与 **OCI 镜像 tar 包中的 whiteout**：

| 表示形式 | 文件删除 | 目录整层替换（opaque） |
|---|---|---|
| **OverlayFS 磁盘格式** | `upperdir/<path>` 处的 `0/0` 字符设备 | `upperdir` 中的目录，带有 `trusted.overlay.opaque="y"` 扩展属性 |
| **OCI 镜像层（`.tar`）** | 名为 `.wh.<filename>` 的空文件 | 目录内名为 `.wh..wh..opq` 的空文件 |

`containerd` 解包 OCI 镜像层时，differ 会把 tar 中的 `.wh.*` 条目转换为 OverlayFS 的 `0/0` 字符设备和 `trusted.overlay.opaque` 属性；提交容器层回写为 OCI tar 时则执行逆向转换。

### Opaque 目录

如果容器执行 `rm -rf /var/cache/pkg && mkdir /var/cache/pkg`，为下层数千个文件逐一创建 whiteout 既慢又浪费 inode。OverlayFS 的做法是在 `upperdir/var/cache/pkg` 新建目录，并为其打上扩展属性：

```
trusted.overlay.opaque = "y"
```

后续所有路径查找与 `readdir` 都会在该上层目录处停止，彻底忽略下层 `/var/cache/pkg` 中的一切内容。

### 目录重命名与 `redirect_dir`

重命名下层普通文件只需将其 copy-up 到新路径，并在旧路径留下 whiteout。但重命名**合并目录**（存在于下层的目录）就棘手得多：在单次 `rename(2)` 系统调用中递归 copy-up 整个目录树可能瞬间拷贝数 GB 数据。

- **默认行为（`redirect_dir=off`）**：OverlayFS 拒绝重命名下层/合并目录，直接返回 `EXDEV`。`mv` 这类工具收到 `EXDEV` 后会自动回退到递归复制再删除，但直接调用 `rename(2)` 的程序（如 `dpkg`、`rpm` 或部分构建工具）则会报错失败。
- **启用 `redirect_dir=on`**：OverlayFS 在目标位置创建一个空的上层目录，设置 `trusted.overlay.redirect="<旧路径>"`，并在旧路径放置 whiteout。此后对新目录的访问会透明重定向到下层原目录，无需拷贝内容。

### 硬链接与 `index=on`

若下层存在两个指向同一 inode 的硬链接 `/a` 与 `/b`，默认情况下对 `/a` 触发 copy-up 会在上层分配一个全新 inode，悄无声息地**断开硬链接**——对 `/a` 的修改不再通过 `/b` 可见。

启用 `index=on` 后，OverlayFS 会在 `workdir/index` 中维护一张以下层文件句柄（`trusted.overlay.origin`）为键的索引目录。`/a` 被 copy-up 时写入索引；之后访问或修改 `/b` 时通过索引解析到同一个上层 inode，从而保持硬链接语义（代价是少量查找开销及更严格的挂载兼容性要求）。

---

## 4. 页缓存共享、Inode 语义与 VFS 边界行为

### 跨容器的 Linux 页缓存共享

Linux 容器能做到极高部署密度的一个重要原因，在于 OverlayFS 与内核**页缓存（Page Cache）**的协作方式。

Linux 页缓存以 `(inode, page_offset)` 为索引。当同一节点上有 50 个容器基于同一基础镜像（例如 `python:3.12-slim` 或 `debian:bookworm-slim`）运行时，它们的 OverlayFS 挂载点会把 `lowerdir` 指向宿主机上**完全相同的已解包只读目录**。

- 对于所有只读文件（Python 解释器、`libc.so.6`、动态链接库、静态资源），50 个容器打开的是**同一个下层 inode**。
- 内核因此在物理内存中只需保留**一份页缓存**，并将其映射到 50 个容器的页表中。
- 一旦某个容器对文件触发了 copy-up，OverlayFS 就会在该容器的 `upperdir` 中分配**新的 inode**，此后该容器的页缓存与其余容器彻底分道扬镳，占用独立物理内存。

这也是为什么推荐将容器根文件系统设为只读（`readOnlyRootFilesystem: true`）并避免原地修改共享二进制：不仅降低磁盘 I/O，也直接节省节点内存。

### Inode 编号与 `xino`

许多 POSIX 工具（如 `tar`、`find`、`rsync` 或语言运行时）假定同一挂载点下的每个文件都拥有唯一且稳定的 `(st_dev, st_ino)` 组合。

然而 OverlayFS 合并了多个底层目录（各自维护独立的 inode 编号空间），不同层的无关文件可能撞号；更麻烦的是，文件被 copy-up 后其底层 inode 号会发生变化。

Linux 通过 `xino=on`（扩展 inode 编号，在 64 位内核搭配 32 位底层 inode 文件系统时自动启用）解决这一问题：

- OverlayFS 使用 64 位 `st_ino` 的高位编码**层 ID**，低位保留底层 inode 号。
- 配合 `trusted.overlay.origin`，被 copy-up 的文件依然可以对外报告原始下层 `st_ino`，从而在整个挂载视图内维持一致的 `st_dev` 与 `st_ino`。

### 已打开文件描述符的分叉现象

OverlayFS 存在一个容易踩坑的 POSIX 差异：当两个进程并发访问同一个下层文件时：

1. 进程 A 以 `O_RDONLY` 打开 `/etc/app/state.json`，拿到指向**下层 inode** 的文件描述符。
2. 进程 B 以 `O_WRONLY` 打开 `/etc/app/state.json`，触发 copy-up，拿到指向**新上层 inode** 的文件描述符。
3. 进程 B 写入新数据并刷盘。
4. 进程 A 继续在原有文件描述符上调用 `pread()`，**读到的仍然是旧的下层 inode**——除非进程 A 重新 `open()` 该路径，否则永远看不到进程 B 的写入。

依赖“读者保持打开 FD、写者并发更新同一文件”的程序（例如某些嵌入式 KV 存储或 WAL 日志组件），只要文件最初位于下层镜像就会出现数据不可见问题。将可变状态挂载到独立卷即可彻底规避。

### 面向短生命周期任务的 `volatile` 挂载

Linux 5.10 为 OverlayFS 新增了 `volatile` 挂载选项：启用后，OverlayFS 会**忽略对上层文件系统的所有 `fsync`、`fdatasync` 和 `syncfs` 调用**。

- **适用场景**：宿主机宕机时整个 `upperdir` 本就会丢弃的 CI 构建容器或一次性工作节点。`dpkg`、`apt` 等包管理器在安装时会发出数百次 `fsync`，启用 `volatile` 能显著缩短构建耗时。
- **约束条件**：使用 `volatile` 挂载后，OverlayFS 会在 `workdir` 中写入 `incompat/volatile` 标记；若发生崩溃，内核会拒绝以常规方式重新挂载该 `upperdir`，以防读取不一致数据。

---

## 5. containerd、Docker 与 Kubernetes 如何集成 OverlayFS

### containerd OverlayFS Snapshotter 目录结构

在运行 `containerd` 的现代 Kubernetes 节点上，镜像层与容器可写层由 **overlayfs snapshotter** 统一管理：

```
/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/
├── metadata.db                # BoltDB，记录 snapshot 父子链关系
└── snapshots/
    ├── 101/fs/                # 已提交（只读）镜像层 0（基础层）
    ├── 102/fs/                # 已提交（只读）镜像层 1
    ├── 103/fs/                # 已提交（只读）镜像层 2
    └── 205/                   # 活跃（可读写）容器 snapshot
        ├── fs/                # 容器的 upperdir
        └── work/              # 容器的 workdir
```

启动容器时，`containerd` 在 `metadata.db` 中沿父链回溯（`205 -> 103 -> 102 -> 101`），组装出挂载参数：

- `lowerdir=snapshots/103/fs:snapshots/102/fs:snapshots/101/fs`
- `upperdir=snapshots/205/fs`
- `workdir=snapshots/205/work`

容器退出并被清理时，`containerd` 卸载合并视图并删除 `snapshots/205/`，而下层只读 snapshot 纹丝不动，继续供节点上其他容器共享。

### 根文件系统与卷挂载：为什么数据库绝不应跑在 OverlayFS 上

OverlayFS 仅覆盖**未被其他挂载遮蔽**的路径。Bind mount、Kubernetes `emptyDir`、`tmpfs` 与 CSI 持久卷都会完全绕过 OverlayFS，直接与底层文件系统（ext4、XFS、NVMe、云盘等）交互：

```
/                   -> OverlayFS (lowerdir + upperdir)   [存在 copy-up 与多层 VFS 查找]
/var/lib/postgresql -> CSI PV (原生 ext4/XFS)             [原生 I/O，无 copy-up]
/tmp                -> emptyDir (宿主机 ext4/XFS 或 tmpfs) [原生 I/O，无 copy-up]
```

将写密集型数据库、消息队列或高频缓存放在容器根文件系统上，不仅会引发 copy-up 抖动、已打开 FD 分叉，还会带来额外的元数据开销。所有高频可变数据目录都必须挂载独立卷。

### Kubernetes 临时存储统计与 XFS 项目配额

容器可写层（`upperdir`）、容器日志（`/var/log/pods`）以及基于磁盘的 `emptyDir`，全部计入 **Kubernetes 临时存储（ephemeral storage）**（`resources.requests.ephemeral-storage` 与 `resources.limits.ephemeral-storage`）。

kubelet 实施限制的方式取决于底层文件系统配置：

1. **默认周期扫描（无文件系统配额）**：kubelet 定时遍历容器可写层与 `emptyDir` 目录（类似 `du`）。一旦 Pod 超出 `limits.ephemeral-storage` 就将其驱逐。但扫描存在时间间隔，高速写入的容器可能在两次扫描之间把整块节点磁盘写满，触发节点级 `DiskPressure` 驱逐。
2. **XFS 项目配额（`pquota`）**：当 `/var/lib/containerd` 位于以 `pquota` 挂载的 XFS 分区上（且 kubelet 开启 `LocalStorageCapacityIsolationFSQuotaMonitoring`）时，内核会为每个目录实时强制执行配额。失控容器的 `upperdir` 一旦触达上限就会立刻收到 `ENOSPC`，从而保护同节点其他 Pod 免受磁盘耗尽波及。

```yaml
resources:
  requests:
    ephemeral-storage: "1Gi"
  limits:
    ephemeral-storage: "4Gi"
```

---

## 6. 存储后端对比：OverlayFS、EROFS + composefs、ZFS/Btrfs 与 DeviceMapper

OverlayFS 之所以成为默认方案，是因为它结构简单、读性能优秀且内置于所有现代 Linux 内核，但它并非唯一选择。随着容器集群规模扩大和供应链安全要求提高，新一代只读镜像文件系统正与传统块级 CoW 方案形成鲜明对比。

| 存储方案 | CoW 粒度 | 跨容器页缓存共享 | `chmod -R` 放大 | 运行期完整性校验（`fs-verity`） | 核心取舍 |
|---|---|---|---|---|---|
| **OverlayFS (ext4/XFS)** | 文件级 | 支持（共享下层 inode） | 无 `metacopy` 时高；启用 `metacopy=on` 时低 | 无（解包文件位于宿主机可写分区） | 通用场景最佳默认；解包 tar 会在宿主机产生海量 inode |
| **EROFS + OverlayFS**（containerd EROFS snapshotter） | 只读 EROFS 下层 + 文件级上层 | 支持（共享 EROFS 镜像页） | 启用 `metacopy=on` 时低 | 支持镜像摘要 / fs-verity | 消除 tar 解包带来的 inode 爆炸；原生压缩且支持内核文件直挂 |
| **composefs + OverlayFS** | 只读 EROFS 元数据 + 内容寻址对象库 + 可写上层 | 支持（甚至可跨**不同镜像**按内容哈希去重共享） | 启用 `metacopy=on` 时低 | 强（每次读页由内核执行 `fs-verity` 校验） | 依赖 Linux 6.6+ data-only 下层特性；强防篡改能力 |
| **ZFS / Btrfs** | 块 / extent 级 | 有限（取决于克隆与 ARC 实现） | 低（仅改元数据块） | 原生块校验和 | 适合写密集型可写层；内存占用（如 ZFS ARC）与运维复杂度较高 |
| **DeviceMapper (thin-pool)** | 块级（64 KiB+ chunk） | **不支持**（每个容器独立块设备） | 低 | 无 | Docker 中已废弃；相同文件在每个容器内重复缓存，内存密度差 |

### 为什么 EROFS 与 composefs 正在普及

传统 OverlayFS 要求 `containerd` 把每个 OCI 镜像层 tar **解包**成宿主机文件系统上的普通文件。当单节点运行数十个大型 AI/ML、Node.js 或 Python 镜像时，解包会制造数百万个宿主机 inode、加剧元数据碎片；更关键的是，被攻破的宿主机进程若悄悄篡改已解包的下层文件，镜像 digest 校验并不会察觉。

**composefs**（以及 containerd 的 **EROFS snapshotter**）在保留 OverlayFS 可写上层的同时重构了下层架构：

1. 镜像目录结构、权限与扩展属性打包在紧凑且不可变的 **EROFS** 镜像中。
2. 文件内容存放在内容寻址对象库里，并受 Linux **`fs-verity`**（内核在每次读取数据页时校验 Merkle 树哈希）保护。
3. 借助 Linux 6.6+ 的 **data-only lower layers**（`lowerdir+=/erofs-meta,datadir+=/object-store`）以及 `metacopy=on,verity=require`，OverlayFS 从 EROFS 超级块解析路径、从对象库读取经校验的数据页，同时将容器写入照常导向 `upperdir`。

这套组合实现了跨镜像文件级去重、不同镜像共享同一份动态库页缓存、大幅减少宿主机 inode 消耗，以及内核级防篡改保护。

---

## 7. 生产故障模式、诊断命令与实践清单

### 故障一：`df -h` 显示空间充足，容器却报 `ENOSPC`

遇到 `No space left on device` 但磁盘字节数未满时，按以下顺序排查三类根因：

1. **Inode 耗尽**：包含海量小文件的解包镜像（如 `node_modules` 或 Python 虚拟环境）耗尽了 ext4 固定大小的 inode 表。
   ```bash
   df -i /var/lib/containerd
   ```
2. **已删除但仍被打开的文件**：进程 unlink 了 `upperdir` 里数 GB 的日志文件，`du` 已看不到它，但进程仍持有 FD 导致数据块无法回收。
   ```bash
   lsof +L1 | head -n 20
   ```
3. **触发 XFS 项目配额（`pquota`）或临时存储上限**：宿主机分区仍有余量，但该容器的 `upperdir` 已达到配额上限。
   ```bash
   xfs_quota -x -c 'report -p -h' /var/lib/containerd
   ```

### 故障二：重命名目录时报错 `EXDEV`

如果应用在重命名来自基础镜像的目录时返回 `Invalid cross-device link`：

- 检查挂载参数：`findmnt -t overlay -o TARGET,OPTIONS`。
- 确认内核是否启用 `redirect_dir=on`（`/sys/module/overlay/parameters/redirect_dir`），或将该可变目录移到独立卷（`emptyDir` / PV），使其不再是下层合并目录。

### 故障三：无特权 / 用户命名空间容器与 `chown` 开销

过去在启用用户命名空间（`userns`）运行容器时，往往需要对镜像层中的全部文件做 UID/GID 偏移（触发全量 copy-up）。现代 Linux 内核通过两项特性彻底化解了这一痛点：

- **`userxattr`**（Linux 5.11+）：将 OverlayFS 扩展属性存放在 `user.overlay.*` 而非 `trusted.overlay.*`，允许非特权用户在 user namespace 内直接挂载 OverlayFS。
- **ID-mapped mounts**（Linux 5.12+ VFS、Linux 5.19+ OverlayFS 支持，Kubernetes `hostUsers: false`）：在 VFS 层动态映射 UID/GID，无需修改磁盘上任何字节或 inode，彻底消除 `chown` copy-up。

### 常用诊断命令速查

```bash
# 1. 查看所有活跃的 OverlayFS 挂载点及其 lowerdir/upperdir/选项
findmnt -t overlay -o TARGET,OPTIONS

# 2. 查看 OverlayFS 内核模块默认参数（metacopy、redirect_dir、index、xino）
grep -H . /sys/module/overlay/parameters/*

# 3. 确认容器存储分区的 XFS ftype=1 与 pquota 挂载标志
xfs_info /var/lib/containerd
findmnt -no OPTIONS /var/lib/containerd

# 4. 查看 upperdir 中文件的 OverlayFS 扩展属性
getfattr -d -m '^trusted\.overlay\.' /var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/snapshots/205/fs/path

# 5. 查看 containerd snapshotter 与运行时状态
crictl info | jq '.config.containerd.defaultRuntimeName, .status'
```

### 生产实践清单

- **底层文件系统**：为 `/var/lib/containerd` 分配独立分区，优先使用开启 `ftype=1` 与 `pquota` 的 XFS（若使用 ext4 且承载大量小文件镜像，格式化时调高 inode 密度如 `-i 8192`）。
- **保持根文件系统只读**：为业务容器配置 `securityContext.readOnlyRootFilesystem: true`，并为 `/tmp` 及临时目录挂载 `emptyDir` 或 `tmpfs`，既避免意外 copy-up，又最大化页缓存共享。
- **有状态 I/O 严禁落盘 OverlayFS**：数据库、WAL、搜索索引与高吞吐队列一律挂载 CSI 持久卷或 `emptyDir`。
- **构建精简镜像层**：用 `COPY --chown=...` 替代单独的 `RUN chown -R`；在同一条 `RUN` 指令中完成临时文件生成与清理，避免在体积庞大的下层之上叠加 whiteout。
- **管控临时存储**：为所有工作负载配置 `requests.ephemeral-storage` 与 `limits.ephemeral-storage`，并同时监控 `imagefs` 与 `nodefs` 的容量和 inode 剩余量（`node_filesystem_files_free`）。
- **评估 EROFS / composefs**：对于镜像体量大、密度高或对供应链运行期防篡改有严格要求的集群，可以评估 containerd 的 EROFS snapshotter 或基于 `fs-verity` 的 composefs。

---

## 总结

OverlayFS 通过将只读镜像层堆叠在每个容器专属的可写 `upperdir` 之下，让同一节点上的数十个容器得以共享 Linux 页缓存中的同一份只读文件，成为 Linux 容器高密度、秒级启动的基石。它在生产中展现出的种种“怪癖”——整文件 copy-up 停顿、`chown -R` 体积翻倍、`0/0` whiteout、`EXDEV` 目录重命名失败、inode 变化以及已打开 FD 分叉——本质上都源于其文件级联合挂载的设计。理解 `workdir`、`metacopy`、`redirect_dir`、`xino`、XFS `pquota` 以及新一代 EROFS/composefs 下层如何协同工作，才能把看似神秘的存储卡顿与 `ENOSPC` 事故转化为清晰、可控的工程问题。

---

## 参考资料

- [Linux Kernel Documentation — Overlay Filesystem](https://docs.kernel.org/filesystems/overlayfs.html)
- [Docker Engine Storage — Use the OverlayFS storage driver](https://docs.docker.com/engine/storage/drivers/overlayfs-driver/)
- [OCI Image Format Specification — Filesystem Changesets and Whiteouts](https://github.com/opencontainers/image-spec/blob/main/layer.md)
- [containerd Documentation — Snapshotters Overview](https://github.com/containerd/containerd/blob/main/docs/snapshotters/README.md)
- [composefs — A File System for Mounting Container Images with fs-verity](https://github.com/containers/composefs/blob/main/README.md)
- [Kubernetes Documentation — Resource Management for Pods and Containers (Ephemeral Storage)](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
