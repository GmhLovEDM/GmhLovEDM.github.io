---
title: "深入主线程响应能力：INP、长动画帧（LoAF）、优先级任务调度与 scheduler.yield()"
tag: performance
description: "现代浏览器如何度量与保障主线程响应能力：Interaction to Next Paint（INP）的阈值、98 分位规则与三段延迟拆解（输入延迟、处理耗时与呈现延迟）；为什么 Long Tasks API 不足以定位问题，以及长动画帧（LoAF）API 如何暴露 renderStart、styleAndLayoutStart、blockingDuration 与 PerformanceScriptTiming 脚本归因；基于 scheduler.postTask()、TaskController 的优先级任务调度与动态调优；scheduler.yield() 如何解决 setTimeout(0) 续执行时的优先级反转；分片执行、取消过期计算、避免强制同步布局与 RUM 监控的工程实践"
date: "2026-12-23T10:29:03.491Z"
---

## 目标

一个 Web 应用即使首屏加载很快，也可能在用户点击筛选器、展开下拉菜单或在搜索框里输入时显得卡顿。当浏览器主线程正忙于执行 JavaScript、重算样式或绘制庞大的 DOM 树时，用户输入只能在队列里等待，画面会停滞到下一帧提交为止。

本文解释浏览器如何度量这种交互响应能力、如何在生产环境中将慢帧精确归因到具体脚本，以及如何通过现代调度原语拆分和编排任务。本文承接此前关于[浏览器渲染流水线](/blog/134-browser-rendering-pipeline/zh_CN)、[React Fiber 与并发渲染](/blog/139-react-fiber-concurrent-rendering/zh_CN)以及[事件循环、宏任务、微任务与渲染](/blog/152-event-loop-tasks-microtasks-rendering/zh_CN)的文章。

本文内容包括：

1. Interaction to Next Paint（INP）：哪些操作计入交互、官方阈值与三段延迟结构。
2. 长动画帧（LoAF）API：帧级时间字段、`PerformanceScriptTiming` 脚本归因，以及在 RUM 中将 LoAF 与 Event Timing 关联。
3. 优先级任务调度：`scheduler.postTask()`、`TaskController`、动态优先级调整与任务取消。
4. 用 `scheduler.yield()` 拆分长任务，以及它与 `setTimeout(0)` 的本质区别。
5. 针对输入延迟、处理耗时与呈现延迟的工程优化模式。
6. 常见浏览器调度原语的能力与取舍对比。
7. 生产实践清单与参考资料。

## 1. Interaction to Next Paint（INP）：一次交互的完整拆解

### 1.1 INP 度量的是什么

Interaction to Next Paint（INP）已于 2024 年 3 月正式取代 First Input Delay（FID）成为 Core Web Vitals 指标。FID 只关注页面首次交互的输入延迟，而 INP 会观察页面整个生命周期内所有符合条件的交互，并取一个具有代表性的高分位值——交互次数较少时取最差值，交互次数较多时取第 98 百分位（每 50 次交互忽略 1 个极端离群值）。

INP 只观察离散的输入手势：

- 鼠标点击。
- 触摸屏点按。
- 物理键盘或屏幕键盘的按键。

悬停（hover）、滚动（scroll）和缩放（zoom）本身不计入 INP，但如果其中包含点击、点按或按键手势，这些手势仍会被统计。

一次用户交互往往会派发多个 DOM 事件。例如，一次点按可能依次触发 `pointerdown`、`pointerup` 和 `click`；一次按键可能触发 `keydown`、`keypress` 和 `keyup`。Event Timing API 会通过相同的 `interactionId` 将它们归为同一组。这次交互的总延迟，从用户触发硬件输入的时间戳开始，到浏览器将事件处理结果真正呈现到下一帧为止，以该交互组中耗时最长的事件为准。

Core Web Vitals 的官方阈值（基于线上真实用户移动端与桌面端的第 75 百分位页面加载数据）为：

- **良好（Good）**：`<= 200 ms`
- **需改进（Needs improvement）**：`> 200 ms` 且 `<= 500 ms`
- **较差（Poor）**：`> 500 ms`

### 1.2 交互延迟的三个阶段

每一次交互的延迟都可以拆成三个首尾相连的阶段：

```text
用户输入到达
  |
  |--- [1. 输入延迟 Input Delay] ---> 事件回调开始执行
  |                                     |
  |                                     |--- [2. 处理耗时 Processing Duration] ---> 回调与微任务结束
  |                                                                                  |
  |                                                                                  |--- [3. 呈现延迟 Presentation Delay] ---> 下一帧绘制并呈现
```

- **输入延迟（Input Delay）**：从用户实际触发输入（`entry.startTime`）到浏览器开始执行第一个事件回调（`entry.processingStart`）之间的等待时间。它由当时正在占用主线程的其他工作决定，例如水合（hydration）、第三方脚本、定时器回调或尚未结束的上一次交互。
- **处理耗时（Processing Duration）**：执行该交互所有事件回调与微任务所花的时间（`entry.processingEnd - entry.processingStart`）。繁重的状态计算、同步 JSON 解析、触发强制同步布局的 DOM 读取以及大规模框架重渲染都会体现在这里。
- **呈现延迟（Presentation Delay）**：从事件回调结束（`entry.processingEnd`）到浏览器完成绘制并呈现下一帧（`entry.startTime + entry.duration`）的时间。样式重算、布局、绘制、合成以及 `requestAnimationFrame` 回调都属于这一阶段。

如果找错了阶段，优化往往徒劳无功。例如把点击回调里的重计算挪进 `requestAnimationFrame`，只会让处理耗时减少、呈现延迟等量增加，最终 INP 丝毫不变。

## 2. 用长动画帧（LoAF）API 定位主线程卡顿

### 2.1 为什么旧的 Long Tasks API 不够用

过去线上监控常用 Long Tasks API（`entryType: "longtask"`），它会记录所有超过 50 ms 的单个任务。但在工程实践中它有两处明显盲区：

1. **看不到渲染阶段**：如果连续跑了三个 25 ms 的任务，随后又触发了一次 60 ms 的样式与布局计算，没有任何单个任务超过 50 ms，但整个动画帧长达 135 ms，照样会卡住用户输入。
2. **归因粒度过粗**：Long Tasks 只能告诉你阻塞发生在哪个浏览上下文（如 `self` 或 `cross-origin-iframe`），无法定位到具体的脚本 URL、函数名或事件监听器。

### 2.2 长动画帧记录了什么

长动画帧（Long Animation Frames，简称 LoAF）API（`entryType: "long-animation-frame"`）观测总时长超过 50 ms 的完整动画帧，同时覆盖渲染前执行的任务以及渲染更新本身。每条 `PerformanceLongAnimationFrameTiming` 记录包含以下关键字段：

- `startTime` 与 `duration`：该长动画帧的起始时间戳与总耗时。
- `renderStart`：渲染周期开始的时间（涵盖 `requestAnimationFrame` 回调、`ResizeObserver`、`IntersectionObserver` 以及样式和布局计算）。若该帧没有发生渲染，则为 `0`。
- `styleAndLayoutStart`：渲染周期内样式与布局计算的起始时间。
- `firstUIEventTimestamp`：当前动画帧期间第一个进入队列的 UI 事件（如鼠标或键盘事件）的时间戳。
- `blockingDuration`：主线程无法响应高优先级任务（如用户输入）的总阻塞毫秒数。计算方式是找出帧内所有超过 50 ms 的长任务，各自减去 50 ms，将渲染耗时计入最长任务，再求和。
- `paintTime` 与 `presentationTime`：渲染阶段结束的时间，以及画面真正呈现在屏幕上的时间。
- `scripts`：一个 `PerformanceScriptTiming` 数组，列出该帧中执行过的脚本归因信息。

### 2.3 通过 `PerformanceScriptTiming` 精确归因到脚本

`entry.scripts` 中的每一项都给出细粒度的定位信息（跨域脚本仍受 CORS 与 `Timing-Allow-Origin` 限制）：

- `invokerType`：触发该脚本执行的入口类别。规范定义了 6 种枚举值：`"event-listener"`、`"user-callback"`、`"resolve-promise"`、`"reject-promise"`、`"classic-script"` 和 `"module-script"`。
- `invoker`：具体的触发源标识，例如 `"BUTTON#apply-filter.onclick"`、`"TimerHandler:setTimeout"` 或 `"FrameRequestCallback"`。
- `sourceURL`、`sourceFunctionName` 与 `sourceCharPosition`：脚本来源 URL、函数名以及字符偏移位置。
- `startTime`、`executionStart` 与 `duration`：`executionStart - startTime` 可以直接反映脚本在真正执行前的编译开销。
- `forcedStyleAndLayoutDuration`：该脚本内部触发强制同步样式与布局（布局抖动）所消耗的总时间。
- `pauseDuration`：脚本被同步阻塞操作（如 `alert()` 或同步 `XMLHttpRequest`）暂停的总时长。
- `windowAttribution`：脚本所属窗口与当前文档的关系（如 `"self"`、`"descendant"`、`"same-page"`）。

### 2.4 在线上 RUM 中将慢交互与 LoAF 关联

生产监控通常不需要上报每一条 LoAF 记录。更实用的做法是在内存中维护一个固定长度的 LoAF 环形缓冲区，仅当某次 Event Timing 交互超过响应预算（例如 200 ms）时，再关联时间窗口重叠的 LoAF 脚本归因：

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

      // 通过 navigator.sendBeacon(...) 上报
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

注意做好特性检测：LoAF 目前主要在 Chromium 内核浏览器中可用，尚未成为全引擎 Baseline。用 `PerformanceObserver.supportedEntryTypes` 做保护即可保证安全降级。

## 3. 优先级任务调度：`scheduler.postTask()` 与 `TaskController`

在 Prioritized Task Scheduling API 出现之前，Web 应用缺乏向浏览器声明任务重要性的标准手段，只能拼凑 `setTimeout`、`MessageChannel`、`requestAnimationFrame` 与 `requestIdleCallback`，彼此之间没有统一的优先级模型。

### 3.1 三个显式优先级

在支持的浏览器中，`globalThis.scheduler`（Window 与 Web Worker 均可用）提供 `scheduler.postTask(callback, options)`，返回一个以回调结果兑现的 Promise，并按三种优先级调度任务：

- `"user-blocking"`：最高优先级，用于当前用户交互或关键视觉反馈直接依赖的工作。
- `"user-visible"`：默认优先级，用于影响用户当前可见内容、但不必抢占即时输入响应的工作。
- `"background"`：最低优先级，用于埋点上报、预取、缓存预热或后台建索引等可在用户交互期间安全延后的任务。

同一优先级内的任务按先入先出（FIFO）顺序执行。

### 3.2 用 `TaskController` 动态调整优先级与取消任务

如果直接传入 `{ priority: "background" }`，任务优先级就是固定不可变的。在真实业务中，任务的重要性经常会变化——例如后台预取的内容突然被用户点开，或者用户又敲了一个字导致上一次搜索计算作废。此时可以配合 `TaskController`：

```ts
const controller = new TaskController({ priority: "background" });

const indexPromise = scheduler.postTask(
  () => buildSearchIndex(documents),
  { signal: controller.signal }
);

// 如果在索引开始前用户打开了搜索弹窗，立即提权：
controller.setPriority("user-blocking");

// 如果用户已经离开当前页面，直接取消尚未执行的任务：
// controller.abort(new DOMException("Route changed", "AbortError"));
```

`TaskController` 继承自 `AbortController`，因此 `controller.signal` 是一个同时支持 `abort()` 和 `setPriority()` 的 `TaskSignal`。此外，`postTask()` 还支持 `delay` 参数（单位毫秒），用来延迟入队而无需额外套一层 `setTimeout`。

## 4. 用 `scheduler.yield()` 拆分长任务

### 4.1 为什么 `setTimeout(0)` 在真实负载下表现不佳

拆分长任务的传统做法是在循环里插入 `await new Promise((r) => setTimeout(r, 0))`。在空页面里这看似有效，但在复杂的生产页面里会暴露两个问题：

1. **优先级反转（排到队尾的代价）**：`setTimeout(0)` 会把后续工作丢到定时器任务队列末尾。如果页面上已有第三方脚本、埋点或后台任务在排队，原本高优先级的点击后续逻辑就得排在它们后面等。
2. **定时器 4 ms 最小钳制**：HTML 规范规定，当 `setTimeout` 嵌套超过 5 层后，浏览器会施加至少 4 ms 的最小延迟。一个拆成 20 片的循环即使在主线程完全空闲时也会白白多等几十毫秒。

### 4.2 `scheduler.yield()` 如何解决续执行调度

`scheduler.yield()` 返回一个 Promise，先把主线程交还给事件循环，让待处理的高优先级工作（如用户输入或即将进行的绘制）先执行，然后以**高于同级未开始任务的续执行优先级**安排剩余代码继续运行。

它的核心特性包括：

- **续执行优先**：`await scheduler.yield()` 之后的恢复执行会优先于同优先级的新任务，不会被不相关的后台队列插队。
- **继承优先级与取消信号**：若在 `scheduler.postTask()` 回调内部调用 `scheduler.yield()`，它会自动继承外层任务的优先级与 `AbortSignal`；如果让出期间对应的 `TaskController` 被中止，Promise 会直接以中止原因拒绝。
- **无 4 ms 嵌套钳制**：在循环中多次让出不会触发定时器的 4 ms 钳制惩罚。

### 4.3 渐进增强的 `yieldToMain()` 封装

鉴于 `scheduler.yield()` 尚未在所有浏览器引擎中普及，生产代码中应当封装一个带降级的工具函数：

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

比起每处理一条数据就让出一次，按时间片预算让出可以避免单条数据很轻时的调度开销：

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

对交互类任务而言，16 ms 是一个务实的起始预算：在 60 Hz 屏幕上既能及时给输入和渲染留出机会，又能把 Promise 与任务切换开销摊薄到多条数据上。对于后台索引类任务，配合 `priority: "background"` 即可避免干扰前台交互。

## 5. 针对 INP 三个阶段的工程优化模式

### 5.1 降低输入延迟（Input Delay）

输入延迟来源于用户点击之前主线程已经被占满。

- **推迟非关键启动逻辑**：埋点 SDK 初始化、特性开关同步、次要浮层预渲染等不必在水合阶段同步执行，可交给 `scheduler.postTask(fn, { priority: "background" })`（不支持时降级到 `requestIdleCallback` 或 `setTimeout`）。
- **打散同步共振的定时器**：多个组件各自注册相同周期的 `setInterval` 时，回调容易在同一时刻撞车造成周期性 100 ms 卡顿。应合并轮询逻辑，并将非紧急任务放入低优先级队列。
- **采用渐进式水合**：一次性水合整棵页面树会让首屏之后数百毫秒内的点击都遭遇严重输入延迟。选择性水合、孤岛架构或可恢复性（见[水合、孤岛架构与可恢复性](/blog/157-hydration-islands-resumability/zh_CN)）能够直接削减启动期的输入延迟。

### 5.2 降低处理耗时（Processing Duration）

处理耗时取决于事件监听器内部究竟跑了多少同步代码。

- **先绘制即时反馈，再让出做重活**：一次点击往往既包含轻量 UI 反馈（展开抽屉、显示加载态、勾选复选框），又包含后续重操作（过滤上万条记录、同步本地存储、发埋点）。先更新可见状态并 `await yieldToMain()` 让浏览器提交这一帧，再去执行重操作。
- **高频输入时取消过期计算**：在联想搜索或范围滑块场景中，新一次按键会让前一次计算立刻失效。给 `processInChunks` 或 `scheduler.postTask` 传入 `AbortController`，新输入到来时立即中止旧任务。
- **消除强制同步布局**：在修改样式之后紧接着读取几何属性（`offsetHeight`、`getBoundingClientRect()`、`scrollTop`），会迫使浏览器在 JS 执行中途同步重算样式与布局——这在 LoAF 的 `forcedStyleAndLayoutDuration` 字段里一目了然。应当先集中读、再集中写，或改用 `ResizeObserver` / `IntersectionObserver`。
- **把纯 CPU 计算移出主线程**：大文本解析、Diff、哈希计算、语法高亮与客户端建索引更适合放到 Web Worker 中执行，让主线程专注处理输入与 DOM 更新。

### 5.3 降低呈现延迟（Presentation Delay）

即使点击回调只跑了 5 ms，如果它触发了极其昂贵的样式、布局或绘制过程，INP 依然可能飙到 300 ms 以上。

- **控制实际挂载的 DOM 规模**：样式匹配与布局耗时随受影响节点数增长。对长列表和大数据表格做虚拟滚动，避免把屏外节点全量挂在 DOM 树里。
- **善用 `content-visibility: auto`**：对于包含多个独立区块的长页面（评论区、长文档、仪表盘面板），结合 `contain-intrinsic-size` 使用 `content-visibility: auto`，可以让浏览器跳过屏外子树的布局与绘制，同时保持滚动条稳定。
- **让动画停留在合成层**：优先对 `transform` 和 `opacity` 做动画，避免在动画中修改 `top`、`left`、`width`、`height` 等每帧都会触发布局的属性。

## 6. 主流调度原语的定位与取舍

不同调度原语解决的是不同层面的问题，选型时应按场景区分：

- **`scheduler.yield()`**：最适合在已开始执行的任务中途让出主线程，让输入和渲染先跑，再以续执行优先级恢复，避免被后台队列插队。取舍：目前跨浏览器支持尚未全面普及，需要封装降级路径。
- **`scheduler.postTask()`**：最适合编排带有明确优先级（`user-blocking`、`user-visible`、`background`）的独立任务，支持通过 `TaskController` 动态改优先级以及通过 `AbortSignal` 取消。取舍：在尚未实现的引擎上需要特性检测或轻量降级。
- **`setTimeout(fn, 0)`**：全平台可用的通用让出兜底方案。取舍：高负载下容易发生队尾优先级反转，且嵌套超过 5 层后会触发 4 ms 最小钳制延迟。
- **`MessageChannel`**：可以绕开 `setTimeout(0)` 的 4 ms 钳制（这也是 React 调度器历史上采用它的原因）。取舍：没有原生优先级体系、没有内置取消信号，也不具备续执行优先权。
- **`requestAnimationFrame()`**：在下一帧渲染步骤前执行，最适合与屏幕刷新率对齐的视觉更新。取舍：不适合用来“先画完再做重活”，因为 `rAF` 回调仍在当前帧提交之前运行，会把重活算进 INP 的呈现延迟。
- **`requestIdleCallback()`**：仅在帧末有空闲时间时运行，适合严格可选的后台任务。取舍：在繁忙页面上若不设 `timeout` 可能长期饿死，且跨浏览器一致性不如预期；在支持环境下，`scheduler.postTask({ priority: "background" })` 语义更清晰。
- **Web Workers**：真正脱离主线程的并行执行，最适合持续性的 CPU 密集型计算（解析、建索引、压缩、图像编码）。取舍：`postMessage` 存在结构化克隆开销（可用 Transferable 或 `SharedArrayBuffer` 缓解），且无法直接操作 DOM。

## 7. 生产实践清单

1. **在线上按三阶段拆解 INP**：按路由和设备档位同时采集 `inputDelay`、`processingDuration` 与 `presentationDelay` 的 p75 和 p98。
2. **接入 LoAF 脚本归因**：在客户端缓冲近期 `long-animation-frame` 条目，当交互超过 200 ms 时附带耗时最高的 `PerformanceScriptTiming` 信息（包含 `forcedStyleAndLayoutDuration`）。
3. **给启动与后台任务分级**：把非关键初始化、埋点和预取放到 `background` 优先级，避免页面刚打开时的点击被阻塞。
4. **在重交互回调里先画反馈再让出**：先提交轻量 UI 状态，再通过 `scheduler.yield()`（带 `setTimeout(0)` 降级）让出主线程，最后执行次要计算。
5. **为高频交互接入取消机制**：在搜索、筛选和图表重算中接入 `AbortController` 或 `TaskController`，确保快速输入不会堆积过时任务。
6. **守住呈现开销上限**：用虚拟滚动限制 DOM 规模，对屏外区块使用 `content-visibility: auto`，并持续清理强制同步布局。

## 参考资料

- [Interaction to Next Paint (INP) — web.dev](https://web.dev/articles/inp)
- [Optimize Interaction to Next Paint — web.dev](https://web.dev/articles/optimize-inp)
- [Long Animation Frames API (`PerformanceLongAnimationFrameTiming`) — MDN](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceLongAnimationFrameTiming)
- [`PerformanceScriptTiming` — MDN](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceScriptTiming)
- [Prioritized Task Scheduling API — MDN](https://developer.mozilla.org/en-US/docs/Web/API/Prioritized_Task_Scheduling_API)
- [`Scheduler.yield()` — MDN](https://developer.mozilla.org/en-US/docs/Web/API/Scheduler/yield)
- [WICG Prioritized Task Scheduling Specification](https://wicg.github.io/scheduling-apis/)
- [W3C Long Animation Frames API Specification](https://w3c.github.io/long-animation-frames/)
