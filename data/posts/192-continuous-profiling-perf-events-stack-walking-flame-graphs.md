---
title: "Continuous Profiling in Production: perf_events, Timers and PMU Sampling, Statistical Error, Stack Walking with Frame Pointers, DWARF and ORC, Symbolization, On-CPU vs Off-CPU Profiles, Flame Graphs, Managed Runtimes and Fleet-Wide Profiling"
tag: devops
description: "How continuous profiling turns a running fleet into a queryable record of where CPU time and waiting time go: tracing versus statistical profiling; how perf_events delivers periodic interrupts from hardware counters or software timers, and what perf_event_paranoid and containers change; why profiling frequencies are often chosen as odd numbers; how many observations a share estimate needs and how the binomial error shrinks with the square root of the count; stack walking with frame pointers, DWARF and .eh_frame, ORC in the kernel, and eBPF stack helpers and BPF iterators; symbolization of kernel, user-space, stripped, JITed and interpreted code, and build IDs and debug-info storage; on-CPU, off-CPU and wall-clock profiles; flame graphs, icicle graphs and differential flame graphs; safepoint bias and signal issues in the JVM, Go and Python; whole-fleet systems such as Google-Wide Profiling, Parca and Pyroscope, and the OpenTelemetry profiles signal; finding CPU regressions and comparing releases; measurements on one machine of stack completeness, data volume, overhead, frequency and an off-CPU trace; and a checklist"
date: "2026-12-17T10:45:39.000Z"
---

## Goal

Metrics tell you that a service uses 30% more CPU than last week. Traces tell you which request was slow. Neither tells you *which function* burned the extra CPU. That is the question profiling answers: it records where a program spends its time, down to functions and source lines, and attributes that time to call stacks.

Profiling used to be something engineers did on a laptop, with a specially built binary, after reproducing a slow scenario. Continuous profiling moves it into production: a low-overhead profiler runs on every machine, all the time, and stores the results so that they can be queried later by service, version, host or time range. When a regression appears, the profile from before and after the release is already there.

The idea sounds simple, but each step hides mechanisms and trade-offs that decide whether the resulting picture is trustworthy:

- the profiler only looks at the program at discrete moments, so every percentage in a profile is an estimate with statistical error;
- the call stack captured at each moment can be complete, truncated or wrong, depending on how the code was compiled;
- an address is not a function name, and turning one into the other needs debug information that production builds often lack;
- a CPU profile says nothing about time spent waiting, which is often what makes requests slow;
- managed runtimes add their own problems, such as stacks that can only be walked safely at certain points.

This post walks through the whole pipeline, from the interrupt that captures a stack to the flame graph that compares two releases, and includes measurements from one machine: an 8-vCPU x86-64 KVM guest running Debian 13 with kernel 6.12, GCC 14.2.0, Go 1.27.3 and perf 6.12. The guest does not expose a hardware performance monitoring unit, so the measurements use the software `cpu-clock` event. Related background is in the earlier posts on [eBPF internals](/blog/149-ebpf-internals-verifier-xdp/en), [stack unwinding](/blog/185-stack-unwinding-zero-cost-exceptions-eh-frame/en) and the [backend observability trinity](/blog/117-backend-observability-trinity/en).

This post covers:

1. What profiling measures: tracing versus statistical profiling.
2. perf_events: hardware counters, software timers and permissions.
3. Frequency, periodicity and statistical error.
4. Stack walking: frame pointers, DWARF, ORC, eBPF.
5. Symbolization.
6. On-CPU, off-CPU and wall-clock profiles.
7. Flame graphs, icicle graphs and differential flame graphs.
8. Managed runtimes: JVM, Go and Python.
9. Whole-fleet continuous profiling systems.
10. Engineering use: regressions and release comparison.
11. Measurements on one machine.
12. A checklist.

## 1. What profiling measures

### 1.1 Tracing profilers and statistical profilers

There are two broad ways to find out where time goes.

A **tracing profiler** instruments the program so that every function entry and exit is recorded, usually with a timestamp. Python's `cProfile` is a classic example. The result is exact for the instrumented events: you know how many times each function was called and how long each call took. The price is overhead on every call, which changes the behaviour being measured, especially for programs with many small function calls.

A **statistical profiler** does not instrument anything. It interrupts the program periodically, records the current instruction pointer and call stack, and counts how often each stack appears. If a function is on the stack in 40% of the observations, it is estimated to account for about 40% of the time. The overhead is roughly proportional to the rate of interrupts, not to the number of function calls, which is why statistical profiling can run in production.

Parca's documentation draws the same distinction and says that Parca focuses on statistical profiling because it can be done with very little overhead and therefore can always be on in production. That is the foundation of continuous profiling: collect all the time, at low resolution, and let the volume of data over time compensate for the coarseness of each observation.

| | Tracing profiler | Statistical profiler |
| --- | --- | --- |
| Mechanism | Record every call and return | Interrupt periodically and record the stack |
| Call counts | Exact | Not available directly |
| Overhead | Grows with the number of calls | Grows with the profiling frequency |
| Short functions | Visible | May be missed if rarely hit |
| Suitable for production | Rarely | Yes, at low frequency |

### 1.2 What a profile actually contains

The raw output of a statistical profiler is a multiset of stacks. Each stack is a list of addresses from the leaf (the function executing at that moment) to the root (the thread entry point). Tools aggregate identical stacks, count them, and present the result as percentages or as estimated time.

Two kinds of attribution are used throughout:

- **Self** (or *flat*) time: observations where the function was at the top of the stack, that is, executing its own code.
- **Total** (or *cumulative*) time: observations where the function appeared anywhere on the stack, including inside functions it called.

A function with low self time but high total time is not slow itself; it calls something that is. A function with high self time is where the CPU cycles are actually spent.

## 2. perf_events: where the interrupts come from

### 2.1 The kernel interface

On Linux, the usual source of profile observations is the `perf_event_open` system call, which creates a performance event attached to a thread or to a CPU. The `perf` tool, runtime profilers and many eBPF-based profilers are built on it.

Events come from two families:

- **Hardware events** are counted by the CPU's performance monitoring unit (PMU): CPU cycles, retired instructions, cache misses, branch mispredictions. When configured for profiling, the counter is set so that it overflows after a chosen number of events, and the overflow raises an interrupt in which the kernel records the program state.
- **Software events** are generated by the kernel itself. The `perf_event_open` manual lists `PERF_COUNT_SW_CPU_CLOCK`, a high-resolution per-CPU timer, and `PERF_COUNT_SW_TASK_CLOCK`, a clock specific to the running task. These work even when no PMU is available, for example in some virtual machines.

The difference matters for interpretation. A cycles-based hardware profile attributes time in proportion to CPU cycles, so a thread running on a down-clocked core accumulates fewer events per second than one on a fast core. A timer-based profile attributes time in proportion to elapsed time on the CPU. For finding hot functions the two usually agree closely; for comparing across machines with different frequencies they can differ.

### 2.2 Frequency or period

An event can be configured either with a **period** (interrupt every *n* events) or with a **frequency** (aim for *n* interrupts per second). With frequency mode, the kernel adjusts the period dynamically to approach the requested rate. `perf record -F 99` uses frequency mode.

```bash
# Record a process and its call stacks at 99 Hz with frame-pointer unwinding
perf record -F 99 -g --call-graph fp -o profile.data -- ./myservice

# Same, but let perf unwind with DWARF by copying part of the user stack
perf record -F 99 -g --call-graph dwarf -o profile.data -- ./myservice

# System-wide recording for 30 seconds
perf record -F 99 -a -g -- sleep 30

# Show the aggregated result
perf report -i profile.data --stdio
perf script -i profile.data > profile.txt
```

### 2.3 Permissions

Profiling can reveal what other processes and the kernel are doing, so access is restricted. The kernel documentation describes `kernel.perf_event_paranoid`:

| Value | Effect (simplified) |
| --- | --- |
| -1 | No perf-specific scope restrictions |
| >= 0 | Per-process and system-wide monitoring allowed; raw tracepoints excluded |
| >= 1 | Per-process monitoring only; no system-wide monitoring |
| >= 2 | Per-process monitoring only, and only of user-space execution |

The `CAP_PERFMON` capability, added in Linux 5.8, lets a process perform profiling without full root privileges. On the machine used for this post the paranoid value was 2, and an unprivileged `perf record` refused to run, while the same command under `sudo` worked.

In containers, the story is stricter. A profiler agent that profiles the whole node needs to see processes in other PID namespaces and read their memory maps and binaries, which usually means running on the host or in a privileged DaemonSet with access to the host's `/proc`. Profilers built into a runtime, such as Go's `net/http/pprof`, avoid this because the process profiles itself.

## 3. Frequency, periodicity and statistical error

### 3.1 Why 99 Hz instead of 100 Hz

Profiling guides often recommend frequencies such as 49, 99 or 999 Hz rather than round numbers. The reason is **lockstep**: if the profiler interrupts exactly 100 times per second and the application has a timer, loop or batch that also runs 100 times per second, the interrupt can keep landing at the same phase of that periodic work. The profile then over-represents whatever happens at that phase and under-represents the rest. A frequency that is not a harmonic of common timers makes the observation points drift across phases.

This is a real concern for timer-driven systems, but it is not a guarantee of correctness. Any fixed relationship between the profiling period and a periodic workload can bias the result; varying workloads and long collection windows reduce the risk.

### 3.2 How much error does a profile have?

Each observation either lands in a given function or it does not. If the function truly accounts for a fraction *p* of the time, and *n* observations are collected independently, the number that land in it behaves like a binomial count. The estimated share has standard error

```text
SE = sqrt(p * (1 - p) / n)
```

and an approximate 95% interval of plus or minus 1.96 standard errors. Some values:

| Observations n | Share p | Standard error | Approx. 95% half-width |
| --- | --- | --- | --- |
| 100 | 50% | 5.0 pp | 9.8 pp |
| 300 | 50% | 2.9 pp | 5.7 pp |
| 1,000 | 50% | 1.6 pp | 3.1 pp |
| 1,000 | 5% | 0.7 pp | 1.4 pp |
| 10,000 | 5% | 0.2 pp | 0.4 pp |
| 10,000 | 1% | 0.1 pp | 0.2 pp |

(pp = percentage points.)

The practical consequences:

- At 99 Hz, one thread produces about 99 observations per second, about 6,000 per minute. A function that takes 1% of CPU gets about 60 hits per minute on that thread, enough to see it but not to measure it precisely.
- Rare functions need either a long collection window or aggregation across many machines. This is one of the main arguments for continuous, fleet-wide profiling: a function that is invisible in a 10-second profile of one instance becomes clear when thousands of instance-seconds are merged.
- The error shrinks with the square root of *n*. To halve the uncertainty you need four times the data.

The binomial model assumes independent observations. Real programs have phases, and observations close together in time can be correlated, so the real uncertainty can be larger than the formula suggests. Treat the formula as a lower bound on the noise.

### 3.3 Choosing a frequency

Higher frequency gives more observations per second and better resolution for short events, but more interrupts and more data. Continuous profilers usually run at low rates such as tens of hertz per core, because they run everywhere, all the time. On-demand profiling sessions for a single process can afford higher rates.

## 4. Stack walking

Recording the instruction pointer tells you which function was executing. It does not tell you *who called it*. A hot `memcpy` is only actionable if you know which code path calls it. So every observation needs a **stack walk**: recover the chain of return addresses from the current frame to the thread entry.

The earlier post on [stack unwinding](/blog/185-stack-unwinding-zero-cost-exceptions-eh-frame/en) explains the formats in detail. Here the focus is on what each method means for profilers.

### 4.1 Frame pointers

With frame pointers, each function prologue saves the caller's frame pointer and sets its own, so the stack becomes a linked list. Walking it is a few memory reads per frame, and it can be done in interrupt context, inside the kernel, or inside an eBPF program.

The costs and caveats:

- one register is reserved and every non-leaf call pays a couple of instructions; the kernel's ORC documentation cites a kernel `.text` increase of about 3.2% and measurements showing 5-10% slowdowns for some workloads when frame pointers were enabled in the kernel;
- compilers may omit frame pointers in **leaf** functions even when `-fno-omit-frame-pointer` is set, unless `-mno-omit-leaf-frame-pointer` is also used; Fedora's change proposal for enabling frame pointers by default lists both flags;
- optimized code uses **tail calls**, which remove the caller from the stack entirely, and inlining, which merges frames.

Because system-wide profiling in production is hard without cheap unwinding, some distributions enabled frame pointers in their builds. The Fedora proposal argues that recompiling everything with debug information and reproducing a problem is impractical for large systems, and that profiling the whole system in production avoids both hurdles.

### 4.2 DWARF and .eh_frame

DWARF call frame information describes, for each instruction address, how to recover the caller's registers. Compilers emit it into `.eh_frame` by default on x86-64 (`-fasynchronous-unwind-tables`), because exception handling needs it, so it is usually present even in optimized binaries.

For profilers, the difficulty is *where* the unwinding happens. Interpreting DWARF requires reading unwind tables and evaluating rules, which is awkward in interrupt context. The common approach in `perf` is to copy a chunk of the user stack into the recorded data at each observation and unwind it later in user space. That is robust, but it multiplies the amount of data recorded, as the measurements in section 11 show.

DWARF unwinding can also recover **inline** frames from debug information, which frame-pointer walks cannot, because inlined functions have no frame at all.

### 4.3 ORC in the kernel

The kernel itself needs reliable stack traces for oops reports, tracing and profiling. The kernel documentation describes the ORC unwinder as similar in concept to DWARF but with a much simpler data format, which lets the unwinder be simpler and faster. ORC data is generated by `objtool`, which analyses all code paths of each object file and records the stack state at each instruction address. Because the information is stored out of band, the documentation notes that ORC has no effect on text size or runtime performance, unlike frame pointers in the kernel.

### 4.4 eBPF stack traces and BPF iterators

eBPF-based profilers attach a BPF program to a perf event. When the event fires, the program asks the kernel for the stack with helpers such as `bpf_get_stackid`, which stores the stack in a stack-trace map and returns an identifier, or `bpf_get_stack`, which copies the stack into a buffer. The program then increments a counter for that stack in a map. Aggregation therefore happens in the kernel, and user space only reads the counts periodically. This is how low-overhead system-wide profilers can collect stacks from every process on a host.

The earlier post on [eBPF internals](/blog/149-ebpf-internals-verifier-xdp/en) covers the verifier, maps and program types that make this possible. BPF iterators are another mechanism in this family: they let a BPF program iterate over kernel objects, such as tasks, and produce output, which is useful for collecting per-task information without walking `/proc` from user space.

eBPF profilers still depend on the unwinding method. Frame pointers give cheap and reliable user stacks; without them, kernel-side user stack walking is limited, and newer approaches such as the kernel's BPF-based unwinders and the SFrame format aim to close that gap.

### 4.5 Comparison

| Method | Works without rebuild | Cost at collection | Data volume | Typical weakness |
| --- | --- | --- | --- | --- |
| Frame pointers | No, unless the distribution enables them | Very low | Small | Leaf functions and tail calls; omitted by default in many builds |
| DWARF stack copies | Yes, if `.eh_frame` is present | Copy of the user stack per observation | Large | Data volume; missing unwind info in hand-written assembly |
| ORC (kernel) | Kernel build option | Low | Out of band | Kernel only |
| LBR (hardware branch records) | Yes | Low | Small | Limited depth; needs PMU support |

Last Branch Record stacks use the CPU's recorded recent branches to reconstruct a shallow call chain. They were not available on the machine used here, because it exposes no PMU.

## 5. Symbolization

A stack walk produces addresses. **Symbolization** turns addresses into function names, files and lines.

### 5.1 From address to function

For each address, the symbolizer finds which binary or shared library it belongs to, using the memory mappings recorded by the kernel, subtracts the load address to get an offset within the file, and looks up that offset in the symbol table. If debug information is present, it can also report the source file and line, and the chain of inlined functions.

Several things make this harder in production:

- **Stripped binaries** have no symbol table. Function names are then unavailable unless separate debug files are kept.
- **Position-independent executables and ASLR** mean the same function has different virtual addresses in different processes; the offset within the file is what matters.
- **Kernel addresses** are resolved through `/proc/kallsyms`, whose visibility depends on `kptr_restrict` and privileges.
- **Deleted or replaced files**, for example after an upgrade while the old process still runs, break lookups unless the profiler captured the mapping information.

### 5.2 Build IDs and debug information

Binaries can carry a **build ID**, a unique identifier stored in an ELF note. Debug information can be stored separately and indexed by build ID, for example under `/usr/lib/debug/.build-id/`. A profiler or profiling backend can then fetch the debug information for exactly the build that was running, even if the binary on disk has changed. Fleet-wide systems often include a symbolization service or debug-info upload step for this reason.

### 5.3 JIT and interpreted runtimes

JITed code has no file on disk. The JVM can export a perf map file (`perf-PID.map`) that lists generated code addresses and names, and `perf` can read it. Interpreted languages add another layer: the native stack shows the interpreter loop, not the Python, Ruby or JavaScript functions being interpreted. A useful profile must walk the interpreter's own frames, which requires runtime-specific support. Recent Linux perf versions can merge interpreter frames when the runtime provides the necessary information, but support varies by runtime and version.

## 6. On-CPU, off-CPU and wall-clock profiles

A CPU profile answers "where is the CPU busy?". It does not answer "why is this request slow?" when the request spends most of its time waiting for a lock, a disk, a network response or a timer.

- **On-CPU profile**: stacks recorded while a thread is running on a CPU. This is the classic CPU profile produced by timer or PMU-driven profiling.
- **Off-CPU profile**: stacks recorded when a thread blocks, weighted by the time it stayed blocked. Brendan Gregg's off-CPU analysis describes collecting the stack at the point where a thread leaves the CPU and measuring the time until it runs again. It can be built from scheduler tracepoints, such as `sched:sched_switch`, or with eBPF programs attached to the scheduler.
- **Wall-clock profile**: stacks recorded periodically for all threads, whether running or blocked. It attributes elapsed time rather than CPU time, and is useful for latency questions.

The JVM documentation for JEP 509 makes the same distinction: a method that sorts an array spends all of its time on the CPU, while a method that reads from a network socket may spend most of its time waiting, so CPU time and elapsed time are not the same.

| Profile | Weights by | Good for | Blind to |
| --- | --- | --- | --- |
| On-CPU | Time running on a CPU | Hot functions, CPU regressions, cost optimization | Lock waits, I/O waits, idle time |
| Off-CPU | Time blocked | Lock contention, slow dependencies, disk and network waits | Where CPU is spent |
| Wall-clock | Elapsed time of all threads | End-to-end latency of code paths | Distinguishing busy from waiting without extra context |

The earlier post on [locks and futexes](/blog/180-futex-mutex-spinning-parking/en) mentions off-CPU profiles as a way to find contended locks, and notes the opposite trap: spinning on a lock appears in CPU profiles as useful work.

## 7. Flame graphs, icicle graphs and differential flame graphs

### 7.1 Flame graphs

A flame graph, introduced by Brendan Gregg, visualizes aggregated stacks. Each box is a function; its width is proportional to the number of observations in which that function appeared on the stack (total time for that path). The vertical axis is stack depth: the bottom is the root, and boxes above a function are its callees. The horizontal order is alphabetical by stack, not chronological, so adjacent boxes are not necessarily adjacent in time.

Reading a flame graph:

- look for wide boxes near the top: they are functions with high self time;
- look for wide plateaus: a function that is wide and has nothing above it spends its time in its own code;
- the colours are usually random warm colours and carry no meaning, unless a palette is chosen to encode something.

An **icicle graph** is the same layout upside down: the root is at the top and callees grow downward. Some profiling user interfaces use this orientation because it reads like a tree from top to bottom.

### 7.2 Differential flame graphs

Comparing two profiles by eye is hard. A differential flame graph draws the stacks of the second profile and colours each box by the change relative to the first: red for an increase, blue for a decrease, with intensity showing the size of the change. This makes regressions visible as red regions.

`perf diff` provides a textual comparison of two `perf.data` files:

```bash
perf record -F 99 -g -o before.data -- ./service-v1
perf record -F 99 -g -o after.data  -- ./service-v2
perf diff before.data after.data
```

The important caveat is that profiles usually report **shares**, not absolute time. If one function becomes slower, its share grows and every other function's share shrinks, even if those functions did exactly the same work. Section 11 shows this effect in a measurement. Normalizing by throughput, or comparing absolute CPU time per request, avoids mistaking a relative drop for an improvement.

## 8. Managed runtimes: JVM, Go and Python

### 8.1 The JVM and safepoint bias

Many traditional JVM profilers obtain stack traces through JVM interfaces that can only walk a thread's Java stack safely when the thread is at a **safepoint**, a point where the JVM knows the state of the stack, for example at certain method calls or loop back-edges. If a thread is executing a long counted loop that has no safepoint check, the profiler cannot observe it until the thread reaches a safepoint, and the observation is then attributed to the code near that safepoint. The result is **safepoint bias**: hot loops can be under-reported and the code after them over-reported.

async-profiler describes itself as not suffering from the safepoint bias problem, and says that it uses a HotSpot-specific API to collect stack traces, and that it also monitors non-Java threads such as GC and JIT compiler threads and shows native and kernel frames. JEP 509 adds experimental CPU-time profiling to JDK Flight Recorder on Linux; it describes limitations of JFR's existing execution profiler, including that it only observes threads executing Java code and not native code called from Java, and that it may fail to obtain an observation without reporting how many were missed.

### 8.2 Go

Go's runtime has a built-in CPU profiler. `runtime/pprof` starts it with `StartCPUProfile`, and on Unix-like systems it relies on the `SIGPROF` signal. The `runtime/pprof` source in Go 1.27.3 sets the rate to 100 Hz. Go maintains its own information for walking goroutine stacks and has kept frame pointers on amd64 and arm64, as discussed in the earlier post on [stack unwinding](/blog/185-stack-unwinding-zero-cost-exceptions-eh-frame/en). Because goroutines move between threads and have their own stacks, a runtime-aware profiler sees Go frames correctly, and can add labels through `pprof.WithLabels` to attribute CPU time to requests or tenants.

```go
f, err := os.Create("cpu.pprof")
if err != nil { log.Fatal(err) }
if err := pprof.StartCPUProfile(f); err != nil { log.Fatal(err) }
defer pprof.StopCPUProfile()
```

```bash
# Services that import net/http/pprof expose profiles over HTTP
curl -o cpu.pprof "http://localhost:6060/debug/pprof/profile?seconds=30"
go tool pprof -http=:8081 cpu.pprof
```

### 8.3 Python

Python's classic `cProfile` is a tracing profiler. PEP 799, which proposes a `profiling` package in the standard library, explains that tracing profilers instrument every call and return, introduce significant overhead and can disable interpreter optimizations, and that `cProfile` only observes the main thread. The same PEP says that Python 3.15 introduced a statistical profiler, known as tachyon, that works with low overhead, supports multiple threads and free-threaded builds, and can attach to running processes. External profilers that observe Python from outside, including eBPF-based ones, walk the interpreter frames to recover Python function names.

### 8.4 Signals and async-signal safety

Profilers that use signals, such as `SIGPROF`, run their handler in the interrupted thread. The handler must only use async-signal-safe operations; allocating memory or taking locks inside it can deadlock if the thread was interrupted while holding the same lock. Runtimes that install their own signal handlers can also interfere with each other, which is why the Go documentation notes that profiling does not work by default when Go code is built as a C archive or shared library, because `SIGPROF` goes to the main program's handler.

## 9. Whole-fleet continuous profiling systems

### 9.1 Google-Wide Profiling

The Google-Wide Profiling paper describes a continuous profiling infrastructure for data centers. Its abstract says that with negligible overhead it provides stable, accurate profiles and a datacenter-scale tool for traditional performance analyses, and that it introduces new applications of profiles, such as measuring affinity between applications and platforms and identifying platform-specific microarchitectural peculiarities. The key shift is that profiling data from many machines becomes a dataset that can be aggregated and queried, not just a snapshot of one process.

### 9.2 Parca and Pyroscope

**Parca** describes itself as a continuous profiling project that collects, stores and makes profiles available to be queried over time. Its documentation lists a multi-dimensional data model in which series of profiles are identified by profile type and key/value labels, a label-selector query language, built-in storage, pushing and pulling profiles from targets discovered through service discovery, and an eBPF-based profiler.

**Grafana Pyroscope** describes itself as an open source project for aggregating continuous profiling data, integrated with Grafana so that profiles can be correlated with metrics, logs and traces. It supports SDK instrumentation and auto-instrumentation, including an eBPF profiler.

Both label profiles much like metrics are labelled, with service, namespace, pod and other dimensions, which makes it possible to select "all profiles of service X running version Y during the incident".

### 9.3 OpenTelemetry profiles

OpenTelemetry has a profiles signal in its specification, alongside traces, metrics and logs. A common data model lets profilers, collectors and backends exchange profiles, which reduces the lock-in of per-vendor formats. The earlier post on the [backend observability trinity](/blog/117-backend-observability-trinity/en) describes how logs, traces and metrics complement each other; profiles add the fourth view: which code consumed the resources.

### 9.4 Architecture patterns

| Pattern | How profiles are collected | Pros | Cons |
| --- | --- | --- | --- |
| Node agent with eBPF | One agent per host profiles all processes | No application changes; covers native code | Needs privileges; symbolization of many languages |
| Runtime SDK push | Application sends its own profiles | Accurate runtime frames and labels | Per-language integration |
| Pull from endpoints | Scraper fetches `/debug/pprof` or similar | Simple for Go services | Only processes that expose endpoints |

Storage must handle many stacks over long periods. Systems typically aggregate stacks into compact structures, compress them, and keep coarser data for older time ranges.

## 10. Engineering use

### 10.1 Finding CPU regressions

A typical workflow after a CPU usage alert:

1. Select the profiles for the affected service in the time window of the alert.
2. Compare them with the same service before the alert, or with the previous version.
3. Use a differential view to find stacks whose share increased.
4. Drill down to the function and line, then check the change in source control.

Because the data was collected continuously, no reproduction is needed, and the profile reflects real production traffic rather than a synthetic workload.

### 10.2 Comparing releases

For release comparison, label profiles by version and compare the new version with the previous one over similar traffic. Watch for:

- **share versus absolute cost**: normalize by requests per second or CPU seconds, as shares can mislead;
- **traffic mix**: a change in the kind of requests can change the profile without any code change;
- **statistical noise**: small differences in small functions are often noise; check the observation counts;
- **truncated stacks**: if one version was built differently, stack quality can differ and distort the comparison.

### 10.3 Cost optimization

Profiles aggregated across a fleet show which functions consume the most CPU-hours in total. Optimizing a function that uses 5% of the CPU across thousands of cores saves more than optimizing a function that uses 50% of one small service. Parca's documentation lists saving money through statistically significant insight into resource usage as one of the common uses of continuous profiling.

## 11. Measurements on one machine

The machine is an 8-vCPU x86-64 KVM guest running Debian 13, kernel 6.12.115, with perf 6.12.121, GCC 14.2.0 and Go 1.27.3. It exposes no hardware PMU, so all perf recordings used the software `cpu-clock` event. `kernel.perf_event_paranoid` was 2, so recordings ran under `sudo`. These are measurements of one small program on one virtual machine; they illustrate the mechanisms, not general benchmark results.

### 11.1 The program

The program has a request handler that parses and then compresses, with a flag that selects a slower parser:

```c
__attribute__((noinline)) static uint64_t parse_fast(uint64_t x, int n) {
    for (int i = 0; i < n; i++) x = x * 6364136223846793005ULL + 1442695040888963407ULL;
    return x;
}
__attribute__((noinline)) static uint64_t parse_slow(uint64_t x, int n) {
    for (int i = 0; i < n; i++) { x = x * 6364136223846793005ULL + 1442695040888963407ULL; x ^= x >> 29; }
    return x;
}
__attribute__((noinline)) static uint64_t compress(uint64_t x, int n) {
    for (int i = 0; i < n; i++) { x ^= x << 13; x ^= x >> 7; x ^= x << 17; }
    return x;
}
__attribute__((noinline)) static uint64_t handle_request(uint64_t x, int slow) {
    x = slow ? parse_slow(x, 600) : parse_fast(x, 600);
    return compress(x, 300);
}
__attribute__((noinline)) static uint64_t route(uint64_t x, int slow) { return handle_request(x, slow); }
```

It was compiled twice with `-O2 -g`: once with `-fno-omit-frame-pointer` and once with `-fomit-frame-pointer`.

### 11.2 Stack completeness

The same 3-second run was profiled at 499 Hz with frame-pointer and DWARF unwinding:

| Binary | Unwind | Stack for observations in `parse_fast` | Stack for observations in `compress` |
| --- | --- | --- | --- |
| frame pointers | `fp` | `parse_fast` <- `main` (853 of 853) | `compress` <- libc (639 of 639) |
| no frame pointers | `fp` | `parse_fast` only (859 of 859) | `compress` only (630 of 630) |
| frame pointers | `dwarf` | `parse_fast` <- `handle_request` <- `main` <- libc ... (851 of 851) | `compress` <- `main` <- libc ... (636 of 636) |
| no frame pointers | `dwarf` | same as above (855 of 855) | same as above (641 of 641) |

Three effects are visible:

- **Without frame pointers**, frame-pointer unwinding returns only the leaf frame. The self-time ranking is still right, but the callers are lost.
- **With frame pointers**, the stacks are still incomplete. Disassembly shows why: `parse_fast` and `compress` are leaf functions and GCC did not emit a frame pointer for them, so the walk starts from the caller's frame pointer and skips one level. In addition, `route` is compiled to a jump to `handle_request`, and `handle_request` ends with a tail jump to `compress`, so neither `route` nor `handle_request` is on the stack while `compress` runs.
- **DWARF unwinding** recovers `handle_request` above `parse_fast` and `main` above `compress`, and works the same with or without frame pointers. It cannot recover `route`, because the tail call means `route` never had a frame on the stack, and it cannot show `handle_request` above `compress` for the same reason.

So a "missing" caller in a profile is not always a profiler bug; sometimes the compiler removed the call.

### 11.3 Data volume

For 4-second runs at 999 Hz, the recorded files had these sizes:

| Unwind | File size |
| --- | --- |
| `fp` | 326,353 bytes |
| `dwarf` | 33,480,673 bytes |

DWARF mode recorded about 103 times more data for the same run, because each observation carries a copy of the user stack. Across a fleet, this difference decides how much storage and bandwidth profiling needs, and why frame pointers are attractive for continuous profiling.

### 11.4 Overhead

The program reports nanoseconds per iteration. Five interleaved runs of 3 seconds each gave these medians:

| Condition | Median ns per iteration | Change versus baseline |
| --- | --- | --- |
| No profiling | 1319.5 | - |
| `perf record`, 999 Hz, `fp` | 1326.0 | +0.5% |
| `perf record`, 999 Hz, `dwarf` | 1329.1 | +0.7% |
| `perf record`, 3999 Hz, `fp` | 1337.3 | +1.3% |

The overhead grew with frequency and was small at 999 Hz for this CPU-bound program. Real services have more threads, deeper stacks and more processes, so fleet profilers measure and report their own overhead rather than relying on such numbers.

### 11.5 Frequency and stability of shares

The same 3-second workload was profiled at four frequencies with frame-pointer unwinding:

| Frequency | Observations | `parse_fast` share | `compress` share |
| --- | --- | --- | --- |
| 49 Hz | 147 | 59.86% | 39.46% |
| 99 Hz | 297 | 56.57% | 43.43% |
| 499 Hz | 1497 | 54.71% | 45.02% |
| 999 Hz | 2988 | 56.93% | 42.84% |

At 49 Hz the shares differ by several percentage points from the runs with thousands of observations, which is consistent with the binomial error of roughly 4 percentage points (one standard error) for a share near 50% at 147 observations. The variation between the higher-frequency runs is smaller, though not perfectly monotone, as expected from noise.

### 11.6 Shares versus absolute cost

The slow-parser variant was compared with the fast one. Each ran for 6 seconds under `perf` at 499 Hz with DWARF unwinding, and separately the time per iteration was measured without profiling:

| Build | ns per iteration | `parse` share | `compress` share |
| --- | --- | --- | --- |
| fast parser | 1319.6 | 56.63% (`parse_fast`) | 42.83% |
| slow parser | 1699.7 | 65.92% (`parse_slow`) | 33.98% |

`perf diff` reported `compress` with a delta of -8.85%. But `compress` did not change: it does the same work per iteration. Its share fell because the parser took longer. Multiplying each share by the measured time per iteration gives about 565 ns in the fast build and about 578 ns in the slow build, essentially unchanged. This is the share trap from section 7.2: a decrease in share is not necessarily an improvement.

### 11.7 On-CPU versus off-CPU

The program was run with six extra threads that each sleep for 1 ms in a loop. The on-CPU profile at 499 Hz looked almost the same as before: `parse_fast` 55.58% and `compress` 42.96%. The sleeping threads were invisible, because they were almost never on a CPU.

For an off-CPU view, scheduler switches were recorded system-wide:

```bash
perf record -a -e sched:sched_switch -g -- ./work_fp 3 0 6
```

A small script paired each switch-out of a program thread in sleeping state with the switch-in that resumed it. Over the 3-second run, the program's threads accumulated 17.95 seconds of off-CPU time, all in stacks ending in `do_nanosleep`, close to the 18 thread-seconds that six threads sleeping through the run would produce. The captured stacks contained only kernel frames; the user-space callers were not present in this recording. The on-CPU profile and the off-CPU trace therefore told opposite stories about the same process: the CPU profile showed computation, and the scheduler trace showed waiting.

### 11.8 Go's built-in profiler

A Go version of the same workload, with `parse`, `compress` and `handle` marked `noinline`, was profiled with `pprof.StartCPUProfile` for 3 seconds. `go tool pprof -top` reported `main.parse` at 62.21% flat and `main.compress` at 37.46% flat, with `main.handle` and `main.main` at 0 flat but nearly 100% cumulative. The traces showed `compress` called from `handle`, `main` and `runtime.main`, so the runtime-aware profiler recovered the caller chain in Go code.

## 12. Checklist

- Prefer statistical profiling for production; keep tracing profilers for development.
- Decide explicitly which event you profile: cycles, CPU time, off-CPU time or wall-clock time.
- Use a frequency that is not a harmonic of common timers, such as 99 Hz, and record the frequency with the data.
- Check observation counts before trusting small differences.
- Make sure stacks are complete: enable frame pointers (including leaf functions) in builds you control, or use DWARF or runtime-aware profilers, and watch data volume.
- Keep debug information or symbol tables, indexed by build ID, for production binaries.
- Enable perf map or runtime support for JIT and interpreted languages.
- Review `perf_event_paranoid`, capabilities and container privileges before deploying node agents.
- Compare releases with differential views, normalized by throughput, and account for traffic mix.
- Keep profiles labelled by service and version so that incidents can be investigated after the fact.

## Summary

- Statistical profiling interrupts a program periodically and counts stacks; its overhead depends on frequency, not on call counts, which makes continuous profiling in production practical.
- perf_events supplies observations from PMU counters or software timers; permissions and container boundaries control who can profile what.
- Every share in a profile is an estimate whose error shrinks with the square root of the number of observations, which is why aggregating over time and across a fleet matters.
- Stack quality depends on compilation: without frame pointers, frame-pointer walks returned single-frame stacks here; with frame pointers, leaf functions and tail calls still removed callers; DWARF recovered more frames but wrote about 103 times more data.
- Symbolization needs symbol tables or debug information, build IDs for matching, and runtime support for JIT and interpreted code.
- On-CPU, off-CPU and wall-clock profiles answer different questions; in the measurement, sleeping threads were invisible to the CPU profile but dominated the scheduler trace.
- In the release comparison, `compress` lost 8.85 percentage points of share without changing, because the parser became slower.
- Fleet-wide systems such as Google-Wide Profiling, Parca and Pyroscope, and the OpenTelemetry profiles signal, turn profiles into labelled, queryable data for regression analysis and cost optimization.

## References

- Linux manual page, [perf_event_open(2)](https://man7.org/linux/man-pages/man2/perf_event_open.2.html)
- Linux manual page, [perf-record(1)](https://man7.org/linux/man-pages/man1/perf-record.1.html)
- Linux manual page, [perf-diff(1)](https://man7.org/linux/man-pages/man1/perf-diff.1.html)
- Linux kernel documentation, [Perf events and tool security](https://docs.kernel.org/admin-guide/perf-security.html)
- Linux kernel documentation, [ORC unwinder](https://docs.kernel.org/arch/x86/orc-unwinder.html)
- Linux kernel documentation, [BPF iterators](https://docs.kernel.org/bpf/bpf_iterators.html)
- eBPF Docs, [bpf_get_stack](https://docs.ebpf.io/linux/helper-function/bpf_get_stack/)
- Fedora, [Changes/fno-omit-frame-pointer](https://fedoraproject.org/wiki/Changes/fno-omit-frame-pointer)
- B. Gregg, [Flame Graphs](https://www.brendangregg.com/flamegraphs.html)
- B. Gregg, [CPU Flame Graphs](https://www.brendangregg.com/FlameGraphs/cpuflamegraphs.html)
- B. Gregg, [Off-CPU Flame Graphs](https://www.brendangregg.com/FlameGraphs/offcpuflamegraphs.html)
- B. Gregg, [Off-CPU Analysis](https://www.brendangregg.com/offcpuanalysis.html)
- Brendan Gregg, [FlameGraph tools](https://github.com/brendangregg/FlameGraph)
- [Google-Wide Profiling: A Continuous Profiling Infrastructure for Data Centers](https://research.google/pubs/google-wide-profiling-a-continuous-profiling-infrastructure-for-data-centers/), Google Research
- Parca, [Overview](https://www.parca.dev/docs/overview)
- Parca, [Symbolization](https://www.parca.dev/docs/symbolization)
- Grafana, [Grafana Pyroscope introduction](https://grafana.com/docs/pyroscope/)
- OpenTelemetry, [Profiles](https://opentelemetry.io/docs/specs/otel/profiles/)
- Go, [runtime/pprof package](https://pkg.go.dev/runtime/pprof)
- Go, [Diagnostics](https://go.dev/doc/diagnostics)
- OpenJDK, [JEP 509: JFR CPU-Time Profiling (Experimental)](https://openjdk.org/jeps/509)
- async-profiler, [async-profiler](https://github.com/async-profiler/async-profiler)
- Python, [PEP 799 - A dedicated profiling package for organizing Python profiling tools](https://peps.python.org/pep-0799/)
- Earlier posts: [eBPF Internals](/blog/149-ebpf-internals-verifier-xdp/en), [How Exceptions Really Unwind the Stack](/blog/185-stack-unwinding-zero-cost-exceptions-eh-frame/en), [Backend Observability: The Trinity of Logs, Traces, and Metrics](/blog/117-backend-observability-trinity/en), [How Locks Really Work](/blog/180-futex-mutex-spinning-parking/en)
