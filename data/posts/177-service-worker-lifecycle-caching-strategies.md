---
title: "Service Workers in Depth: Lifecycle, Fetch Interception, Cache Storage Strategies, Navigation Preload and Safe Updates"
tag: javascript
description: How a service worker is registered, scoped and moved through installing, installed, activating and activated; why a new version waits and why reloading the only tab does not release it; what skipWaiting and clients.claim really change and why controllerchange fires before your activate handler finishes; how the browser checks for updates (byte-for-byte comparison, updateViaCache, the 24-hour rule); how fetch interception, respondWith and the Cache Storage API behave (atomic addAll, no expiry, Vary, 206 and POST rejections, opaque response padding); cache-first, network-first and stale-while-revalidate compared; navigation preload and the Static Routing API for removing boot cost; and production scenarios such as stale app shells, missing chunks, logout, kill switches and quota, with reproducible experiments in Chrome 156
date: "2026-12-02T11:45:00.000Z"
---

## Goal

A service worker is a script the browser runs on its own thread, separate from any page, that sits between your pages and the network. Once it controls a page, every request that page makes (the HTML navigation, scripts, images, `fetch()` calls, even cross-origin ones) is first offered to the worker as a `fetch` event, and the worker may answer from a cache, from the network, from a synthesized `Response`, or not at all.

That is enormous power, and it is easy to misuse. Most service worker incidents are not about the fetch handler logic. They are about **time**: which version of the worker is running, which version of the HTML and JavaScript it serves, and when the browser decides to replace it. Typical production problems:

- users keep seeing an old version of the app for days after a deploy;
- an old cached `index.html` references hashed chunks that the CDN no longer has, and lazy routes fail with chunk load errors;
- a broken worker is deployed and the site stays broken even after the bug is fixed on the server;
- the cache quietly grows to hundreds of megabytes because of opaque third-party responses;
- a user logs out, and the next person on the same machine sees cached personal data;
- navigations become *slower* after adding a worker, because the worker has to boot before the network request starts.

This article goes through the mechanisms underneath:

1. Registration, scope and the secure-context requirement.
2. The lifecycle: installing, installed (waiting), activating, activated, redundant.
3. `skipWaiting()`, `clients.claim()` and `controllerchange`.
4. How updates are detected: byte-for-byte comparison, `updateViaCache`, and when checks happen.
5. Fetch interception: what is intercepted, `respondWith()` rules, what bypasses the worker.
6. The Cache Storage API and how it differs from the HTTP cache.
7. Caching strategies and their trade-offs, with measured behavior.
8. Navigation preload and the Static Routing API.
9. Storage, quota and opaque responses.
10. Production scenarios and runbooks, and a checklist.

The experiments use a 100-line Node.js HTTP server on `localhost:8177` and Google Chrome 156.0.8078.47 driven by puppeteer-core 26.0.0 on a Debian x86-64 machine. The server logs every request with its `Service-Worker`, `Service-Worker-Navigation-Preload` and `Cache-Control` headers and can switch the worker version, change API data or simulate an outage by dropping connections. Output shown below is copied from those runs. Where a behavior is specified, the article cites the specification; where it is an implementation detail, it says so.

## 1. Registration and scope

```js
// page.js
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js', { scope: '/', updateViaCache: 'imports' })
    .then((reg) => console.log('registered for', reg.scope))
    .catch((err) => console.error('registration failed', err));
}
```

A few rules from the [Service Workers specification](https://www.w3.org/TR/service-workers/):

- **Secure context only.** Registration works on HTTPS origins and on `http://localhost` (which is treated as potentially trustworthy). A worker that can rewrite every response must not be injectable over plain HTTP.
- **Same origin.** The script URL must have the same origin as the page.
- **Scope.** A registration is keyed by `(storage key, scope URL)`. The default scope is the directory of the script: `/static/sw.js` controls `/static/...` only. To control a wider path from a script in a subdirectory, the server must send `Service-Worker-Allowed: /` with the script response. This is why most sites serve the worker from the root.
- **Longest scope wins.** If `/` and `/admin/` both have registrations, a navigation to `/admin/users` is matched to the `/admin/` registration.

`register()` is idempotent for the same script URL and scope: calling it on every page load is fine and just returns the existing registration (and triggers an update check, see section 4).

A registration has three slots, each holding at most one worker: `installing`, `waiting` and `active`. Most of the confusion around updates goes away once you picture those three slots.

## 2. The lifecycle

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

**install** fires once per worker version. It is where you precache the files the new version needs. `event.waitUntil(promise)` extends the event; if the promise rejects, the install fails and the new worker is thrown away while the old one keeps running. That is a safety property: a version that could not download its app shell never takes over.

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

**activate** fires when the worker becomes the active one. This is the place to delete caches that belonged to older versions and to migrate IndexedDB schemas, because the old worker can no longer be using them.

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

**Workers are not long-lived.** The browser starts a worker to deliver an event and stops it when it has been idle for a while (the timeout is browser-specific). Global variables do not survive. Anything that must persist goes into Cache Storage or IndexedDB.

### Experiment 1: the first visit is not controlled

The page registers the worker and watches its `statechange` events:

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

Even after the worker is `activated`, `navigator.serviceWorker.controller` is still `null`, and a `fetch('/api/cache-first')` from the page went straight to the server. A page's controller is decided when the page's navigation is handled; a page that loaded without a worker stays uncontrolled for its lifetime unless the worker calls `clients.claim()`. After a reload:

```text
## after reload
controller: http://localhost:8177/sw.js | preload v1
[{"path":"/","preload":"true","sw":null,"cc":"max-age=0"}]
```

Now the page is controlled, and the navigation was served by the worker using navigation preload (section 8): the server saw `Service-Worker-Navigation-Preload: true`.

### Experiment 2: a new version waits, and reload does not release it

The server switches to a byte-different `sw.js` (v2). The page calls `registration.update()`:

```text
## E3 update: byte-different sw.js with max-age=86400
new worker state: installing
active=true waiting=true waiting.state=installed
[{"path":"/sw.js","preload":null,"sw":"script","cc":"max-age=0"},{"path":"/app.css","preload":null,"sw":null,"cc":null}]
after plain reload: waiting still=true | preload v1
```

v2 installed (and precached `/app.css`), then stopped in the `waiting` slot. Reloading the tab did not activate it, and the reloaded page was still served by v1 (`preload v1`).

That surprises many people. The reason is the overlap during navigation: when you reload, the current document stays alive until the response for the new document arrives, so there is never a moment with zero clients using v1. The new document is fetched through v1 and becomes a v1 client. The waiting worker activates only when **every** window and worker controlled by v1 is gone: close all tabs of the site, or navigate them away, and v2 takes over on the next visit.

The rule exists for correctness. If v2 took over a page that was loaded by v1, the page's JavaScript (built for v1's caches and APIs) would suddenly be talking to a worker that has deleted those caches.

## 3. skipWaiting, clients.claim and controllerchange

Two methods change the default:

- `self.skipWaiting()` (in the worker): do not wait for old clients to go away; activate as soon as install finishes. The [MDN page](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerGlobalScope/skipWaiting) notes that it is usually used with `clients.claim()`.
- `self.clients.claim()` (in the worker, during or after activate): make this worker the controller of all in-scope clients that are currently uncontrolled or controlled by a different worker. See [Clients.claim()](https://developer.mozilla.org/en-US/docs/Web/API/Clients/claim).

```text
after ready, controller=false
after clients.claim(), controller=true
```

That is Experiment 1 repeated with `clients.claim()`: the first-visit page becomes controlled without a reload.

Calling `skipWaiting()` on the waiting v2 from Experiment 2:

```text
after skipWaiting: controllerchange fired, controller version=v2, cache keys=["static-v1","api","static-v2"]
```

Two observations:

1. The page got a `controllerchange` event and its controller is now v2. **The JavaScript already running in the page is still v1 code.** Its lazy routes, its expectations about API shapes and cache names are from v1. This is why `skipWaiting()` + `claim()` unconditionally is risky for single-page applications: an old page is now served by a new worker, which may have deleted the old precache or serve a new `index.html` whose chunks the old router does not know.
2. When `controllerchange` fired, `static-v1` still existed. The specification's Activate algorithm sets the worker's state to `activating`, then updates the controller of each client and queues `controllerchange`, and only then dispatches the `activate` event. So a page cannot assume that cleanup in `activate` has finished when it sees the new controller.

### The update prompt pattern

The common safe pattern is to let the user decide when to switch:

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

When the user clicks, the page asks the worker to skip waiting, receives `controllerchange`, and reloads, so that page code and worker version match again. If several tabs are open, each receives `controllerchange`; the `reloading` guard avoids loops in a single tab, and you may choose to reload only the focused tab and show a banner in the others. Workbox's `workbox-window` wraps exactly this flow ([Handling service worker updates](https://developer.chrome.com/docs/workbox/handling-service-worker-updates)).

When is unconditional `skipWaiting()` fine? When the worker is backwards compatible with every page version that can still be open: for example, a worker that only does runtime caching of images and keeps cache names stable, or a site of mostly independent documents where each navigation loads fresh HTML.

## 4. How updates are detected

An update check means the browser fetches the registered script URL again and compares it byte for byte with the installed one. If anything differs, the new script is installed as a new worker. Since Chrome 78, scripts pulled in with `importScripts()` are part of the comparison too ([Fresher service workers, by default](https://developer.chrome.com/blog/fresher-sw)). Changing only a comment is a change; changing a file the worker *fetches at runtime* (say `/app.css`) is not.

Checks happen:

- on a navigation to a page in scope;
- when `register()` is called (with the same URL it just checks);
- when `registration.update()` is called;
- on functional events such as `push` and `sync`, if the last check was more than 24 hours ago.

### updateViaCache and the HTTP cache

Before Chrome 68, update requests went through the HTTP cache, so serving `sw.js` with `Cache-Control: max-age=600` delayed updates by up to ten minutes, and the max-age was capped at 24 hours so nobody could be stuck forever. Since Chrome 68 the default (`updateViaCache: 'imports'`) bypasses the HTTP cache for the top-level script while imported scripts still use it. The options are:

| `updateViaCache` | top-level `sw.js` | `importScripts()` files |
| --- | --- | --- |
| `'imports'` (default) | always revalidated with the network | may come from HTTP cache |
| `'all'` | may come from HTTP cache | may come from HTTP cache |
| `'none'` | always network | always network |

The experiment server sends `sw.js` with `Cache-Control: max-age=86400`. Both the initial fetch and the update check reached the server, and Chrome marked them with `Service-Worker: script` and `Cache-Control: max-age=0`:

```text
{"path":"/sw.js","preload":null,"sw":"script","cc":"max-age=0"}
```

An `update()` with no byte change also reached the server and produced nothing:

```text
## E4 no-change update check
installing=false waiting=false
[{"path":"/sw.js","preload":null,"sw":"script","cc":"max-age=0"}]
```

Practical consequences:

- Still serve `sw.js` with `Cache-Control: no-cache` (or `max-age=0`). Your CDN is a cache too: an edge that serves a stale `sw.js` delays updates no matter what the browser does.
- Keep the worker file URL **stable**. Do not put a content hash in the worker file name (`sw.3f9c2a.js`): the old worker's pages register the old URL, and the browser keeps checking that URL forever. Put version identifiers *inside* the file.
- A long-lived single-page application never navigates, so it never triggers a navigation-based check. Call `reg.update()` on an interval or on `visibilitychange`.

## 5. Fetch interception

Once a client is controlled, the browser dispatches a `fetch` event for:

- navigations to URLs in the worker's scope (`request.mode === 'navigate'`);
- every subresource request made by a controlled client, **including cross-origin requests** (fonts from a CDN, analytics, third-party APIs).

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

Rules that matter:

- **`respondWith()` must be called synchronously** during event dispatch. You can pass it a promise that resolves later, but you cannot decide to call it after an `await`. If no handler calls it, the browser performs the request normally, as if there were no worker (the request still paid for dispatching the event and, if needed, booting the worker).
- **Returning early is a feature.** Requests you do not understand (POST, range requests for video, third-party scripts, server-sent events) are best left to the browser.
- The promise must resolve to a `Response`. Rejecting, or resolving with `Response.error()`, results in a network error for the page.
- `event.clientId` identifies the client making the request; for navigations, `event.resultingClientId` identifies the document that will be created.
- **A hard reload bypasses the worker.** In the experiment, after a Shift+Reload (`page.reload({ ignoreCache: true })`):

```text
## E5 hard reload bypass
after shift-reload controller: null
```

The specification makes a force-refreshed page uncontrolled. That is the user's escape hatch, and it is also why "it works after Ctrl+Shift+R" during an incident is a strong signal that a worker is serving stale content.

## 6. Cache Storage is not the HTTP cache

`caches` (the `CacheStorage` interface, also available in pages) is a programmatic store of `Request` → `Response` pairs. It does not replace the HTTP cache; it sits in front of it. A `fetch()` made by the worker goes through the HTTP cache as usual, so a response can be served by the worker's cache, or by the HTTP cache behind it, or by the network.

The semantics differ from the HTTP cache in ways that bite. Experiment 3 exercises them:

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

Reading that line by line:

- **Only GET.** `put()` with a POST request throws. Offline writes need IndexedDB plus a replay queue (Background Sync where available).
- **No partial responses.** A 206 cannot be stored, so caching media that the `<video>` element requests with `Range` headers requires storing the full 200 response and slicing it yourself (Workbox has `workbox-range-requests` for this).
- **`put()` stores errors.** A 500 response was stored without complaint. Always check `response.ok` (or allow `status === 0` deliberately for opaque responses) before putting, or a single bad deploy can be cached for the long term.
- **`addAll()` is atomic.** One failed URL (`/missing-404`) made the whole call reject and stored nothing (only the earlier `/e` entry remained). That is what makes install-time precaching safe, and also why one missing file in your precache list blocks every update.
- **Query strings matter** unless you ask for `ignoreSearch`.
- **`Vary` is honored** on match unless you pass `ignoreVary`.
- **No expiry.** `Cache-Control` and `Expires` on a stored response are ignored; the entry stays until you delete it. Eviction, versioning and size limits are your code's responsibility.

## 7. Caching strategies and trade-offs

The [Offline Cookbook](https://web.dev/articles/offline-cookbook) and the [Workbox strategies overview](https://developer.chrome.com/docs/workbox/caching-strategies-overview) name the classic recipes.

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

`res.clone()` is required because a body can be read only once: one copy goes to the cache, the other to the page. `event.waitUntil()` in stale-while-revalidate keeps the worker alive until the background refresh is stored, even after the response has been handed back.

### Experiment 4: three strategies against changing data

The `/api/*` endpoint returns `{"data": N}` and the harness increments `N` between calls. For each strategy: call once, bump the data, call again, wait 200 ms, call a third time, then make the server drop connections and call a fourth time.

```text
cache-first   | 1st: {"data":2} | after bump: {"data":2} | 3rd: {"data":2} | server down: {"data":2}
network-first | 1st: {"data":4} | after bump: {"data":5} | 3rd: {"data":5} | server down: {"data":5}
swr           | 1st: {"data":6} | after bump: {"data":6} | 3rd: {"data":7} | server down: {"data":7}
```

- **Cache-first** never saw new data. Perfect for immutable, content-hashed assets (`/assets/app.3f9c2a.js`), wrong for anything that changes under a stable URL.
- **Network-first** was always fresh and fell back to the last good value when the server was down. It costs a full round trip on every request, and on a "lie-fi" connection (connected but not delivering) it waits for the timeout before falling back. Good for HTML and for API reads where freshness matters.
- **Stale-while-revalidate** served the previous value immediately and updated the cache in the background, so the change showed up one request later. During the outage it served the cached value and the failed refresh was swallowed. Good for avatars, non-critical API data, fonts' CSS, anything where "one visit behind" is acceptable.

The full table:

| Strategy | Latency on hit | Freshness | Offline | Typical use |
| --- | --- | --- | --- | --- |
| Cache only | cache | only what was precached | yes | precached app shell |
| Network only | network | always | no | POST, analytics, auth flows |
| Cache first | cache | never updates by itself | yes | hashed static assets, fonts |
| Network first (+ timeout) | network | fresh | stale fallback | HTML navigations, important reads |
| Stale-while-revalidate | cache | one request behind | yes | avatars, non-critical data |

A useful frame: a service worker strategy is an explicit, per-route version of what `Cache-Control` already offers (`immutable`, `no-cache`, `stale-while-revalidate=`). If the HTTP cache already does what you need, adding a worker only adds boot cost and a new class of staleness bugs. A worker pays off when you need behavior HTTP caching cannot express: offline fallbacks, an app shell for navigations, composing responses, or controlling exactly what is kept.

## 8. The boot cost, navigation preload and static routes

A worker that is not running must be started before it can handle a `fetch` event. Jake Archibald's [navigation preload article](https://web.dev/blog/navigation-preload) puts typical boot time around 50 ms on desktop, around 250 ms on mobile, and over 500 ms in extreme cases. For a cache-first response that is a good deal; for a network-first navigation it is pure added latency, because the network request cannot start until the worker runs and calls `fetch()`.

**Navigation preload** lets the browser start the navigation request in parallel with booting the worker:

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

The preload request carries `Service-Worker-Navigation-Preload: true` (seen in Experiment 1's server log), and `navigationPreload.setHeaderValue()` lets you change that value, for example to ask the server for only the page body when the worker already has the shell. If you enable preload, use `event.preloadResponse`; otherwise the browser has made the request for nothing. Support listed in the article: Chrome 59, Edge 18, Firefox 99, Safari 15.4. Workbox exposes it in [workbox-navigation-preload](https://developer.chrome.com/docs/workbox/navigation-preload).

**Static Routing API.** Since Chrome 123 a worker can declare routes in its install event that the browser evaluates *without* starting the worker ([announcement](https://developer.chrome.com/blog/service-worker-static-routing), [MDN `addRoutes()`](https://developer.mozilla.org/en-US/docs/Web/API/InstallEvent/addRoutes)):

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

Conditions can combine `urlPattern`, `requestMethod`, `requestMode`, `requestDestination`, `runningStatus`, plus `or` and `not`; sources are `"network"`, `"cache"`, `"fetch-event"`, `"race-network-and-fetch-handler"` or `{ cacheName }`. MDN marks it as limited availability, so treat it as progressive enhancement over the fetch handler.

## 9. Storage, quota and opaque responses

Cache Storage shares the origin's quota with IndexedDB and other storage. According to [MDN's quota page](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria), Chromium-based browsers allow an origin up to 60% of the total disk, and WebKit-based browser apps from macOS 14 and iOS 17 allow around 60% as well (around 15% for other apps embedding web content). Storage is "best-effort" by default and can be evicted under pressure; `navigator.storage.persist()` asks for persistent mode. `navigator.storage.estimate()` reports usage.

**Opaque responses** are cross-origin responses fetched with `mode: 'no-cors'` (for example an `<img>` or a `<script>` from a CDN without CORS). The worker can store and return them, but it cannot read their status or body:

```text
no-cors cross-origin: type=opaque status=0 ok=false bodyReadable=""
cache usage bytes: before=512 after opaque(17-byte body)=14268518 after same body same-origin=14269030
```

The body is 17 bytes. Stored as an opaque response, Chrome 156 charged about 14.3 MB against the origin's quota in this run; the same 17 bytes stored as a normal same-origin response added 512 bytes. Browsers pad opaque responses so that a page cannot learn the size of a cross-origin resource by measuring quota; the Workbox documentation's [storage quota page](https://developer.chrome.com/docs/workbox/understanding-storage-quota) describes "around 7 megabytes" per opaque response in Chrome. The exact padding is an implementation detail that varies; the lesson is stable: **a few hundred cached opaque responses can consume gigabytes of quota**, and because `status` is 0 you cannot even tell whether you stored an error page. Prefer CORS (`crossorigin` attributes and `Access-Control-Allow-Origin` on the CDN), and cap runtime caches by entry count.

## 10. Production scenarios

### The stale app shell and missing chunks

An SPA precaches `index.html`, which references `/assets/main.a1b2.js`, which lazily imports `/assets/settings.c3d4.js`. A deploy replaces all hashed files on the CDN. A user with the old worker opens the app: the old shell and `main.a1b2.js` come from cache, then the router imports `settings.c3d4.js`, which is neither precached nor on the CDN any more. Result: a chunk load error on that route.

Defenses, in order of strength:

1. **Keep old hashed assets on the CDN** for a retention window (weeks), never delete on deploy. Hashed files never collide, so this is cheap.
2. **Precache the full build output** per version (every chunk, not just the entry), with a revisioned manifest (Workbox `precacheAndRoute(self.__WB_MANIFEST)` generated at build time). An old worker then serves a complete, consistent old version.
3. **Network-first for navigations** with an offline fallback, so online users always get the current HTML.
4. Handle `vite:preloadError` / chunk load errors in the router by reloading once.

### Shipping a broken worker: the kill switch

If a worker caches the wrong thing, fixing the server is not enough: clients keep using the cached responses. Because the browser rechecks `sw.js` on navigation, you can always replace it. Two options:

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

Or send the [`Clear-Site-Data`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Clear-Site-Data) header from a response the browser will see (for example the logout or an account endpoint): `"storage"` unregisters service workers and clears origin storage such as IndexedDB and local storage, and `"cache"` clears the browser cache for the origin. Pair it with explicit `caches.delete()` calls from the page so the outcome does not depend on how a given browser maps those directives. This is the reason never to serve `sw.js` itself from a path the worker caches, and never to return 404 for `sw.js` without a plan: a 404 on the update check leaves the existing worker in place. Keep a no-op worker ready in your repository.

### Logout and personalized responses

Runtime caching of `/api/me` or of server-rendered personalized HTML means that data survives logout. Either never cache authenticated responses (network-only for those routes), or delete the relevant caches on logout (`caches.delete('runtime')` from the page, plus a `Clear-Site-Data: "cache", "storage"` header on the logout response). Partition caches by user ID if offline personal data is a requirement.

### Third-party requests

A worker that calls `respondWith(fetch(event.request))` for every request "just to be safe" adds overhead to every third-party request and changes error behavior (a rejected `fetch` becomes a network error from the worker). Leave origins you do not own alone unless you have a concrete reason (for example caching a font CDN with CORS).

### Long-lived tabs

Dashboards and mail clients stay open for days and never navigate. Call `registration.update()` periodically, show an update prompt, and design workers to remain compatible with the previous page version for at least one release.

### How it fits with other mechanisms

- **HTTP cache:** works without any script; prefer it whenever it is sufficient.
- **bfcache:** restores a whole page from memory on back/forward without any request; a worker does not help there ([bfcache](https://web.dev/articles/bfcache)).
- **Speculation rules prefetch/prerender:** make the *next* navigation fast while online; a worker makes navigations work offline and lets you shape responses. They solve different problems and can be used together.

## Checklist

- Serve `sw.js` from the root, at a stable URL, with `Cache-Control: no-cache`, and make sure the CDN does not cache it longer.
- Precache with `addAll()` (atomic) in `install`; delete old caches in `activate`; version cache names.
- Do not call `skipWaiting()` unconditionally in SPAs; use an update prompt and reload on `controllerchange`.
- Never assume `activate` cleanup has finished when `controllerchange` fires.
- Only call `respondWith()` for requests you deliberately handle; skip non-GET and third-party requests.
- Check `response.ok` before `cache.put()`; avoid caching opaque responses; cap runtime caches.
- Cache-first only for content-hashed URLs; network-first with a timeout for HTML; stale-while-revalidate where one-visit-behind is fine.
- Enable navigation preload if navigations go to the network; consider static routes in Chromium.
- Keep old hashed assets on the CDN; precache all chunks of a version.
- Keep a kill-switch worker in the repo; know how to use `Clear-Site-Data`.
- Clear user-specific caches on logout.
- Call `registration.update()` periodically in long-lived apps.

## Summary

- A registration holds up to three workers: installing, waiting and active. A page is controlled only if its navigation was handled by a worker, or if a worker calls `clients.claim()`.
- A new version waits until no client uses the old one; reloading the only tab does not release it because the old document stays alive until the new one is fetched (through the old worker). `skipWaiting()` removes the wait at the price of running old page code against a new worker, and `controllerchange` fires before the `activate` handler finishes.
- Updates are a byte-for-byte comparison of `sw.js` and its imported scripts; since Chrome 68 the top-level script bypasses the HTTP cache by default, but CDNs and hashed worker URLs can still freeze clients.
- Cache Storage stores only GET, rejects 206 and `Vary: *`, stores errors if you let it, never expires entries, and makes `addAll()` atomic. Opaque responses are padded heavily against quota (about 14.3 MB for a 17-byte body in Chrome 156 here).
- Strategy choice is a freshness/latency/offline trade-off per route; measured, cache-first never updated, network-first was always fresh, and stale-while-revalidate was exactly one request behind.
- Worker boot time is real; navigation preload and static routes remove it from the critical path.
- In production, most service worker pain is version skew. Keep old assets, precache complete versions, prompt for updates, and keep a kill switch.

## References

- W3C, [Service Workers](https://www.w3.org/TR/service-workers/) and the [living specification on GitHub](https://w3c.github.io/ServiceWorker/) (lifecycle, Activate algorithm, update algorithm, `updateViaCache`, static routing)
- WHATWG, [Fetch Standard](https://fetch.spec.whatwg.org/) (request modes, opaque responses) and [Storage Standard](https://storage.spec.whatwg.org/)
- MDN: [Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API), [skipWaiting()](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerGlobalScope/skipWaiting), [Clients.claim()](https://developer.mozilla.org/en-US/docs/Web/API/Clients/claim), [updateViaCache](https://developer.mozilla.org/en-US/docs/Web/API/ServiceWorkerRegistration/updateViaCache), [FetchEvent.preloadResponse](https://developer.mozilla.org/en-US/docs/Web/API/FetchEvent/preloadResponse), [NavigationPreloadManager](https://developer.mozilla.org/en-US/docs/Web/API/NavigationPreloadManager), [InstallEvent.addRoutes()](https://developer.mozilla.org/en-US/docs/Web/API/InstallEvent/addRoutes), [Service-Worker-Allowed](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Service-Worker-Allowed), [Clear-Site-Data](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Clear-Site-Data), [Storage quotas and eviction criteria](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)
- Jake Archibald, [The service worker lifecycle](https://web.dev/articles/service-worker-lifecycle), [Speed up service worker with navigation preloads](https://web.dev/blog/navigation-preload), [The Offline Cookbook](https://web.dev/articles/offline-cookbook)
- Jeff Posnick, [Fresher service workers, by default](https://developer.chrome.com/blog/fresher-sw) (Chrome 68 HTTP cache change, Chrome 78 importScripts comparison)
- Chrome for Developers, [Service Worker Static Routing API](https://developer.chrome.com/blog/service-worker-static-routing) (Chrome 123)
- Workbox: [documentation](https://developer.chrome.com/docs/workbox), [Caching strategies overview](https://developer.chrome.com/docs/workbox/caching-strategies-overview), [Handling service worker updates](https://developer.chrome.com/docs/workbox/handling-service-worker-updates), [Navigation preload](https://developer.chrome.com/docs/workbox/navigation-preload), [Understanding storage quota](https://developer.chrome.com/docs/workbox/understanding-storage-quota)
- web.dev, [Back/forward cache](https://web.dev/articles/bfcache)
