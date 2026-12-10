---
title: "How Exceptions Really Unwind the Stack: Zero-Cost EH, .eh_frame and DWARF CFI, LSDA and Personality Routines, Two-Phase Unwinding, Rust Panics, Go Defers and Frame Pointers"
tag: performance
description: What actually happens between a throw and the matching catch — why unwinding is a register-recovery problem and how SJLJ, frame-pointer chains and table-driven schemes solve it; the .eh_frame section, CIEs, FDEs, the CFA and CFI programs read from a real readelf dump; .eh_frame_hdr, PT_GNU_EH_FRAME and how the unwinder finds an FDE (dl_iterate_phdr versus glibc 2.35's _dl_find_object); landing pads, the call-site table in .gcc_except_table and _Unwind_Resume in annotated GCC output; the Itanium C++ ABI's two-phase search-then-cleanup protocol, personality routines, __cxa_allocate_exception and the emergency pool, std::terminate and noexcept; what "zero-cost" really costs in time, code size and optimisation; the global-lock scalability problem from P2544 and how glibc and libgcc fixed it, including the b-tree for JIT frames; Rust panics on the same machinery (catch_unwind, panic=abort, C-unwind and the 1.81 abort rule), Go's runtime-driven panic, recover and open-coded defers; Windows x64 SEH, ARM EHABI, macOS compact unwind and JVM exception tables; unwinding for profilers — frame pointers, DWARF stack copies, ORC and SFrame; production pitfalls such as forced unwinding in pthread_cancel, backtrace() in signal handlers and stripped unwind tables; and three reproducible experiments on an 8 vCPU x86-64 machine measuring throw cost by depth, multicore scaling and profiler overhead
date: "2026-12-10T13:40:00.000Z"
---

## Goal

`throw` is one of the strangest statements in a systems language. It looks like a jump, but the target is not known at compile time, it can be dozens of frames away, every frame in between may own resources that must be released, and the CPU registers those frames saved have to be put back exactly as they were. On mainstream 64-bit Linux, all of that happens without a single instruction being executed on the normal path to prepare for it. That is the famous "zero-cost" exception model — and it explains a surprising list of real-world behaviours:

- why a C++ `try` block costs nothing until something is thrown, and then a single throw through ten frames costs several microseconds;
- why a highly parallel C++ service used to slow down dramatically on many-core machines when its error rate crept up to 1%, and why that is mostly fixed today;
- why Rust can catch a panic but asks you not to, and why a panic crossing an `extern "C"` boundary now aborts the process;
- why Go's `panic`/`recover` is an order of magnitude cheaper per frame than C++ unwinding, yet still far more expensive than returning an `error`;
- why Fedora and Ubuntu turned frame pointers back on.

This article covers:

1. What unwinding actually has to do, and the three families of implementation.
2. Unwind tables: `.eh_frame`, CIE, FDE, the CFA and CFI programs.
3. Finding the right FDE: `.eh_frame_hdr`, `dl_iterate_phdr` and `_dl_find_object`.
4. What the compiler emits: landing pads and the LSDA.
5. The Itanium C++ ABI: two-phase unwinding and personality routines.
6. Experiment 1: what "zero-cost" costs.
7. Experiment 2: does throwing scale across cores?
8. Rust panics.
9. Go: panic, recover and defer without unwind tables.
10. Other platforms and the JVM.
11. Unwinding for observers: profilers, frame pointers, ORC and SFrame (experiment 3).
12. Production pitfalls and a checklist.

All numbers come from one Linux 6.12 x86-64 virtual machine with 8 vCPUs (Intel Xeon, one thread per core), Debian 13, GCC 14.2.0, glibc 2.41, Rust 1.85.1, Go 1.27.3 and perf 6.12. The machine is shared with other workloads, so absolute numbers are noisy; I give ranges across repeated runs, and the ratios and mechanisms are what matter.

## 1. What unwinding has to do

When a function returns normally, the compiler-generated epilogue does three things: it releases the stack frame (restores the stack pointer), restores the callee-saved registers the function used (`rbx`, `rbp`, `r12`–`r15` on x86-64 System V), and jumps to the return address. Unwinding is the same job done from the outside, for many frames at once, by code that did not write those epilogues. Given the register state at the throw point, the unwinder must, for each frame:

1. **Find the caller**: compute where the return address is stored and what the caller's stack pointer was.
2. **Recover the caller's registers**: callee-saved registers may have been pushed anywhere in the frame, or may still be live in a register.
3. **Decide what to do in this frame**: nothing, run cleanups (destructors, `defer`, `finally`, `Drop`), or stop here because a handler matches.

Historically there have been three ways to make this possible.

| Approach | Normal-path cost | Throw cost | Where it is used |
| --- | --- | --- | --- |
| setjmp/longjmp (SJLJ) | Every `try` and every frame with cleanups registers a context in a per-thread linked list | Cheap: one `longjmp` per handler/cleanup | Old GCC on some targets, early MinGW, some embedded toolchains |
| Frame-pointer chain | One register (`rbp`) reserved, two instructions per prologue | Walking is trivial, but frame pointers alone do not say where other callee-saved registers are | Profilers, Go, kernels; not sufficient for C++ EH by itself |
| Table-driven ("zero-cost") | Nothing executed; tables stored in read-only sections | Expensive: interpret tables for every frame | Itanium C++ ABI on Linux/BSD/macOS, Windows x64, ARM EHABI |

The table-driven model bets that exceptions are rare: all the work moves into metadata next to the code and into a runtime library (the *unwinder*) that interprets it only when something is thrown.

## 2. Unwind tables: `.eh_frame`, CIE, FDE and the CFA

On ELF platforms the metadata lives in `.eh_frame`, a format derived from DWARF's `.debug_frame` (DWARF 5 §6.4, "Call Frame Information"), with a few GNU extensions documented in the Linux Standard Base. It is a sequence of two kinds of records:

- **CIE** (Common Information Entry): settings shared by many functions — code and data alignment factors, which column holds the return address, the augmentation string, the pointer encodings, and the **personality routine** used by languages with exceptions.
- **FDE** (Frame Description Entry): one per function (or per hot/cold part of a function). It holds the address range it covers, a pointer to its CIE, an optional pointer to the function's **LSDA** (Language-Specific Data Area), and a small bytecode program describing how the frame changes as the function executes.

The central concept is the **CFA**, the Canonical Frame Address: by definition, the value of the stack pointer in the caller just before the `call` instruction. On x86-64, the return address sits at CFA − 8. Every callee-saved register that the function spills is described relative to the CFA. The CFI program is a series of instructions such as "advance location by 2 bytes; now CFA = rsp + 16; register 13 is saved at CFA − 16". Conceptually it builds a table with one row per instruction address and one column per register; the unwinder executes the program up to the current PC and reads the row.

Here is a small C++ function that owns a `std::string` and calls something that may throw:

```cpp
#include <string>
void consume(const std::string&);
void f(const char* p) {
  std::string s(p);   // has a destructor -> needs a cleanup landing pad
  consume(s);         // may throw
}
```

Compiled with `g++ -O2 -c` and decoded with `readelf --debug-dump=frames-interp`, the unwind table looks like this (output trimmed):

```text
00000000 000000000000001c 00000000 CIE "zPLR" cf=1 df=-8 ra=16
   LOC           CFA      ra
0000000000000000 rsp+8    c-8

00000020 000000000000003c 00000024 FDE cie=00000000 pc=0000000000000000..00000000000000d5
   LOC           CFA      rbx   rbp   r12   r13   ra
0000000000000000 rsp+8    u     u     u     u     c-8
0000000000000002 rsp+16   u     u     u     c-16  c-8
0000000000000004 rsp+24   u     u     c-24  c-16  c-8
0000000000000005 rsp+32   u     c-32  c-24  c-16  c-8
0000000000000006 rsp+40   c-40  c-32  c-24  c-16  c-8
000000000000000a rsp+96   c-40  c-32  c-24  c-16  c-8
0000000000000076 rsp+40   c-40  c-32  c-24  c-16  c-8
...
0000000000000080 rsp+96   c-40  c-32  c-24  c-16  c-8
```

How to read it:

- The CIE augmentation `"zPLR"` says there is augmentation data (`z`), a personality pointer (`P`), an LSDA pointer in each FDE (`L`) and an FDE address encoding (`R`). `ra=16` is the return-address column (`rip` on x86-64).
- At function entry (LOC 0) the CFA is `rsp+8` — the `call` pushed 8 bytes of return address — and the return address is at `c-8`, CFA − 8.
- Each `push` in the prologue moves the CFA rule (`rsp+16`, `rsp+24`, …) and records where a callee-saved register now lives: `r13` at CFA − 16, `r12` at CFA − 24, and so on. `u` means "undefined/unchanged so far".
- At LOC `0xa`, `sub rsp, 56` brings the CFA to `rsp+96`. From that point until the epilogue, any PC in this range can be unwound: read the return address at `rsp+96-8`, restore `rbx` from `rsp+96-40`, and so on.
- At LOC `0x76` the epilogue starts popping and the rules change back; at `0x80` a second path has the full frame again (`.cfi_remember_state`/`.cfi_restore_state`).

The rows cover *every* instruction, not just call sites — that is what GCC's default `-fasynchronous-unwind-tables` on x86-64 guarantees, and what profilers, debuggers and signal handlers rely on.

These rows are produced by the `.cfi_def_cfa_offset` and `.cfi_offset` directives GCC writes after each `push`. The CIE also names the personality routine with encoding `0x9b` (PC-relative, signed 4-byte, *indirect*): it points at a slot, `DW.ref.__gxx_personality_v0`, that holds the routine's address, so one CIE can be shared across a position-independent object.

How big is this metadata in practice? Section sizes from the binaries on the same machine:

| Binary | `.text` | `.eh_frame` | `.eh_frame_hdr` | `.gcc_except_table` | Unwind metadata / `.text` |
| --- | --- | --- | --- | --- | --- |
| `libstdc++.so.6.0.33` | 1,198,110 | 212,232 | 41,060 | 36,350 | 24.2% |
| `g++-14` driver | 425,326 | 67,448 | 14,052 | 1,195 | 19.4% |
| `perf` (written in C) | 2,497,710 | 241,984 | 46,068 | — | 11.5% |

`perf` is a C program that never throws, yet carries a quarter of a megabyte of `.eh_frame`: that is what lets gdb, sanitizers, `pthread_cancel` and DWARF-based profilers walk its frames.

## 3. Finding the FDE: `.eh_frame_hdr` and `_dl_find_object`

The first thing the unwinder does for each frame is map a PC to an FDE. Scanning `.eh_frame` linearly would be hopeless, so the linker builds `.eh_frame_hdr`: a small header plus a table sorted by function start address, with entries of two 32-bit offsets (initial location, FDE address). The program header `PT_GNU_EH_FRAME` points at it, so a runtime can find it without section headers (which may be stripped). In `libstdc++`, `.eh_frame_hdr` is 41,060 bytes, which at 8 bytes per entry is about 5,100 FDEs, binary-searched in about 13 steps.

But before searching, the unwinder has to know *which loaded object* contains the PC: the executable, `libc.so.6`, a `dlopen`ed plugin, or JIT-generated code. For years libgcc did that with `dl_iterate_phdr`, a glibc callback API that walks the list of loaded objects under the loader's lock. In effect, every frame of every throw on every thread took a global lock.

glibc 2.35 (February 2022) added `_dl_find_object(pc, &result)`, designed by Florian Weimer specifically for unwinders: it returns the object's address range and its `PT_GNU_EH_FRAME` pointer from a lock-free data structure that the dynamic loader updates on `dlopen`/`dlclose`. libgcc's `_Unwind_Find_FDE` in `unwind-dw2-fde-dip.c` uses it when available; on this machine `nm -D libgcc_s.so.1` shows an undefined reference to `_dl_find_object@GLIBC_2.35`.

Code that is not in any ELF object — JIT output from LLVM, a JavaScript engine or a database query compiler — must register its unwind tables explicitly with `__register_frame`. Those registrations used to live in a linked list behind a global mutex. Thomas Neumann's patches (merged into libgcc for GCC 13) replaced it with a b-tree using optimistic lock coupling (`unwind-dw2-btree.h`): readers validate a version counter instead of writing to shared memory, so concurrent unwinding through registered frames no longer contends.

## 4. What the compiler emits: landing pads and the LSDA

Unwind tables tell the unwinder how to step through a frame. They say nothing about *what the frame wants to do* when an exception passes through. That is the job of the LSDA, which GCC places in `.gcc_except_table`, and of **landing pads**, extra code paths in the function itself.

Here is the relevant part of the GCC output for `f` (assembly trimmed):

```asm
.LEHB0:                                   # call-site 0 begins
    call    consume(std::string const&)@PLT
.LEHE0:                                   # call-site 0 ends
    ...                                   # normal path: free the string, return
.L10:                                     # landing pad for call-site 0
    movq    %rax, %rbx                    # rax = _Unwind_Exception*
    jmp     .L8

# in the cold part, f(char const*) [clone .cold]:
.L8:
    call    std::string::_M_dispose()     # the destructor of s
    movq    %rbx, %rdi
    call    _Unwind_Resume@PLT            # continue unwinding to the caller

    .section .gcc_except_table,"a",@progbits
.LLSDA1424:
    .byte   0xff          # LPStart encoding: omitted (landing pads relative to function start)
    .byte   0xff          # TType encoding: omitted (no catch clauses -> no type table)
    .byte   0x1           # call-site encoding: uleb128
    .uleb128 .LLSDACSE1424-.LLSDACSB1424   # call-site table length
.LLSDACSB1424:
    .uleb128 .LEHB0-.LFB1424   # start of region
    .uleb128 .LEHE0-.LEHB0     # length of region
    .uleb128 .L10-.LFB1424     # landing pad
    .uleb128 0                 # action: 0 = cleanup only
    .uleb128 .LEHB1-.LFB1424   # second region: the allocation inside std::string
    .uleb128 .LEHE1-.LEHB1
    .uleb128 0                 # no landing pad: nothing to clean up yet
    .uleb128 0
```

The mechanics:

- The function is cut into **call-site regions**. Every instruction range that may throw (in C++ without `-fnon-call-exceptions`, only calls) gets an entry: start, length, landing pad, action.
- A **landing pad** runs during unwinding with the frame restored. Here it destroys `s` and calls `_Unwind_Resume` to continue with the caller; `catch` landing pads also call `__cxa_begin_catch` and branch on a type selector.
- The **action** field indexes an action table of (type filter, next action) pairs over a table of `std::type_info` pointers; `0` means "cleanup only".
- If the PC is in a function's range but in **no call-site entry**, the personality routine treats it as "must not throw" and calls `std::terminate`. This is how a `noexcept` function can stop an exception without any extra instructions on its normal path.
- GCC moves landing pads into a `.cold` clone in `.text.unlikely`, keeping the hot path compact.

Is the happy path really free? No instructions run, but the optimiser pays: values visible in a landing pad cannot be freely sunk or reordered across a potentially-throwing call, and inlining sees the extra cleanup paths. For the tiny function above, compiling with `-fno-exceptions` changed the sections like this:

| Section (bytes) | default | `-fno-exceptions` |
| --- | --- | --- |
| `.text` | 189 | 181 |
| `.text.unlikely` | 45 | 12 |
| `.gcc_except_table` | 22 | 0 |
| `.eh_frame` | 120 | 104 |

Even with exceptions disabled, `.eh_frame` remains, because asynchronous unwind tables are independent of the language feature.

## 5. The Itanium C++ ABI: two phases and a personality

Linux, the BSDs and macOS follow the exception-handling chapter of the Itanium C++ ABI (the name is historical). It splits the work into two layers:

- **Level I, the language-independent unwinder** (`_Unwind_*` functions in libgcc_s or LLVM libunwind). It knows how to read `.eh_frame`, step frames and install a register context. It knows nothing about C++.
- **Level II, the language runtime** (`__cxa_*` in libstdc++/libc++abi, `rust_eh_personality` in Rust's std, and so on). It knows how to allocate exception objects, match types and run handlers. It talks to the unwinder through the **personality routine** named in each CIE.

A `throw expr;` compiles roughly to:

```cpp
void* obj = __cxa_allocate_exception(sizeof(T));   // header + object, on the heap
new (obj) T(expr);
__cxa_throw(obj, &typeid(T), dtor_of_T);           // never returns
```

`__cxa_allocate_exception` reserves a `__cxa_exception` header in front of the object. The header embeds an `_Unwind_Exception` with an 8-byte `exception_class` (`"GNUCC++\0"` for GCC's C++), so a personality can tell its own exceptions from foreign ones — a Rust panic passing through a C++ frame, for example. If `malloc` fails, libstdc++ falls back to an **emergency pool** sized at startup; since GCC 13 it can be tuned or disabled with `GLIBCXX_TUNABLES=glibcxx.eh_pool.obj_count=N:glibcxx.eh_pool.obj_size=M` (or fixed at build time with `--enable-libstdcxx-static-eh-pool`).

`__cxa_throw` calls `_Unwind_RaiseException`, which runs the two phases:

**Phase 1, search.** Starting from the thrower, the unwinder steps frame by frame *without modifying anything*. For each frame that has a personality, it calls

```c
_Unwind_Reason_Code personality(int version, _Unwind_Action actions,
                                uint64_t exception_class,
                                struct _Unwind_Exception* exc,
                                struct _Unwind_Context* ctx);
```

with `actions = _UA_SEARCH_PHASE`. The C++ personality (`__gxx_personality_v0`, in `eh_personality.cc`) parses the LSDA, finds the call-site entry for the frame's PC, walks the action chain and compares the thrown type against each `catch` clause. It returns `_URC_CONTINUE_UNWIND` (no handler here) or `_URC_HANDLER_FOUND`. Cleanups are ignored in this phase.

**Phase 2, cleanup.** If a handler was found, the unwinder restarts from the thrower with `_UA_CLEANUP_PHASE`. Now, for each frame that has a landing pad, the personality returns `_URC_INSTALL_CONTEXT` after placing the exception pointer and type selector into designated registers; the unwinder restores the frame's registers and jumps into the landing pad. A cleanup pad runs destructors and calls `_Unwind_Resume`, which re-enters phase 2 at the next frame. When the unwinder reaches the handler frame it adds `_UA_HANDLER_FRAME`, and the landing pad calls `__cxa_begin_catch`, runs the `catch` body, and finally `__cxa_end_catch`, which destroys the exception object unless it was rethrown or captured by `std::exception_ptr`.

Why two phases instead of one? Because of what happens when **no handler exists**. Phase 1 reaches the end of the stack and `_Unwind_RaiseException` returns `_URC_END_OF_STACK`; `__cxa_throw` then calls `std::terminate` *before any frame has been unwound*. The C++ standard makes it implementation-defined whether the stack is unwound in that case, and the Itanium implementation chooses not to — so the core dump contains the complete stack of the throw site, including all local variables. An uncaught exception's core file therefore shows exactly where it came from — unless `main` is wrapped in `catch (...) { log; abort(); }`, which unwinds first.

There is a third mode, **forced unwinding** (`_Unwind_ForcedUnwind`), used by glibc's `pthread_cancel` and `pthread_exit`. It runs cleanup landing pads but is not allowed to be stopped by a handler. In C++ code, a `catch (...)` that swallows a forced unwind triggers `FATAL: exception not rethrown` and an abort; libstdc++ exposes the type `abi::__forced_unwind` so that code can catch it explicitly and rethrow.

## 6. Experiment 1: what "zero-cost" costs

The benchmark builds a recursive chain of `noinline` functions. Each frame has a local object with a non-trivial destructor (it increments a `thread_local volatile` counter), so every frame has a landing pad. The innermost frame either returns an error code or throws `std::runtime_error`, and the outermost frame catches it.

```cpp
struct Guard { ~Guard() { sink = sink + 1; } };   // sink is thread_local volatile

__attribute__((noinline)) int ec_chain(int depth, bool fail) {
  Guard g;
  if (depth == 0) return fail ? -1 : 0;
  int r = ec_chain(depth - 1, fail);
  if (r < 0) return r;
  return r + 1;
}

__attribute__((noinline)) int ex_chain(int depth, bool fail) {
  Guard g;
  if (depth == 0) { if (fail) throw std::runtime_error("x"); return 0; }
  return ex_chain(depth - 1, fail) + 1;
}
// measured: ec_chain(d, false/true), try { ex_chain(d, false/true) } catch (const std::exception&) {}
```

Built with `g++ -O2 -std=c++20 -pthread`; dynamically linked against the system libstdc++ and libgcc_s. Each cell is the time per call, as the range across four runs:

| Depth (frames below the catch) | Error code, success | Error code, failure | Exception, no throw | Exception, throw |
| --- | --- | --- | --- | --- |
| 0 | 1.0–1.1 ns | 0.7–1.1 ns | 1.1–1.2 ns | 1.27–1.38 µs |
| 10 | 13.6–15.2 ns | 13.5–14.9 ns | 15.5–16.5 ns | 6.80–7.82 µs |
| 100 | 726–882 ns | 725–864 ns | 776–914 ns | 57.8–60.4 µs |

What the numbers say:

- **The non-throwing path really is about the same.** The exception version without a throw costs within a few nanoseconds of the error-code version, and the difference is in the noise of code layout. (The jump from depth 10 to depth 100 is non-linear for both; the likely reason is that a 100-deep recursion overflows the CPU's return stack buffer, so returns start mispredicting. It affects both styles equally.)
- **A throw has a fixed cost of about 1.3 µs**: allocation, constructing `std::runtime_error`, both phases, begin/end catch and freeing.
- **Each additional frame costs about 0.55–0.6 µs** (roughly (58.5 − 1.3) / 100). Every frame is visited twice (once per phase), and each visit means finding the FDE, executing its CFI program, parsing its LSDA, and, in phase 2, restoring registers, jumping into the landing pad and re-entering via `_Unwind_Resume`.

So a throw through ten frames is roughly 450–500 times more expensive than an error-code return (about 6.9 µs versus 14 ns): *nothing* on success, *a lot* on failure.

Where does that time go? `perf record` on a single-threaded loop of the depth-10 throw, grouped by shared object:

| Shared object | Share of CPU time |
| --- | --- |
| `libgcc_s.so.1` (the unwinder) | 73.8% |
| `libstdc++.so` (personality, `__cxa_*`) | 18.8% |
| `libc.so.6` (malloc/free, memcpy) | 5.1% |
| `ld-linux-x86-64.so.2` (`_dl_find_object`) | 2.0% |

The system libgcc_s has no symbols, so to see function names I linked the same program statically (`-static`), which pulls in libgcc's unwinder with symbols:

| Function (static build) | Share |
| --- | --- |
| `read_encoded_value_with_base` (decoding `DW_EH_PE_*` pointers) | 19.2% + 5.5% |
| `execute_cfa_program_specialized` (running CFI bytecode) | 16.4% |
| `_Unwind_Find_FDE` (PC → FDE lookup) | 13.3% |
| `uw_update_context_1` (computing the caller's registers) | 9.8% |
| `uw_install_context_1` (jumping into a landing pad) | 9.8% |
| `uw_frame_state_for` | 9.2% |
| `__gxx_personality_v0` | 4.9% |

Three-quarters of the cost is generic DWARF machinery, not anything C++-specific. Oddly, the static binary was *slower* (about 9.3 µs per depth-10 throw versus 6.9 µs); its FDE lookup takes a different route, which I did not investigate further.

A useful rule of thumb follows from these numbers. If a function normally takes *T* and throws with probability *p*, the throw adds about *p* × (1.3 µs + 0.55 µs × depth) to its average cost. At *T* = 10 µs, depth 10 and *p* = 1%, that is 69 ns, under 1%: exceptions are fine. At *T* = 50 ns (a parser on a hot path, a hash-map lookup), the same 1% failure rate more than doubles the average cost. Exceptions are for errors that are rare *relative to the work done between them*, not for "not found" results in a tight loop.

## 7. Experiment 2: does throwing scale across cores?

In 2022 Thomas Neumann's WG21 paper P2544, "C++ exceptions are becoming more and more problematic", showed that on many-core machines exception throughput collapsed as the thread count grew. With GCC 11.2, a workload with a 1% failure rate slowed down drastically as threads were added, and the root cause was the unwinder taking a global mutex to protect its object list (the `dl_iterate_phdr` path and libgcc's own frame registry). It also discussed language-level alternatives such as Herb Sutter's value-based exceptions (P0709).

What happened next was mostly an implementation fix, not a language change: glibc's `_dl_find_object` removed the loader lock from the common path, and the libgcc b-tree removed the lock from registered (JIT) frames. Neumann's December 2024 follow-up measured GCC 14.2 on a dual-socket EPYC and found that exception-heavy code now scales with core count. He also pointed out a remaining gap: LLVM's libunwind still used a global lock in its `DwarfFDECache` at that time, so a pure LLVM toolchain (clang + libc++ + libunwind) could still contend, while clang on most Linux distributions uses libgcc and is unaffected.

I ran a smaller version on this 8 vCPU machine: each thread throws through ten frames 100,000 times, and as a control each thread runs a pure ALU loop of similar length (~4.4 µs) that touches no shared memory. If throwing scales perfectly, the per-operation time stays flat as threads are added.

| Threads | Throw, µs per op (3 runs) | ALU control, µs per op |
| --- | --- | --- |
| 1 | 6.76–7.39 | 4.13–4.40 |
| 2 | 6.93–8.29 | 4.17–4.60 |
| 4 | 7.40–10.39 | 4.22–4.54 |
| 8 | 7.28–11.49 | 4.48–5.04 |

In a separate run of the first benchmark, 8 threads delivered 1.06 million throws per second against 0.144 million with one thread: 7.4 times the throughput on 8 vCPUs, with per-throw time going from 6.96 to 7.56 µs. There is more variance than in the ALU control (the throw path allocates and touches many more cache lines, and the machine is shared), but no collapse. On glibc 2.35+ with GCC 12+ libgcc, the global-lock problem is gone for ordinary programs.

My first version of this experiment was wrong in an instructive way: it used a plain `static volatile int` counter in the destructor, shared by all threads. With 8 threads the throw cost went from about 6.8 µs to 15–18.5 µs, which looked exactly like "the unwinder still has a lock". `perf` showed 32% of the time on one instruction in libgcc_s that loads through a pointer — the indirect `DW.ref.__gxx_personality_v0` slot, which lives in the executable's data segment right next to my counter. Every destructor wrote the counter, every frame's unwinding read the personality slot from the same cache line, and the line bounced between cores. Making the counter `thread_local` fixed it. Before you blame the runtime for an exception scalability problem, check for false sharing in your own cleanup code.

## 8. Rust panics: the same machinery, used differently

Rust's `panic!` with the default `panic = "unwind"` strategy uses exactly the Itanium machinery: the compiler emits `.eh_frame` and LSDAs, `Drop` implementations become cleanup landing pads, the standard library's `rust_eh_personality` is the personality routine, and libgcc_s (or LLVM libunwind on some targets) does the stepping. The Rust exception object carries its own `exception_class` so that C++ personalities treat it as foreign.

The differences are in policy:

- **Panics are not for error handling.** Recoverable errors are `Result<T, E>` and `?`; a panic means a bug or a broken invariant. `std::panic::catch_unwind` exists for isolation boundaries — thread pools, plugin hosts, FFI — and requires the closure to be `UnwindSafe`, a marker trait that warns you when shared mutable state might be observed half-updated after a panic.
- **`panic = "abort"`** in `Cargo.toml` removes landing pads and LSDAs: a panic prints its message and calls `abort()`. Binaries get smaller and sometimes faster, `catch_unwind` stops working, and `Drop` is not run on panic. Many embedded and some server projects choose this.
- **The panic hook runs first**, printing the message and, with `RUST_BACKTRACE` set, capturing a backtrace with the same tables — often the most expensive part of a production panic.
- **FFI boundaries.** Unwinding from Rust into C (or the reverse) through an `extern "C"` function used to be undefined behaviour. Rust 1.71 added the `"C-unwind"` ABI for functions that are allowed to unwind across the boundary, and since Rust 1.81 a panic that tries to escape an `extern "C"` function aborts the process instead.

I measured a Rust equivalent of experiment 1 with `rustc -C opt-level=3`: a chain of `#[inline(never)]` functions each holding a value with a `Drop` implementation, returning `Err` versus panicking and being caught by `catch_unwind`. The panic hook was replaced with an empty closure so that printing is not measured.

| Depth | `Result::Err` through the chain | `panic!` + `catch_unwind` |
| --- | --- | --- |
| 0 | 4.5–5.5 ns | 1.82–1.97 µs |
| 10 | 47.6–50.6 ns | 5.98–6.72 µs |
| 100 | 436–1,047 ns (bimodal across runs) | 42.7–45.2 µs |

The shape matches C++: a fixed cost of about 1.9 µs (hook call, boxing the payload into a `Box<dyn Any + Send>`, both phases) plus about 0.4 µs per frame. The per-frame cost is in the same range as C++ because the same libgcc code is doing the same table interpretation.

## 9. Go: panic, recover and defer without unwind tables

Go does not use `.eh_frame` for panics. The runtime owns its (movable, growable) stacks, knows every frame's size from the **pclntab** tables the linker writes into each binary, and its calling convention keeps no values in callee-saved registers across calls, so stepping a frame is much simpler than running a CFI program.

A `panic` in Go:

1. creates a `_panic` record on the goroutine and starts running deferred calls of the current function, then of its callers, frame by frame;
2. if a deferred function calls `recover()`, the panic is marked recovered; when that deferred call returns, the runtime resumes execution as if the function that deferred it had returned normally (with its named results as they are);
3. if no deferred call recovers, the runtime prints the panic value and the panicking goroutine's stack (all goroutines with `GOTRACEBACK=all`) and exits with status 2.

Defers themselves were historically a linked list of heap- or stack-allocated records, which made `defer` noticeably expensive. Go 1.14 introduced **open-coded defers** (design document 34481): for functions with at most eight defers and no defers in loops, the compiler inlines the deferred calls at every return site and records a bitmask of which defers are active. Normal returns then cost almost nothing. The price is paid in panics: the runtime must find those open-coded defers by scanning function metadata (`funcdata`) for every frame, which is part of why panic is slower than returning.

The same experiment in Go 1.27.3, each frame having a `defer` that increments a counter:

| Depth | Return `error` through the chain | `panic` + `recover` |
| --- | --- | --- |
| 0 | 2.3–3.0 ns | 189–206 ns |
| 10 | 22.5–25.0 ns | 641–882 ns |
| 100 | 265–848 ns (bimodal across runs) | 4.59–5.71 µs |

Go pays about 0.2 µs fixed and roughly 45–55 ns per frame — around ten times cheaper per frame than DWARF unwinding in C++ and Rust, because the runtime walks its own compact tables and does not need to reconstruct callee-saved registers. It is still far more expensive than returning an `error` — 26 to 39 times at depth 10 in these runs — which is consistent with Go's guidance: panics are for programmer errors and truly exceptional situations, `error` values for everything expected. A `recover` at the top of a worker goroutine is Go's `catch_unwind` at an isolation boundary; `net/http` does this for each request.

Go also kept **frame pointers** on amd64 and arm64 (since Go 1.7 on amd64), so external profilers can walk Go stacks cheaply, and since Go 1.21 the execution tracer uses frame-pointer unwinding instead of the pclntab-based unwinder to cut its overhead.

## 10. Other platforms and the JVM

The same problem has been solved several times with different trade-offs:

- **Windows x64** is table-based too: every non-leaf function has a `RUNTIME_FUNCTION` entry in `.pdata` pointing at `UNWIND_INFO` in `.xdata`, which describes the prologue with a small fixed set of operations, so it is simpler to interpret than general DWARF CFI. C++ exceptions sit on top of SEH; MSVC keeps the thrown object on the stack and runs `catch` blocks as **funclets** on top of the stack, popping the original frames only after the `catch` finishes — no heap allocation per throw, but more stack in use.
- **32-bit ARM** uses EHABI (`.ARM.exidx`/`.ARM.extab`, often a few bytes per function); AArch64 went back to `.eh_frame`. **macOS** uses compact unwind (`__unwind_info`) for most functions and falls back to DWARF for the rest.
- **The JVM** never interprets native tables for Java code. Each method's `Code` attribute has an `exception_table` of (start_pc, end_pc, handler_pc, catch_type) entries (JVMS §4.7.3), the same idea as an LSDA call-site table. The dominant cost of a Java exception is usually **`fillInStackTrace`**, which records the whole stack when the exception is *constructed*. You can create cheap control-flow exceptions with the `Throwable(String, Throwable, boolean, boolean writableStackTrace)` constructor, and HotSpot's default `-XX:+OmitStackTraceInFastThrow` replaces frequently thrown implicit exceptions such as `NullPointerException` with a preallocated instance without a stack trace — if your logs show a stackless NPE, run with `-XX:-OmitStackTraceInFastThrow`.

## 11. Unwinding for observers: profilers, frame pointers, ORC and SFrame

Profilers, debuggers, crash reporters and `backtrace()` also walk stacks, often from a signal handler or the kernel, where the walk must be fast, must not allocate and cannot fault in user pages from interrupt context.

The options:

- **Frame pointers.** Each prologue does `push rbp; mov rbp, rsp`, which turns the stack into a linked list. Walking it is a few loads per frame and works from any context. The cost is one fewer general-purpose register and two instructions per call; compilers have defaulted to `-fomit-frame-pointer` at `-O2` for years. Fedora 38 (2023) and Ubuntu 24.04 LTS rebuilt their distributions with `-fno-omit-frame-pointer` so that system-wide profiling works out of the box, accepting a small cost: Canonical estimated 1–2% in most cases on 64-bit architectures and kept frame pointers off for the Python interpreter, and Fedora's proposal cited 2.4% for a kernel build with GCC and 1–10% on CPython benchmarks. Brendan Gregg's "The Return of the Frame Pointers" (2024) summarises the debate.
- **DWARF stack copies.** `perf record --call-graph dwarf` copies a chunk of the user stack (8 KiB by default) and the registers for each event into the trace, and the `perf report` step later unwinds that copy with libdw or libunwind. It works on binaries without frame pointers but is heavy.
- **ORC** is the Linux kernel's own unwinder for x86-64 (since Linux 4.14): `objtool` generates simple per-instruction tables (CFA base register and offset, location of the previous `rbp`) at build time, so the kernel can be built without frame pointers and still have reliable stack traces.
- **SFrame** ("Simple Frame") is a GNU toolchain format that brings the ORC idea to user space: just enough information to recover the CFA, the frame pointer and the return address, in a compact, fast-to-parse table. The assembler can emit it with `--gsframe` (version 2 since binutils 2.41, version 3 in binutils 2.46). The kernel's deferred user-space unwinding infrastructure, which waits until the task returns to user space so that it can safely fault in the `.sframe` section, has been under development since 2025, and as of 2026 the SFrame-based user-space unwinder for perf was still being iterated on the kernel mailing list. On distributions that ship `.sframe` sections, it promises frame-pointer-cheap profiling without frame pointers.

**Experiment 3** compares the first two on this machine. The same exception loop was profiled at 999 Hz once with `--call-graph fp` (binary built with `-fno-omit-frame-pointer`) and once with `--call-graph dwarf`:

| Mode | Stack events recorded | `perf.data` size | Bytes per event |
| --- | --- | --- | --- |
| `--call-graph fp` | 698 | 81,077 | ~116 |
| `--call-graph dwarf` | 716 | 6,069,005 | ~8,476 |

The DWARF mode wrote 75 times more data for the same number of events, because each one carries an 8 KiB user-stack copy. At production frequencies across many CPUs that becomes gigabytes per minute and measurable overhead in the kernel's copy path, which is the practical reason continuous profilers prefer frame pointers or eBPF-based unwinders that interpret `.eh_frame` tables in the kernel without copying stacks. DWARF mode also truncates stacks deeper than the copy, and frame-pointer mode loses frames in any library built without them — which is why distributions rebuilt everything.

## 12. Production pitfalls and a checklist

Most unwinding bugs in production come from code that breaks the unwinder's assumptions.

- **Keep `.eh_frame` and `PT_GNU_EH_FRAME`.** Size-reduction pipelines that remove them make exceptions call `std::terminate`, stop `pthread_cancel` cleanups and break profilers.
- **C code on an exception path needs `-fexceptions`.** When C++ throws from a callback invoked by C (`qsort` with a C++ comparator, a callback-based parser), the C frames have CFI but no landing pads; their resources leak, and `__attribute__((cleanup))` only runs if they were compiled with `-fexceptions`. Code built with `-fno-exceptions` likewise skips its destructors silently.
- **`catch (...)` and cancellation.** On glibc, a `catch (...)` that swallows the forced unwind of `pthread_cancel`/`pthread_exit` aborts with "exception not rethrown"; catch `abi::__forced_unwind` and rethrow.
- **Say when you unwind across `extern "C"`.** Use `extern "C-unwind"` in Rust deliberately; in C++ make callbacks called from C `noexcept` and convert exceptions to error codes there.
- **`backtrace()` in signal handlers.** It is built on libgcc, which is loaded on first use and may call `malloc`; call it once at startup and use `backtrace_symbols_fd` in crash handlers.
- **JIT code must register its frames** with `__register_frame` (or the JIT framework's equivalent) and deregister them on free; and do not `dlclose` a library whose frames or personality another thread may be unwinding through.
- **Watch the throw rate.** Count throws (`bpftrace -e 'uprobe:/lib/x86_64-linux-gnu/libstdc++.so.6:__cxa_throw { @[ustack] = count(); }'`) and turn hot, expected failures into values (`std::expected`, `Result`, `error`).
- **Keep uncaught exceptions uncaught.** A top-level `catch (...)` that logs and exits destroys the stack that `std::terminate` would have preserved in the core file.
- **Choose a profiling strategy explicitly**: frame pointers everywhere, DWARF copies, or eBPF/SFrame unwinders. Mixed setups produce truncated stacks that look like application bugs.

## Summary

- Unwinding restores the stack pointer and callee-saved registers of each frame between a throw and its handler and runs cleanups on the way. Table-driven schemes keep per-instruction recovery rules in `.eh_frame` (CIEs and FDEs with CFI bytecode relative to the CFA) and per-call-site actions in the LSDA, so the normal path executes nothing.
- PC-to-FDE lookup goes through `.eh_frame_hdr`; finding the loaded object used to take a global lock via `dl_iterate_phdr`, and now uses glibc 2.35's lock-free `_dl_find_object`, with JIT frames in a lock-free b-tree since GCC 13.
- The Itanium ABI throws in two phases — a read-only search by personality routines, then a cleanup pass through landing pads — and calls `std::terminate` before unwinding anything if no handler exists, which preserves the throw site in core dumps.
- Measured here, the non-throwing path costs the same as error codes, while a C++ throw costs about 1.3 µs plus 0.55–0.6 µs per frame (roughly 450–500 times an error-code return through ten frames), three-quarters of it generic DWARF decoding. Throwing scaled to 8 threads; the only contention I found was false sharing in my own destructor.
- Rust panics share the machinery (about 1.9 µs plus 0.4 µs per frame) and are meant for bugs; Go's runtime-driven panic is about ten times cheaper per frame but still tens of times dearer than returning an `error` at shallow depth.
- For profilers, frame pointers are back on Fedora and Ubuntu, DWARF stack copies wrote 75 times more data per event here, ORC serves the kernel and SFrame aims to do the same for user space.

## References

- [Itanium C++ ABI: Exception Handling](https://itanium-cxx-abi.github.io/cxx-abi/abi-eh.html) — the two-phase model, `_Unwind_*` API, personality routine contract and `__cxa_*` runtime
- DWARF Standards Committee, [DWARF Debugging Information Format Version 5](https://dwarfstd.org/doc/DWARF5.pdf), §6.4 Call Frame Information
- Linux Foundation, [LSB Core: Exception Frames (.eh_frame, .eh_frame_hdr)](https://refspecs.linuxfoundation.org/LSB_5.0.0/LSB-Core-generic/LSB-Core-generic/ehframechpt.html)
- GCC source: [libgcc/unwind-dw2-fde-dip.c](https://github.com/gcc-mirror/gcc/blob/master/libgcc/unwind-dw2-fde-dip.c) (`_Unwind_Find_FDE`, `_dl_find_object` path), [libgcc/unwind-dw2-btree.h](https://github.com/gcc-mirror/gcc/blob/master/libgcc/unwind-dw2-btree.h) (lock-free registered frames), [libsupc++/eh_personality.cc](https://github.com/gcc-mirror/gcc/blob/master/libstdc%2B%2B-v3/libsupc%2B%2B/eh_personality.cc), [libsupc++/eh_alloc.cc](https://github.com/gcc-mirror/gcc/blob/master/libstdc%2B%2B-v3/libsupc%2B%2B/eh_alloc.cc) (emergency pool and `GLIBCXX_TUNABLES`)
- Jonathan Wakely, [libstdc++: Allow emergency EH alloc pool size to be tuned (PR68606)](https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg292731.html)
- Florian Weimer, [libgcc: Fix _Unwind_Find_FDE for missing unwind data with glibc 2.35](https://patchwork.sourceware.org/project/gcc/patch/877dap2h51.fsf@oldenburg.str.redhat.com/); GNU C Library manual, [Dynamic Linker Introspection](https://www.gnu.org/software/libc/manual/html_node/Dynamic-Linker-Introspection.html) (`_dl_find_object`)
- Thomas Neumann, [P2544R0: C++ exceptions are becoming more and more problematic](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2544r0.html), 2022; [C++ exception performance three years later](https://databasearchitects.blogspot.com/2024/12/c-exception-performance-three-years.html), 2024
- Herb Sutter, [P0709R4: Zero-overhead deterministic exceptions: Throwing values](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0709r4.pdf)
- Fangrui Song (MaskRay), [Stack unwinding](https://maskray.me/blog/2020-11-08-stack-unwinding)
- [LLVM libunwind](https://github.com/llvm/llvm-project/tree/main/libunwind)
- Rust: [std::panic::catch_unwind](https://doc.rust-lang.org/std/panic/fn.catch_unwind.html), [Announcing Rust 1.71.0](https://blog.rust-lang.org/2023/07/13/Rust-1.71.0.html) (`C-unwind`), [Announcing Rust 1.81.0](https://blog.rust-lang.org/2024/09/05/Rust-1.81.0.html) (abort on uncaught panics in `extern "C"`)
- Go: [src/runtime/panic.go](https://github.com/golang/go/blob/master/src/runtime/panic.go); Dan Scales, Keith Randall, Austin Clements, [Proposal: Low-cost defers through inline code (34481)](https://github.com/golang/proposal/blob/master/design/34481-opencoded-defers.md)
- Microsoft, [x64 exception handling](https://learn.microsoft.com/en-us/cpp/build/exception-handling-x64)
- Oracle, [JVM Specification, Chapter 4: The class File Format](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html) (§4.7.3 `Code` attribute, `exception_table`); [java.lang.Throwable](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Throwable.html)
- Linux man-pages, [backtrace(3)](https://man7.org/linux/man-pages/man3/backtrace.3.html)
- Linux kernel documentation, [ORC unwinder](https://docs.kernel.org/arch/x86/orc-unwinder.html); GNU Binutils, [The SFrame Format](https://sourceware.org/binutils/docs/sframe-spec.html); LWN, [SFrame-based stack unwinding for the kernel](https://lwn.net/Articles/1029189/)
- Fedora, [Changes/fno-omit-frame-pointer](https://fedoraproject.org/wiki/Changes/fno-omit-frame-pointer); Canonical, [Performance engineering on Ubuntu leaps forward with frame pointers by default in Ubuntu 24.04 LTS](https://ubuntu.com/blog/ubuntu-performance-engineering-with-frame-pointers-by-default); Brendan Gregg, [The Return of the Frame Pointers](https://www.brendangregg.com/blog/2024-03-17/the-return-of-the-frame-pointers.html)
