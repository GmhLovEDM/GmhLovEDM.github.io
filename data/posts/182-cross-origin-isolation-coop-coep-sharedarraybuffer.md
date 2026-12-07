---
title: "Cross-Origin Isolation in Depth: Spectre, COOP, COEP, CORP and How the Browser Earns Back SharedArrayBuffer"
tag: javascript
description: Why a web page needs two response headers before it may use SharedArrayBuffer, WebAssembly threads or a 5-microsecond clock — Spectre and the collapse of language-level confidentiality, why a shared counter is a nanosecond timer and why browsers disabled SharedArrayBuffer overnight in January 2018; the model the HTML spec actually uses (origins, sites, browsing context groups, agent clusters, processes and the none / logical / concrete isolation modes); Cross-Origin-Opener-Policy value by value with the full navigation and window.open() decision tables; Cross-Origin-Embedder-Policy, Cross-Origin-Resource-Policy and CORS, with the Fetch spec's resource-policy check transcribed into runnable code; credentialless COEP, credentialless iframes and Chrome's Document-Isolation-Policy; workers, iframes and permissions policy; deploying the headers on nginx, Express, Vite and static hosts that cannot set headers; and three reproducible experiments
date: "2026-12-07T10:36:21.000Z"
---

## Goal

Sooner or later a frontend team hits this wall: the WebAssembly build of a video encoder, a physics engine, SQLite or a CAD kernel works perfectly in single-threaded mode, but the multi-threaded build fails with `ReferenceError: SharedArrayBuffer is not defined`. The fix that every forum answer gives is two lines of configuration:

```http
Cross-Origin-Opener-Policy: same-origin
Cross-Origin-Embedder-Policy: require-corp
```

Then the real trouble starts:

- the "Sign in with ..." popup stops reporting back, because `window.opener` is suddenly `null`;
- avatars from a CDN, an analytics pixel and a YouTube embed silently disappear;
- the page works locally and breaks in production, or works in Chrome and Firefox and not in Safari;
- a dedicated worker refuses to start with an error that mentions an "embedder policy";
- on a static host that does not let you set headers at all, nothing seems possible.

None of this is arbitrary. Each symptom follows from one security argument: after Spectre, the browser cannot keep a secret from code that runs in the same process, so it only hands out precise clocks and shared memory to pages that can prove that **everything in their process agreed to be there**. COOP proves it for windows, COEP proves it for subresources and frames, and CORP and CORS are how individual resources give their consent.

This article starts with the attack, builds the HTML spec's model, goes through each header with the exact decision rules, and ends with deployment and incident playbooks. It sits next to the earlier posts on the [event loop](/blog/152-event-loop-tasks-microtasks-rendering/en), [service workers](/blog/177-service-worker-lifecycle-caching-strategies/en) and [memory ordering and atomics](/blog/156-memory-ordering-atomics-cpu-caches/en); the last one explains what `Atomics` guarantees once you have shared memory, this one explains how you get it.

Normative sources throughout are the [HTML Standard](https://html.spec.whatwg.org/) (COOP, COEP, cross-origin isolation, structured serialization), the [Fetch Standard](https://fetch.spec.whatwg.org/) (CORP and the resource policy check), the [High Resolution Time](https://w3c.github.io/hr-time/) specification and the WICG [Document-Isolation-Policy](https://wicg.github.io/document-isolation-policy/) incubation specification. Browser version numbers come from MDN's browser-compat-data.

## 1. Why the browser stopped trusting its own sandbox

### Spectre in one paragraph

Modern CPUs execute instructions speculatively: they guess the outcome of a branch and run ahead. If the guess was wrong the architectural results are discarded, but microarchitectural side effects, most importantly which cache lines were loaded, remain. [Spectre](https://spectreattack.com/spectre.pdf) (Kocher et al., IEEE S&P 2019) showed how to train a branch predictor so that code like

```js
if (i < array.length) {          // predicted "true" even when i is out of bounds
  const secret = array[i];        // speculative out-of-bounds read
  probe[secret * 4096];           // leaves a footprint in the cache that depends on secret
}
```

reads memory it is not allowed to read, and encodes the value into the cache state. The attacker then times accesses to each `probe` slot; the fast one reveals the byte. JavaScript bounds checks still hold architecturally. They just do not hold under speculation.

The V8 team's retrospective, [A year with Spectre](https://v8.dev/blog/spectre), splits every Spectre attack into two parts: leak data into hidden CPU state, then **extract it with a clock of sufficient precision**. Browsers attacked both. They added JIT mitigations (masking loads with a "poison" register on mispredicted paths) and they took away clocks. But the conclusion of that post is blunt: software mitigations were "an unsustainable path", some variants were "simply infeasible" to stop in software, and "Chrome's security model no longer assumes language-enforced confidentiality within a renderer process". The only robust defence is to keep secrets out of the attacker's process in the first place. That is [Site Isolation](https://www.usenix.org/conference/usenixsecurity19/presentation/reis) (Reis, Moshchuk and Oskov, USENIX Security 2019), which Chrome deployed on desktop in 2018.

### Why shared memory is a clock

Coarsening `performance.now()` is cheap. Per the V8 post, Chrome went from 5 µs to 100 µs and added jitter. But Schwarz et al. had already shown in [Fantastic Timers and Where to Find Them](https://gruss.cc/files/fantastictimers.pdf) (FC 2017) that a web page can build its own clock: put a counter in a `SharedArrayBuffer`, let a worker increment it in a tight loop, and read it from the main thread. The counter's rate is the clock's resolution, and no API coarsening applies to it. So in January 2018 all major browsers disabled `SharedArrayBuffer`.

### Experiment A: a nanosecond clock from a shared counter

You can reproduce the clock outside a browser with Node.js, which never restricted `SharedArrayBuffer`:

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

Three runs with Node 24 on an 8-vCPU Intel Xeon cloud VM:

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

A homemade clock with roughly 11 ns resolution, which separates a cached access from a likely-uncached one (about 24 ticks, a few hundred nanoseconds) with a two-thousand-iteration median. A 100 µs `performance.now()` cannot see either. This is a demonstration of the clock, not an attack. But it is exactly the clock that Spectre extraction needs, and why `SharedArrayBuffer` is now gated. (A first version of this script did not pre-fill the array and measured about 318 ticks for the "uncached" case. That number was page faults on first touch, not cache misses. Microbenchmarks lie in instructive ways.)

### How SharedArrayBuffer came back

The way back was to make shared memory available only where the process boundary already protects everything worth stealing:

- Chrome re-enabled `SharedArrayBuffer` on desktop in Chrome 68 relying on Site Isolation, and then, to align with other engines, [required cross-origin isolation on desktop from Chrome 92](https://developer.chrome.com/blog/enabling-shared-array-buffer/) (Android Chrome 88 already required it).
- Firefox 79 re-enabled it for cross-origin isolated documents, and Safari 15.2 shipped COOP, COEP and `SharedArrayBuffer` together.

The W3C note [Post-Spectre Web Development](https://www.w3.org/TR/post-spectre-webdev/) states the guiding principle: assume that any data that ends up in your process can be read by any code in your process. Cross-origin isolation is the opt-in mechanism that makes "what ends up in my process" a controlled set.

## 2. The model: who can share a process with whom

You cannot reason about COOP and COEP without four nested concepts from the HTML spec.

**Origin and site.** An origin is (scheme, host, port). A site is scheme plus registrable domain (eTLD+1 from the Public Suffix List): `https://a.example.com` and `https://b.example.com` are different origins but the same site.

**Browsing context group (BCG).** All windows that can obtain a scripting reference to each other: a tab, its iframes, popups it opened and their openers. `window.opener`, `window.open()` return values and `frames[i]` all stay inside a BCG. If two windows are in different BCGs, they have no references at all, not even cross-origin `WindowProxy` objects that only allow `postMessage`.

**Agent cluster.** Within a BCG, the set of realms that may share memory (a `SharedArrayBuffer` cannot leave its agent cluster). Normally keyed by site; with isolation, keyed by origin.

**Process.** This is the implementation's choice, not the spec's. But a browser can only put a BCG's documents into separate processes where the documents cannot reach each other synchronously, so BCG and agent-cluster boundaries are what make process boundaries possible.

The danger is now concrete. Without any headers, a page from `evil.example` can `window.open('https://bank.example/')`, keep the reference, and stay in the same BCG; it can embed `<img src="https://bank.example/statement.png">`, and that response, with the user's cookies, gets decoded in the attacker's process. With a 10 ns clock, a Spectre gadget in the attacker's script could read both.

### What "cross-origin isolated" means in the spec

The HTML spec gives every BCG and agent cluster a **cross-origin isolation mode**: `"none"`, `"logical"` or `"concrete"`. A BCG gets a non-`none` mode when its top-level document is navigated with a COOP of `same-origin` together with a COEP that is "compatible with cross-origin isolation" (`require-corp` or `credentialless`). The spec internally calls this combination `same-origin-plus-COEP`. Then:

- `"logical"` and `"concrete"` both apply the restrictions (agent clusters become origin-keyed, `document.domain` can no longer be set, embedded documents must satisfy COEP).
- Only `"concrete"` grants the **cross-origin isolated capability**. That is for platforms that can actually back the isolation with processes; the spec says `"logical"` is for platforms where "it is difficult to provide the security properties required".
- The capability also requires the document to be allowed the `cross-origin-isolated` permissions-policy feature. Its default allowlist is `self`, so a cross-origin iframe needs `<iframe allow="cross-origin-isolated">`.

`self.crossOriginIsolated` reports that capability, in windows and in workers.

### What the capability unlocks

| Gated behaviour | Without isolation | With isolation |
| --- | --- | --- |
| `SharedArrayBuffer` global | deleted from the global object at realm creation | present |
| `postMessage` of a `SharedArrayBuffer` | throws `DataCloneError` | shares memory with the receiving agent |
| WebAssembly threads (`shared` memory) | unusable across workers | usable |
| `performance.now()` resolution floor | 100 µs (or coarser) | 5 µs (or coarser) |
| `performance.measureUserAgentSpecificMemory()` | unavailable | available (Chromium) |
| `document.domain` setter | works (legacy) | no effect |

The first two rows come straight from the HTML spec: when the agent cluster's isolation mode is `"none"`, the spec deletes `SharedArrayBuffer` from the global object, with a note that this exists "for compatibility with web content". The note also points out that the constructor is still reachable through `new WebAssembly.Memory({ shared: true, initial: 0, maximum: 0 }).buffer.constructor`. Hiding the name was never the security boundary. The real gate is structured serialization: serializing a `SharedArrayBuffer` throws `DataCloneError` when the current settings object lacks the cross-origin isolated capability. One thread with shared memory is harmless. Two threads with the same memory make a clock. The timer floors come from the High Resolution Time "coarsen time" algorithm: 100 µs by default, 5 µs when cross-origin isolated, "or a higher implementation-defined value" in both cases.

Feature detection should therefore look at the capability, not at the global:

```js
const threaded = self.crossOriginIsolated === true && typeof SharedArrayBuffer === 'function';
const engine = threaded ? await import('./engine-mt.js') : await import('./engine-st.js');
```

## 3. Cross-Origin-Opener-Policy: cutting the window graph

COOP is a response header on top-level documents (it is ignored in iframes). It decides whether a navigation or popup stays in the current BCG or starts a fresh one. Starting a fresh one severs all references: the opener sees `popup.closed === true` and the popup sees `window.opener === null`.

Values, as defined in the HTML spec and documented on [MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Opener-Policy):

- `unsafe-none` (default): share a BCG with anyone who also does not care.
- `same-origin`: share a BCG only with same-origin documents that also send `same-origin`. This is the value cross-origin isolation requires.
- `same-origin-allow-popups`: like `same-origin`, but popups this document opens that have `unsafe-none` may stay in the group. This is for OAuth and payment popups where the opener needs a reference. It does not by itself enable isolation.
- `noopener-allow-popups` (Chrome 131, Safari 18.4): the document is always placed in a new BCG when opened, even by a same-origin opener. It exists to separate two applications that are stuck on one origin.

### Experiment B: the decision tables as code

The rules are compact enough to transcribe. Two policies "match" when both are `unsafe-none`, or when they are equal and the documents are same-origin. Navigations require matching policies. `window.open()` adds two special cases.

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

Output (each cell is "same-origin pair / cross-origin pair"):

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

These match MDN's two tables cell for cell. Three readings matter in practice:

1. **Row `same-origin` has a single `same`.** An isolated page cannot keep a reference to any popup that is not same-origin and also `same-origin`. That is why OAuth popups break: the identity provider's page lands in a new BCG, `window.opener` is `null` there, and the `opener.postMessage(token)` call that the SDK relies on goes nowhere. Use a redirect flow, or put the isolated app on its own route or origin and keep login on a non-isolated page.
2. **`same-origin-allow-popups` keeps popups but is not isolation.** It is the right choice for a page that wants protection from being opened and scripted by others (an XS-Leaks defence) and also needs a payment popup.
3. **COOP takes effect on navigation, and the browser may swap the process.** Navigating from a non-isolated page to an isolated one creates a new BCG. In Chromium this "browsing context group switch" usually also means a fresh renderer process.

COOP also supports `Cross-Origin-Opener-Policy-Report-Only` and a `report-to` parameter (Chrome 96, Safari 16.4 per MDN). Report-only mode is how you find the popups that would break before you break them. Report bodies have types such as `navigation-from-response` and, in report-only mode, `access-from-coop-page-to-openee`.

## 4. Cross-Origin-Embedder-Policy, CORP and CORS: consent for everything you load

COOP clears other windows out of your group. COEP handles everything you pull in: images, scripts, styles, fonts, media, iframes and worker scripts.

### no-cors versus cors

The key distinction is the request mode in the Fetch spec:

- **`cors` requests** (`fetch()` by default for cross-origin, `<img crossorigin>`, `<script type="module">`, fonts) succeed only if the server returns `Access-Control-Allow-Origin`. The server has already consented, so COEP has nothing to add.
- **`no-cors` requests** (plain `<img>`, classic `<script>`, `<link rel=stylesheet>`, `<video>`) are the web's original "embed anything" model: the response lands in your process as an opaque blob that script cannot read directly. Spectre makes "cannot read directly" worthless.

COEP is a policy on `no-cors` cross-origin responses. **Cross-Origin-Resource-Policy** (CORP) is how such a response declares where it may be embedded: `same-origin`, `same-site` or `cross-origin`. CORP predates COEP and is enforced even without it: `CORP: same-origin` blocks embedding by other origins for everyone.

COEP values: `unsafe-none` (default), `require-corp` (a cross-origin `no-cors` response without CORP is treated as if it had `CORP: same-origin`, so it is blocked), and `credentialless` (Chrome 96, Firefox 119, not Safari per MDN). With `credentialless`, a cross-origin `no-cors` request is sent without cookies and other credentials, and the response is accepted without CORP. The reasoning: a response fetched without credentials is what any server could fetch for itself, so it carries no user secrets worth stealing.

### Experiment C: the Fetch spec's resource-policy check, transcribed

The Fetch spec's "cross-origin resource policy internal check" is short enough to transcribe directly:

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

How to read the table:

- **Row 1 vs row 2 is the whole idea of `credentialless`.** The response is acceptable only if it was not personalised. Under `credentialless` the browser omits credentials on cross-origin `no-cors` requests, so in practice you land in row 1. Row 2 is the guard for a response that did come back from a credentialed request.
- **Row 5: CORP is enforced even under `unsafe-none`.** Sending `CORP: same-origin` on user-specific API responses and images is worth doing on every site, isolated or not. It also stops other sites from pulling your authenticated resources into their processes.
- **Row 6: `credentialless` does not cover iframes.** For navigations, the spec treats a missing CORP under `credentialless` as `same-origin`. A cross-origin iframe in an isolated page must itself send CORP and, per the HTML spec's COEP rules, a COEP compatible with isolation, all the way down the frame tree. Third-party widgets almost never do. That is the largest practical blocker, and section 5 covers the escape hatches.
- **`same-site` rejects an http response for an https page** (the last condition in the code). Mixed schemes never count as same-site for CORP.

Real browsers add more around this core: CORP is checked after redirects against the final response, Opaque Response Blocking ([ORB](https://github.com/annevk/orb), the successor to Chromium's CORB) separately refuses to hand JSON, HTML and similar responses to `no-cors` contexts that expect images or scripts, and violation reports go to the `report-to` endpoint.

### Workers and the embedder policy

Workers are where many deployments fail in confusing ways. From the HTML worker processing model:

- A **dedicated worker** gets its embedder policy from its own script response. If the owner document's COEP is compatible with isolation and the worker script's is not, the HTML "check a global object's embedder policy" algorithm turns the worker's response into a network error and queues a `worker initialization` violation report. Serve worker scripts with the same COEP header as your pages. Workers created from `blob:` URLs inherit the creator's policy container instead.
- A dedicated worker's `crossOriginIsolated` is forced to `false` if its owner is not isolated, and also if the worker was loaded from a `data:` URL.
- **Shared workers and service workers** are not dedicated workers. Their own COEP header decides whether their agent cluster becomes isolated.
- Worker scripts must be same-origin (or `blob:`/`data:`) anyway. The usual CDN pattern of `new Worker('https://cdn.../worker.js')` does not work, with or without isolation.

The resulting worker can share memory with the page:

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

On the main thread, `Atomics.wait` is not allowed (the window agent cannot block), so the page side uses `Atomics.waitAsync` or polls in a `requestAnimationFrame` callback. That is a design constraint of the main thread, not of isolation.

## 5. Escape hatches: credentialless iframes and Document-Isolation-Policy

Requiring the whole frame tree and every popup to cooperate turned out to be too strict for many real applications, so browsers added narrower tools.

### Credentialless iframes (Chromium)

`<iframe credentialless src="https://widget.example/">` ([Chrome 110](https://developer.chrome.com/blog/iframe-credentialless), earlier called "anonymous iframe") loads the frame in a new ephemeral context: an empty cookie jar, and `localStorage`, IndexedDB and Cache Storage in a partition that is cleared when the top-level document goes away. Because nothing personalised can load inside it, it is exempt from COEP's embedding rules. The credentialless property is inherited by nested iframes, popups from it open as if `noopener` were set, and inside it `window.credentialless === true`.

This suits maps, video players and public embeds. It does not suit anything that relies on the user being logged in to the third party, such as comment widgets with accounts or "pay with" buttons that read a session.

### Document-Isolation-Policy (Chromium desktop)

`Document-Isolation-Policy` ([explainer and spec](https://wicg.github.io/document-isolation-policy/), [shipped in Chrome 137 on desktop](https://developer.chrome.com/blog/document-isolation-policy)) moves the decision from the whole BCG to a single document:

```http
Document-Isolation-Policy: isolate-and-credentialless
```

- The document gets `crossOriginIsolated === true` for itself. The browser backs this with process isolation instead of asking other windows to stay away.
- No requirements apply to the rest of the page. It may open cross-origin popups and keep references, embed any iframe, and be embedded by a non-isolated parent.
- Its own cross-origin `no-cors` subresources follow `isolate-and-require-corp` or `isolate-and-credentialless`, which work like the COEP values of the same name.
- An isolated frame cannot synchronously script a non-isolated same-origin frame. Communication between them goes through `postMessage`.

The [intent to ship](https://groups.google.com/a/chromium.org/g/blink-dev/c/cFuPRXcpc84) lists desktop platforms only (Android needed more work because of its process model) and notes that other browser vendors had given no signals about implementing it. Treat it as a progressive enhancement: send it together with a COOP+COEP plan or a single-threaded fallback, and gate behaviour on `crossOriginIsolated`.

### Choosing a mechanism

| Need | COOP `same-origin` + COEP `require-corp` | COOP + COEP `credentialless` | Document-Isolation-Policy |
| --- | --- | --- | --- |
| Engine support | Chrome 83, Firefox 79, Safari 15.2 | Chrome 96, Firefox 119; not Safari | Chrome 137 desktop |
| Cross-origin images/scripts without CORP | blocked | loaded without cookies | depends on mode |
| Cross-origin popups with a live reference | no | no | yes |
| Arbitrary third-party iframes | only if they send CORP + COEP | only if they send CORP + COEP (or credentialless iframe) | yes |
| Scope | whole tab (BCG) | whole tab (BCG) | one document |

## 6. Deploying it

### Put the headers on the right responses

The policy headers belong on **documents** (COOP, COEP) and **worker scripts** (COEP). CORP belongs on **subresources**. Example configurations:

```nginx
# nginx: isolated app under /studio/, assets on the same origin
location /studio/ {
    add_header Cross-Origin-Opener-Policy  "same-origin" always;
    add_header Cross-Origin-Embedder-Policy "require-corp" always;
    add_header Cross-Origin-Resource-Policy "same-origin" always;
    try_files $uri $uri/ /studio/index.html;
}
```

Remember that nginx `add_header` directives are not inherited by a `location` that declares its own `add_header`. Many "the header is missing on some files" incidents come from that rule.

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

For assets on a CDN you control, add `Cross-Origin-Resource-Policy: cross-origin` (public assets) or send CORS headers and load them with `crossorigin`. For third-party assets you do not control, prefer CORS mode (`<img crossorigin>`, `<script crossorigin>`) where the provider supports it. Otherwise `credentialless` is your option in Chromium and Firefox.

### Static hosts without header control

GitHub Pages and similar hosts do not let you set response headers. The widely used workaround is [coi-serviceworker](https://github.com/gzuidhof/coi-serviceworker): a service worker that intercepts navigation and subresource fetches and adds COOP and COEP to the responses it returns, after a one-time reload on first visit. That works because the policy headers are read from the response the page actually receives, and a service worker can synthesize that response (the [service worker article](/blog/177-service-worker-lifecycle-caching-strategies/en) covers the interception model). The costs are real: the first visit is not isolated until the reload, the script must be served from your own origin (not a CDN), it needs a secure context, and a hard reload that bypasses the service worker leaves the page non-isolated. Always gate on `crossOriginIsolated`, never on "the service worker is installed".

### Roll out with report-only first

1. Send `Cross-Origin-Embedder-Policy-Report-Only: require-corp; report-to="coep"` and `Cross-Origin-Opener-Policy-Report-Only: same-origin; report-to="coop"` with a `Reporting-Endpoints` header. Collect reports for a release cycle. COEP reports name the `blockedURL` and `destination`. COOP reports name the navigation or the property that would have broken.
2. Fix every report: add CORP or CORS to your own assets, switch third-party tags to CORS mode, replace or wrap iframes, and move popup-based flows to redirects.
3. Isolate a **route**, not the whole site, if only one feature needs threads. The editor at `/studio/` can be isolated while the marketing site, checkout and login stay as they are. COOP applies per top-level document, so navigating between them simply swaps BCGs.
4. Enforce, keep reporting, and keep the single-threaded fallback. Browsers differ (no `credentialless` in Safari, Document-Isolation-Policy only in Chromium desktop), and an embedding context such as an in-app WebView may not grant isolation at all.

### Real-world shapes

- **WebAssembly with pthreads.** Emscripten's [pthreads support](https://emscripten.org/docs/porting/pthreads.html) is built on `SharedArrayBuffer`, so any C/C++ codebase compiled with `-pthread` (codecs, physics, SQLite builds, image processing) needs isolation to start its threads. Ship two builds, or use a build that falls back to a single thread.
- **Image and media tools.** web.dev's [COOP/COEP guide](https://web.dev/articles/coop-coep) mentions that Squoosh uses COOP and COEP for WebAssembly threads. In-browser encoders follow the same pattern: isolate the tool, keep the shell non-isolated.
- **Memory measurement.** `performance.measureUserAgentSpecificMemory()` returns per-frame memory attribution and requires isolation.
- **Hardening without features.** `COOP: same-origin-allow-popups` (or `same-origin`) plus `CORP: same-origin` on sensitive responses is worth doing even if you never need `SharedArrayBuffer`, because it cuts the window references and embedding paths that XS-Leaks and Spectre-style attacks depend on.

## 7. Incident runbooks

| Symptom | Likely cause | Check | Fix |
| --- | --- | --- | --- |
| `SharedArrayBuffer is not defined` | page not isolated | `self.crossOriginIsolated` in console; response headers of the **document** | add COOP + COEP to the HTML response (and the dev server) |
| `DataCloneError` on `postMessage(sab)` | sender context not isolated (often an iframe) | `crossOriginIsolated` in that frame; `allow="cross-origin-isolated"` on the iframe | isolate the whole frame chain, or use Document-Isolation-Policy |
| Images or scripts vanish after enabling COEP | `no-cors` cross-origin responses without CORP | DevTools Network: `blocked:NotSameOriginAfterDefaultedToSameOriginByCoep` | CORP on owned assets, `crossorigin` + CORS, or `credentialless` |
| Third-party iframe blank | frame lacks CORP/COEP | COEP report with destination `iframe` | credentialless iframe, ask the vendor, or move the embed to a non-isolated page |
| OAuth popup never returns | COOP put the popup in a new BCG; `window.opener` is `null` | COOP report `navigation-to-response` / `navigation-from-response` | redirect flow; isolate only the route that needs it |
| Worker fails to start | worker script lacks a compatible COEP | COEP report type `worker initialization` | serve the worker script with the same COEP |
| Works locally, not in production (or reverse) | headers set in one environment only, or CDN strips or caches them | `curl -sI` the HTML in each environment | set headers at the edge; include them in `vite preview` / staging |
| Isolated only after a reload | header injection via service worker | first-visit `crossOriginIsolated` | real headers where possible; otherwise accept and gate on the flag |
| `performance.now()` deltas look quantized | not isolated (100 µs floor) or intentional jitter | `crossOriginIsolated` | expected; do not build product logic on sub-100 µs timings |

## Checklist

- Decide whether you need the capability (shared memory, Wasm threads, precise timers, memory measurement) or only the hardening. The second needs far fewer changes.
- Isolate the smallest scope that works: a route or a subdomain, not the whole product.
- Send COOP `same-origin` and COEP on documents and worker scripts in every environment, including dev and preview servers.
- Give every owned subresource CORP (`same-origin` for private, `cross-origin` for public CDN assets) or proper CORS.
- Start with report-only headers and a `Reporting-Endpoints` collector; enforce only when the reports are quiet.
- Replace popup-based integrations with redirects on isolated pages, or keep them on non-isolated pages.
- Use `credentialless` COEP and credentialless iframes where supported, and Document-Isolation-Policy as a Chromium-desktop enhancement. Never rely on any of them alone across browsers.
- Feature-detect with `crossOriginIsolated`, and ship and monitor a single-threaded fallback.

## Summary

- Spectre means code can read anything in its own process, given a precise enough clock. A `SharedArrayBuffer` counter makes such a clock (about 11 ns in Experiment A), which is why browsers disabled shared memory in 2018 and now grant it only to cross-origin isolated contexts.
- "Cross-origin isolated" is a property of the browsing context group and agent cluster: COOP `same-origin` on the top-level document plus a compatible COEP on every document gives an isolation mode; only the `"concrete"` mode on capable platforms, together with the `cross-origin-isolated` permissions policy, grants the capability that `self.crossOriginIsolated` reports.
- The capability gates serialization of `SharedArrayBuffer` (deleting the global is only a compatibility measure), lowers the `performance.now()` floor from 100 µs to 5 µs, and enables memory measurement.
- COOP decides who shares your window graph. Under `same-origin`, only same-origin `same-origin` documents stay in the group, which is what breaks OAuth popups. `same-origin-allow-popups` and `noopener-allow-popups` are hardening tools, not isolation.
- COEP decides what may enter your process: cross-origin `no-cors` responses need CORP (`require-corp`) or must be fetched without credentials (`credentialless`). Iframes and dedicated worker scripts must carry compatible policies themselves. CORP `same-origin` is enforced on every site.
- Credentialless iframes and Document-Isolation-Policy relax the all-or-nothing model in Chromium. Deploy with report-only first, isolate the smallest scope, and always keep a non-isolated fallback.

## References

- WHATWG HTML Standard: [cross-origin opener policies](https://html.spec.whatwg.org/multipage/browsers.html#cross-origin-opener-policies), [embedder policies](https://html.spec.whatwg.org/multipage/browsers.html#coep), [browsing context groups and cross-origin isolation mode](https://html.spec.whatwg.org/multipage/document-sequences.html#browsing-context-group-set), [agent clusters](https://html.spec.whatwg.org/multipage/webappapis.html#integration-with-the-javascript-agent-cluster-formalism), [structured serialization of SharedArrayBuffer](https://html.spec.whatwg.org/multipage/structured-data.html#structuredserializeinternal), [worker processing model](https://html.spec.whatwg.org/multipage/workers.html#worker-processing-model)
- WHATWG Fetch Standard: [Cross-Origin-Resource-Policy and the cross-origin resource policy check](https://fetch.spec.whatwg.org/#cross-origin-resource-policy-header); [Opaque Response Blocking](https://github.com/annevk/orb)
- W3C [High Resolution Time](https://w3c.github.io/hr-time/) (coarsen time: 100 µs default, 5 µs when cross-origin isolated)
- WICG [Document-Isolation-Policy](https://wicg.github.io/document-isolation-policy/); Chrome for Developers, [Document Isolation Policy](https://developer.chrome.com/blog/document-isolation-policy); [Intent to Ship](https://groups.google.com/a/chromium.org/g/blink-dev/c/cFuPRXcpc84)
- MDN: [Cross-Origin-Opener-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Opener-Policy), [Cross-Origin-Embedder-Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Embedder-Policy), [browser-compat-data](https://github.com/mdn/browser-compat-data)
- web.dev: [Making your website "cross-origin isolated" using COOP and COEP](https://web.dev/articles/coop-coep), [Why you need "cross-origin isolated" for powerful features](https://web.dev/articles/why-coop-coep); Chrome for Developers: [SharedArrayBuffer updates in Android Chrome 88 and Desktop Chrome 92](https://developer.chrome.com/blog/enabling-shared-array-buffer/), [Iframe credentialless](https://developer.chrome.com/blog/iframe-credentialless)
- Paul Kocher et al., [Spectre Attacks: Exploiting Speculative Execution](https://spectreattack.com/spectre.pdf), IEEE S&P 2019
- Michael Schwarz, Clémentine Maurice, Daniel Gruss and Stefan Mangard, [Fantastic Timers and Where to Find Them: High-Resolution Microarchitectural Attacks in JavaScript](https://gruss.cc/files/fantastictimers.pdf), Financial Cryptography 2017
- Ben L. Titzer and Jaroslav Sevcik, [A year with Spectre: a V8 perspective](https://v8.dev/blog/spectre), 2019
- Charles Reis, Alexander Moshchuk and Nasko Oskov, [Site Isolation: Process Separation for Web Sites within the Browser](https://www.usenix.org/conference/usenixsecurity19/presentation/reis), USENIX Security 2019
- W3C, [Post-Spectre Web Development](https://www.w3.org/TR/post-spectre-webdev/)
- [Emscripten pthreads](https://emscripten.org/docs/porting/pthreads.html); [coi-serviceworker](https://github.com/gzuidhof/coi-serviceworker)
