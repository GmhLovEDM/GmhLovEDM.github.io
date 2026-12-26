---
title: "深入 Go 运行时调度器：GMP、运行队列、工作窃取、自旋线程、网络轮询器、抢占、Goroutine 栈与 GOMAXPROCS"
tag: performance
description: "Go 运行时如何把 goroutine 多路复用到操作系统线程上：G/M/P 模型以及为什么需要 P 这一层间接；本地运行队列、runnext 槽位与全局运行队列；findRunnable 查找工作的顺序、每 61 个调度 tick 一次的公平性检查，以及窃取受害者队列一半的工作窃取；自旋 M、wakep 与 handoffp，以及运行时如何决定何时挂起或唤醒线程；sysmon 的职责，包括从长时间系统调用中收回 P，以及在 10 ms 时间片之后请求抢占；网络轮询器如何让数十万连接在不占用线程的情况下等待；阻塞系统调用、cgo 与线程增长；函数序言处的同步抢占与 Go 1.14 起基于信号的异步抢占；通过复制增长并在 GC 期间收缩的连续 goroutine 栈；GOMAXPROCS、容器 CPU 限制以及 Go 1.25 起的容器感知默认值；在 Go 1.27.3 上的测量，涵盖每个 goroutine 的栈内存、channel 乒乓切换开销、开启与关闭异步抢占时的抢占延迟、CPU 负载随 GOMAXPROCS 的扩展、CPU 负载下的定时器延迟、可轮询 I/O 与阻塞 I/O 的线程数，以及 cgo 调用开销；以及工程落地清单。"
date: "2026-12-26T10:43:00.000Z"
---

## 目标

goroutine 看起来就像线程：它有自己的栈，可以阻塞在 channel、锁、定时器或网络读取上，而程序员很少需要关心到底是哪个操作系统线程在执行它。在底层，Go 运行时运行着一个用户态调度器，把数量可能极其庞大的 goroutine 多路复用到数量少得多的线程上。几乎所有关于 Go 并发的性能问题——为什么一个服务有成千上万个线程，为什么在旧版本中一个紧凑循环会延迟垃圾回收，为什么所有 CPU 繁忙时延迟会飙升，为什么 CPU 限制很小的容器表现不佳——最终都会回到这个调度器的工作方式上。

本文是第 201 篇博文，属于"编程语言与底层内部机制"轮换分类，深入讲解调度器：

1. **GMP 模型**：G、M、P 分别是什么，以及为什么调度器有三个实体而不是两个。
2. **运行队列**：每个 P 的本地队列、`runnext` 槽位与全局队列。
3. **调度决策**：线程查找工作的顺序、公平性与工作窃取。
4. **线程管理**：自旋 M、`wakep`、`handoffp` 与线程挂起。
5. **sysmon、网络轮询器与阻塞系统调用**。
6. **抢占**：函数序言处的同步抢占，以及 Go 1.14 起基于信号的异步抢占。
7. **Goroutine 栈**：通过复制增长、收缩与上限。
8. **GOMAXPROCS 与容器**。
9. **在本机使用 Go 1.27.3 运行的测量**。
10. **实际工程问题与清单**。

下文的描述依据 Go 1.27.3 的运行时源码（`src/runtime/proc.go`、`stack.go`、`preempt.go`）、调度器设计文档以及 Go 官方文档。如果实现随时间发生过变化，文中会加以说明。

---

## 1. 为什么需要用户态调度器

操作系统线程是通用的。线程切换要经过内核，保存和恢复完整的寄存器集合，通常需要微秒量级甚至更多的时间；而且每个线程都会预留一块栈，在 Linux 上默认通常是数 MB 的虚拟地址空间。对于几百个线程来说这没有问题，但 Go 程序经常使用数十万个 goroutine，通常每个连接或每个请求一个。

因此运行时在用户态调度 goroutine：

- **切换代价低。** goroutine 切换只保存 Go 调用约定所需的少数几个寄存器（程序计数器、栈指针以及另外少量寄存器），并且不进入内核。
- **栈初始很小，按需增长。** 新 goroutine 以很小的栈开始（在 Linux 上 Go 代码最少 2 KiB），并按需增长，因此空闲的 goroutine 在内存上很便宜。
- **阻塞是集成的。** 阻塞在 channel、互斥锁、定时器或网络 I/O 上时，运行时会挂起该 goroutine，让同一个线程去运行别的 goroutine，而不是阻塞线程。

代价是复杂性：运行时必须决定下一个运行哪个 goroutine、何时创建或唤醒线程、如何在不浪费 CPU 空转的情况下让所有 CPU 保持忙碌，以及如何停止一个从不阻塞的 goroutine。

---

## 2. GMP 模型

调度器围绕三种结构构建，这在 `runtime/proc.go` 的开头有描述：

| 实体 | 含义 | 关键状态 |
|---|---|---|
| **G** | Goroutine | 栈边界与栈保护值、保存的寄存器（`sched`）、状态（`_Grunnable`、`_Grunning`、`_Gwaiting`、`_Gsyscall` 等）、当前正在运行它的 M |
| **M** | Machine，即操作系统线程 | 当前的 G、它的 g0（调度器栈）、它持有的 P、是否处于自旋状态、是否被锁定到某个 G |
| **P** | Processor，执行 Go 代码所必需的调度上下文 | 本地运行队列与 `runnext`、定时器堆、内存分配器缓存、调度 tick 计数器 |

核心规则是：**M 必须持有 P 才能执行 Go 代码**，但 M 可以在没有 P 的情况下阻塞在系统调用中或处于挂起状态。P 的数量等于 `GOMAXPROCS`，因此 `GOMAXPROCS` 就是同时执行 Go 代码的 goroutine 数量上限。

### 2.1 为什么需要 P

早期的 Go 调度器只有 G 和 M，以及一个由单把锁保护的全局运行队列。这种设计扩展性很差：每次调度决策都要争用同一把锁，而且被另一个线程唤醒的 goroutine 往往会迁移到远离它刚刚访问过的数据的地方。

一个自然的改进是每个线程一个运行队列，再加上工作窃取。但在 Go 中，线程并不是调度状态的稳定所有者：当一个 goroutine 发起阻塞系统调用时，它的线程被卡在内核中，而运行时希望把可运行的工作从这个线程上分离出来，交给另一个线程。如果运行队列和分配器缓存存放在 M 上，它们也会一起被卡住。

P 就是解决这个问题的间接层。每个 P 的状态（本地运行队列、定时器、`mcache`）属于一个调度上下文，而不属于某个线程。当 M 阻塞在系统调用中时，它可以把自己的 P 交给另一个 M，由后者继续运行队列中的 goroutine。即使线程数因为阻塞系统调用而增长，P 的数量仍然固定为 `GOMAXPROCS`。

```text
        global run queue (sched.runq, protected by sched.lock)
        +----------------------------------------------+
        |  G   G   G   G                               |
        +----------------------------------------------+
              ^                    ^
              | overflow / inject  | every 61 ticks, and when local is empty
   +----------+---------+   +------+----------------+
   | P0                 |   | P1                    |    ... GOMAXPROCS Ps
   | runnext: G         |   | runnext: -            |
   | runq: [G G G ...]  |   | runq: [G G ...]       |    local queues: 256 slots
   | timers             |   | timers                |
   +---------+----------+   +----------+------------+
             |                         |
           +-+-+                     +-+-+         +-----+
           | M0|  running Go code    | M1|         | M2 |  blocked in syscall, no P
           +---+                     +---+         +-----+
             |                         |
          OS thread                 OS thread
```

---

## 3. 运行队列

### 3.1 本地运行队列与 runnext

每个 P 都有一个无锁的本地运行队列：一个包含 **256** 个 goroutine 指针的环形缓冲区（`runtime2.go` 中的 `runq [256]guintptr`），带有头尾索引，另外还有一个单槽位的 `runnext`。

- **拥有该队列的 P** 在常见情况下无需加锁即可入队和出队。其他 P 只有在窃取时才会用原子比较并交换操作访问队列头部。
- **`runnext`** 是一个槽位，用于存放下一个应该运行的 goroutine。当一个 goroutine 创建新的 goroutine（`go f()`）时，`newproc` 会把新的 G 放入当前 P 的 `runnext`，并把之前的 `runnext` 挤到常规队列中。当一个 goroutine 在同一个 P 上解除另一个 goroutine 的阻塞时（例如向 channel 发送数据），新变为可运行的 G 也常常被放入 `runnext`。
- 从 `runnext` 取出的 G 会**继承**前一个 G 的**剩余时间片**（`inheritTime`）。这有利于局部性：生产者和它刚刚唤醒的消费者往往会在同一个 P 上前后相继地运行，此时缓存是热的。缺点是，一对不断互相唤醒的 goroutine 可能独占一个 P，这就是为什么时间片是共享的，并且 sysmon 的抢占作用于整条链（见第 7 节）。

当本地队列已满时，`runqputslow` 会把**本地队列的一半加上新的 G** 作为一个批次移到全局队列。

### 3.2 全局运行队列

全局运行队列是一个由 `sched.lock` 保护的链表。它存放：

- 从本地队列溢出的 goroutine；
- 由没有 P 的 M 变为可运行的 goroutine（例如从系统调用返回后未能重新获得 P）；
- 批量注入的 goroutine，例如由网络轮询器通过 `injectglist` 唤醒的 goroutine。

由于需要加锁，全局队列是一条较慢的路径，但它也是没有 P 的线程所产生的工作对所有人可见的地方。

---

## 4. 查找工作：findRunnable 中的顺序

当一个 goroutine 阻塞、结束或被抢占时，M 进入 `schedule`，后者调用 `findRunnable` 来选择下一个 G。简化之后，并省略追踪与 GC 的细节，Go 1.27 中的顺序如下：

1. **GC worker 与追踪读取器**，如果它们需要运行。
2. **全局队列，每 61 个调度 tick 检查一次**（`pp.schedtick % 61 == 0`）。源码中的注释解释了原因：否则两个 goroutine 可能通过不断互相重新创建而永远占据本地队列，使全局队列中的 goroutine 饥饿。
3. **本地运行队列**，包括 `runnext`。
4. **全局运行队列**，取出最多为本地队列容量一半（`len(pp.runq) / 2`）的一个批次，从而填充本地队列。
5. **网络轮询器**，非阻塞方式，并且同一时刻只由一个线程执行。
6. **从其他 P 进行工作窃取**，但仅当这个 M 处于自旋状态，或者自旋 M 的数量少于繁忙 P 数量的一半时才进行。
7. **空闲时 GC 标记**，如果 GC 处于标记阶段并且有工作可做。
8. **放弃 P 并挂起**：在休眠之前再次检查全局队列，然后释放 P，并再次查找工作（包括阻塞式地轮询网络，直到下一个定时器到期），以避免丢失唤醒。

有两个设计选择很突出。第一，**优先处理本地工作**，这保留了缓存局部性。第二，**公平性是周期性强制执行的**，而不是在每次决策时都执行，因此常见路径保持快速。

---

## 5. 工作窃取

如果一个 P 的本地工作已经耗尽，而其他 P 的队列很长，那么空闲的 P 应该从它们那里拿走一些工作。`stealWork` 负责这件事：

- 它最多尝试 **4** 轮（`stealTries = 4`）。
- 每一轮中，它从一个随机偏移开始，以**伪随机顺序**枚举所有 P，这样窃取者不会全部冲击同一个受害者。
- `runqsteal` 取走受害者本地队列的**一半**（当队列长度为奇数时，按运行时的方式取整），并返回一个 G 立即运行；其余的放入窃取者的本地队列。
- **仅在最后一轮**，窃取者还会检查受害者的定时器，并可能窃取受害者的 `runnext` G。窃取 `runnext` 是最后的手段，因为那个 G 是为了局部性而被特意放在那里的，可能马上就要在它的所有者上运行。
- 通过一个空闲 P 的位掩码跳过空闲的 P。

窃取一半队列可以摊薄窃取的成本：一次成功的窃取之后，窃取者在一段时间内都有工作可做，不需要马上再次窃取。随机选择受害者可以分散争用。

工作窃取平衡的是**可运行的 goroutine**，而不是 CPU 时间。一个只有一个 goroutine 但该 goroutine 会运行很长时间的 P，在窃取者看来是空的，这也是抢占和全局队列很重要的原因之一。

---

## 6. 自旋 M、wakep、handoffp 与线程挂起

有可运行的 goroutine 还不够，还必须有被唤醒的线程来运行它们。运行时需要平衡两个目标：保持足够多的线程运行以利用可用的并行度，以及挂起多余的线程以节省 CPU 和电力。`proc.go` 开头的长注释"Worker thread parking/unparking"解释了这一设计，并列出了被否决的替代方案，例如把新变为可运行的 goroutine 直接交给一个刚被唤醒的线程，这会导致线程状态反复抖动并破坏局部性。

### 6.1 自旋 M

**自旋 M** 是一个正在寻找工作的线程：它没有本地工作，正在检查全局队列、网络轮询器以及其他 P 的队列，看看有没有可以窃取的东西。这里的"自旋"指的是在用户态主动搜索，而不是锁语境下的 CPU 暂停循环，不过它在搜索期间确实会消耗 CPU。

关键策略如下：

- 当有工作被提交时（某个 goroutine 变为可运行，或者某个定时器被添加或被提前），**`wakep`** 只有在存在**空闲 P** 且**没有自旋 M** 的情况下，才会唤醒一个额外的线程。
- 以这种方式被唤醒的线程一开始就是自旋状态，因为它没有被直接交给某个特定的 goroutine。
- 如果一个自旋 M 找到了工作并停止自旋，**并且它是最后一个自旋 M**，它会唤醒另一个线程来接替搜索工作（`resetspinning`）。这使得系统能够达到完全的并行度，同时又不会一次唤醒很多线程。
- 自旋 M 的数量被限制在大约**繁忙 P 数量的一半**（`2 * nmspinning < gomaxprocs - npidle`），这可以防止在 `GOMAXPROCS` 很大但程序并行度很低时，搜索线程过度消耗 CPU。

从自旋到非自旋的转换很微妙，因为它会与工作提交发生竞争。运行时使用类似 StoreLoad 的顺序：提交者先把工作入队，执行一个屏障，然后检查自旋计数；停止自旋的线程先减少计数，执行一个屏障，然后重新检查所有队列。这可以防止"丢失唤醒"的情况，即工作已经入队，但所有线程都在休眠。

### 6.2 handoffp

当 M 进入阻塞系统调用，或者 sysmon 从一个卡在系统调用中的 M 那里收回 P 时，P 被释放，由 **`handoffp`** 决定如何处理它：

- 如果该 P 有本地工作，或者全局队列非空，或者有 GC 或追踪工作，就立即在它上面启动一个 M。
- 否则，如果没有自旋 M 也没有空闲 P，就在它上面启动一个自旋 M。
- 如果这是最后一个正在运行的 P，并且没有人在轮询网络，就启动一个 M，以确保网络事件仍然能被观察到。
- 否则，把该 P 放入空闲列表；如果该 P 有定时器，确保会有某个线程为下一个定时器醒来。

---

## 7. sysmon：监控线程

**sysmon** 是一个**不带 P** 运行的运行时线程，因此即使所有 P 都很忙，它也能继续工作。它以自适应的休眠时间循环：从 **20 µs** 开始，在空闲一段时间后逐步退避，每次翻倍，最多到 **10 ms**。如果所有 P 都空闲，它可以进入更深的休眠，并在工作恢复时被唤醒。

它的主要职责：

| 职责 | 细节 |
|---|---|
| **从系统调用中收回 P** | 如果一个 M 在系统调用中停留超过一个 sysmon tick（至少 20 µs），并且有其他工作要做或空闲线程稀缺，sysmon 会拿走该 P 并调用 `handoffp`。如果没有其他工作，它最终也会在 10 ms 之后收回该 P。 |
| **抢占长时间运行的 goroutine** | 如果一个 P 在同一个调度 tick 上已经运行了 **10 ms**（`forcePreemptNS = 10 * 1000 * 1000`），sysmon 会请求抢占正在运行的 G。这个 tick 由一条 `runnext` goroutine 链共享，因此 10 ms 适用于整条链。 |
| **轮询网络** | 如果网络轮询器超过 10 ms 没有被轮询，sysmon 会轮询它并注入就绪的 goroutine。 |
| **强制 GC** | 如果在强制 GC 周期（默认两分钟）内没有运行过垃圾回收，就触发一次垃圾回收。 |
| **更新 GOMAXPROCS** | 从 Go 1.25 起，最多每秒检查一次是否需要因为 CPU 亲和性或 cgroup 配额的变化而调整默认的 `GOMAXPROCS`。 |
| **调度器追踪** | 当设置了 `GODEBUG=schedtrace` 时打印调度器状态。 |

`GODEBUG=schedtrace=1000` 每秒打印一行，`scheddetail=1` 会增加每个 P 和每个 M 的细节。一行输出如下所示（在本机上以 `GOMAXPROCS=4` 运行 8 个 CPU 密集 worker 时捕获）：

```text
SCHED 205ms: gomaxprocs=4 idleprocs=0 threads=7 spinningthreads=0 needspinning=1 idlethreads=0 runqueue=2 [ 1 0 0 1 ] schedticks=[ 13 11 13 13 ]
```

方括号中的数字是各个 P 本地队列的长度。这是一种快速查看工作是否均衡、存在多少线程以及 P 是否空闲的方法。

---

## 8. 网络轮询器

网络 I/O 是 goroutine 等待的最常见原因。如果每个等待中的连接都占用一个线程，那么一个拥有十万个空闲连接的服务器就需要十万个线程。

Go 的做法是通过**网络轮询器**（`runtime/netpoll.go` 以及各操作系统专用文件）使用操作系统的就绪通知机制——Linux 上的 **epoll**、BSD 和 macOS 上的 kqueue、Windows 上的 IOCP：

1. 网络套接字被设置为非阻塞模式。
2. 当一个 goroutine 读取而数据尚未就绪时，运行时向轮询器注册该 goroutine 的关注，并**挂起该 goroutine**（`gopark`）。线程可以自由地去运行其他 goroutine。
3. 当 fd 变为就绪时，轮询器把该 goroutine 恢复为可运行状态，之后它就像其他任何可运行的 G 一样被调度。

轮询器会在多个地方被检查：在 `findRunnable` 中窃取之前以非阻塞方式检查；如果超过 10 ms 没有被轮询，由 sysmon 检查；以及当一个线程即将休眠且没有其他线程在轮询时，以阻塞等待的方式检查，其超时时间由最近的定时器决定。从 Go 1.14 起，定时器存放在每个 P 的堆中，并与这一机制集成，因此等待定时器不需要专门的定时器线程。

同一个轮询器也用于其他可轮询的描述符。在 Linux 上，`os` 包会在可能的情况下把管道和某些其他文件设置为非阻塞模式，因此从 `os.Pipe` 创建的管道读取时，会在轮询器中等待，而不是阻塞线程。磁盘上的普通文件不可轮询，而通过 `syscall` 包直接以阻塞模式使用的描述符确实会阻塞线程。

---

## 9. 阻塞系统调用、cgo 与线程

### 9.1 进入和离开系统调用

当一个 goroutine 发起一个可能阻塞的系统调用时，运行时会调用 `entersyscall`（或者在已知该调用会阻塞时调用 `entersyscallblock`）。goroutine 进入 `_Gsyscall` 状态。对于预期会阻塞的调用，M 会**在进入内核之前释放它的 P**，如果有工作要做，`handoffp` 会把这个 P 交给另一个 M。其他 goroutine 继续在其他线程上运行，并行度保持在 `GOMAXPROCS`。

当系统调用返回时，`exitsyscall` 会尝试快速恢复：

1. 如果 M 仍然持有它的 P（sysmon 没有收回它），就继续在它上面运行。这是快速路径。
2. 否则，尝试获取一个空闲的 P。
3. 如果没有可用的 P，就把该 goroutine 放入**全局运行队列**，并挂起该 M。

因此，阻塞系统调用不一定会创建新线程：P 可以交给一个已有的空闲 M。只有当某个 goroutine 已经就绪可以运行，但所有现有线程都阻塞在系统调用、cgo 调用中，或者被锁定到其他 goroutine 时，才会创建新线程。`runtime/debug.SetMaxThreads` 的文档直接说明了这一点，并指出默认的线程上限是 **10,000**；超过这个上限时，程序会以 `runtime: program exceeds 10000-thread limit` 崩溃。

### 9.2 cgo

cgo 调用同样会经过 `entersyscall`，因为 C 代码可能阻塞，而运行时无法看到它的内部。其后果是：

- 每次 cgo 调用都要付出切换到系统栈以及进入和离开系统调用状态的成本，这比 Go 函数调用昂贵得多。
- 长时间运行或阻塞的 C 调用会占用它的线程。如果许多 goroutine 同时调用阻塞的 C 代码，运行时会创建更多线程。
- 如果 C 代码回调 Go，回调需要一个线程和一个 P 才能运行 Go 代码。

对于大量小型 cgo 调用的紧密循环，这部分开销可能占主导；通常的解决办法是在 C 这一侧批量处理工作。

### 9.3 LockOSThread

`runtime.LockOSThread` 把一个 goroutine 绑定到它当前的线程上，某些库需要这样做（例如带有线程本地状态的 GUI 工具包或图形 API）。当被锁定的 goroutine 阻塞时，被锁定的线程不能运行其他 goroutine，因此大量使用锁定线程会增加线程数。

---

## 10. 抢占

### 10.1 协作式调度及其局限

最初，Go 的 goroutine 只能在**函数调用**处被抢占：函数序言中的栈增长检查同时充当抢占检查。一个运行没有函数调用的循环的 goroutine——例如一个紧密的数值循环，或者一个被编译器转换成无调用循环的循环——可能会无限期地运行下去。在 `GOMAXPROCS=1` 时，这可能冻结整个程序，包括需要停止每个 goroutine 的垃圾回收。

### 10.2 同步抢占

为了请求抢占，运行时设置 `gp.preempt = true`，并把该 goroutine 的栈保护值（`stackguard0`）设置为特殊值 `stackPreempt`。下一个函数序言的栈检查会失败并调用 `morestack`，后者进入 `newstack`。`newstack` 看到抢占保护值后，不会增长栈，而是调用 `gopreempt_m`，把该 goroutine 放回运行队列并调度其他 goroutine。由于这发生在函数序言处，垃圾回收器对该栈拥有精确的信息。

### 10.3 Go 1.14 起的异步抢占

Go 1.14 增加了**异步抢占**。发布说明中写道："Goroutines are now asynchronously preemptible. As a result, loops without function calls no longer potentially deadlock the scheduler or significantly delay garbage collection."（goroutine 现在可以被异步抢占。因此，没有函数调用的循环不再可能使调度器死锁或显著延迟垃圾回收。）

其机制在 `runtime/preempt.go` 中有描述：

1. sysmon（或者 GC，或者其他需要挂起某个 goroutine 的运行时操作）把该 goroutine 标记为需要抢占，并向运行它的线程发送一个**信号**。在 Unix 系统上这是 `SIGURG`，选择它是因为应用程序很少使用它。
2. 信号处理器检查该 goroutine 是否处于**异步安全点**：即可以保守地扫描栈和寄存器，并且可以安全地暂停该 goroutine 的位置。
3. 如果是，它会修改保存的信号上下文，使得处理器返回时，线程从 `asyncPreempt` 继续执行，后者保存所有寄存器并调用调度器。
4. 之后，该 goroutine 会从被中断的位置精确地恢复执行。

有些位置不适合异步抢占，例如运行时代码，运行时不会在这些区域抢占 goroutine；它们会在之后的同步安全点被抢占。

一个可见的副作用记录在 Go 1.14 发布说明中：在 Unix 系统上，程序会收到更多信号，因此直接通过 `syscall` 或 `golang.org/x/sys/unix` 发起的慢速系统调用可能更频繁地以 `EINTR` 失败，必须重试。标准库对自己的调用会在内部处理这一点。可以通过 `GODEBUG=asyncpreemptoff=1` 禁用异步抢占，这对于理解该机制很有用，但不建议在生产环境中这样做。

### 10.4 对比

| 方面 | 同步抢占 | 异步抢占 |
|---|---|---|
| 发生位置 | 函数序言（栈检查） | 用户 Go 代码中几乎任何指令，位于异步安全点 |
| 机制 | 用 `stackPreempt` 污染 `stackguard0` | 向线程发送信号，将其重定向到 `asyncPreempt` |
| 对没有调用的循环是否有效 | 否 | 是 |
| 栈信息 | 精确 | 对被中断帧进行保守扫描 |
| 起始版本 | Go 早期版本 | Go 1.14 |
| 成本 | 栈增长本来就需要的一次检查 | 仅在请求抢占时发生的信号传递与寄存器保存 |

---

## 11. Goroutine 栈

### 11.1 从分段栈到连续栈

在 Go 1.3 之前，goroutine 栈是**分段的**：当栈空间耗尽时，会分配一个新的段并链接起来。这导致了"热点分裂"（hot split）问题：一个反复跨越段边界的函数调用，每次调用都要付出分配和释放的代价。

Go 1.3 发布说明描述了这一变化："Go 1.3 has changed the implementation of goroutine stacks away from the old, 'segmented' model to a contiguous model. When a goroutine needs more stack than is available, its stack is transferred to a larger single block of memory. The overhead of this transfer operation amortizes well and eliminates the old 'hot spot' problem when a calculation repeatedly steps across a segment boundary."（Go 1.3 把 goroutine 栈的实现从旧的"分段"模型改为连续模型。当 goroutine 需要比现有更多的栈空间时，它的栈会被转移到一块更大的单一内存中。这种转移操作的开销能够很好地被摊薄，并消除了计算反复跨越段边界时旧有的"热点"问题。）

### 11.2 增长

- 每个函数序言都会把栈指针与 `g.stackguard0` 进行比较。为了节省一条指令，栈帧很小的函数使用更短的检查，并且允许栈稍微超出保护值之下一点；栈帧很大的函数总是调用 `morestack`，然后再检查边界。
- 如果栈太小，函数会调用 `morestack`，后者切换到系统栈并调用 `newstack`。
- `newstack` 分配一个大小为旧栈**两倍**的新栈（如果单个栈帧需要更多，则分配更大），`copystack` 复制已使用的部分，然后**调整所有指向旧栈的指针**——包括栈帧中的指针，以及指向栈的结构中的指针，例如 channel 操作使用的 `sudog` 条目。
- 由于栈可能移动，Go 代码不能像 C 那样假设局部变量的地址在多次调用之间保持稳定。运行时和编译器知道哪些值是指针，这就是为什么跨越栈增长把指针转换为 `uintptr` 再转换回来是不安全的。

Go 代码的最小栈大小是 **2048 字节**（`stack.go` 中的 `stackMin`）。最大值在 **64 位**系统上是 **1 GB**，在 **32 位**系统上是 **250 MB**；超过它会导致致命的 `stack overflow`，且无法恢复。`debug.SetMaxStack` 可以修改这个上限。

### 11.3 收缩

在垃圾回收期间，运行时可能会收缩 goroutine 的栈。如果栈的使用量不到四分之一（包括保留的 nosplit 区域），`shrinkstack` 会把栈缩小一半，并且不会低于最小大小。这会回收那些曾经深入递归、但现在基本空闲的 goroutine 的内存。

---

## 12. GOMAXPROCS

`GOMAXPROCS` 设置 P 的数量，也就是并行执行 Go 代码的 goroutine 数量上限。它**不**限制线程数量：阻塞系统调用和 cgo 可以创建比 `GOMAXPROCS` 更多的线程。

修改 `GOMAXPROCS` 需要停止整个世界（stop the world），因为 P 的集合会被重建。

### 12.1 容器与 CPU 限制

从 Go 1.5 到 Go 1.24，默认的 `GOMAXPROCS` 是机器上的逻辑 CPU 数量，而不是容器的 CPU 限制。Go 博客文章"Container-aware GOMAXPROCS"（2025 年 8 月）解释了这个问题：如果容器的 CPU 限制低于机器的核心数，Go 程序可能尝试使用超过允许量的 CPU，内核就会对容器进行限流，在限流周期的剩余时间内暂停它，这个周期通常是 100 ms，从而损害尾延迟。

从 **Go 1.25** 起，Linux 上默认的 `GOMAXPROCS` 是以下两者中的较小值：

1. 可用的逻辑 CPU 数量，考虑 CPU 亲和性掩码；以及
2. cgroup CPU 吞吐量限制（配额除以周期），向上取整为整数，但**不会低于 2**，除非 CPU 数量或亲和性掩码低于 2。

当这些值发生变化时，运行时还会周期性地更新默认值（由 sysmon 执行，最多每秒一次）。设置 `GOMAXPROCS` 环境变量或调用 `runtime.GOMAXPROCS` 会禁用自动更新；`runtime.SetDefaultGOMAXPROCS` 可以恢复默认行为。这些默认值是否生效取决于 `go.mod` 中的 `go` 版本。

这篇博客文章还指出了一个微妙的区别：`GOMAXPROCS` 是**并行度**限制，而 CPU 限制是**吞吐量**限制（每个周期的 CPU 时间）。它基于 CPU **限制**，而不是 CPU **请求**，因为只设置了请求的容器可以使用超出其请求的空闲 CPU。

在容器中运行的旧版 Go 经常使用 `go.uber.org/automaxprocs` 来获得类似的行为。

---

## 13. 测量

以下所有测量都是在本机（Linux x86-64，8 个逻辑 CPU，Intel Xeon）上使用 **Go 1.27.3** 运行的。这台机器是共享的，因此不同运行之间的耗时会有波动；在注明的地方，报告的是多次运行的中位数。这些数字只描述这台机器和这个 Go 版本。

### 13.1 每个阻塞 goroutine 的内存

启动一批 goroutine 并让它们阻塞在一个 channel 上，然后用 `MemStats.StackInuse` 的增量除以 goroutine 数量。

| Goroutine 数量 | StackInuse 增量 | 每个 goroutine |
|---:|---:|---:|
| 1,000 | 2,162,688 字节 | 2,163 字节 |
| 10,000 | 20,578,304 字节 | 2,058 字节 |
| 100,000 | 204,931,072 字节 | 2,049 字节 |

一个阻塞的 goroutine 大约占用 2 KiB 栈空间，与 `stackMin = 2048` 一致，此外还有运行时的 `g` 结构以及它引用的其他堆对象。100,000 个阻塞的 goroutine 使用了大约 205 MB 的栈。在持有 100,001 个 goroutine 时，进程有 10–11 个线程。

### 13.2 Channel 乒乓

两个 goroutine 通过两个无缓冲 channel 交换令牌，共进行 200,000 次往返。每次往返包含两次 goroutine 切换。

| GOMAXPROCS | 每次往返，三次运行 |
|---:|---|
| 1 | 387 ns、385 ns、392 ns |
| 2 | 342 ns、342 ns、337 ns |
| 8 | 342 ns、337 ns、340 ns |

一次往返大约需要 340–390 ns，即每次交接大约 170–195 ns，其中包含 channel 操作本身。在 `GOMAXPROCS=1` 时，两个 goroutine 共享一个 P，切换发生在同一个线程上；当 P 更多时，这两个 goroutine 可能在不同线程上运行，并通过缓存传递令牌。

### 13.3 抢占没有调用的循环

一个 goroutine 运行下面这个循环，编译器会把它变成四条指令，没有调用，也没有栈检查（已用 `go tool objdump` 验证）：

```go
//go:noinline
func burn(stop *uint32) {
	for atomic.LoadUint32(stop) == 0 {
	}
}
```

在 `GOMAXPROCS=1` 时，主 goroutine 启动 `burn`，休眠 100 ms，然后调用 `time.Sleep(1 * time.Millisecond)`，并测量这次休眠花了多长时间才返回。只有当 `burn` 被抢占时，主 goroutine 才能恢复运行。

| 配置 | 结果 |
|---|---|
| 默认（开启异步抢占） | `Sleep(1ms)` 在 20.14 ms、20.10 ms、20.12 ms、20.12 ms、20.12 ms 后返回（五次运行） |
| `GODEBUG=asyncpreemptoff=1` | 15 s 内没有返回（两次运行，由 `timeout` 终止） |

在 `GOMAXPROCS=1` 时，垃圾回收也出现了同样的模式：

| 配置 | `runtime.GC()` 耗时 |
|---|---|
| 没有繁忙的 goroutine | 335 µs |
| `burn` 正在运行，默认配置 | 20.48 ms、20.45 ms、20.42 ms |
| `burn` 正在运行，`GODEBUG=asyncpreemptoff=1` | 15 s 内没有完成 |

开启异步抢占时，无调用的循环会在大约 10 ms 时间片量级的延迟之后被停止；关闭异步抢占时，这个循环会无限期地独占唯一的 P。观察到的约 20 ms 延迟大于 10 ms 阈值本身，因为 sysmon 必须先观察到该 P 在同一个调度 tick 上运行，然后在至少 10 ms 之后再次观察到它，而且 sysmon 在两次检查之间会休眠。

### 13.4 CPU 负载下的定时器延迟

一个 goroutine 反复调用 `time.Sleep(1 * time.Millisecond)` 共 300 次，并记录超出 1 ms 的部分。后台负载由运行紧密循环的 CPU 密集 goroutine 构成。

| GOMAXPROCS | 负载 goroutine 数 | p50 超出量 | p99 超出量 |
|---:|---:|---|---|
| 8 | 0 | 57.2 µs、57.0 µs | 81.8 µs、74.3 µs |
| 8 | 4 | 60.3 µs、58.2 µs | 2.43 ms、85.1 µs |
| 8 | 8（紧密循环，无调用） | 19.13 ms、19.12 ms | 39.25 ms、39.23 ms |
| 8 | 32（紧密循环，无调用） | 19.13 ms、19.13 ms | 39.25 ms、39.25 ms |
| 8 | 8（带有栈检查的函数调用的循环） | 19.12 ms、19.13 ms | 42.02 ms、39.25 ms |
| 8 | 8（带栈检查的循环），`asyncpreemptoff=1` | 19.11 ms、19.12 ms | 39.23 ms、39.23 ms |
| 8 | 8（紧密循环，无调用），`asyncpreemptoff=1` | 15 s 内没有返回 | — |

当存在空闲 P 时，被唤醒的 goroutine 几乎立即运行，超出量约为 57 µs，这主要反映了定时器和唤醒的开销。当每个 P 都被 CPU 密集的 goroutine 占满时，被唤醒的 goroutine 必须等到某个正在运行的 goroutine 被抢占或阻塞，中位数超出量上升到约 19 ms。带有同步安全点的循环在禁用异步抢占时表现相同，因为 sysmon 仍然只在 10 ms 时间片之后才请求抢占。没有安全点的紧密循环在禁用异步抢占时，会使定时器 goroutine 饥饿。

实际的教训是：**饱和状态下的调度延迟主要由时间片决定**，而不是由上下文切换的成本决定。对延迟敏感的 goroutine 会与 CPU 密集的工作争夺 P。

### 13.5 CPU 负载随 GOMAXPROCS 的扩展

8 个 worker goroutine 各自执行 300,000,000 次整数运算。五次运行的中位数：

| GOMAXPROCS | 中位数耗时 | 最小值 | 最大值 | 相对 GOMAXPROCS=1 的加速比 |
|---:|---:|---:|---:|---:|
| 1 | 3.0076 s | 3.0070 s | 3.0211 s | 1.00 |
| 2 | 1.5179 s | 1.5087 s | 1.5535 s | 1.98 |
| 4 | 0.7752 s | 0.7679 s | 0.7868 s | 3.88 |
| 8 | 0.3926 s | 0.3893 s | 0.4244 s | 7.66 |

对于纯 CPU 密集的工作，吞吐量在达到逻辑 CPU 数量之前与 `GOMAXPROCS` 基本成比例地扩展。这也是为什么相对于容器 CPU 限制而言过大的 `GOMAXPROCS` 会导致限流：运行时会毫不犹豫地运行与 P 数量一样多的并行线程。

### 13.6 goroutine 等待 I/O 时的线程数

让 50 个 goroutine 阻塞在读取操作上，并在它们阻塞之前和阻塞期间记录操作系统线程数（`/proc/self/status` 中的 `Threads:`）。

| 阻塞读取的类型 | 阻塞的 goroutine 数 | 之前的线程数 | 阻塞期间的线程数 |
|---|---:|---:|---:|
| TCP 连接读取（`net.Conn`） | 50 | 6 | 6 |
| 通过 `os.Pipe` 读取管道 | 50 | 6 | 7 |
| 在阻塞 fd 上通过 `syscall.Read` 读取管道 | 50 | 6 | 54 |
| 在阻塞 fd 上通过 `syscall.Read` 读取管道 | 200 | 6 | 204 |

可轮询的描述符（TCP 套接字，以及通过 `os` 包打开的管道）在网络轮询器中等待，因此 50 个阻塞的 goroutine 最多只增加一个线程。通过 `syscall.Read` 进行的原始阻塞读取会阻塞线程，运行时大约为每个阻塞的 goroutine 创建一个额外线程：50 个阻塞读取使线程数从 6 增加到 54，200 个则增加到 204。

### 13.7 cgo 调用开销

一个简单的函数被调用了 2,000,000 次，一次作为 Go 函数，一次作为通过 cgo 调用的 C 函数：

| 运行 | Go 调用 | cgo 调用 |
|---:|---:|---:|
| 1 | 1.4 ns/次 | 31.5 ns/次 |
| 2 | 1.5 ns/次 | 30.8 ns/次 |
| 3 | 1.5 ns/次 | 31.0 ns/次 |

这个 Go 函数非常小，可能被内联或优化，因此绝对数值并不能代表真实的函数，但这个差距表明，每次 cgo 调用都带有数十纳秒的固定开销，用于栈切换和系统调用状态转换。

---

## 14. 实际工程问题

### 14.1 goroutine 过多

goroutine 很便宜，但并非没有成本。常见问题包括：

- **无限制地创建 goroutine。** 在没有限制的情况下为每个请求或每条消息启动一个 goroutine，可能在过载时创建数百万个 goroutine，耗尽内存。可以使用 worker 池、信号量（例如带缓冲的 channel），或者带有 `SetLimit` 的 `golang.org/x/sync/errgroup`。
- **Goroutine 泄漏。** 一个永远阻塞在没人发送数据的 channel 上，或者阻塞在没有设置截止时间的网络读取上的 goroutine，会一直存活，连同它的栈以及它引用的所有内容。可以使用 `context` 取消、超时，并检查 `runtime.NumGoroutine` 或 goroutine 性能剖析（`pprof`、`/debug/pprof/goroutine`）。
- **GC 成本。** GC 必须扫描每个 goroutine 的栈，因此数量非常庞大的 goroutine 会增加 GC 的工作量。

### 14.2 调度延迟

如上文测量所示，当所有 P 都繁忙时，一个可运行的 goroutine 可能要等待大约 10 ms 时间片量级的时间，如果它在队列中排在许多其他 goroutine 后面，等待时间会更长。缓解措施：

- 让 `GOMAXPROCS` 与可用 CPU 相匹配，并避免与其他进程过度占用 CPU。
- 把繁重的 CPU 工作从对延迟敏感的服务中移走，或者把它拆分，使其周期性地阻塞或让出。`runtime.Gosched` 会主动让出，但通常普通的阻塞和抢占就足够了。
- 使用执行追踪器（`runtime/trace`、`go tool trace`）直接查看调度延迟：它会显示 goroutine 在运行之前保持可运行状态多长时间。

### 14.3 阻塞系统调用与 cgo

- 对于可轮询的描述符，优先使用标准库中感知轮询器的 API（`net`、`os`），而不是原始的阻塞系统调用。
- 关注线程数（`/proc/<pid>/status`，或 `schedtrace` 中的 `threads` 值）。线程数远高于 `GOMAXPROCS` 通常意味着存在阻塞系统调用、cgo 或锁定线程。
- 尽可能批量进行 cgo 调用。

### 14.4 容器

- 在 Go 1.25 或更高版本上，只要模块的 `go` 版本是 1.25.0 或更高，并且没有显式设置 `GOMAXPROCS`，默认的 `GOMAXPROCS` 就会遵循 cgroup CPU 限制。
- 在旧版本上，应显式设置 `GOMAXPROCS` 或使用 `automaxprocs`。
- 请记住，CPU **请求**不会影响默认值，并且小数形式的限制会向上取整。
- 监控 cgroup 限流（`cpu.stat`：`nr_throttled`、`throttled_usec`）。

### 14.5 GOMAXPROCS=1 与调试

以 `GOMAXPROCS=1` 运行会消除 goroutine 之间的并行，这使得依赖某个 goroutine 独占一个 P 的问题（例如抢占问题）更容易复现。竞态检测器（`-race`）还会随机化某些调度决策，例如新 goroutine 是否放入 `runnext`，以暴露潜在的顺序假设。

---

## 15. 总结对比

| 机制 | 目的 | 关键参数或行为 |
|---|---|---|
| P 间接层 | 在线程阻塞时保持调度状态可迁移 | P 的数量 = `GOMAXPROCS` |
| 本地运行队列 | 快速、无锁的常见路径，具有局部性 | 256 个槽位；溢出时把一半移到全局队列 |
| `runnext` | 让新创建或新唤醒的 G 下一个运行，并继承时间片 | 每个 P 一个槽位 |
| 全局运行队列 | 溢出、来自没有 P 的 M 的工作、注入的批次 | 为公平起见每 61 个 tick 检查一次 |
| 工作窃取 | 平衡可运行的 goroutine | 4 轮，随机顺序，窃取一半 |
| 自旋 M | 在不唤醒过多线程的情况下寻找工作 | 最多约为繁忙 P 的一半 |
| sysmon | 收回 P、请求抢占、轮询网络、强制 GC | 休眠 20 µs 到 10 ms；10 ms 时间片 |
| 网络轮询器 | 无需线程即可等待大量 fd | epoll/kqueue/IOCP |
| 同步抢占 | 在函数序言处停止 goroutine | `stackPreempt` 保护值 |
| 异步抢占 | 停止没有调用的循环 | 基于信号，从 Go 1.14 起 |
| 连续栈 | 低成本增长，没有热点分裂 | 最小 2 KiB，翻倍增长，64 位上最大 1 GB |
| 容器感知的 GOMAXPROCS | 避免 CPU 限流 | 从 Go 1.25 起，基于 cgroup 配额，最小为 2 |

### 15.1 工程落地清单

- [ ] 限制并发：使用 worker 池、信号量或有限制的 errgroup，而不是无限制地创建 goroutine。
- [ ] 确保每个 goroutine 都会退出：传递 `context.Context`，为网络操作设置截止时间，并用 goroutine 性能剖析检查泄漏。
- [ ] 对于可轮询的描述符，使用 `net` 和 `os` API，而不是原始的阻塞系统调用。
- [ ] 关注线程数，如果线程数大大超过 `GOMAXPROCS`，就进行排查。
- [ ] 批量处理小型 cgo 调用，避免在许多 goroutine 上同时进行阻塞的 C 调用。
- [ ] 确保容器中的 `GOMAXPROCS` 与可用 CPU 相匹配；依赖 Go 1.25+ 的默认值，或者在旧版本上显式设置。
- [ ] 使用 `GODEBUG=schedtrace` 和执行追踪器来诊断调度延迟和负载不均衡。
- [ ] 避免长时间的 CPU 密集工作使对延迟敏感的 goroutine 饥饿；在 CPU 饱和的情况下测量尾延迟。
- [ ] 不要在生产环境中禁用异步抢占。

---

## 参考资料

- Go 运行时源码，`src/runtime/proc.go`（调度器、运行队列、工作窃取、自旋线程、sysmon）、`src/runtime/stack.go`（栈增长与收缩）、`src/runtime/preempt.go`（抢占）、`src/runtime/runtime2.go`（G、M、P 结构），Go 1.27.3。
- Dmitry Vyukov，*"Scalable Go Scheduler Design Doc"*，https://golang.org/s/go11sched。
- The Go Programming Language，*"Go 1.3 Release Notes"*（连续栈），https://go.dev/doc/go1.3。
- The Go Programming Language，*"Go 1.14 Release Notes"*（可异步抢占的 goroutine），https://go.dev/doc/go1.14。
- Austin Clements，*"Proposal: Non-cooperative goroutine preemption"*，golang/proposal design 24543，https://github.com/golang/proposal/blob/master/design/24543-non-cooperative-preemption.md。
- Michael Pratt 和 Carlos Amedee，*"Container-aware GOMAXPROCS"*，The Go Blog，2025 年 8 月，https://go.dev/blog/container-aware-gomaxprocs。
- Go 文档，`runtime.GOMAXPROCS` 与 `runtime.SetDefaultGOMAXPROCS`，以及 `runtime/debug.SetMaxThreads`。
- Go 文档，*"Diagnostics"*（使用 `GODEBUG=schedtrace` 进行调度器追踪、执行追踪器），https://go.dev/doc/diagnostics。
