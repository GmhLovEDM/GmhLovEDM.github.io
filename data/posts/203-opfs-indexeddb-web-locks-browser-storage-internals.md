---
title: "Browser Storage Internals and Local-First Web Architecture: OPFS SyncAccessHandle, IndexedDB Transactions, Web Locks and Eviction"
tag: javascript
description: "How modern browsers persist large client-side data for local-first web apps: why localStorage blocks the main thread; Origin Private File System (OPFS) internals, swap-file atomicity in createWritable() vs synchronous Worker-only createSyncAccessHandle() for SQLite-Wasm and random byte I/O; locking modes (readwrite, read-only, readwrite-unsafe); IndexedDB ACID transactions, the microtask auto-commit trap and durability relaxed vs strict; cross-tab single-writer leader election with Web Locks API and BroadcastChannel; Chrome, Firefox and Safari storage quotas, best-effort vs persistent eviction and StorageManager; plus a storage decision matrix and production checklist"
date: "2026-12-28T13:33:16.655Z"
---

## Goal

Local-first web applications have moved far beyond caching a few JSON preferences. Browser-based design tools, collaborative document editors, offline-capable dashboards, embedded SQLite-Wasm or DuckDB-Wasm analytics engines, and on-device AI workflows routinely manage hundreds of megabytes—or gigabytes—of structured records and binary blobs directly on the user's machine.

At that scale, treating browser storage as an opaque key-value bag leads to subtle production failures:

- Main-thread jank when large payloads are serialized synchronously or cloned across structured-clone boundaries.
- `TransactionInactiveError` crashes in IndexedDB when an `async` function awaits a network request inside an open transaction.
- `NoModificationAllowedError` failures when a user opens a second browser tab and both tabs attempt to mount the same OPFS-backed SQLite database.
- Silent data loss when an origin's best-effort storage is evicted under disk pressure or Safari's 7-day script-writable storage cap.

This post explains how the browser storage stack works underneath, how OPFS, IndexedDB, Cache API and Web Locks fit together, and how to design resilient local-first storage in production. It complements earlier posts on [Service Worker lifecycle and caching strategies](/blog/177-service-worker-lifecycle-caching-strategies/en), [Cross-Origin Isolation and SharedArrayBuffer](/blog/182-cross-origin-isolation-coop-coep-sharedarraybuffer/en), and [CRDTs for conflict-free replication](/blog/158-crdt-conflict-free-replicated-data-types/en).

---

## 1. The Browser Storage Stack and Why `localStorage` Does Not Scale

Modern browsers expose four primary persistent storage APIs scoped to an **origin** (scheme + host + port, optionally further partitioned inside third-party iframes):

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                         Browser Origin Storage                          │
├──────────────────┬───────────────────┬──────────────────┬───────────────┤
│   Web Storage    │     Cache API     │    IndexedDB     │     OPFS      │
│  (localStorage)  │ (Request/Response)│ (Object Stores)  │ (Virtual FS)  │
├──────────────────┼───────────────────┼──────────────────┼───────────────┤
│ Sync, UTF-16     │ Async, streaming  │ Async, ACID tx,  │ Async swap or │
│ strings, ~5 MiB  │ HTTP payloads     │ B-tree indexes   │ Sync Worker   │
│ main-thread only │ immutable assets  │ structured clone │ random-access │
└──────────────────┴───────────────────┴──────────────────┴───────────────┘
                              │
                              ▼
         Browser Storage Manager (Per-Origin Quota & LRU Eviction)
```

### Why `localStorage` breaks down early

`localStorage` is synchronous and only accessible on the main thread (not in Web Workers or Service Workers). Every `getItem` and `setItem` call blocks JavaScript execution and rendering while the browser reads or writes UTF-16 string data (typically capped at **5 MiB** for `localStorage` and **5 MiB** for `sessionStorage` per origin). Storing JSON objects forces full `JSON.stringify` / `JSON.parse` round-trips on the main thread, directly degrading Interaction to Next Paint (INP).

`localStorage` remains fine for tiny, flat UI flags (such as theme or sidebar state). For everything larger—or anything requiring binary data, queries, or worker access—you need Cache API, IndexedDB, or the Origin Private File System (OPFS).

---

## 2. Origin Private File System (OPFS) Internals

The **Origin Private File System (OPFS)** is a sandboxed, origin-isolated virtual filesystem defined by the WHATWG File System Standard. Unlike the user-facing File System Access API (`showOpenFilePicker()`, `showSaveFilePicker()`), OPFS files are hidden from the user's normal OS file picker and require **no permission prompt**.

You enter OPFS via `navigator.storage.getDirectory()`, which returns a `FileSystemDirectoryHandle`:

```ts
const root = await navigator.storage.getDirectory();
const dbDir = await root.getDirectoryHandle("app-db", { create: true });
const fileHandle = await dbDir.getFileHandle("workspace.bin", { create: true });
```

Under the hood, OPFS exposes two fundamentally different write paths with very different performance and durability semantics.

### 2.1 Asynchronous path: `createWritable()` and swap-file atomicity

On the main thread or in a worker, `fileHandle.createWritable()` returns a `FileSystemWritableFileStream`. Rather than mutating the live file in place, browsers write into a temporary **swap file** and atomically replace the target file when `writable.close()` completes:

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
    await writable.close(); // Atomic swap onto the target file
  } catch (err) {
    await writable.abort(); // Discards swap file; original remains intact
    throw err;
  }
}
```

**Trade-off:** Swap-file semantics guarantee crash-safe whole-file updates—a mid-write tab crash never leaves a half-written JSON or binary snapshot. However, if you pass `{ keepExistingData: true }` to patch 4 KiB inside a 200 MiB database file, the browser may have to copy the entire 200 MiB file into the swap file first. That makes `createWritable()` poorly suited for frequent random-access page writes.

### 2.2 Synchronous Worker path: `createSyncAccessHandle()`

To support high-throughput random byte I/O—such as SQLite's 4 KiB page cache, DuckDB-Wasm, or media frame editing—OPFS provides `fileHandle.createSyncAccessHandle()`, available **only inside Dedicated Web Workers** (never on the main thread or SharedWorker).

Once opened, `FileSystemSyncAccessHandle` exposes synchronous, in-place POSIX-like operations:

- `read(buffer, { at })` and `write(buffer, { at })`
- `truncate(newSize)`
- `getSize()`
- `flush()` (persists buffered writes to disk)
- `close()` (releases the file lock)

Because these methods run synchronously directly against an OS file descriptor inside the worker process, they avoid per-syscall async Promise allocation, IPC hop overhead, and swap-file duplication. For WebAssembly modules compiled via Emscripten or Rust's `wasm32` targets, synchronous byte-offset I/O maps almost 1:1 onto POSIX `pread` / `pwrite`.

```ts
// Inside a Dedicated Web Worker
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
    // Critical: always close in finally, or the lock stays held until worker termination
    accessHandle.close();
  }
}
```

### 2.3 `createSyncAccessHandle()` locking modes

Opening a `FileSystemSyncAccessHandle` acquires a lock on the underlying OPFS file. Per the File System specification and MDN, `createSyncAccessHandle(options)` supports three `mode` values:

1. **`"readwrite"` (default):** Exclusive lock. Only one `FileSystemSyncAccessHandle` can exist for the file at a time; any second open attempt throws `NoModificationAllowedError`.
2. **`"read-only"`:** Shared read lock. Multiple workers or tabs can open read-only handles concurrently, calling `read()`, `getSize()`, and `close()`.
3. **`"readwrite-unsafe"`:** Multiple handles may open the file simultaneously for both reading and writing without browser-enforced exclusion. Application code (for example, a custom VFS using external coordination) becomes responsible for preventing torn writes.

In SQLite-Wasm, this locking behavior directly explains why there are two prominent OPFS VFS implementations:

- **Standard `opfs` VFS:** Uses `SharedArrayBuffer` + `Atomics.wait` with an async proxy worker to bridge synchronous SQLite calls to OPFS, requiring Cross-Origin Isolation headers (COOP/COEP).
- **`opfs-sahpool` (SyncAccessHandle Pool) VFS:** Pre-allocates a pool of opaque OPFS files with open `FileSystemSyncAccessHandle` instances inside a Dedicated Worker. It requires **no COOP/COEP headers** and delivers near-native random I/O throughput, at the cost of exclusive single-origin-instance ownership (multiple tabs cannot directly mount the same pool simultaneously without coordination).

---

## 3. IndexedDB Internals: ACID Transactions and Hidden Traps

While OPFS excels at byte streams and embedded databases, **IndexedDB** remains the browser's built-in transactional, indexed document store. Chromium backs IndexedDB with LevelDB (and is migrating components toward SQLite), while Firefox and Safari back it with SQLite.

IndexedDB gives you:

- **ACID transactions** scoped to one or more object stores (`"readonly"` or `"readwrite"`).
- **Ordered B-tree indexes** supporting range queries (`IDBKeyRange.bound`), compound keys (`[tenantId, updatedAt]`), and multi-entry indexes over arrays.
- **Direct binary storage** for `Blob`, `File`, and `ArrayBuffer` values without base64 inflation.

### 3.1 The microtask auto-commit trap

The single most common IndexedDB bug in real codebases comes from its **automatic transaction commit** rule. IndexedDB has no explicit `tx.commit()` requirement; instead, the browser automatically commits a transaction as soon as control returns to the event loop with **no active IDB requests** queued on that transaction.

If you `await` any non-IndexedDB Promise—such as `fetch()`, `crypto.subtle.digest()`, or `setTimeout()`—inside an open transaction, the microtask queue drains while no IDB request is pending, the transaction auto-commits, and the next `store.put()` throws `TransactionInactiveError`:

```ts
// BROKEN: awaiting fetch() lets the IDB transaction auto-commit
async function syncBroken(db: IDBDatabase, id: string): Promise<void> {
  const tx = db.transaction("records", "readwrite");
  const store = tx.objectStore("records");
  const existing = await reqToPromise(store.get(id));

  // Event loop yields with zero pending IDB requests -> tx commits here!
  const remote = await fetch(`/api/records/${id}`).then((r) => r.json());

  // Throws TransactionInactiveError
  store.put({ ...existing, ...remote });
}

// FIXED: perform network/CPU work outside the transaction, then open a short write tx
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

### 3.2 Transaction `durability`: `"strict"` vs `"relaxed"`

Modern browsers accept a third options argument on `db.transaction(stores, mode, { durability })`:

- **`"strict"`:** Forces the OS to flush committed data to disk (`fsync`) before firing the `complete` event. Essential for irreplaceable user mutations, but slow when executing hundreds of small transactions sequentially.
- **`"relaxed"`:** Fires `complete` once the transaction reaches the OS page cache without waiting for a physical disk flush. For derived caches, search indexes, or sync replicas that can be rebuilt from a server, `"relaxed"` can improve bulk write throughput dramatically.

### 3.3 Batching and structured-clone overhead

Every `store.put(value)` runs the **structured clone algorithm** to copy the JavaScript object across the renderer-to-storage boundary. Putting 10,000 small objects in 10,000 separate transactions is orders of magnitude slower than putting them inside **one** `readwrite` transaction, and reading large ranges with `store.getAll(range, count)` avoids the per-row event overhead of stepping an `IDBCursor` one record at a time.

---

## 4. Cross-Tab Concurrency: Web Locks API and Single-Writer Coordination

Local-first apps almost always face the **multi-tab problem**: a user opens two tabs of your app at the same origin.

- If both tabs run independent IndexedDB sync loops, they can race on server cursors and issue duplicate mutations.
- If both tabs spawn a Dedicated Worker that calls `createSyncAccessHandle()` on the same SQLite-Wasm OPFS file, the second tab immediately fails with `NoModificationAllowedError`.

The **Web Locks API** (`navigator.locks`) solves cross-tab coordination cleanly at the browser engine level:

- Supports `"exclusive"` (single writer) and `"shared"` (multiple readers) locks scoped by origin.
- The lock remains held for the exact lifetime of the Promise returned by the callback.
- **Crash safety:** If the tab holding a lock is closed, navigated away, or crashes at the OS process level, the browser automatically releases the lock so waiting tabs unblock immediately—eliminating the stale-lock hazards of `localStorage` timestamp heartbeats.

### Pattern: Single-Writer Leader Election with Failover

A proven production architecture for OPFS + SQLite-Wasm (or any single-writer storage engine) combines **Web Locks** for leader election with **`BroadcastChannel`** for cross-tab RPC:

```ts
// leader-election.ts
const LOCK_NAME = "app-storage-writer";
const channel = new BroadcastChannel("app-storage-rpc");

export function startStorageLeaderLoop(
  onBecomeLeader: () => Promise<void>
): void {
  // Queue for the exclusive lock; only one tab enters the callback at a time
  navigator.locks.request(LOCK_NAME, { mode: "exclusive" }, async () => {
    // This tab is now the sole writer and may safely open OPFS SyncAccessHandle
    await onBecomeLeader();

    // Hold the lock until this tab unloads or explicitly resigns
    await new Promise<void>((resolve) => {
      window.addEventListener("pagehide", () => resolve(), { once: true });
    });
  });
}

// Non-leader tabs check whether a leader exists without blocking
export async function hasActiveLeader(): Promise<boolean> {
  return navigator.locks.request(
    LOCK_NAME,
    { mode: "exclusive", ifAvailable: true },
    (lock) => lock === null
  );
}
```

How this behaves in practice:

1. **Tab A** opens first, acquires `"app-storage-writer"`, boots its Dedicated Worker with OPFS `SyncAccessHandle`, and listens for RPC messages on `BroadcastChannel`.
2. **Tab B** opens, queues on `navigator.locks.request(LOCK_NAME, ...)` (staying in follower mode), and forwards SQL queries or mutations over `BroadcastChannel` to Tab A.
3. When the user closes **Tab A**, the browser releases the lock immediately. **Tab B**'s pending lock callback resolves, Tab B opens the OPFS handle cleanly with zero `NoModificationAllowedError`, and announces leadership on `BroadcastChannel`.

> **Note:** `SharedWorker` can also centralize a single worker across tabs on desktop Chrome/Firefox, but Safari's support history and mobile WebView constraints—plus the fact that `createSyncAccessHandle()` is restricted to **Dedicated** Workers—make Web Locks + Dedicated Worker + `BroadcastChannel` the most portable pattern.

---

## 5. Storage Quotas, Persistence and Eviction Policies

Browser storage is finite and governed per origin by the **StorageManager** (`navigator.storage`). Understanding quota math and eviction rules prevents surprise data loss.

### 5.1 Best-effort vs. persistent storage

By default, every origin operates in **best-effort** mode: the browser stores data silently without prompting, and under disk pressure it may evict the least-recently-used (LRU) origin's data without asking.

Crucially, eviction is **atomic per origin** (or per storage bucket): the browser deletes an origin's IndexedDB, OPFS, and Cache API data together rather than deleting individual files inside OPFS, preventing torn cross-store state.

To opt out of automatic eviction, request **persistent storage**:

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

Browsers grant `persist()` differently: Chrome evaluates site engagement heuristics (bookmarks, installed PWA, notification permission, frequent visits) without a prompt, Firefox prompts the user, and Safari ties persistence closely to user engagement and Home Screen installation.

### 5.2 Per-origin quotas across browser engines

Per MDN's Storage Quotas and Eviction Criteria documentation, limits differ meaningfully by engine:

| Engine / Browser | Per-Origin Quota (Best-Effort) | Persistent Storage / Extra Rules |
| --- | --- | --- |
| **Chrome / Edge (Chromium)** | Up to **60% of total disk size** | Same 60% cap; exempt from automatic LRU eviction when persisted |
| **Firefox** | Smaller of **10% of total disk** or **10 GiB** (shared group limit across same-site origins) | Up to **50% of total disk** (capped at **8 TiB**), exempt from the 10 GiB group limit |
| **Safari / WebKit (macOS 14+, iOS 17+)** | ~**60% of total disk** for browser apps & Home Screen/Dock web apps; ~**15%** for embedded `WKWebView` apps | Overall cap across all origins: **80%** (browser) / **20%** (embedded). Cross-origin frames get ~1/10 of parent. **ITP 7-day cap:** script-writable storage (IndexedDB, OPFS, Cache API, `localStorage`) can be evicted after 7 days without user interaction unless installed as a web app |

Two subtle details matter in production:

1. **Quotas are derived from total disk size, not free disk space** (to prevent disk-usage fingerprinting). Therefore, `navigator.storage.estimate()` can report 400 GiB of quota on a nearly full disk—and a write can still throw `QuotaExceededError` when the OS runs out of physical space.
2. **Private / Incognito browsing** applies much tighter in-memory or ephemeral quotas and may restrict or wipe OPFS on session close. Always wrap storage initialization in feature detection and `QuotaExceededError` handling.

---

## 6. Comparing Browser Storage Primitives

| Dimension | `localStorage` | Cache API | IndexedDB | OPFS (`createWritable`) | OPFS (`SyncAccessHandle` + SQLite-Wasm) |
| --- | --- | --- | --- | --- | --- |
| **API Model** | Sync key-value (UTF-16 strings) | Async HTTP `Request`/`Response` | Async ACID object stores | Async virtual files (swap-file commit) | Sync in-place byte I/O in Dedicated Worker |
| **Main-Thread Safety** | Blocks main thread | Non-blocking | Non-blocking (watch structured clone) | Non-blocking | Dedicated Worker only (zero main-thread I/O) |
| **Random Byte Access** | None | None (stream/replace whole response) | None (replaces whole value) | Poor (copies on `keepExistingData`) | Excellent (`read`/`write` at byte offset) |
| **Query & Indexing** | Manual key scan | URL / header match | Built-in B-tree & compound indexes | Manual (filename/path) | Full SQL, FTS5, JSONB, joins, transactions |
| **Cross-Tab Concurrency** | Last-write-wins + `storage` event | Concurrent async | ACID transactions across tabs | Last-close-wins swap | Exclusive lock by default; pair with Web Locks |
| **Best-Fit Workloads** | Tiny UI preferences (<100 KiB) | Static assets, API responses, model shards | Offline records, sync queues, structured blobs | Atomic binary snapshots, project exports | Local-first SQLite/DuckDB, media/CAD editors |

### Practical selection rule

- **Immutable HTTP assets or large read-mostly model weights** -> **Cache API** (streams cleanly into `fetch` and Service Workers).
- **Structured app state, offline queues, multi-tab reads/writes without a Wasm runtime** -> **IndexedDB** (with short transactions and `durability: "relaxed"` for caches).
- **Atomic whole-file binary snapshots or user-downloadable artifacts** -> **OPFS with `createWritable()`**.
- **High-frequency random-access writes, local SQL/analytics, or large binary documents** -> **OPFS `createSyncAccessHandle()` in a Dedicated Worker + Web Locks leader election**.

---

## 7. Production Checklist

1. **Always close `SyncAccessHandle` in a `finally` block** and call `flush()` at durability boundaries; an unclosed handle blocks subsequent opens with `NoModificationAllowedError` until the worker terminates.
2. **Coordinate multi-tab OPFS ownership with `navigator.locks`** instead of assuming only one tab is open; forward follower-tab requests over `BroadcastChannel` and handle leader failover cleanly.
3. **Keep IndexedDB transactions short and pure**: never `await` `fetch()`, timers, or unrelated async work inside a transaction callback.
4. **Choose `durability: "relaxed"` deliberately** for rebuildable caches and bulk sync imports, reserving `"strict"` for user-authored mutations that cannot be re-fetched.
5. **Request `navigator.storage.persist()` early** for local-first apps and surface a clear warning or cloud-sync reminder on Safari/iOS where 7-day ITP eviction applies to non-installed web apps.
6. **Handle `QuotaExceededError` explicitly**—never trust `storage.estimate().quota` as guaranteed free disk space—and implement graceful cache pruning (e.g., evicting old Cache API shards before touching user databases).
7. **Provide a fallback path for restricted contexts** (private browsing, embedded WebViews, or browsers missing `createSyncAccessHandle`), degrading cleanly to IndexedDB or in-memory state with an explicit user notice.

---

## References

- [MDN: Origin private file system (OPFS)](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system)
- [MDN: FileSystemFileHandle.createSyncAccessHandle()](https://developer.mozilla.org/en-US/docs/Web/API/FileSystemFileHandle/createSyncAccessHandle)
- [MDN: Storage quotas and eviction criteria](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)
- [MDN: Web Locks API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Locks_API)
- [WHATWG File System Living Standard](https://fs.spec.whatwg.org/)
- [WHATWG Storage Living Standard](https://storage.spec.whatwg.org/)
- [SQLite Wasm: Persistent Storage Options (OPFS & SAHPool VFS)](https://sqlite.org/wasm/doc/trunk/persistence.md)
