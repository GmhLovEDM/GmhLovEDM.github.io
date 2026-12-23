---
title: "Main-Thread Responsiveness in Depth: INP, Long Animation Frames (LoAF), Prioritized Task Scheduling and scheduler.yield()"
tag: performance
description: "How modern browsers measure and preserve main-thread responsiveness: Interaction to Next Paint (INP) thresholds, the 98th-percentile rule and the three latency phases (input delay, processing duration and presentation delay); why the Long Tasks API fell short and how the Long Animation Frames (LoAF) API exposes renderStart, styleAndLayoutStart, blockingDuration and PerformanceScriptTiming attribution; Prioritized Task Scheduling with scheduler.postTask(), TaskController and dynamic priorities; why scheduler.yield() solves the priority inversion of setTimeout(0) continuations; engineering patterns for chunking, cancellation, layout-thrashing prevention and RUM telemetry"
date: "2026-12-23T10:29:03.491Z"
---

## Goal

A web application can load quickly and still feel unresponsive the moment a user clicks a filter, opens a dropdown or types into a search box. When the browser's main thread is busy running JavaScript, recalculating styles or painting a large DOM tree, user input waits in a queue and the screen freezes until the next frame is committed.

This post explains how browsers measure that responsiveness, how to attribute slow frames in production, and how to schedule work so user interactions stay fast. It builds on earlier posts covering the [browser rendering pipeline](/blog/134-browser-rendering-pipeline/en), [React Fiber and concurrent rendering](/blog/139-react-fiber-concurrent-rendering/en), and the [event loop, tasks, microtasks and rendering](/blog/152-event-loop-tasks-microtasks-rendering/en).

This post covers:

1. Interaction to Next Paint (INP): what counts as an interaction, thresholds, and the three latency phases.
2. Long Animation Frames (LoAF) API: frame timing fields, `PerformanceScriptTiming` attribution, and joining LoAF with Event Timing in RUM.
3. Prioritized Task Scheduling: `scheduler.postTask()`, `TaskController`, dynamic priority changes and cancellation.
4. Breaking up long tasks with `scheduler.yield()` and why it behaves differently from `setTimeout(0)`.
5. Practical engineering patterns for input delay, processing duration and presentation delay.
6. Comparing browser scheduling primitives and their trade-offs.
7. A production checklist and references.

## 1. Interaction to Next Paint (INP): anatomy of an interaction

### 1.1 What INP measures

Interaction to Next Paint (INP) is a Core Web Vital that replaced First Input Delay (FID) in March 2024. While FID measured only the input delay of the very first interaction on a page, INP observes the latency of all qualifying interactions throughout a page's entire lifecycle and reports a single representative value—typically the worst interaction, or the 98th percentile of interactions on pages with many interactions (ignoring one outlier per 50 interactions).

Only discrete input gestures are observed for INP:

- Clicking with a mouse.
- Tapping on a touchscreen device.
- Pressing a key on a physical or onscreen keyboard.

Hovering, scrolling and zooming are not counted as INP interactions, although gestures within them that trigger clicks, taps or key presses are measured.

A single user interaction often dispatches multiple DOM events. For example, a tap can fire `pointerdown`, `pointerup` and `click`; a keystroke can fire `keydown`, `keypress` and `keyup`. The Event Timing API groups those events under a shared `interactionId`. An interaction's latency is the duration from the hardware timestamp of the user action until the browser presents the next visual frame reflecting the result of the event handlers, determined by the longest event in that interaction group.

The official Core Web Vitals thresholds (evaluated at the 75th percentile of field page loads across mobile and desktop) are:

- **Good**: `<= 200 ms`
- **Needs improvement**: `> 200 ms` and `<= 500 ms`
- **Poor**: `> 500 ms`

### 1.2 The three phases of an interaction

Every interaction latency breaks down into three sequential components:

```text
User input arrives
  |
  |--- [1. Input Delay] -----------> Event handler starts executing
  |                                    |
  |                                    |--- [2. Processing Duration] ---> Handlers & microtasks finish
  |                                                                         |
  |                                                                         |--- [3. Presentation Delay] ---> Frame painted & presented
```

- **Input delay** is the time between the user's physical action (`entry.startTime`) and the moment the browser begins running the first event callback (`entry.processingStart`). Input delay is caused by whatever was already occupying the main thread: hydration, third-party scripts, timer callbacks, or an overlapping previous interaction.
- **Processing duration** is the time spent executing all event callbacks and microtasks for that interaction (`entry.processingEnd - entry.processingStart`). Heavy state updates, synchronous JSON parsing, synchronous DOM queries that force layout, and large framework re-renders show up here.
- **Presentation delay** is the time from when event callbacks finish (`entry.processingEnd`) until the browser paints and presents the next frame (`entry.startTime + entry.duration`). Style recalculation, layout, paint, compositing, and `requestAnimationFrame` callbacks live in this phase.

Optimizing the wrong phase wastes effort. Moving work out of a click handler into a `requestAnimationFrame` callback shrinks processing duration while inflating presentation delay by the same amount, leaving INP unchanged.

## 2. Diagnosing responsiveness with the Long Animation Frames (LoAF) API

### 2.1 Why the Long Tasks API was not enough

For years, field diagnostics relied on the Long Tasks API (`entryType: "longtask"`), which reports any single task exceeding 50 ms. In practice, `longtask` has two major blind spots:

1. **No rendering visibility**: If three 25 ms tasks run back-to-back and trigger a 60 ms style-and-layout pass, no single task exceeded 50 ms, yet the animation frame took 135 ms and blocked input.
2. **Coarse attribution**: Long Tasks only identify the browsing context (such as `self` or `cross-origin-iframe`), not which script URL, function name or event listener caused the stall.

### 2.2 What a Long Animation Frame records

The Long Animation Frames (LoAF) API (`entryType: "long-animation-frame"`) observes complete animation frames whose total duration exceeds 50 ms, covering both the tasks that ran before rendering and the rendering update itself. Each `PerformanceLongAnimationFrameTiming` entry exposes:

- `startTime` and `duration`: start timestamp and total elapsed time of the long animation frame.
- `renderStart`: when the rendering phase began (including `requestAnimationFrame` callbacks, `ResizeObserver`, `IntersectionObserver`, style and layout). If no rendering occurred in the frame, this is `0`.
- `styleAndLayoutStart`: when style and layout calculation began within the rendering phase.
- `firstUIEventTimestamp`: timestamp of the first queued UI event (such as a mouse or keyboard event) during the frame.
- `blockingDuration`: total milliseconds the main thread was blocked from high-priority work, computed by taking every long task over 50 ms in the frame, subtracting 50 ms from each, adding rendering time to the longest task, and summing the result.
- `paintTime` and `presentationTime`: when rendering finished and when the update was actually drawn on screen.
- `scripts`: an array of `PerformanceScriptTiming` entries describing the scripts that ran during the frame.

### 2.3 Script-level attribution with `PerformanceScriptTiming`

Each item in `entry.scripts` provides concrete attribution (subject to CORS and `Timing-Allow-Origin` for cross-origin scripts):

- `invokerType`: the category of entry point that triggered the script. The specification defines six values: `"event-listener"`, `"user-callback"`, `"resolve-promise"`, `"reject-promise"`, `"classic-script"`, and `"module-script"`.
- `invoker`: the specific API or target, such as `"BUTTON#apply-filter.onclick"`, `"TimerHandler:setTimeout"`, or `"FrameRequestCallback"`.
- `sourceURL`, `sourceFunctionName`, and `sourceCharPosition`: where the script came from and the function/offset that ran.
- `startTime`, `executionStart`, and `duration`: `executionStart - startTime` reveals compilation time before execution began.
- `forcedStyleAndLayoutDuration`: time spent inside the script triggering synchronous forced style and layout (layout thrashing).
- `pauseDuration`: time blocked on synchronous pausing operations such as `alert()` or synchronous `XMLHttpRequest`.
- `windowAttribution`: relationship of the script's window to the current document (e.g., `"self"`, `"descendant"`, `"same-page"`).

### 2.4 Correlating slow interactions with LoAF in RUM

In production telemetry, you rarely want to ship every LoAF entry. A practical pattern is to keep a short ring buffer of recent LoAF entries in memory and attach matching LoAF scripts whenever an Event Timing entry exceeds a responsiveness budget (for example, 200 ms):

```ts
interface SlowInteractionReport {
  name: string;
  duration: number;
  inputDelay: number;
  processingDuration: number;
  presentationDelay: number;
  offendingScripts: Array<{
    invokerType: string;
    invoker: string;
    sourceURL: string;
    sourceFunctionName: string;
    duration: number;
    forcedLayout: number;
  }>;
}

const recentLoafs: PerformanceLongAnimationFrameTiming[] = [];
const MAX_LOAF_BUFFER = 20;

if (PerformanceObserver.supportedEntryTypes?.includes("long-animation-frame")) {
  const loafObserver = new PerformanceObserver((list) => {
    for (const entry of list.getEntries() as PerformanceLongAnimationFrameTiming[]) {
      recentLoafs.push(entry);
      if (recentLoafs.length > MAX_LOAF_BUFFER) {
        recentLoafs.shift();
      }
    }
  });
  loafObserver.observe({ type: "long-animation-frame", buffered: true });
}

if (PerformanceObserver.supportedEntryTypes?.includes("event")) {
  const eventObserver = new PerformanceObserver((list) => {
    for (const entry of list.getEntries() as PerformanceEventTiming[]) {
      if (!entry.interactionId || entry.duration <= 200) continue;

      const interactionEnd = entry.startTime + entry.duration;
      const overlappingLoafs = recentLoafs.filter(
        (loaf) =>
          loaf.startTime < interactionEnd &&
          loaf.startTime + loaf.duration > entry.startTime
      );

      const offendingScripts = overlappingLoafs
        .flatMap((loaf) => loaf.scripts)
        .filter((s) => s.duration >= 10)
        .sort((a, b) => b.duration - a.duration)
        .slice(0, 5)
        .map((s) => ({
          invokerType: s.invokerType,
          invoker: s.invoker,
          sourceURL: s.sourceURL,
          sourceFunctionName: s.sourceFunctionName,
          duration: Math.round(s.duration),
          forcedLayout: Math.round(s.forcedStyleAndLayoutDuration),
        }));

      const report: SlowInteractionReport = {
        name: entry.name,
        duration: Math.round(entry.duration),
        inputDelay: Math.round(entry.processingStart - entry.startTime),
        processingDuration: Math.round(entry.processingEnd - entry.processingStart),
        presentationDelay: Math.round(interactionEnd - entry.processingEnd),
        offendingScripts,
      };

      // Send report via navigator.sendBeacon(...)
      console.debug("Slow interaction", report);
    }
  });
  eventObserver.observe({
    type: "event",
    buffered: true,
    durationThreshold: 40,
  } as PerformanceObserverInit);
}
```

Feature detection matters: LoAF is currently supported in Chromium-based browsers and is not yet Baseline across all engines. Keeping telemetry guarded behind `PerformanceObserver.supportedEntryTypes` ensures clean degradation.

## 3. Prioritized Task Scheduling: `scheduler.postTask()` and `TaskController`

Before the Prioritized Task Scheduling API, web applications had no standard way to tell the browser which JavaScript task mattered most. Developers stitched together `setTimeout`, `MessageChannel`, `requestAnimationFrame`, and `requestIdleCallback`, each with different timing guarantees and no shared priority model.

### 3.1 Three explicit priority levels

The `globalThis.scheduler` object (available in both Window and Worker contexts where supported) exposes `scheduler.postTask(callback, options)`, which returns a Promise resolved with the callback's return value. Tasks are ordered by three priority levels:

- `"user-blocking"`: highest priority, reserved for work directly required for the current user interaction or critical visual update.
- `"user-visible"`: default priority, suitable for work that affects what the user sees on screen but does not block immediate input acknowledgement.
- `"background"`: lowest priority, suitable for analytics flushing, prefetching, cache warming, or indexing that can safely wait while the user is interacting.

Within the same priority level, tasks run in FIFO order.

### 3.2 Dynamic priorities and cancellation with `TaskController`

If you pass `{ priority: "background" }` directly, the task's priority is fixed. When work can change importance—for example, a background prefetch becomes urgently needed because the user clicked that tab, or a search query becomes obsolete because the user typed another character—use `TaskController`:

```ts
const controller = new TaskController({ priority: "background" });

const indexPromise = scheduler.postTask(
  () => buildSearchIndex(documents),
  { signal: controller.signal }
);

// Later, if the user opens the search modal before indexing ran:
controller.setPriority("user-blocking");

// Or if the user navigates away before the task starts:
// controller.abort(new DOMException("Route changed", "AbortError"));
```

`TaskController` extends `AbortController`, so `controller.signal` is a `TaskSignal` that supports both `abort()` and `setPriority()`. You can also pass `delay` (in milliseconds) to `postTask()` to schedule a task only after a minimum wait without resorting to nested `setTimeout` wrappers.

## 4. Breaking up long work with `scheduler.yield()`

### 4.1 Why `setTimeout(0)` breaks down under contention

The classic advice for avoiding long tasks is to split a loop into chunks and yield to the event loop with `await new Promise((r) => setTimeout(r, 0))`. That works in an empty page, yet under real production load it introduces two subtle problems:

1. **Priority inversion (back-of-the-queue penalty)**: `setTimeout(0)` places the continuation at the tail of the timer task queue. If analytics scripts, third-party widgets or background jobs already queued tasks, your high-priority click handler's continuation waits behind all of them.
2. **Timer clamping**: HTML specifies a minimum 4 ms clamping delay once `setTimeout` nesting depth exceeds 5 levels, turning a 20-chunk loop into at least ~60 ms of artificial wait time even when the main thread is completely idle.

### 4.2 How `scheduler.yield()` solves continuation scheduling

`scheduler.yield()` returns a Promise that yields control back to the browser's event loop so pending high-priority work—such as user input or a pending paint—can run first, and then schedules the continuation at elevated continuation priority relative to normal tasks of the same level.

Key properties of `scheduler.yield()`:

- **Continuation priority**: Work resumed after `await scheduler.yield()` runs ahead of unstarted tasks of the same priority, rather than being pushed behind unrelated background work.
- **Priority and abort inheritance**: When called inside a `scheduler.postTask()` callback, `scheduler.yield()` automatically inherits the enclosing task's priority and `AbortSignal`. If the `TaskController` is aborted while yielded, the returned Promise rejects with the abort reason.
- **No 4 ms nesting clamp**: Unlike nested `setTimeout(0)`, yielding in a loop does not accumulate artificial 4 ms timer delays.

### 4.3 A progressive-enhancement `yieldToMain()` helper

Because `scheduler.yield()` is not yet supported in every browser engine, production code should wrap it with a clean fallback:

```ts
export function yieldToMain(): Promise<void> {
  if (typeof globalThis.scheduler?.yield === "function") {
    return globalThis.scheduler.yield();
  }
  return new Promise((resolve) => {
    setTimeout(resolve, 0);
  });
}
```

Using a time-sliced loop instead of yielding on every single iteration avoids micro-overhead when individual items are cheap:

```ts
export async function processInChunks<T>(
  items: readonly T[],
  work: (item: T) => void,
  options: { budgetMs?: number; signal?: AbortSignal } = {}
): Promise<void> {
  const budgetMs = options.budgetMs ?? 16;
  let sliceStart = performance.now();

  for (const item of items) {
    options.signal?.throwIfAborted();
    work(item);

    if (performance.now() - sliceStart >= budgetMs) {
      await yieldToMain();
      sliceStart = performance.now();
    }
  }
}
```

A 16 ms budget is a sensible starting point for interactive work: it leaves room for input and rendering on a 60 Hz display while amortizing Promise and task-switching overhead across many items. For background indexing, a slightly smaller or larger slice paired with `priority: "background"` keeps foreground interactions untouched.

## 5. Engineering patterns for each INP phase

### 5.1 Reducing input delay

Input delay happens when the main thread is already busy before the user clicks.

- **Defer non-critical startup work**: Analytics initialization, feature-flag syncing, secondary tooltips and telemetry buffers do not need to run synchronously during hydration. Schedule them with `scheduler.postTask(fn, { priority: "background" })` (falling back to `requestIdleCallback` or `setTimeout`).
- **Avoid synchronized timer bursts**: Multiple components registering `setInterval` callbacks at the same cadence can align into periodic 100 ms stalls. Coalesce polling loops and run non-urgent work in background tasks.
- **Keep hydration incremental**: Large monolithic hydration blocks input for hundreds of milliseconds. Techniques such as selective hydration, islands or resumability—discussed in [Hydration, Islands and Resumability](/blog/157-hydration-islands-resumability/en)—directly cut startup input delay.

### 5.2 Reducing processing duration

Processing duration is dominated by what runs inside event listeners.

- **Paint immediate visual feedback first**: When a button click triggers both a lightweight UI state change (opening a drawer, showing a loading indicator, toggling a checkbox) and heavy follow-up work (filtering 10,000 rows, updating local state, sending analytics), update the visible state, call `await yieldToMain()` so the browser can commit the frame, and then run the heavy work.
- **Cancel obsolete work on rapid input**: In type-ahead search or filter sliders, every keystroke can invalidate the previous computation. Pass an `AbortController` signal into `processInChunks` (or `scheduler.postTask`) and abort the previous controller when a new keystroke arrives.
- **Eliminate layout thrashing**: Reading geometric properties (`offsetHeight`, `getBoundingClientRect()`, `scrollTop`) right after mutating styles forces synchronous style and layout calculation inside JavaScript—visible directly in LoAF's `forcedStyleAndLayoutDuration`. Batch all DOM reads before DOM writes, or use `ResizeObserver` / `IntersectionObserver` instead of polling layout geometry.
- **Move pure CPU work off the main thread**: Heavy parsing, diffing, cryptographic hashing, syntax highlighting or client-side search indexing belong in a Web Worker. Keep the main thread focused on DOM updates and input handling.

### 5.3 Reducing presentation delay

Even a 5 ms click handler can produce a 300 ms INP if the resulting DOM update triggers an expensive style, layout or paint pass.

- **Constrain DOM size**: Layout and selector matching scale with the number of affected nodes. Virtualize long lists and tables so off-screen rows are not mounted in the DOM.
- **Use `content-visibility: auto`**: For long pages with independent sections (comments, documentation blocks, dashboard panels), applying `content-visibility: auto` alongside `contain-intrinsic-size` lets the browser skip layout and paint for off-screen subtrees while preserving scrollbar stability.
- **Keep animations on the compositor**: Animate `transform` and `opacity` rather than properties like `top`, `left`, `width` or `height` that trigger layout on every frame.

## 6. Comparing scheduling primitives and their trade-offs

Choosing the right primitive depends on whether you are continuing an in-progress interaction, scheduling new prioritized work, synchronizing with a visual frame, or offloading CPU-bound computation:

- **`scheduler.yield()`**: Best for breaking up an already-running task so the browser can handle input or paint, then resuming without losing priority to background queues. Trade-off: limited browser availability today, so wrap with a fallback.
- **`scheduler.postTask()`**: Best for scheduling discrete tasks with explicit priorities (`user-blocking`, `user-visible`, `background`), dynamic reprioritization via `TaskController`, and clean cancellation via `AbortSignal`. Trade-off: requires feature detection or a small polyfill/fallback on engines that have not shipped it yet.
- **`setTimeout(fn, 0)`**: Universal fallback for yielding to the event loop. Trade-off: suffers from back-of-queue priority inversion and the 4 ms clamping delay after 5 nested calls.
- **`MessageChannel`**: Avoids the 4 ms nesting clamp of `setTimeout(0)` (which is why React's scheduler historically used it for time slicing). Trade-off: no native priority levels, no built-in abort signal, and no continuation priority over other queued tasks.
- **`requestAnimationFrame()`**: Runs right before the browser's rendering steps for the next frame. Best for visual updates that must align with vsync. Trade-off: not suitable for yielding *after* a paint (work inside `rAF` still blocks that frame's presentation and extends INP presentation delay).
- **`requestIdleCallback()`**: Runs during idle periods at the end of a frame when time remains. Best for strictly optional low-priority work. Trade-off: can starve indefinitely on busy pages unless a `timeout` is set, and Safari historically lacked support; `scheduler.postTask({ priority: "background" })` offers a cleaner priority model where available.
- **Web Workers**: True parallelism off the main thread. Best for sustained CPU-bound work (parsing, indexing, compression, image encoding). Trade-off: serialization and structured-clone overhead across `postMessage` (mitigated with Transferables or `SharedArrayBuffer`), and no direct DOM access.

## 7. Production checklist

1. **Measure INP in the field with phase breakdown**: Track `inputDelay`, `processingDuration`, and `presentationDelay` at p75 and p98, segmented by route and device class.
2. **Collect LoAF script attribution**: Buffer recent `long-animation-frame` entries and attach top `PerformanceScriptTiming` offenders (including `forcedStyleAndLayoutDuration`) when an interaction exceeds 200 ms.
3. **Prioritize startup and background tasks**: Move non-critical initialization, analytics and prefetching to `background` tasks so early clicks do not hit multi-hundred-millisecond input delays.
4. **Yield cleanly in long handlers**: Paint immediate UI feedback first, then yield with `scheduler.yield()` (with `setTimeout(0)` fallback) before running secondary work.
5. **Cancel stale interactive work**: Wire `AbortController` or `TaskController` into search, filtering and chart recalculations so rapid user input never queues redundant work.
6. **Guard presentation cost**: Keep rendered DOM nodes bounded with virtualization, use `content-visibility: auto` for off-screen sections, and eliminate forced synchronous layouts.

## References

- [Interaction to Next Paint (INP) — web.dev](https://web.dev/articles/inp)
- [Optimize Interaction to Next Paint — web.dev](https://web.dev/articles/optimize-inp)
- [Long Animation Frames API (`PerformanceLongAnimationFrameTiming`) — MDN](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceLongAnimationFrameTiming)
- [`PerformanceScriptTiming` — MDN](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceScriptTiming)
- [Prioritized Task Scheduling API — MDN](https://developer.mozilla.org/en-US/docs/Web/API/Prioritized_Task_Scheduling_API)
- [`Scheduler.yield()` — MDN](https://developer.mozilla.org/en-US/docs/Web/API/Scheduler/yield)
- [WICG Prioritized Task Scheduling Specification](https://wicg.github.io/scheduling-apis/)
- [W3C Long Animation Frames API Specification](https://w3c.github.io/long-animation-frames/)
