---
title: "深入跨源隔离：Spectre、COOP、COEP、CORP，以及浏览器如何重新放出 SharedArrayBuffer"
tag: javascript
description: 为什么网页要先发两个响应头，才能使用 SharedArrayBuffer、WebAssembly 线程或 5 微秒精度的时钟——Spectre 与“语言级保密性”的崩塌，为什么一个共享计数器就是纳秒级计时器，以及浏览器为何在 2018 年 1 月一夜之间禁用 SharedArrayBuffer；HTML 规范真正使用的模型（源、站点、浏览上下文组、代理集群、进程，以及 none / logical / concrete 三种隔离模式）；逐值拆解 Cross-Origin-Opener-Policy，并给出导航与 window.open() 的完整决策表；Cross-Origin-Embedder-Policy、Cross-Origin-Resource-Policy 与 CORS，并把 Fetch 规范中的资源策略检查逐行转写成可运行代码；credentialless COEP、credentialless iframe 与 Chrome 的 Document-Isolation-Policy；Worker、iframe 与权限策略；在 nginx、Express、Vite 以及无法设置响应头的静态托管上部署；以及三组可复现实验
date: "2026-12-07T10:36:21.000Z"
---

## 目标

前端团队迟早会撞上这堵墙：视频编码器、物理引擎、SQLite 或 CAD 内核的 WebAssembly 版本，单线程模式下运行完美，多线程版本却报 `ReferenceError: SharedArrayBuffer is not defined`。各个论坛给出的修复方法都是两行配置：

```http
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

然后真正的麻烦才开始：

- “使用 ... 登录”的弹窗不再回传结果，因为 `window.opener` 突然变成了 `null`；
- CDN 上的头像、统计像素和 YouTube 嵌入悄无声息地消失了；
- 本地正常、线上异常，或者 Chrome 和 Firefox 正常、Safari 不行；
- 一个专用 Worker 拒绝启动，报错里提到了“embedder policy”；
- 在根本不允许设置响应头的静态托管上，似乎什么都做不了。

这些都不是随意的规定。每个症状都源于同一条安全论证：Spectre 之后，浏览器无法对同一进程内运行的代码保守秘密，所以它只把精确时钟和共享内存交给那些能够证明**自己进程里的一切都同意待在这里**的页面。COOP 负责为窗口证明这一点，COEP 负责为子资源和框架证明这一点，而 CORP 和 CORS 则是单个资源表达“同意”的方式。

本文从攻击本身讲起，搭建 HTML 规范的模型，按精确的决策规则逐个讲解这些响应头，最后给出部署方法和故障处置手册。它与之前关于[事件循环](/blog/152-event-loop-tasks-microtasks-rendering/zh_CN)、[Service Worker](/blog/177-service-worker-lifecycle-caching-strategies/zh_CN) 以及[内存序与原子操作](/blog/156-memory-ordering-atomics-cpu-caches/zh_CN)的文章互为补充：最后那篇讲的是拿到共享内存之后 `Atomics` 能保证什么，这篇讲的是如何拿到它。

全文的规范依据包括 [HTML 标准](https://html.spec.whatwg.org/)（COOP、COEP、跨源隔离、结构化序列化）、[Fetch 标准](https://fetch.spec.whatwg.org/)（CORP 与资源策略检查）、[High Resolution Time](https://w3c.github.io/hr-time/) 规范，以及 WICG 的 [Document-Isolation-Policy](https://wicg.github.io/document-isolation-policy/) 孵化规范。浏览器版本号取自 MDN 的 browser-compat-data。

## 1. 浏览器为何不再信任自己的沙箱

### 一段话讲清 Spectre

现代 CPU 会推测执行指令：先猜分支结果，再提前执行。如果猜错，架构层面的结果会被丢弃，但微架构层面的副作用（最重要的是哪些缓存行被加载了）会留下来。[Spectre](https://spectreattack.com/spectre.pdf)（Kocher 等，IEEE S&P 2019）展示了如何训练分支预测器，让下面这样的代码

```js
if (i < array.length) {          // predicted "true" even when i is out of bounds
  const secret = array[i];        // speculative out-of-bounds read
  probe[secret * 4096];           // leaves a footprint in the cache that depends on secret
}
```

读取本不允许读取的内存，并把读到的值编码进缓存状态。攻击者随后对每个 `probe` 槽位的访问计时，最快的那个就暴露了这个字节。JavaScript 的边界检查在架构层面依然成立，只是在推测执行下不成立。

V8 团队的回顾文章 [A year with Spectre](https://v8.dev/blog/spectre) 把每次 Spectre 攻击拆成两部分：先把数据泄漏进隐藏的 CPU 状态，再**用足够精确的时钟把它提取出来**。浏览器对两部分都做了防御：加入 JIT 缓解（在误预测路径上用一个“poison”寄存器屏蔽加载结果），同时收走时钟。但那篇文章的结论很直白：软件缓解是“一条不可持续的路”，某些变体在软件中“根本无法”缓解，并且“Chrome 的安全模型不再假设渲染进程内存在语言层面强制的保密性”。唯一可靠的防御，是从一开始就不让秘密进入攻击者的进程。这就是 [Site Isolation](https://www.usenix.org/conference/usenixsecurity19/presentation/reis)（Reis、Moshchuk 与 Oskov，USENIX Security 2019），Chrome 于 2018 年在桌面端部署了它。

### 为什么共享内存就是时钟

降低 `performance.now()` 的精度代价很小。据 V8 那篇文章，Chrome 把它从 5 µs 调到 100 µs，并加入了抖动。但 Schwarz 等人早在 [Fantastic Timers and Where to Find Them](https://gruss.cc/files/fantastictimers.pdf)（FC 2017）中就证明，网页可以自己造时钟：在 `SharedArrayBuffer` 里放一个计数器，让一个 Worker 在死循环里不断递增，主线程去读它。计数器的速率就是时钟的分辨率，任何 API 层面的精度降低都管不到它。因此在 2018 年 1 月，所有主流浏览器都禁用了 `SharedArrayBuffer`。

### 实验 A：用共享计数器造一个纳秒级时钟

在浏览器之外，用从未限制过 `SharedArrayBuffer` 的 Node.js 就能复现这个时钟：

```js
// counter-clock.mjs
import { Worker, isMainThread, workerData } from 'node:worker_threads';

if (isMainThread) {
  const sab = new SharedArrayBuffer(8);
  const ticks = new BigInt64Array(sab);
  const w = new Worker(new URL(import.meta.url), { workerData: sab });
  await new Promise(r => setTimeout(r, 200));           // let the worker warm up

  // How many counter ticks fit into one second of wall-clock time?
  const t0 = performance.now(), c0 = Atomics.load(ticks, 0);
  while (performance.now() - t0 < 1000) {}
  const t1 = performance.now(), c1 = Atomics.load(ticks, 0);
  const perUs = Number(c1 - c0) / ((t1 - t0) * 1000);
  console.log(`ticks per microsecond: ${perUs.toFixed(1)}`);
  console.log(`implied clock resolution: ${(1000 / perUs).toFixed(2)} ns`);

  // Distinguish two operations that differ by a few hundred nanoseconds.
  const arr = new Uint8Array(64 * 1024 * 1024).fill(1);   // pre-fault every page
  function measure(fn) {
    const a = Atomics.load(ticks, 0); fn(); return Number(Atomics.load(ticks, 0) - a);
  }
  const small = [], big = [];
  for (let i = 0; i < 2000; i++) {
    small.push(measure(() => { arr[0]++; }));
    big.push(measure(() => { arr[(i * 4099 * 64) % arr.length]++; }));
  }
  const med = xs => xs.sort((a, b) => a - b)[xs.length >> 1];
  console.log(`median ticks, cached access: ${med(small)}, likely-uncached access: ${med(big)}`);
  w.terminate();
} else {
  const ticks = new BigInt64Array(workerData);
  for (;;) Atomics.add(ticks, 0, 1n);
}
```

在一台 8 vCPU 的 Intel Xeon 云主机上用 Node 24 运行三次：

```text
ticks per microsecond: 87.8
implied clock resolution: 11.39 ns
median ticks, cached access: 0, likely-uncached access: 25
ticks per microsecond: 93.3
implied clock resolution: 10.71 ns
median ticks, cached access: 0, likely-uncached access: 24
ticks per microsecond: 93.8
implied clock resolution: 10.66 ns
median ticks, cached access: 0, likely-uncached access: 24
```

这是一个分辨率约 11 ns 的自制时钟，取两千次迭代的中位数，就能区分一次命中缓存的访问和一次很可能未命中的访问（约 24 个 tick，也就是几百纳秒）。100 µs 精度的 `performance.now()` 两者都看不见。这只是在演示时钟，不是一次攻击。但它正是 Spectre 提取阶段需要的那种时钟，也正是 `SharedArrayBuffer` 如今需要门槛的原因。（这个脚本的第一个版本没有预先填充数组，“未命中”那一项测得约 318 个 tick。那其实是首次访问时的缺页中断，而不是缓存未命中。微基准会以很有启发性的方式骗人。）

### SharedArrayBuffer 是怎么回来的

回归之路是：只在进程边界已经保护好所有值得窃取的东西的地方，才提供共享内存：

- Chrome 在桌面端 Chrome 68 中依托 Site Isolation 重新启用了 `SharedArrayBuffer`；之后为了与其他引擎保持一致，[从 Chrome 92 起在桌面端要求跨源隔离](https://developer.chrome.com/blog/enabling-shared-array-buffer/)（Android 版 Chrome 88 已经这样要求）。
- Firefox 79 为跨源隔离的文档重新启用了它；Safari 15.2 则同时推出了 COOP、COEP 和 `SharedArrayBuffer`。

W3C 的说明文档 [Post-Spectre Web Development](https://www.w3.org/TR/post-spectre-webdev/) 给出了指导原则：假设进入你进程的任何数据，都能被你进程中的任何代码读到。跨源隔离就是一种主动选择加入的机制，它让“什么会进入我的进程”变成一个受控的集合。

## 2. 模型：谁可以和谁共享进程

不理解 HTML 规范中四个层层嵌套的概念，就没法推理 COOP 和 COEP。

**源（origin）与站点（site）。** 源是（协议，主机，端口）三元组。站点是协议加可注册域名（依据公共后缀列表得出的 eTLD+1）：`https://a.example.com` 与 `https://b.example.com` 是不同的源，但属于同一站点。

**浏览上下文组（browsing context group，BCG）。** 所有能相互获得脚本引用的窗口的集合：一个标签页、它的 iframe、它打开的弹窗，以及这些弹窗的打开者。`window.opener`、`window.open()` 的返回值和 `frames[i]` 都只在一个 BCG 内部有效。如果两个窗口处于不同的 BCG，它们之间完全没有引用，连只允许 `postMessage` 的跨源 `WindowProxy` 都没有。

**代理集群（agent cluster）。** BCG 内可以共享内存的 realm 的集合（`SharedArrayBuffer` 无法离开它所在的代理集群）。通常按站点划分；开启隔离后按源划分。

**进程。** 这是实现层面的选择，规范并不规定。但浏览器只能把那些彼此无法同步访问的文档放进不同进程，所以 BCG 和代理集群的边界，正是进程边界得以成立的前提。

危险由此变得具体。在没有任何响应头的情况下，`evil.example` 的页面可以 `window.open('https://bank.example/')` 并保留引用，从而留在同一个 BCG 中；它也可以嵌入 `<img src="https://bank.example/statement.png">`，这个带着用户 Cookie 的响应会在攻击者的进程里被解码。有了 10 ns 级的时钟，攻击者脚本中的 Spectre gadget 就可能把这两者都读出来。

### 规范中“跨源隔离”的含义

HTML 规范给每个 BCG 和代理集群定义了**跨源隔离模式（cross-origin isolation mode）**：`"none"`、`"logical"` 或 `"concrete"`。当一个 BCG 的顶层文档在导航时同时带有值为 `same-origin` 的 COOP 和一个“与跨源隔离兼容”的 COEP（`require-corp` 或 `credentialless`）时，该 BCG 会获得非 `none` 的模式。规范内部把这个组合称为 `same-origin-plus-COEP`。此时：

- `"logical"` 与 `"concrete"` 都会施加限制（代理集群改为按源划分，`document.domain` 不能再被设置，被嵌入的文档必须满足 COEP）。
- 只有 `"concrete"` 才授予**跨源隔离能力（cross-origin isolated capability）**。它面向真正能用进程来支撑隔离的平台；规范说 `"logical"` 用于那些“难以提供所需安全属性”的平台。
- 该能力还要求文档被允许使用权限策略特性 `cross-origin-isolated`。它的默认允许列表是 `self`，所以跨源 iframe 需要写成 `<iframe allow="cross-origin-isolated">`。

`self.crossOriginIsolated` 报告的就是这个能力，在窗口和 Worker 中都可用。

### 这个能力解锁了什么

| 受限行为 | 未隔离 | 已隔离 |
| --- | --- | --- |
| 全局 `SharedArrayBuffer` | 在 realm 创建时从全局对象上删除 | 存在 |
| `postMessage` 一个 `SharedArrayBuffer` | 抛出 `DataCloneError` | 与接收方代理共享内存 |
| WebAssembly 线程（`shared` 内存） | 无法跨 Worker 使用 | 可用 |
| `performance.now()` 精度下限 | 100 µs（或更粗） | 5 µs（或更粗） |
| `performance.measureUserAgentSpecificMemory()` | 不可用 | 可用（Chromium） |
| `document.domain` setter | 生效（遗留行为） | 不生效 |

前两行直接来自 HTML 规范：当代理集群的隔离模式为 `"none"` 时，规范会把 `SharedArrayBuffer` 从全局对象上删除，并附注说明这样做是“为了与现有网页内容兼容”。附注还指出，构造函数依然可以通过 `new WebAssembly.Memory({ shared: true, initial: 0, maximum: 0 }).buffer.constructor` 拿到。隐藏这个名字从来都不是安全边界。真正的门槛在结构化序列化：当前设置对象不具备跨源隔离能力时，序列化 `SharedArrayBuffer` 会抛出 `DataCloneError`。一个线程拿着共享内存是无害的；两个线程共享同一块内存，就构成了时钟。计时器精度下限来自 High Resolution Time 规范中的 “coarsen time” 算法：默认 100 µs，跨源隔离时 5 µs，两种情况下都允许“更高的由实现定义的值”。

因此特性检测应当检查能力本身，而不是全局变量：

```js
const threaded = self.crossOriginIsolated === true && typeof SharedArrayBuffer === 'function';
const engine = threaded ? await import('./engine-mt.js') : await import('./engine-st.js');
```

## 3. Cross-Origin-Opener-Policy：切断窗口关系图

COOP 是作用于顶层文档的响应头（在 iframe 中会被忽略）。它决定一次导航或一个弹窗是留在当前 BCG 中，还是开启一个全新的 BCG。开启新 BCG 会切断所有引用：打开者看到 `popup.closed === true`，弹窗看到 `window.opener === null`。

取值如下，定义见 HTML 规范，文档见 [MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Opener-Policy)：

- `unsafe-none`（默认）：与任何同样不在意的文档共享 BCG。
- `same-origin`：只与同样发送 `same-origin` 的同源文档共享 BCG。这是跨源隔离要求的值。
- `same-origin-allow-popups`：类似 `same-origin`，但本文档打开的、COOP 为 `unsafe-none` 的弹窗可以留在组内。这是为打开者需要保留引用的 OAuth 和支付弹窗准备的。它本身并不能开启隔离。
- `noopener-allow-popups`（Chrome 131、Safari 18.4）：文档被打开时总是被放进新的 BCG，即使打开者同源也一样。它的用途是把被迫共用一个源的两个应用隔开。

### 实验 B：把决策表写成代码

规则足够精简，可以直接转写。两个策略“匹配”的条件是：两者都是 `unsafe-none`，或者两者相等且文档同源。导航要求策略匹配；`window.open()` 额外有两条特殊规则。

```js
// coop-model.mjs
const P = ['unsafe-none', 'same-origin-allow-popups', 'same-origin', 'noopener-allow-popups'];
const SHORT = { 'unsafe-none': 'none', 'same-origin-allow-popups': 'so-ap',
                'same-origin': 'so', 'noopener-allow-popups': 'noop-ap' };

function matching(a, b, sameOrigin) {
  if (a === 'unsafe-none' && b === 'unsafe-none') return true;
  return a === b && sameOrigin;
}

// Top-level navigation from a document with policy `from` to a response with policy `to`.
function navigation(from, to, sameOrigin) {
  return matching(from, to, sameOrigin) ? 'same' : 'NEW';
}

// window.open() from an opener with policy `opener` to a popup whose response has policy `popup`.
function windowOpen(opener, popup, sameOrigin) {
  if (popup === 'noopener-allow-popups') return 'NEW';
  if (popup === 'unsafe-none' &&
      (opener === 'same-origin-allow-popups' || opener === 'noopener-allow-popups')) return 'same';
  return matching(opener, popup, sameOrigin) ? 'same' : 'NEW';
}

function table(name, fn) {
  console.log(`\n${name} (rows: opener, columns: opened; same-origin / cross-origin)`);
  for (const a of P) {
    const cells = P.map(b => `${fn(a, b, true)}/${fn(a, b, false)}`.padEnd(10));
    console.log(a.padEnd(26), cells.join(''));
  }
}
console.log(' '.repeat(26), P.map(p => SHORT[p].padEnd(10)).join(''));
table('navigation', navigation);
table('window.open()', windowOpen);
```

输出（每个单元格为“同源组合 / 跨源组合”）：

```text
                           none      so-ap     so        noop-ap

navigation (rows: opener, columns: opened; same-origin / cross-origin)
unsafe-none                same/same NEW/NEW   NEW/NEW   NEW/NEW
same-origin-allow-popups   NEW/NEW   same/NEW  NEW/NEW   NEW/NEW
same-origin                NEW/NEW   NEW/NEW   same/NEW  NEW/NEW
noopener-allow-popups      NEW/NEW   NEW/NEW   NEW/NEW   same/NEW

window.open() (rows: opener, columns: opened; same-origin / cross-origin)
unsafe-none                same/same NEW/NEW   NEW/NEW   NEW/NEW
same-origin-allow-popups   same/same same/NEW  NEW/NEW   NEW/NEW
same-origin                NEW/NEW   NEW/NEW   same/NEW  NEW/NEW
noopener-allow-popups      same/same NEW/NEW   NEW/NEW   NEW/NEW
```

这与 MDN 的两张表逐格一致。实践中最重要的有三点：

1. **`same-origin` 那一行只有一个 `same`。** 隔离页面无法保留任何弹窗的引用，除非那个弹窗同源且同样是 `same-origin`。这就是 OAuth 弹窗失效的原因：身份提供方的页面落入新的 BCG，那里的 `window.opener` 为 `null`，SDK 依赖的 `opener.postMessage(token)` 无处可去。解决办法是改用重定向流程，或者把需要隔离的应用放到单独的路由或源上，让登录留在非隔离页面。
2. **`same-origin-allow-popups` 保留了弹窗，但它不是隔离。** 对于既想防止被别人打开并操控（防御 XS-Leaks）、又需要支付弹窗的页面，它是正确选择。
3. **COOP 在导航时生效，浏览器可能切换进程。** 从非隔离页面导航到隔离页面会创建新的 BCG。在 Chromium 中，这种“浏览上下文组切换”通常也意味着一个新的渲染进程。

COOP 还支持 `Cross-Origin-Opener-Policy-Report-Only` 和 `report-to` 参数（据 MDN，Chrome 96、Safari 16.4 支持）。仅报告模式能让你在真正弄坏弹窗之前，先找出哪些会坏。报告体的类型包括 `navigation-from-response`，以及仅报告模式下的 `access-from-coop-page-to-openee` 等。

## 4. Cross-Origin-Embedder-Policy、CORP 与 CORS：你加载的一切都需要“同意”

COOP 把其他窗口清出你的组；COEP 管的是你拉进来的一切：图片、脚本、样式、字体、媒体、iframe 和 Worker 脚本。

### no-cors 与 cors

关键区别在于 Fetch 规范中的请求模式：

- **`cors` 请求**（跨源时默认的 `fetch()`、`<img crossorigin>`、`<script type="module">`、字体）只有在服务器返回 `Access-Control-Allow-Origin` 时才会成功。服务器已经表示了同意，COEP 无需再加限制。
- **`no-cors` 请求**（普通 `<img>`、经典 `<script>`、`<link rel=stylesheet>`、`<video>`）是 Web 最初“什么都能嵌”的模型：响应作为脚本无法直接读取的不透明数据落入你的进程。而 Spectre 让“无法直接读取”变得一文不值。

COEP 是针对跨源 `no-cors` 响应的策略。**Cross-Origin-Resource-Policy**（CORP）则是这类响应声明自己可被嵌入到哪里的方式：`same-origin`、`same-site` 或 `cross-origin`。CORP 比 COEP 更早出现，并且即使没有 COEP 也会被强制执行：`CORP: same-origin` 对所有人都会阻止其他源嵌入。

COEP 的取值：`unsafe-none`（默认）；`require-corp`（没有 CORP 的跨源 `no-cors` 响应会被当作 `CORP: same-origin` 处理，因而被阻止）；`credentialless`（据 MDN，Chrome 96、Firefox 119 支持，Safari 不支持）。在 `credentialless` 下，跨源 `no-cors` 请求会不带 Cookie 等凭据发送，响应即使没有 CORP 也会被接受。背后的道理是：不带凭据取回的响应，任何服务器自己也能取到，因此其中不包含值得窃取的用户秘密。

### 实验 C：逐行转写 Fetch 规范的资源策略检查

Fetch 规范中的 “cross-origin resource policy internal check” 短到可以直接转写：

```js
// corp-check.mjs
// The Fetch spec's "cross-origin resource policy internal check", transcribed.
// site() is a toy eTLD+1 (last two labels); real browsers use the Public Suffix List.
const site = host => host.split('.').slice(-2).join('.');

function corpCheck({ origin, coep, url, corp, withCredentials, forNavigation = false }) {
  const req = new URL(origin), res = new URL(url);
  if (forNavigation && coep === 'unsafe-none') return 'allowed';
  let policy = ['same-origin', 'same-site', 'cross-origin'].includes(corp) ? corp : null;
  if (policy === null) {
    if (coep === 'credentialless' && (withCredentials || forNavigation)) policy = 'same-origin';
    if (coep === 'require-corp') policy = 'same-origin';
  }
  switch (policy) {
    case null:
    case 'cross-origin': return 'allowed';
    case 'same-origin': return req.origin === res.origin ? 'allowed' : 'BLOCKED';
    case 'same-site':
      return site(req.hostname) === site(res.hostname) &&
             (req.protocol === 'https:' || res.protocol !== 'https:') ? 'allowed' : 'BLOCKED';
  }
}

const origin = 'https://app.example.com';
const cases = [
  ['CDN image, no CORP',              { url: 'https://cdn.other.net/a.png' }],
  ['CDN image, no CORP, cookies sent', { url: 'https://cdn.other.net/a.png', withCredentials: true }],
  ['CDN image, CORP cross-origin',    { url: 'https://cdn.other.net/a.png', corp: 'cross-origin' }],
  ['sibling host, CORP same-site',    { url: 'https://img.example.com/a.png', corp: 'same-site' }],
  ['sibling host, CORP same-origin',  { url: 'https://img.example.com/a.png', corp: 'same-origin' }],
  ['cross-origin iframe, no CORP',    { url: 'https://widget.other.net/', forNavigation: true }],
];
const policies = ['unsafe-none', 'credentialless', 'require-corp'];
console.log('case'.padEnd(36), policies.map(p => p.padEnd(15)).join(''));
for (const [name, c] of cases) {
  console.log(name.padEnd(36),
    policies.map(coep => corpCheck({ origin, coep, ...c }).padEnd(15)).join(''));
}
```

```text
case                                 unsafe-none    credentialless require-corp
CDN image, no CORP                   allowed        allowed        BLOCKED
CDN image, no CORP, cookies sent     allowed        BLOCKED        BLOCKED
CDN image, CORP cross-origin         allowed        allowed        allowed
sibling host, CORP same-site         allowed        allowed        allowed
sibling host, CORP same-origin       BLOCKED        BLOCKED        BLOCKED
cross-origin iframe, no CORP         allowed        BLOCKED        BLOCKED
```

如何解读这张表：

- **第 1 行与第 2 行的对比就是 `credentialless` 的全部思想。** 只有未经个性化的响应才可接受。在 `credentialless` 下，浏览器发送跨源 `no-cors` 请求时会省略凭据，所以实际上你会落在第 1 行。第 2 行是针对“确实来自带凭据请求的响应”的兜底。
- **第 5 行：即使在 `unsafe-none` 下，CORP 也会被强制执行。** 给与用户相关的 API 响应和图片加上 `CORP: same-origin`，无论是否隔离都值得做。这也能阻止其他站点把你需要登录态的资源拉进它们的进程。
- **第 6 行：`credentialless` 不覆盖 iframe。** 对于导航，规范在 `credentialless` 下把缺失的 CORP 视为 `same-origin`。隔离页面中的跨源 iframe 必须自己发送 CORP，并且按照 HTML 规范的 COEP 规则，发送与隔离兼容的 COEP，整棵框架树一路向下都要如此。第三方组件几乎从不这样做。这是实践中最大的障碍，第 5 节会介绍几个“逃生口”。
- **`same-site` 会拒绝 https 页面加载的 http 响应**（代码中的最后一个条件）。对 CORP 而言，混合协议永远不算同站。

真实浏览器在这个核心之外还会做更多：CORP 在重定向后针对最终响应检查；不透明响应阻断（[ORB](https://github.com/annevk/orb)，Chromium CORB 的后继者）会单独拒绝把 JSON、HTML 等响应交给期望图片或脚本的 `no-cors` 上下文；违规报告会发送到 `report-to` 端点。

### Worker 与 embedder policy

很多部署都在 Worker 上以令人困惑的方式失败。根据 HTML 的 Worker 处理模型：

- **专用 Worker** 的 embedder policy 来自它自己的脚本响应。如果所有者文档的 COEP 与隔离兼容，而 Worker 脚本的不兼容，HTML 的 “check a global object's embedder policy” 算法会把 Worker 的响应变成网络错误，并发出一条 `worker initialization` 违规报告。Worker 脚本要和页面一样带上 COEP 响应头。用 `blob:` URL 创建的 Worker 则继承创建者的策略容器。
- 如果所有者未隔离，专用 Worker 的 `crossOriginIsolated` 会被强制设为 `false`；Worker 从 `data:` URL 加载时也一样。
- **共享 Worker 和 Service Worker** 不是专用 Worker，由它们自己的 COEP 响应头决定其代理集群是否被隔离。
- Worker 脚本本来就必须同源（或是 `blob:`/`data:`）。常见的 `new Worker('https://cdn.../worker.js')` 写法无论是否隔离都行不通。

这样得到的 Worker 就可以和页面共享内存：

```js
// main.js (page served with COOP same-origin + COEP require-corp)
const sab = new SharedArrayBuffer(Int32Array.BYTES_PER_ELEMENT * 1024);
const ring = new Int32Array(sab);
const worker = new Worker('/decoder-worker.js', { type: 'module' });  // also served with COEP
worker.postMessage({ sab });          // would throw DataCloneError without isolation

// decoder-worker.js
self.onmessage = ({ data: { sab } }) => {
  const ring = new Int32Array(sab);
  // ... produce frames into the ring buffer, then wake the consumer
  Atomics.store(ring, 0, 1);
  Atomics.notify(ring, 0);
};
```

在主线程上不允许调用 `Atomics.wait`（窗口代理不能阻塞），所以页面一侧要用 `Atomics.waitAsync`，或者在 `requestAnimationFrame` 回调里轮询。这是主线程的设计约束，与隔离无关。

## 5. 逃生口：credentialless iframe 与 Document-Isolation-Policy

要求整棵框架树和所有弹窗都配合，对许多真实应用来说过于严格，于是浏览器增加了作用范围更窄的工具。

### credentialless iframe（Chromium）

`<iframe credentialless src="https://widget.example/">`（[Chrome 110](https://developer.chrome.com/blog/iframe-credentialless)，早期称为 “anonymous iframe”）会在一个新的临时上下文中加载该框架：Cookie 罐是空的，`localStorage`、IndexedDB 和 Cache Storage 位于一个独立分区，顶层文档离开时即被清除。由于其中不可能加载任何个性化内容，它不受 COEP 嵌入规则约束。credentialless 属性会被嵌套的 iframe 继承；从中打开的弹窗相当于设置了 `noopener`；在其内部 `window.credentialless === true`。

它适合地图、视频播放器和公开的嵌入内容，不适合依赖用户在第三方处登录的场景，比如带账号的评论组件，或需要读取会话的“使用 ... 支付”按钮。

### Document-Isolation-Policy（Chromium 桌面版）

`Document-Isolation-Policy`（[说明与规范](https://wicg.github.io/document-isolation-policy/)，[已在 Chrome 137 桌面版发布](https://developer.chrome.com/blog/document-isolation-policy)）把决策单位从整个 BCG 缩小到单个文档：

```http
Document-Isolation-Policy: isolate-and-credentialless
```

- 该文档自身获得 `crossOriginIsolated === true`。浏览器用进程隔离来支撑这一点，而不是要求其他窗口远离。
- 对页面其余部分没有要求。它可以打开跨源弹窗并保留引用，可以嵌入任意 iframe，也可以被非隔离的父页面嵌入。
- 它自己的跨源 `no-cors` 子资源遵循 `isolate-and-require-corp` 或 `isolate-and-credentialless`，效果与同名的 COEP 取值相同。
- 隔离的框架不能同步操作非隔离的同源框架，两者之间通过 `postMessage` 通信。

[Intent to Ship](https://groups.google.com/a/chromium.org/g/blink-dev/c/cFuPRXcpc84) 只列出了桌面平台（由于进程模型不同，Android 还需要更多工作），并指出其他浏览器厂商尚未表示要实现。把它当作渐进增强：与 COOP+COEP 方案或单线程回退一起发送，并以 `crossOriginIsolated` 作为行为开关。

### 如何选择机制

| 需求 | COOP `same-origin` + COEP `require-corp` | COOP + COEP `credentialless` | Document-Isolation-Policy |
| --- | --- | --- | --- |
| 引擎支持 | Chrome 83、Firefox 79、Safari 15.2 | Chrome 96、Firefox 119；Safari 不支持 | Chrome 137 桌面版 |
| 没有 CORP 的跨源图片/脚本 | 被阻止 | 不带 Cookie 加载 | 取决于模式 |
| 保留引用的跨源弹窗 | 不行 | 不行 | 可以 |
| 任意第三方 iframe | 仅当其发送 CORP + COEP | 仅当其发送 CORP + COEP（或用 credentialless iframe） | 可以 |
| 作用范围 | 整个标签页（BCG） | 整个标签页（BCG） | 单个文档 |

## 6. 部署

### 把响应头加在正确的响应上

策略头属于**文档**（COOP、COEP）和 **Worker 脚本**（COEP），CORP 属于**子资源**。配置示例：

```nginx
# nginx: isolated app under /studio/, assets on the same origin
location /studio/ {
    add_header Cross-Origin-Opener-Policy  "same-origin" always;
    add_header Cross-Origin-Embedder-Policy "require-corp" always;
    add_header Cross-Origin-Resource-Policy "same-origin" always;
    try_files $uri $uri/ /studio/index.html;
}
```

注意 nginx 的 `add_header` 指令不会被一个自己也声明了 `add_header` 的 `location` 继承。很多“某些文件上响应头不见了”的故障都源于这条规则。

```js
// Express
app.use('/studio', (req, res, next) => {
  res.set({
    'Cross-Origin-Opener-Policy': 'same-origin',
    'Cross-Origin-Embedder-Policy': 'require-corp',
    'Cross-Origin-Resource-Policy': 'same-origin',
  });
  next();
});
```

```js
// vite.config.js: the dev server and preview need the headers too,
// otherwise the app is isolated in production but not on localhost (or the reverse)
export default {
  server:  { headers: { 'Cross-Origin-Opener-Policy': 'same-origin',
                        'Cross-Origin-Embedder-Policy': 'require-corp' } },
  preview: { headers: { 'Cross-Origin-Opener-Policy': 'same-origin',
                        'Cross-Origin-Embedder-Policy': 'require-corp' } },
};
```

对于你能控制的 CDN 上的资源，加上 `Cross-Origin-Resource-Policy: cross-origin`（公开资源），或者发送 CORS 响应头并用 `crossorigin` 加载。对于你无法控制的第三方资源，在提供方支持时优先使用 CORS 模式（`<img crossorigin>`、`<script crossorigin>`），否则在 Chromium 和 Firefox 中可以选择 `credentialless`。

### 无法设置响应头的静态托管

GitHub Pages 这类托管不允许设置响应头。广泛使用的变通方案是 [coi-serviceworker](https://github.com/gzuidhof/coi-serviceworker)：一个 Service Worker 拦截导航和子资源请求，在返回的响应上加上 COOP 和 COEP，首次访问时会自动重新加载一次。之所以可行，是因为策略头是从页面实际收到的响应中读取的，而 Service Worker 可以合成这个响应（拦截模型见 [Service Worker 那篇文章](/blog/177-service-worker-lifecycle-caching-strategies/zh_CN)）。代价是实实在在的：首次访问在重新加载前没有隔离；脚本必须由你自己的源提供（不能来自 CDN）；需要安全上下文；绕过 Service Worker 的强制刷新会让页面处于非隔离状态。永远以 `crossOriginIsolated` 作为判断依据，而不是“Service Worker 已安装”。

### 先用仅报告模式灰度

1. 发送 `Cross-Origin-Embedder-Policy-Report-Only: require-corp; report-to="coep"` 和 `Cross-Origin-Opener-Policy-Report-Only: same-origin; report-to="coop"`，并配上 `Reporting-Endpoints` 响应头。收集一个发布周期的报告。COEP 报告会给出 `blockedURL` 和 `destination`；COOP 报告会给出本会出问题的导航或属性。
2. 逐条修复：给自己的资源加 CORP 或 CORS，把第三方标签切换到 CORS 模式，替换或包装 iframe，把基于弹窗的流程改为重定向。
3. 如果只有一个功能需要线程，就只隔离一个**路由**，而不是整个站点。`/studio/` 下的编辑器可以隔离，营销页、结账和登录保持原样。COOP 按顶层文档生效，在它们之间导航只是切换 BCG。
4. 正式启用，继续收集报告，并保留单线程回退。浏览器之间存在差异（Safari 不支持 `credentialless`，Document-Isolation-Policy 仅限 Chromium 桌面版），而应用内 WebView 之类的嵌入环境可能根本不授予隔离。

### 真实场景

- **带 pthreads 的 WebAssembly。** Emscripten 的 [pthreads 支持](https://emscripten.org/docs/porting/pthreads.html)建立在 `SharedArrayBuffer` 之上，所以任何用 `-pthread` 编译的 C/C++ 代码库（编解码器、物理引擎、SQLite 构建、图像处理）都需要隔离才能启动线程。要么发布两套构建，要么使用能回退到单线程的构建。
- **图像与媒体工具。** web.dev 的 [COOP/COEP 指南](https://web.dev/articles/coop-coep)提到 Squoosh 通过 COOP 和 COEP 使用 WebAssembly 线程。浏览器内的编码工具都遵循同样的模式：隔离工具本身，外壳保持非隔离。
- **内存测量。** `performance.measureUserAgentSpecificMemory()` 能按框架归因返回内存占用，并且要求隔离。
- **不为功能、只为加固。** 即使永远用不上 `SharedArrayBuffer`，`COOP: same-origin-allow-popups`（或 `same-origin`）加上敏感响应上的 `CORP: same-origin` 也值得部署，因为它切断了 XS-Leaks 和 Spectre 类攻击所依赖的窗口引用与嵌入路径。

## 7. 故障处置手册

| 症状 | 可能原因 | 检查 | 修复 |
| --- | --- | --- | --- |
| `SharedArrayBuffer is not defined` | 页面未隔离 | 在控制台查看 `self.crossOriginIsolated`；查看**文档**的响应头 | 给 HTML 响应（以及开发服务器）加上 COOP + COEP |
| `postMessage(sab)` 时 `DataCloneError` | 发送方上下文未隔离（通常是 iframe） | 在该框架内查看 `crossOriginIsolated`；iframe 上是否有 `allow="cross-origin-isolated"` | 隔离整条框架链，或使用 Document-Isolation-Policy |
| 启用 COEP 后图片或脚本消失 | 跨源 `no-cors` 响应没有 CORP | DevTools Network：`blocked:NotSameOriginAfterDefaultedToSameOriginByCoep` | 自有资源加 CORP，用 `crossorigin` + CORS，或用 `credentialless` |
| 第三方 iframe 空白 | 该框架缺少 CORP/COEP | destination 为 `iframe` 的 COEP 报告 | credentialless iframe、请供应商支持，或把嵌入移到非隔离页面 |
| OAuth 弹窗一去不回 | COOP 把弹窗放进了新的 BCG，`window.opener` 为 `null` | COOP 报告 `navigation-to-response` / `navigation-from-response` | 改用重定向流程；只隔离需要的路由 |
| Worker 启动失败 | Worker 脚本缺少兼容的 COEP | 类型为 `worker initialization` 的 COEP 报告 | 给 Worker 脚本加上相同的 COEP |
| 本地正常线上异常（或反之） | 只在一个环境设置了响应头，或 CDN 剥离/缓存了它们 | 在各环境中对 HTML 执行 `curl -sI` | 在边缘层设置响应头；`vite preview` / 预发环境也要配置 |
| 刷新一次后才隔离 | 通过 Service Worker 注入响应头 | 首次访问时的 `crossOriginIsolated` | 尽量使用真实响应头；否则接受现状，并以该标志作为开关 |
| `performance.now()` 差值呈阶梯状 | 未隔离（100 µs 下限）或有意加入的抖动 | `crossOriginIsolated` | 属于预期行为；不要让产品逻辑依赖低于 100 µs 的计时 |

## 检查清单

- 先判断你需要的是能力（共享内存、Wasm 线程、精确计时、内存测量）还是只需要加固。后者需要的改动少得多。
- 只隔离可行的最小范围：一个路由或一个子域名，而不是整个产品。
- 在所有环境（包括开发和预览服务器）中，给文档和 Worker 脚本发送 COOP `same-origin` 和 COEP。
- 给每个自有子资源加上 CORP（私有资源用 `same-origin`，公开 CDN 资源用 `cross-origin`）或正确的 CORS。
- 从仅报告模式的响应头和一个 `Reporting-Endpoints` 收集端开始；报告清净之后再正式启用。
- 在隔离页面上把基于弹窗的集成改为重定向，或者把它们留在非隔离页面。
- 在支持的浏览器中使用 `credentialless` COEP 和 credentialless iframe，把 Document-Isolation-Policy 当作 Chromium 桌面版的增强。不要指望其中任何一个能单独覆盖所有浏览器。
- 用 `crossOriginIsolated` 做特性检测，发布并监控单线程回退。

## 总结

- Spectre 意味着只要有足够精确的时钟，代码就能读取自己进程中的任何东西。`SharedArrayBuffer` 计数器就能造出这样的时钟（实验 A 中约 11 ns），这就是浏览器在 2018 年禁用共享内存、如今只把它交给跨源隔离上下文的原因。
- “跨源隔离”是浏览上下文组和代理集群的属性：顶层文档的 COOP `same-origin` 加上每个文档的兼容 COEP，会带来一种隔离模式；只有在有能力的平台上的 `"concrete"` 模式，再加上 `cross-origin-isolated` 权限策略，才授予 `self.crossOriginIsolated` 所报告的能力。
- 该能力把守着 `SharedArrayBuffer` 的序列化（删除全局变量只是兼容措施），把 `performance.now()` 的精度下限从 100 µs 降到 5 µs，并启用内存测量。
- COOP 决定谁能共享你的窗口关系图。在 `same-origin` 下，只有同源且同为 `same-origin` 的文档能留在组内，这正是 OAuth 弹窗失效的原因。`same-origin-allow-popups` 和 `noopener-allow-popups` 是加固工具，不是隔离。
- COEP 决定什么可以进入你的进程：跨源 `no-cors` 响应需要 CORP（`require-corp`），或者必须不带凭据获取（`credentialless`）。iframe 和专用 Worker 脚本自身必须带有兼容的策略。CORP `same-origin` 在所有站点上都会被强制执行。
- credentialless iframe 和 Document-Isolation-Policy 在 Chromium 中放宽了“全有或全无”的模型。部署时先用仅报告模式，只隔离最小范围，并始终保留非隔离的回退方案。

## 参考资料

- WHATWG HTML 标准：[cross-origin opener policies](https://html.spec.whatwg.org/multipage/browsers.html#cross-origin-opener-policies)、[embedder policies](https://html.spec.whatwg.org/multipage/browsers.html#coep)、[浏览上下文组与跨源隔离模式](https://html.spec.whatwg.org/multipage/document-sequences.html#browsing-context-group-set)、[代理集群](https://html.spec.whatwg.org/multipage/webappapis.html#integration-with-the-javascript-agent-cluster-formalism)、[SharedArrayBuffer 的结构化序列化](https://html.spec.whatwg.org/multipage/structured-data.html#structuredserializeinternal)、[Worker 处理模型](https://html.spec.whatwg.org/multipage/workers.html#worker-processing-model)
- WHATWG Fetch 标准：[Cross-Origin-Resource-Policy 与跨源资源策略检查](https://fetch.spec.whatwg.org/#cross-origin-resource-policy-header)；[Opaque Response Blocking](https://github.com/annevk/orb)
- W3C [High Resolution Time](https://w3c.github.io/hr-time/)（coarsen time：默认 100 µs，跨源隔离时 5 µs）
- WICG [Document-Isolation-Policy](https://wicg.github.io/document-isolation-policy/)；Chrome for Developers，[Document Isolation Policy](https://developer.chrome.com/blog/document-isolation-policy)；[Intent to Ship](https://groups.google.com/a/chromium.org/g/blink-dev/c/cFuPRXcpc84)
- MDN：[Cross-Origin-Opener-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Opener-Policy)、[Cross-Origin-Embedder-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Embedder-Policy)、[browser-compat-data](https://github.com/mdn/browser-compat-data)
- web.dev：[Making your website "cross-origin isolated" using COOP and COEP](https://web.dev/articles/coop-coep)、[Why you need "cross-origin isolated" for powerful features](https://web.dev/articles/why-coop-coep)；Chrome for Developers：[SharedArrayBuffer updates in Android Chrome 88 and Desktop Chrome 92](https://developer.chrome.com/blog/enabling-shared-array-buffer/)、[Iframe credentialless](https://developer.chrome.com/blog/iframe-credentialless)
- Paul Kocher 等，[Spectre Attacks: Exploiting Speculative Execution](https://spectreattack.com/spectre.pdf)，IEEE S&P 2019
- Michael Schwarz、Clémentine Maurice、Daniel Gruss 与 Stefan Mangard，[Fantastic Timers and Where to Find Them: High-Resolution Microarchitectural Attacks in JavaScript](https://gruss.cc/files/fantastictimers.pdf)，Financial Cryptography 2017
- Ben L. Titzer 与 Jaroslav Sevcik，[A year with Spectre: a V8 perspective](https://v8.dev/blog/spectre)，2019
- Charles Reis、Alexander Moshchuk 与 Nasko Oskov，[Site Isolation: Process Separation for Web Sites within the Browser](https://www.usenix.org/conference/usenixsecurity19/presentation/reis)，USENIX Security 2019
- W3C，[Post-Spectre Web Development](https://www.w3.org/TR/post-spectre-webdev/)
- [Emscripten pthreads](https://emscripten.org/docs/porting/pthreads.html)；[coi-serviceworker](https://github.com/gzuidhof/coi-serviceworker)
