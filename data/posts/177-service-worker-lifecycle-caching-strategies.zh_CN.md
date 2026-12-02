---
title: "深入 Service Worker：生命周期、请求拦截、Cache Storage 缓存策略、导航预加载与安全更新"
tag: javascript
description: Service Worker 如何注册、如何确定作用域，又如何经历 installing、installed、activating、activated 各个状态；为什么新版本会进入等待，为什么刷新唯一的标签页也无法让它接管；skipWaiting 与 clients.claim 实际改变了什么，为什么 controllerchange 会在 activate 处理函数完成之前触发；浏览器如何检查更新（逐字节比较、updateViaCache、24 小时规则）；fetch 拦截、respondWith 与 Cache Storage API 的行为细节（addAll 的原子性、条目永不过期、Vary、拒绝 206 与 POST、不透明响应的配额填充）；缓存优先、网络优先与 stale-while-revalidate 的对比；用导航预加载和静态路由 API 消除启动开销；以及旧应用外壳、缺失 chunk、登出、紧急下线开关和配额等生产场景——并附一组基于 Chrome 156 的可复现实验
date: "2026-12-02T11:45:00.000Z"
---

## 目标

Service Worker 是浏览器在独立线程上运行的一段脚本，它不属于任何页面，而是位于页面与网络之间。一旦它控制了某个页面，这个页面发出的每一个请求（HTML 导航、脚本、图片、`fetch()` 调用，甚至跨源请求）都会先以 `fetch` 事件的形式交给它；它可以从缓存应答、从网络应答、用一个手工构造的 `Response` 应答，也可以完全不管。

这种能力非常强大，也非常容易用错。绝大多数 Service Worker 事故并不出在 fetch 处理逻辑本身，而是出在**时间**上：当前运行的是哪个版本的 Worker，它返回的是哪个版本的 HTML 和 JavaScript，浏览器又在什么时候决定替换它。典型的生产问题包括：

- 发布之后，用户连续几天看到的仍然是旧版本；
- 缓存中的旧 `index.html` 引用了 CDN 上已经不存在的带哈希 chunk，懒加载路由报 chunk 加载错误；
- 上线了一个有问题的 Worker，服务端修好之后网站依然是坏的；
- 由于第三方的不透明响应，缓存悄悄膨胀到几百 MB；
- 用户登出后，同一台机器上的下一个人看到了缓存里的个人数据；
- 加上 Worker 之后导航反而*变慢*，因为必须先启动 Worker 才能发出网络请求。

本文逐一拆解其底层机制：

1. 注册、作用域与安全上下文要求。
2. 生命周期：installing、installed（等待中）、activating、activated、redundant。
3. `skipWaiting()`、`clients.claim()` 与 `controllerchange`。
4. 更新如何被发现：逐字节比较、`updateViaCache`，以及检查发生的时机。
5. 请求拦截：哪些请求会被拦截、`respondWith()` 的规则、哪些情况会绕过 Worker。
6. Cache Storage API 与 HTTP 缓存的区别。
7. 缓存策略及其取舍，附实测行为。
8. 导航预加载与静态路由 API。
9. 存储、配额与不透明响应。
10. 生产场景与处置手册，以及一份检查清单。

实验环境：一台 Debian x86-64 机器，`localhost:8177` 上运行一个约 100 行的 Node.js HTTP 服务器，用 puppeteer-core 26.0.0 驱动 Google Chrome 156.0.8078.47。服务器会记录每个请求的 `Service-Worker`、`Service-Worker-Navigation-Preload` 和 `Cache-Control` 请求头，并且可以切换 Worker 版本、修改 API 数据，或通过直接断开连接来模拟故障。下文展示的输出均直接复制自这些运行结果。规范明确规定的行为会引用规范；属于实现细节的，会明确说明。

## 1. 注册与作用域

```js
// page.js
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js', { scope: '/', updateViaCache: 'imports' })
    .then((reg) => console.log('registered for', reg.scope))
    .catch((err) => console.error('registration failed', err));
}
```

[Service Workers 规范](https://www.w3.org/TR/service-workers/)中的几条规则：

- **只能在安全上下文中使用。** 注册只在 HTTPS 源和 `http://localhost`（被视为潜在可信）上有效。一个能改写所有响应的脚本，绝不能允许通过明文 HTTP 被注入。
- **同源。** 脚本 URL 必须与页面同源。
- **作用域。** 一个注册以 `(存储键, 作用域 URL)` 为键。默认作用域是脚本所在目录：`/static/sw.js` 只能控制 `/static/...`。如果想让子目录中的脚本控制更大的路径，服务器必须在脚本响应中带上 `Service-Worker-Allowed: /`。这就是大多数网站把 Worker 放在根路径的原因。
- **最长作用域优先。** 如果 `/` 和 `/admin/` 都有注册，那么导航到 `/admin/users` 时匹配的是 `/admin/` 那个注册。

对同一个脚本 URL 和作用域，`register()` 是幂等的：每次页面加载都调用它没有问题，它只会返回已有的注册（并触发一次更新检查，见第 4 节）。

一个注册有三个槽位，每个最多放一个 Worker：`installing`、`waiting` 和 `active`。只要脑子里有这三个槽位的图景，围绕更新的大部分困惑就会消失。

## 2. 生命周期

```text
  register()/update()
         |
         v
   [parsed] --> installing --(install ok)--> installed ("waiting")
                    |                               |
              (install fails)            (no clients use old active,
                    v                     or skipWaiting() called)
                redundant                           v
                                              activating --> activated
                                                                 |
                                                     (replaced by newer)
                                                                 v
                                                             redundant
```

**install** 对每个 Worker 版本只触发一次，是预缓存新版本所需文件的地方。`event.waitUntil(promise)` 会延长事件；如果 promise 被拒绝，安装失败，新 Worker 被丢弃，旧的继续运行。这是一条安全属性：一个连自己的应用外壳都下载不全的版本，永远不会接管页面。

```js
const VERSION = 'v2';
const STATIC_CACHE = `static-${VERSION}`;

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(STATIC_CACHE).then((cache) =>
      cache.addAll(['/', '/app.css', '/app.3f9c2a.js', '/offline.html'])
    )
  );
});
```

**activate** 在 Worker 成为活动 Worker 时触发。这里适合删除属于旧版本的缓存、迁移 IndexedDB 的结构，因为旧 Worker 已经不可能再使用它们。

```js
self.addEventListener('activate', (event) => {
  event.waitUntil((async () => {
    const keep = new Set([STATIC_CACHE, 'runtime']);
    for (const key of await caches.keys()) {
      if (!keep.has(key)) await caches.delete(key);
    }
  })());
});
```

**Worker 不是常驻的。** 浏览器为了投递事件而启动 Worker，并在其空闲一段时间后将其停止（超时时间由浏览器决定）。全局变量不会保留，任何需要持久化的东西都要放进 Cache Storage 或 IndexedDB。

### 实验 1：首次访问不受控制

页面注册 Worker 并监听其 `statechange` 事件：

```text
## E1 lifecycle, first visit
controller before register: null
initial state: installing
-> installed
-> activating
-> activated
controller after activate (no claim): null
fetch handled by SW? no
```

即使 Worker 已经是 `activated`，`navigator.serviceWorker.controller` 仍然是 `null`，页面发出的 `fetch('/api/cache-first')` 直接到达了服务器。页面的控制者是在处理该页面的导航时决定的；一个在没有 Worker 时加载的页面，在整个生命周期内都不受控制，除非 Worker 调用 `clients.claim()`。刷新之后：

```text
## after reload
controller: http://localhost:8177/sw.js | preload v1
[{"path":"/","preload":"true","sw":null,"cc":"max-age=0"}]
```

现在页面受控了，导航由 Worker 借助导航预加载（第 8 节）完成：服务器看到了 `Service-Worker-Navigation-Preload: true`。

### 实验 2：新版本会等待，刷新并不能让它接管

服务器切换到一个字节不同的 `sw.js`（v2），页面调用 `registration.update()`：

```text
## E3 update: byte-different sw.js with max-age=86400
new worker state: installing
active=true waiting=true waiting.state=installed
[{"path":"/sw.js","preload":null,"sw":"script","cc":"max-age=0"},{"path":"/app.css","preload":null,"sw":null,"cc":null}]
after plain reload: waiting still=true | preload v1
```

v2 安装完成（并预缓存了 `/app.css`），然后停在 `waiting` 槽位。刷新标签页并没有激活它，刷新后的页面仍由 v1 提供（`preload v1`）。

这让很多人意外。原因在于导航期间的重叠：刷新时，当前文档会一直存活到新文档的响应到达为止，所以从来不存在“没有任何客户端使用 v1”的时刻。新文档是经由 v1 获取的，于是又成了 v1 的客户端。只有当 v1 控制的**所有**窗口和 Worker 都消失时（关闭该站点的所有标签页，或者让它们导航离开），等待中的 Worker 才会激活，v2 在下次访问时接管。

这条规则是为了正确性。如果 v2 接管了一个由 v1 加载的页面，页面里的 JavaScript（按 v1 的缓存和 API 编写）就会突然与一个已经删掉这些缓存的 Worker 对话。

## 3. skipWaiting、clients.claim 与 controllerchange

有两个方法可以改变默认行为：

- `self.skipWaiting()`（在 Worker 中调用）：不必等待旧客户端离开，安装一完成就激活。[MDN](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerGlobalScope/skipWaiting) 指出它通常与 `clients.claim()` 搭配使用。
- `self.clients.claim()`（在 Worker 中，activate 期间或之后调用）：让当前 Worker 成为作用域内所有“未受控或受其他 Worker 控制”的客户端的控制者。见 [Clients.claim()](https://developer.mozilla.org/en-US/docs/Web/API/Clients/claim)。

```text
after ready, controller=false
after clients.claim(), controller=true
```

这是加上 `clients.claim()` 后重做的实验 1：首次访问的页面不需要刷新就变成了受控状态。

对实验 2 中等待的 v2 调用 `skipWaiting()`：

```text
after skipWaiting: controllerchange fired, controller version=v2, cache keys=["static-v1","api","static-v2"]
```

两点观察：

1. 页面收到了 `controllerchange` 事件，控制者已经是 v2。**但页面中正在运行的 JavaScript 仍然是 v1 的代码。** 它的懒加载路由、对 API 结构和缓存名称的假设都来自 v1。这就是为什么在单页应用里无条件 `skipWaiting()` + `claim()` 很危险：旧页面现在由新 Worker 提供服务，而新 Worker 可能已经删除了旧的预缓存，或者返回一个新的 `index.html`，其中的 chunk 旧路由根本不认识。
2. `controllerchange` 触发时，`static-v1` 仍然存在。规范中的 Activate 算法先把 Worker 状态设为 `activating`，再更新每个客户端的控制者并排队 `controllerchange`，最后才派发 `activate` 事件。所以页面看到新控制者时，不能假设 `activate` 中的清理已经完成。

### 更新提示模式

常见的安全做法是让用户决定何时切换：

```js
// sw.js
self.addEventListener('message', (event) => {
  if (event.data?.type === 'SKIP_WAITING') self.skipWaiting();
});
```

```js
// page.js
const reg = await navigator.serviceWorker.register('/sw.js');

function promptWhenWaiting(worker) {
  showToast('A new version is available', {
    action: 'Reload',
    onClick: () => worker.postMessage({ type: 'SKIP_WAITING' }),
  });
}

if (reg.waiting) promptWhenWaiting(reg.waiting);
reg.addEventListener('updatefound', () => {
  const nw = reg.installing;
  nw.addEventListener('statechange', () => {
    // installed + an existing controller means "update", not "first install"
    if (nw.state === 'installed' && navigator.serviceWorker.controller) promptWhenWaiting(nw);
  });
});

let reloading = false;
navigator.serviceWorker.addEventListener('controllerchange', () => {
  if (reloading) return;
  reloading = true;
  window.location.reload(); // load v2 HTML and JS under the v2 worker
});
```

用户点击后，页面请求 Worker 跳过等待，收到 `controllerchange` 后刷新，使页面代码与 Worker 版本重新一致。如果打开了多个标签页，每个都会收到 `controllerchange`；`reloading` 标志避免单个标签页循环刷新，你也可以只刷新获得焦点的标签页，在其他标签页中显示横幅。Workbox 的 `workbox-window` 封装的正是这一流程（[Handling service worker updates](https://developer.chrome.com/docs/workbox/handling-service-worker-updates)）。

什么时候无条件 `skipWaiting()` 是可以的？当 Worker 与所有可能仍处于打开状态的页面版本都向后兼容时：例如只对图片做运行时缓存、缓存名称保持不变的 Worker，或者以相互独立的文档为主、每次导航都加载新 HTML 的网站。

## 4. 更新如何被发现

更新检查指的是浏览器重新获取注册时的脚本 URL，并与已安装版本逐字节比较；只要有任何差异，新脚本就会作为新 Worker 安装。从 Chrome 78 起，通过 `importScripts()` 引入的脚本也参与比较（[Fresher service workers, by default](https://developer.chrome.com/blog/fresher-sw)）。只改一行注释也算变化；而 Worker *在运行时获取的*文件（比如 `/app.css`）变化则不算。

检查发生在：

- 导航到作用域内的页面时；
- 调用 `register()` 时（URL 相同则只是检查）；
- 调用 `registration.update()` 时；
- 在 `push`、`sync` 等功能性事件中，如果距上次检查已超过 24 小时。

### updateViaCache 与 HTTP 缓存

Chrome 68 之前，更新请求会经过 HTTP 缓存，所以给 `sw.js` 设置 `Cache-Control: max-age=600` 会让更新最多延迟十分钟，而 max-age 上限为 24 小时，以免有人被永远卡住。Chrome 68 起，默认值 `updateViaCache: 'imports'` 会让顶层脚本绕过 HTTP 缓存，而被导入的脚本仍然使用它。三个取值：

| `updateViaCache` | 顶层 `sw.js` | `importScripts()` 文件 |
| --- | --- | --- |
| `'imports'`（默认） | 始终向网络重新验证 | 可能来自 HTTP 缓存 |
| `'all'` | 可能来自 HTTP 缓存 | 可能来自 HTTP 缓存 |
| `'none'` | 始终走网络 | 始终走网络 |

实验服务器给 `sw.js` 设置了 `Cache-Control: max-age=86400`。首次获取和更新检查都到达了服务器，并且 Chrome 给它们加上了 `Service-Worker: script` 和 `Cache-Control: max-age=0`：

```text
{"path":"/sw.js","preload":null,"sw":"script","cc":"max-age=0"}
```

一次没有字节变化的 `update()` 同样到达了服务器，但什么也没有发生：

```text
## E4 no-change update check
installing=false waiting=false
[{"path":"/sw.js","preload":null,"sw":"script","cc":"max-age=0"}]
```

实践上的结论：

- 仍然应该用 `Cache-Control: no-cache`（或 `max-age=0`）提供 `sw.js`。CDN 本身也是缓存：边缘节点返回旧的 `sw.js`，无论浏览器怎么做，更新都会被推迟。
- 保持 Worker 文件 URL **稳定**。不要把内容哈希放进 Worker 文件名（`sw.3f9c2a.js`）：旧 Worker 控制的页面注册的是旧 URL，浏览器会一直检查那个旧 URL。版本标识应该写在文件*内部*。
- 长时间打开的单页应用从不导航，也就永远不会触发基于导航的检查。可以定时，或在 `visibilitychange` 时调用 `reg.update()`。

## 5. 请求拦截

客户端一旦受控，浏览器会为以下请求派发 `fetch` 事件：

- 导航到 Worker 作用域内的 URL（`request.mode === 'navigate'`）；
- 受控客户端发出的每一个子资源请求，**包括跨源请求**（CDN 字体、统计脚本、第三方 API）。

```js
self.addEventListener('fetch', (event) => {
  const { request } = event;
  const url = new URL(request.url);

  if (request.method !== 'GET') return;                 // let the browser handle it
  if (url.origin !== self.location.origin) return;      // third parties: no interception

  if (request.mode === 'navigate') {
    event.respondWith(handleNavigation(event));
    return;
  }
  if (url.pathname.startsWith('/assets/')) {
    event.respondWith(cacheFirst(request));
    return;
  }
  // anything else: no respondWith, browser goes to the network as usual
});
```

需要注意的规则：

- **`respondWith()` 必须在事件派发期间同步调用。** 可以传入一个稍后才 resolve 的 promise，但不能在 `await` 之后才决定调用它。如果没有任何处理函数调用它，浏览器会像没有 Worker 一样正常发出请求（但这个请求仍然付出了派发事件以及必要时启动 Worker 的代价）。
- **提前 return 是一种能力。** 你不理解的请求（POST、视频的范围请求、第三方脚本、服务器推送事件）最好交给浏览器处理。
- promise 必须 resolve 为一个 `Response`。被拒绝或 resolve 为 `Response.error()`，页面会得到网络错误。
- `event.clientId` 标识发出请求的客户端；对导航请求，`event.resultingClientId` 标识即将创建的文档。
- **强制刷新会绕过 Worker。** 实验中执行 Shift+刷新（`page.reload({ ignoreCache: true })`）后：

```text
## E5 hard reload bypass
after shift-reload controller: null
```

规范规定强制刷新的页面不受控制。这是留给用户的逃生通道；也正因如此，事故期间“Ctrl+Shift+R 之后就好了”是 Worker 在返回过期内容的强烈信号。

## 6. Cache Storage 不是 HTTP 缓存

`caches`（`CacheStorage` 接口，页面中同样可用）是一个以编程方式管理的 `Request` → `Response` 存储。它并不替代 HTTP 缓存，而是位于其前面。Worker 发出的 `fetch()` 照常经过 HTTP 缓存，所以一个响应可能来自 Worker 的缓存、来自其后的 HTTP 缓存，或者来自网络。

它的语义与 HTTP 缓存有几处容易踩坑的差异。实验 3 逐一验证：

```text
put POST request: TypeError - Failed to execute 'put' on 'Cache': Request method 'POST' is unsupported
put 206 response: TypeError - Failed to execute 'put' on 'Cache': Partial response (status code 206) is unsupported
put Vary: *: TypeError - Failed to execute 'put' on 'Cache': Vary header contains *
put 500 response: ok
addAll with one 404: TypeError - Failed to execute 'addAll' on 'Cache': Request failed
keys after failed addAll: ["/e"]
match /q?v=2: false, with ignoreSearch: true
Vary mismatch match: false, ignoreVary: true
expired-by-headers entry still matched: true
```

逐行解读：

- **只支持 GET。** 用 POST 请求调用 `put()` 会抛异常。离线写入需要 IndexedDB 加一个重放队列（在支持的浏览器中可用 Background Sync）。
- **不支持部分响应。** 206 无法存储，因此要缓存 `<video>` 用 `Range` 请求头获取的媒体，就必须存完整的 200 响应再自行切片（Workbox 为此提供了 `workbox-range-requests`）。
- **`put()` 会存下错误响应。** 一个 500 响应被毫无怨言地存了进去。在 `put` 之前务必检查 `response.ok`（或者有意识地允许不透明响应的 `status === 0`），否则一次有问题的发布可能被长期缓存。
- **`addAll()` 是原子的。** 一个失败的 URL（`/missing-404`）导致整个调用被拒绝，什么也没存（只剩下之前的 `/e`）。这让安装阶段的预缓存是安全的，也意味着预缓存列表里只要缺一个文件，所有更新都会被卡住。
- **查询字符串参与匹配**，除非指定 `ignoreSearch`。
- **匹配时遵守 `Vary`**，除非传入 `ignoreVary`。
- **不会过期。** 已存储响应上的 `Cache-Control` 和 `Expires` 被忽略，条目会一直保留到你删除它。淘汰、版本管理和容量上限都是你的代码的责任。

## 7. 缓存策略及其取舍

[Offline Cookbook](https://web.dev/articles/offline-cookbook) 和 [Workbox 策略概览](https://developer.chrome.com/docs/workbox/caching-strategies-overview)给经典做法起了名字。

```js
async function cacheFirst(request) {
  const cache = await caches.open('runtime');
  const hit = await cache.match(request);
  if (hit) return hit;
  const res = await fetch(request);
  if (res.ok) cache.put(request, res.clone());
  return res;
}

async function networkFirst(request, timeoutMs = 3000) {
  const cache = await caches.open('runtime');
  try {
    const res = await Promise.race([
      fetch(request),
      new Promise((_, reject) => setTimeout(() => reject(new Error('timeout')), timeoutMs)),
    ]);
    if (res.ok) cache.put(request, res.clone());
    return res;
  } catch {
    return (await cache.match(request)) ?? Response.error();
  }
}

function staleWhileRevalidate(event) {
  const { request } = event;
  return (async () => {
    const cache = await caches.open('runtime');
    const hit = await cache.match(request);
    const refresh = fetch(request).then(async (res) => {
      if (res.ok) await cache.put(request, res.clone());
      return res;
    });
    event.waitUntil(refresh.catch(() => {}));  // keep the worker alive for the update
    return hit ?? refresh;
  })();
}
```

必须调用 `res.clone()`，因为响应体只能读取一次：一份进缓存，一份给页面。stale-while-revalidate 中的 `event.waitUntil()` 让 Worker 在响应已经返回之后继续存活，直到后台刷新写入缓存。

### 实验 4：三种策略应对变化的数据

`/api/*` 返回 `{"data": N}`，测量脚本在两次调用之间递增 `N`。每种策略：调用一次，更新数据，再调用，等待 200 ms 后第三次调用，然后让服务器断开连接，第四次调用。

```text
cache-first   | 1st: {"data":2} | after bump: {"data":2} | 3rd: {"data":2} | server down: {"data":2}
network-first | 1st: {"data":4} | after bump: {"data":5} | 3rd: {"data":5} | server down: {"data":5}
swr           | 1st: {"data":6} | after bump: {"data":6} | 3rd: {"data":7} | server down: {"data":7}
```

- **缓存优先**从未看到新数据。非常适合不可变、带内容哈希的资源（`/assets/app.3f9c2a.js`），但对于 URL 不变而内容会变的东西是错误的选择。
- **网络优先**始终是新的，服务器宕机时回退到最后一次成功的值。代价是每个请求都要完整往返一次；在“假在线”（连上了但传不动数据）的网络下，要等到超时才回退。适合 HTML 和对新鲜度要求高的 API 读取。
- **stale-while-revalidate** 立即返回上一个值，并在后台更新缓存，所以变化会晚一次请求才出现。故障期间它返回缓存值，失败的刷新被吞掉。适合头像、非关键 API 数据、字体 CSS 等“晚一次访问”可以接受的内容。

完整对比：

| 策略 | 命中时延迟 | 新鲜度 | 离线 | 典型用途 |
| --- | --- | --- | --- | --- |
| 仅缓存 | 缓存 | 仅限预缓存内容 | 是 | 预缓存的应用外壳 |
| 仅网络 | 网络 | 始终最新 | 否 | POST、统计、认证流程 |
| 缓存优先 | 缓存 | 自身永不更新 | 是 | 带哈希的静态资源、字体 |
| 网络优先（加超时） | 网络 | 最新 | 回退到旧值 | HTML 导航、重要读取 |
| stale-while-revalidate | 缓存 | 晚一次请求 | 是 | 头像、非关键数据 |

一个有用的视角：Service Worker 策略是 `Cache-Control` 已有能力（`immutable`、`no-cache`、`stale-while-revalidate=`）的显式、按路由版本。如果 HTTP 缓存已经能满足需求，引入 Worker 只会增加启动开销和一类新的过期问题。只有当你需要 HTTP 缓存表达不了的行为时，Worker 才值得：离线回退、导航用的应用外壳、组合响应，或者精确控制保留哪些内容。

## 8. 启动开销、导航预加载与静态路由

没有运行的 Worker 必须先启动，才能处理 `fetch` 事件。Jake Archibald 的[导航预加载文章](https://web.dev/blog/navigation-preload)给出的典型启动时间是桌面端约 50 ms、移动端约 250 ms，极端情况下超过 500 ms。对缓存优先的响应来说这很划算；对网络优先的导航来说则是纯粹增加的延迟，因为网络请求要等 Worker 运行起来并调用 `fetch()` 才能开始。

**导航预加载**让浏览器在启动 Worker 的同时发出导航请求：

```js
self.addEventListener('activate', (event) => {
  event.waitUntil(self.registration.navigationPreload?.enable());
});

async function handleNavigation(event) {
  try {
    const preloaded = await event.preloadResponse;   // undefined if not enabled
    if (preloaded) return preloaded;
    return await fetch(event.request);
  } catch {
    const cache = await caches.open(STATIC_CACHE);
    return cache.match('/offline.html');
  }
}
```

预加载请求带有 `Service-Worker-Navigation-Preload: true`（在实验 1 的服务器日志中可以看到），`navigationPreload.setHeaderValue()` 可以修改这个值，例如当 Worker 已经有外壳时，只向服务器请求页面主体。启用了预加载就要使用 `event.preloadResponse`，否则浏览器白白发出了一个请求。文中列出的支持情况：Chrome 59、Edge 18、Firefox 99、Safari 15.4。Workbox 通过 [workbox-navigation-preload](https://developer.chrome.com/docs/workbox/navigation-preload) 提供该能力。

**静态路由 API。** 从 Chrome 123 起，Worker 可以在 install 事件中声明路由，浏览器无需启动 Worker 就能执行这些路由（[发布说明](https://developer.chrome.com/blog/service-worker-static-routing)、[MDN `addRoutes()`](https://developer.mozilla.org/en-US/docs/Web/API/InstallEvent/addRoutes)）：

```js
self.addEventListener('install', (event) => {
  if (!event.addRoutes) return;   // other browsers: fall back to the fetch handler
  event.addRoutes([
    // images come from a named cache; if the cache is missing, the network is used
    { condition: { urlPattern: '/img/*', requestMethod: 'get' }, source: { cacheName: 'images' } },
    // form posts never touch the worker
    { condition: { urlPattern: '/form/*', requestMethod: 'post' }, source: 'network' },
    // articles go to the network if the worker is cold, otherwise to the fetch handler
    { condition: { urlPattern: '/articles/*', runningStatus: 'not-running' }, source: 'network' },
  ]);
});
```

条件可以组合 `urlPattern`、`requestMethod`、`requestMode`、`requestDestination`、`runningStatus`，以及 `or` 和 `not`；来源可以是 `"network"`、`"cache"`、`"fetch-event"`、`"race-network-and-fetch-handler"` 或 `{ cacheName }`。MDN 将其标记为有限可用，因此应把它当作 fetch 处理函数之上的渐进增强。

## 9. 存储、配额与不透明响应

Cache Storage 与 IndexedDB 等存储共享同一个源的配额。根据 [MDN 的配额页面](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)，基于 Chromium 的浏览器允许每个源使用最多总磁盘的 60%；从 macOS 14 和 iOS 17 起，基于 WebKit 的浏览器应用同样约为 60%（嵌入网页内容的其他应用约为 15%）。默认是“尽力而为”模式，存储压力大时可能被清除；`navigator.storage.persist()` 用于请求持久化模式，`navigator.storage.estimate()` 报告用量。

**不透明响应**是以 `mode: 'no-cors'` 获取的跨源响应（例如来自未开启 CORS 的 CDN 的 `<img>` 或 `<script>`）。Worker 可以存储并返回它们，但无法读取状态码或响应体：

```text
no-cors cross-origin: type=opaque status=0 ok=false bodyReadable=""
cache usage bytes: before=512 after opaque(17-byte body)=14268518 after same body same-origin=14269030
```

响应体只有 17 字节。作为不透明响应存储时，本次运行中 Chrome 156 向该源的配额计入了约 14.3 MB；同样的 17 字节作为普通同源响应存储只增加了 512 字节。浏览器会对不透明响应做填充，防止页面通过测量配额推断跨源资源的大小；Workbox 文档的[存储配额页面](https://developer.chrome.com/docs/workbox/understanding-storage-quota)描述 Chrome 中每个不透明响应约为 “7 MB”。具体填充量是会变化的实现细节，但结论是稳定的：**几百个缓存的不透明响应就可能吃掉几个 GB 的配额**，而且由于 `status` 为 0，你甚至无法判断存进去的是不是一个错误页。优先使用 CORS（`crossorigin` 属性加上 CDN 的 `Access-Control-Allow-Origin`），并按条目数限制运行时缓存。

## 10. 生产场景

### 过期的应用外壳与缺失的 chunk

某个单页应用预缓存了 `index.html`，它引用 `/assets/main.a1b2.js`，后者懒加载 `/assets/settings.c3d4.js`。一次发布替换了 CDN 上所有带哈希的文件。一个仍使用旧 Worker 的用户打开应用：旧外壳和 `main.a1b2.js` 来自缓存，路由随后导入 `settings.c3d4.js`，而它既没有被预缓存，也已经不在 CDN 上。结果是该路由出现 chunk 加载错误。

防御手段，按强度排序：

1. **在 CDN 上保留旧的带哈希资源**一段时间（数周），发布时绝不删除。带哈希的文件不会冲突，所以成本很低。
2. **按版本预缓存完整的构建产物**（每个 chunk，而不只是入口），使用构建时生成的带修订号清单（Workbox 的 `precacheAndRoute(self.__WB_MANIFEST)`）。这样旧 Worker 提供的是一个完整、一致的旧版本。
3. **导航使用网络优先**并带离线回退，在线用户总能拿到当前 HTML。
4. 在路由中处理 `vite:preloadError` / chunk 加载错误，出错时刷新一次。

### 发布了有问题的 Worker：紧急下线开关

如果 Worker 缓存了错误的内容，仅仅修好服务端是不够的：客户端会继续使用缓存的响应。由于浏览器会在导航时重新检查 `sw.js`，你总能替换掉它。两种做法：

```js
// sw.js: a no-op replacement that takes over and removes itself
self.addEventListener('install', () => self.skipWaiting());
self.addEventListener('activate', (event) => {
  event.waitUntil((async () => {
    for (const key of await caches.keys()) await caches.delete(key);
    await self.registration.unregister();
    for (const client of await self.clients.matchAll({ type: 'window' })) client.navigate(client.url);
  })());
});
```

或者在浏览器会收到的某个响应上（例如登出或账户接口）发送 [`Clear-Site-Data`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Clear-Site-Data) 响应头：`"storage"` 会注销 Service Worker 并清除 IndexedDB、localStorage 等源存储，`"cache"` 会清除该源的浏览器缓存。再配合页面中显式的 `caches.delete()` 调用，这样结果就不依赖于某个浏览器如何映射这些指令。也正因为如此，绝不要让 `sw.js` 本身落在 Worker 会缓存的路径上，也不要在没有预案的情况下让 `sw.js` 返回 404：更新检查遇到 404 时，现有 Worker 会原样保留。请在仓库里常备一个空操作的 Worker。

### 登出与个性化响应

对 `/api/me` 或服务端渲染的个性化 HTML 做运行时缓存，意味着这些数据在登出后依然存在。要么永不缓存需要认证的响应（这些路由使用仅网络），要么在登出时删除相关缓存（在页面中执行 `caches.delete('runtime')`，并在登出响应上加 `Clear-Site-Data: "cache", "storage"`）。如果确实需要离线的个人数据，就按用户 ID 划分缓存。

### 第三方请求

一个“为了保险”对所有请求都执行 `respondWith(fetch(event.request))` 的 Worker，会给每个第三方请求增加开销，并改变错误行为（被拒绝的 `fetch` 变成来自 Worker 的网络错误）。不属于你的源就别碰，除非有明确理由（例如对开启了 CORS 的字体 CDN 做缓存）。

### 长时间打开的标签页

仪表盘和邮件客户端会打开好几天且从不导航。要定期调用 `registration.update()`，显示更新提示，并让 Worker 至少在一个版本周期内与上一版页面保持兼容。

### 与其他机制的关系

- **HTTP 缓存：**不需要任何脚本；只要够用就优先使用它。
- **bfcache：**前进/后退时直接从内存恢复整个页面，不发任何请求；Worker 在这里帮不上忙（[bfcache](https://web.dev/articles/bfcache)）。
- **Speculation Rules 预取/预渲染：**在线时让*下一次*导航更快；Worker 则让导航在离线时也能工作，并让你塑造响应。二者解决的是不同问题，可以一起使用。

## 检查清单

- 从根路径、以稳定 URL 提供 `sw.js`，设置 `Cache-Control: no-cache`，并确认 CDN 不会更久地缓存它。
- 在 `install` 中用 `addAll()`（原子）预缓存；在 `activate` 中删除旧缓存；缓存名称带版本。
- 单页应用中不要无条件调用 `skipWaiting()`；使用更新提示，并在 `controllerchange` 时刷新。
- 永远不要假设 `controllerchange` 触发时 `activate` 的清理已经完成。
- 只对有意处理的请求调用 `respondWith()`；跳过非 GET 和第三方请求。
- `cache.put()` 之前检查 `response.ok`；避免缓存不透明响应；限制运行时缓存的大小。
- 缓存优先只用于带内容哈希的 URL；HTML 用带超时的网络优先；“晚一次”可接受的内容用 stale-while-revalidate。
- 如果导航要走网络，启用导航预加载；在 Chromium 中考虑静态路由。
- 在 CDN 上保留旧的带哈希资源；预缓存一个版本的所有 chunk。
- 仓库中常备紧急下线 Worker；了解如何使用 `Clear-Site-Data`。
- 登出时清除用户相关缓存。
- 长时间运行的应用中定期调用 `registration.update()`。

## 总结

- 一个注册最多持有三个 Worker：installing、waiting 和 active。只有当页面的导航由 Worker 处理，或者 Worker 调用了 `clients.claim()`，页面才受控。
- 新版本会等到没有任何客户端使用旧版本才激活；刷新唯一的标签页无法让它接管，因为旧文档会一直存活到新文档（经由旧 Worker）获取完成。`skipWaiting()` 去掉了等待，代价是旧页面代码要面对新 Worker；而且 `controllerchange` 会在 `activate` 处理函数完成之前触发。
- 更新是对 `sw.js` 及其导入脚本的逐字节比较；从 Chrome 68 起，顶层脚本默认绕过 HTTP 缓存，但 CDN 和带哈希的 Worker URL 仍然可能把客户端冻结在旧版本。
- Cache Storage 只存 GET，拒绝 206 和 `Vary: *`，只要你允许就会存下错误响应，条目永不过期，`addAll()` 是原子的。不透明响应在配额上被大幅填充（本次实验中 Chrome 156 对 17 字节的响应体计入约 14.3 MB）。
- 策略选择是按路由在新鲜度、延迟和离线能力之间取舍；实测中，缓存优先从不更新，网络优先始终最新，stale-while-revalidate 恰好晚一次请求。
- Worker 的启动时间是真实存在的；导航预加载和静态路由能把它从关键路径上移走。
- 在生产中，大部分 Service Worker 的痛苦都来自版本错位。保留旧资源、预缓存完整版本、提示用户更新，并准备好紧急下线开关。

## 参考资料

- W3C，[Service Workers](https://www.w3.org/TR/service-workers/) 以及 [GitHub 上持续更新的规范](https://w3c.github.io/ServiceWorker/)（生命周期、Activate 算法、更新算法、`updateViaCache`、静态路由）
- WHATWG，[Fetch Standard](https://fetch.spec.whatwg.org/)（请求模式、不透明响应）与 [Storage Standard](https://storage.spec.whatwg.org/)
- MDN：[Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API)、[skipWaiting()](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerGlobalScope/skipWaiting)、[Clients.claim()](https://developer.mozilla.org/en-US/docs/Web/API/Clients/claim)、[updateViaCache](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerRegistration/updateViaCache)、[FetchEvent.preloadResponse](https://developer.mozilla.org/en-US/docs/Web/API/FetchEvent/preloadResponse)、[NavigationPreloadManager](https://developer.mozilla.org/en-US/docs/Web/API/NavigationPreloadManager)、[InstallEvent.addRoutes()](https://developer.mozilla.org/en-US/docs/Web/API/InstallEvent/addRoutes)、[Service-Worker-Allowed](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Service-Worker-Allowed)、[Clear-Site-Data](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Clear-Site-Data)、[存储配额与清除标准](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)
- Jake Archibald，[The service worker lifecycle](https://web.dev/articles/service-worker-lifecycle)、[Speed up service worker with navigation preloads](https://web.dev/blog/navigation-preload)、[The Offline Cookbook](https://web.dev/articles/offline-cookbook)
- Jeff Posnick，[Fresher service workers, by default](https://developer.chrome.com/blog/fresher-sw)（Chrome 68 的 HTTP 缓存变更，Chrome 78 的 importScripts 比较）
- Chrome for Developers，[Service Worker Static Routing API](https://developer.chrome.com/blog/service-worker-static-routing)（Chrome 123）
- Workbox：[文档](https://developer.chrome.com/docs/workbox)、[Caching strategies overview](https://developer.chrome.com/docs/workbox/caching-strategies-overview)、[Handling service worker updates](https://developer.chrome.com/docs/workbox/handling-service-worker-updates)、[Navigation preload](https://developer.chrome.com/docs/workbox/navigation-preload)、[Understanding storage quota](https://developer.chrome.com/docs/workbox/understanding-storage-quota)
- web.dev，[Back/forward cache](https://web.dev/articles/bfcache)
