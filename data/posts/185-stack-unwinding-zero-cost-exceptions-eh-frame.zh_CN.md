---
title: "异常到底是怎样展开栈的：零开销异常处理、.eh_frame 与 DWARF CFI、LSDA 与 personality 例程、两阶段展开、Rust panic、Go defer 与帧指针"
tag: performance
description: 从 throw 到对应的 catch 之间究竟发生了什么——为什么栈展开本质上是一个"恢复寄存器"的问题，以及 SJLJ、帧指针链和表驱动三类方案各自如何解决它；.eh_frame 段、CIE、FDE、CFA 与 CFI 程序，并对照一份真实的 readelf 输出逐行解读；.eh_frame_hdr、PT_GNU_EH_FRAME，以及展开器如何找到 FDE（dl_iterate_phdr 与 glibc 2.35 的 _dl_find_object）；在带注释的 GCC 输出中看 landing pad、.gcc_except_table 里的调用点表和 _Unwind_Resume；Itanium C++ ABI 的"先搜索、再清理"两阶段协议、personality 例程、__cxa_allocate_exception 与紧急内存池、std::terminate 与 noexcept；"零开销"在时间、代码体积和优化上的真实代价；P2544 提出的全局锁扩展性问题以及 glibc 和 libgcc 如何修复它，包括面向 JIT 帧的 b-tree；Rust panic 如何复用同一套机制（catch_unwind、panic=abort、C-unwind 与 1.81 的 abort 规则），Go 由运行时驱动的 panic、recover 与 open-coded defer；Windows x64 SEH、ARM EHABI、macOS compact unwind 与 JVM 异常表；面向性能剖析器的栈展开——帧指针、DWARF 栈拷贝、ORC 与 SFrame；生产环境中的坑，例如 pthread_cancel 的强制展开、信号处理函数里的 backtrace()、被剥离的展开表；以及在一台 8 vCPU x86-64 机器上可复现的三组实验：按深度测量 throw 的开销、多核扩展性和剖析器开销
date: "2026-12-10T13:40:00.000Z"
---

## 目标

在系统编程语言里，`throw` 是最奇特的语句之一。它看起来像一次跳转，但目标在编译期并不知道，可能远在几十个栈帧之外；中间的每一帧都可能持有必须释放的资源；这些帧保存过的 CPU 寄存器还必须原样恢复。在主流的 64 位 Linux 上，这一切都不需要在正常路径上预先执行哪怕一条指令。这就是著名的"零开销"（zero-cost）异常模型——它解释了一连串出人意料的现实现象：

- 为什么 C++ 的 `try` 块在没有抛出时什么都不花，而一次穿过十个栈帧的 throw 却要花好几微秒；
- 为什么一个高度并行的 C++ 服务，过去在错误率涨到 1% 时会在多核机器上急剧变慢，而今天这个问题基本已经解决；
- 为什么 Rust 能捕获 panic 却劝你别这么做，以及为什么穿越 `extern "C"` 边界的 panic 现在会直接让进程 abort；
- 为什么 Go 的 `panic`/`recover` 每帧开销比 C++ 栈展开低一个数量级，却仍然比返回一个 `error` 昂贵得多；
- 为什么 Fedora 和 Ubuntu 又把帧指针打开了。

本文内容：

1. 栈展开到底要做什么，以及三类实现方案。
2. 展开表：`.eh_frame`、CIE、FDE、CFA 与 CFI 程序。
3. 找到正确的 FDE：`.eh_frame_hdr`、`dl_iterate_phdr` 与 `_dl_find_object`。
4. 编译器生成了什么：landing pad 与 LSDA。
5. Itanium C++ ABI：两阶段展开与 personality 例程。
6. 实验一："零开销"的代价。
7. 实验二：throw 能在多核上扩展吗？
8. Rust panic。
9. Go：没有展开表的 panic、recover 与 defer。
10. 其他平台与 JVM。
11. 给观察者用的栈展开：剖析器、帧指针、ORC 与 SFrame（实验三）。
12. 生产环境的坑与检查清单。

所有数字都来自同一台 Linux 6.12 x86-64 虚拟机：8 个 vCPU（Intel Xeon，每核一个线程）、Debian 13、GCC 14.2.0、glibc 2.41、Rust 1.85.1、Go 1.27.3 和 perf 6.12。这台机器同时运行着其他负载，绝对数值有噪声；我给出的是多次重复运行的区间，真正重要的是比例和机制。

## 1. 栈展开要做什么

函数正常返回时，编译器生成的尾声（epilogue）做三件事：释放栈帧（恢复栈指针）、恢复函数用过的被调用者保存寄存器（x86-64 System V 下是 `rbx`、`rbp`、`r12`–`r15`），然后跳到返回地址。栈展开就是从外部完成同样的工作，一次处理许多帧，而且执行者并不是写这些尾声的那段代码。给定 throw 时刻的寄存器状态，展开器需要对每一帧：

1. **找到调用者**：算出返回地址存放在哪里，以及调用者的栈指针是多少。
2. **恢复调用者的寄存器**：被调用者保存寄存器可能被压在栈帧的任意位置，也可能仍然留在寄存器里。
3. **决定在这一帧做什么**：什么都不做、执行清理（析构函数、`defer`、`finally`、`Drop`），或者因为有处理器匹配而停在这里。

历史上有三种实现方式：

| 方案 | 正常路径开销 | throw 开销 | 使用场景 |
| --- | --- | --- | --- |
| setjmp/longjmp（SJLJ） | 每个 `try` 和每个带清理的帧都要把上下文注册到线程私有的链表 | 便宜：每个处理器/清理一次 `longjmp` | 某些目标上的老版本 GCC、早期 MinGW、一些嵌入式工具链 |
| 帧指针链 | 保留一个寄存器（`rbp`），每个序言两条指令 | 遍历很简单，但帧指针本身说不清其他被调用者保存寄存器在哪 | 剖析器、Go、内核；单靠它不足以支持 C++ 异常 |
| 表驱动（"零开销"） | 不执行任何指令；表放在只读段里 | 昂贵：每一帧都要解释表 | Linux/BSD/macOS 上的 Itanium C++ ABI、Windows x64、ARM EHABI |

表驱动模型押注的是"异常很少发生"：所有工作都挪进了紧挨着代码的元数据，以及一个只在抛出时才去解释它们的运行时库（即*展开器*，unwinder）。

## 2. 展开表：`.eh_frame`、CIE、FDE 与 CFA

在 ELF 平台上，这些元数据位于 `.eh_frame`。它的格式源自 DWARF 的 `.debug_frame`（DWARF 5 §6.4 "Call Frame Information"），外加少量记录在 Linux Standard Base 中的 GNU 扩展。它由两类记录组成：

- **CIE**（Common Information Entry，公共信息条目）：许多函数共享的设置——代码与数据对齐因子、哪一列保存返回地址、增强字符串（augmentation string）、指针编码方式，以及带异常的语言所用的 **personality 例程**。
- **FDE**（Frame Description Entry，帧描述条目）：每个函数一个（或者函数的热/冷部分各一个）。它记录覆盖的地址范围、指向所属 CIE 的指针、一个可选的指向该函数 **LSDA**（Language-Specific Data Area，语言相关数据区）的指针，以及一小段描述函数执行过程中栈帧如何变化的字节码程序。

核心概念是 **CFA**（Canonical Frame Address，规范帧地址）：按定义，它是调用者执行 `call` 指令前那一刻的栈指针值。在 x86-64 上，返回地址位于 CFA − 8。函数溢出到栈上的每个被调用者保存寄存器，都用相对 CFA 的偏移来描述。CFI 程序由一系列指令组成，例如"位置前进 2 字节；现在 CFA = rsp + 16；13 号寄存器保存在 CFA − 16"。概念上它构造出一张表：每个指令地址一行，每个寄存器一列；展开器把程序执行到当前 PC，然后读出那一行。

下面是一个小小的 C++ 函数，它持有一个 `std::string`，并调用一个可能抛异常的函数：

```cpp
#include <string>
void consume(const std::string&);
void f(const char* p) {
  std::string s(p);   // has a destructor -> needs a cleanup landing pad
  consume(s);         // may throw
}
```

用 `g++ -O2 -c` 编译，再用 `readelf --debug-dump=frames-interp` 解码，展开表如下（有删节）：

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

怎么读：

- CIE 的增强字符串 `"zPLR"` 表示：有增强数据（`z`）、有 personality 指针（`P`）、每个 FDE 带 LSDA 指针（`L`）、给出 FDE 地址的编码方式（`R`）。`ra=16` 是返回地址所在的列（x86-64 上即 `rip`）。
- 函数入口（LOC 0）处 CFA 为 `rsp+8`——`call` 压入了 8 字节返回地址——返回地址在 `c-8`，即 CFA − 8。
- 序言中的每次 `push` 都会改变 CFA 规则（`rsp+16`、`rsp+24`……），并记录某个被调用者保存寄存器现在存放在哪里：`r13` 在 CFA − 16，`r12` 在 CFA − 24，依此类推。`u` 表示"到目前为止未定义/未改变"。
- 在 LOC `0xa`，`sub rsp, 56` 让 CFA 变成 `rsp+96`。从这里到尾声之前，这一范围内任何 PC 都能被展开：在 `rsp+96-8` 读出返回地址，从 `rsp+96-40` 恢复 `rbx`，等等。
- 在 LOC `0x76` 尾声开始出栈，规则随之变回；在 `0x80`，另一条路径又回到完整栈帧的状态（对应汇编里的 `.cfi_remember_state`/`.cfi_restore_state`）。

这些行覆盖的是*每一条*指令，而不仅是调用点——这正是 GCC 在 x86-64 上默认开启的 `-fasynchronous-unwind-tables` 所保证的，剖析器、调试器和信号处理函数都依赖它。

这些行来自 GCC 在每次 `push` 后写出的 `.cfi_def_cfa_offset` 和 `.cfi_offset` 伪指令。CIE 还用编码 `0x9b`（PC 相对、有符号 4 字节、*间接*）指明 personality 例程：它指向一个槽位 `DW.ref.__gxx_personality_v0`，槽里存着例程的地址，这样一个位置无关的目标文件里就能共享同一个 CIE。

这些元数据在实际中有多大？下面是同一台机器上几个二进制文件的段大小：

| 二进制 | `.text` | `.eh_frame` | `.eh_frame_hdr` | `.gcc_except_table` | 展开元数据 / `.text` |
| --- | --- | --- | --- | --- | --- |
| `libstdc++.so.6.0.33` | 1,198,110 | 212,232 | 41,060 | 36,350 | 24.2% |
| `g++-14` 驱动程序 | 425,326 | 67,448 | 14,052 | 1,195 | 19.4% |
| `perf`（用 C 编写） | 2,497,710 | 241,984 | 46,068 | — | 11.5% |

`perf` 是一个从不 throw 的 C 程序，却带着四分之一兆字节的 `.eh_frame`：正是它让 gdb、sanitizer、`pthread_cancel` 和基于 DWARF 的剖析器能够遍历它的栈帧。

## 3. 找到 FDE：`.eh_frame_hdr` 与 `_dl_find_object`

展开器对每一帧做的第一件事，是把 PC 映射到 FDE。线性扫描 `.eh_frame` 是行不通的，所以链接器会生成 `.eh_frame_hdr`：一个小头部加一张按函数起始地址排序的表，每个表项是两个 32 位偏移（起始位置、FDE 地址）。程序头 `PT_GNU_EH_FRAME` 指向它，因此运行时不需要段头表（可能已被剥离）也能找到它。在 `libstdc++` 中，`.eh_frame_hdr` 有 41,060 字节，按每项 8 字节算大约 5,100 个 FDE，二分查找约 13 步。

但在查找之前，展开器得先知道 PC 属于*哪个已加载对象*：可执行文件、`libc.so.6`、某个 `dlopen` 进来的插件，还是 JIT 生成的代码。多年来 libgcc 用 `dl_iterate_phdr` 完成这一步——这是 glibc 的一个回调式 API，会在加载器的锁保护下遍历已加载对象列表。结果是：每个线程、每次 throw 的每一帧，都要拿一次全局锁。

glibc 2.35（2022 年 2 月）新增了 `_dl_find_object(pc, &result)`，由 Florian Weimer 专门为展开器设计：它从一个无锁数据结构中返回对象的地址范围及其 `PT_GNU_EH_FRAME` 指针，这个结构由动态加载器在 `dlopen`/`dlclose` 时更新。libgcc 在 `unwind-dw2-fde-dip.c` 中的 `_Unwind_Find_FDE` 在可用时就会使用它；在这台机器上，`nm -D libgcc_s.so.1` 能看到对 `_dl_find_object@GLIBC_2.35` 的未定义引用。

不属于任何 ELF 对象的代码——LLVM、JavaScript 引擎或数据库查询编译器生成的 JIT 代码——必须用 `__register_frame` 显式注册自己的展开表。这些注册过去保存在一个由全局互斥锁保护的链表里。Thomas Neumann 的补丁（合入 GCC 13 的 libgcc）把它换成了使用乐观锁耦合（optimistic lock coupling）的 b-tree（`unwind-dw2-btree.h`）：读者通过校验版本计数器而不是写共享内存来保证一致性，因此并发地穿过已注册帧进行展开时不再争用。

## 4. 编译器生成了什么：landing pad 与 LSDA

展开表告诉展开器如何跨过一帧，却不说明异常经过时*这一帧想做什么*。那是 LSDA（GCC 把它放在 `.gcc_except_table`）和 **landing pad**（函数内部额外的代码路径）的职责。

下面是 GCC 为 `f` 生成的相关部分（汇编有删节）：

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

其中的机制：

- 函数被切分为若干**调用点区域**（call-site region）。每段可能抛异常的指令区间（在不加 `-fnon-call-exceptions` 的 C++ 中，只有函数调用）都有一个表项：起点、长度、landing pad、action。
- **landing pad** 在展开过程中、栈帧已恢复的状态下执行。这里它销毁 `s`，然后调用 `_Unwind_Resume` 继续展开到调用者；`catch` 的 landing pad 还会调用 `__cxa_begin_catch`，并根据类型选择子（type selector）分支。
- **action** 字段是 action 表的下标，action 表由（类型过滤器、下一个 action）对组成，类型过滤器指向一张 `std::type_info` 指针表；`0` 表示"只做清理"。
- 如果 PC 落在函数范围内，却**不在任何调用点表项中**，personality 例程会把它当作"不允许抛出"，调用 `std::terminate`。`noexcept` 函数就是这样在正常路径上不加任何指令也能拦住异常的。
- GCC 把 landing pad 移到 `.text.unlikely` 中的 `.cold` 克隆里，让热路径保持紧凑。

正常路径真的免费吗？确实没有执行任何指令，但优化器要付出代价：在 landing pad 中可见的值不能随意跨越可能抛异常的调用下沉或重排，内联决策也要考虑多出来的清理路径。对上面这个小函数，用 `-fno-exceptions` 编译后各段的变化如下：

| 段（字节） | 默认 | `-fno-exceptions` |
| --- | --- | --- |
| `.text` | 189 | 181 |
| `.text.unlikely` | 45 | 12 |
| `.gcc_except_table` | 22 | 0 |
| `.eh_frame` | 120 | 104 |

即使关闭了异常，`.eh_frame` 仍然存在，因为异步展开表与这个语言特性无关。

## 5. Itanium C++ ABI：两个阶段和一个 personality

Linux、各 BSD 和 macOS 遵循 Itanium C++ ABI 中的异常处理一章（这个名字是历史遗留）。它把工作分成两层：

- **第 I 层，与语言无关的展开器**（libgcc_s 或 LLVM libunwind 中的 `_Unwind_*` 函数）。它会读 `.eh_frame`、逐帧前进、装载寄存器上下文，但对 C++ 一无所知。
- **第 II 层，语言运行时**（libstdc++/libc++abi 中的 `__cxa_*`、Rust 标准库中的 `rust_eh_personality` 等）。它负责分配异常对象、匹配类型、运行处理器，并通过每个 CIE 中指定的 **personality 例程**与展开器对话。

一条 `throw expr;` 大致被编译成：

```cpp
void* obj = __cxa_allocate_exception(sizeof(T));   // header + object, on the heap
new (obj) T(expr);
__cxa_throw(obj, &typeid(T), dtor_of_T);           // never returns
```

`__cxa_allocate_exception` 会在对象前面预留一个 `__cxa_exception` 头部。头部内嵌一个 `_Unwind_Exception`，其中有 8 字节的 `exception_class`（GCC 的 C++ 为 `"GNUCC++\0"`），这样 personality 就能区分自家异常和外来异常——比如一个穿过 C++ 帧的 Rust panic。如果 `malloc` 失败，libstdc++ 会退回到启动时分配好的**紧急内存池**；从 GCC 13 起可以用 `GLIBCXX_TUNABLES=glibcxx.eh_pool.obj_count=N:glibcxx.eh_pool.obj_size=M` 调整或禁用它（也可以在构建时用 `--enable-libstdcxx-static-eh-pool` 固定下来）。

`__cxa_throw` 调用 `_Unwind_RaiseException`，后者执行两个阶段：

**阶段一：搜索。**从抛出点开始，展开器逐帧前进，*不修改任何状态*。对每个有 personality 的帧，它调用

```c
_Unwind_Reason_Code personality(int version, _Unwind_Action actions,
                                uint64_t exception_class,
                                struct _Unwind_Exception* exc,
                                struct _Unwind_Context* ctx);
```

并传入 `actions = _UA_SEARCH_PHASE`。C++ 的 personality（`__gxx_personality_v0`，位于 `eh_personality.cc`）解析 LSDA，找到该帧 PC 对应的调用点表项，沿 action 链把抛出的类型与每个 `catch` 子句比较，返回 `_URC_CONTINUE_UNWIND`（这里没有处理器）或 `_URC_HANDLER_FOUND`。这个阶段忽略所有清理。

**阶段二：清理。**如果找到了处理器，展开器带着 `_UA_CLEANUP_PHASE` 从抛出点重新开始。这次，对每个有 landing pad 的帧，personality 把异常指针和类型选择子放进约定的寄存器后返回 `_URC_INSTALL_CONTEXT`；展开器恢复该帧的寄存器并跳进 landing pad。清理型 landing pad 执行析构后调用 `_Unwind_Resume`，在下一帧重新进入阶段二。当展开器到达处理器所在的帧时会附加 `_UA_HANDLER_FRAME`，landing pad 调用 `__cxa_begin_catch`，执行 `catch` 体，最后调用 `__cxa_end_catch`——除非异常被重新抛出或被 `std::exception_ptr` 捕获，否则它会在这里销毁异常对象。

为什么要两个阶段，而不是一个？关键在于**没有处理器**时会发生什么。阶段一走到栈底，`_Unwind_RaiseException` 返回 `_URC_END_OF_STACK`；随后 `__cxa_throw` *在任何帧被展开之前*调用 `std::terminate`。C++ 标准规定这种情况下是否展开栈由实现决定，而 Itanium 的实现选择不展开——于是 core dump 中保留了抛出点的完整栈，包括所有局部变量。因此一个未捕获异常的 core 文件能准确告诉你它从哪里来——除非 `main` 被包在 `catch (...) { log; abort(); }` 里，那样会先把栈展开掉。

还有第三种模式：**强制展开**（`_Unwind_ForcedUnwind`），glibc 的 `pthread_cancel` 和 `pthread_exit` 用的就是它。它会执行清理型 landing pad，但不允许被处理器拦下。在 C++ 代码中，一个吞掉强制展开的 `catch (...)` 会触发 `FATAL: exception not rethrown` 并 abort；libstdc++ 暴露了 `abi::__forced_unwind` 类型，让代码可以显式捕获它并重新抛出。

## 6. 实验一："零开销"的代价

这个实验构造了一条由 `noinline` 函数组成的递归调用链。每一帧都有一个带非平凡析构函数的局部对象（析构时给一个 `thread_local volatile` 计数器加一），因此每一帧都有 landing pad。最内层要么返回错误码，要么抛出 `std::runtime_error`，由最外层捕获。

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

用 `g++ -O2 -std=c++20 -pthread` 构建，动态链接系统自带的 libstdc++ 和 libgcc_s。每格是单次调用耗时，取四次运行的区间：

| 深度（catch 以下的帧数） | 错误码，成功 | 错误码，失败 | 异常，不抛出 | 异常，抛出 |
| --- | --- | --- | --- | --- |
| 0 | 1.0–1.1 ns | 0.7–1.1 ns | 1.1–1.2 ns | 1.27–1.38 µs |
| 10 | 13.6–15.2 ns | 13.5–14.9 ns | 15.5–16.5 ns | 6.80–7.82 µs |
| 100 | 726–882 ns | 725–864 ns | 776–914 ns | 57.8–60.4 µs |

这些数字说明：

- **不抛出的路径确实基本一样。**不抛出时，异常版本和错误码版本只差几纳秒，这个差异落在代码布局带来的噪声之内。（从深度 10 到深度 100，两者的增长都不是线性的；可能的原因是 100 层递归超出了 CPU 返回栈缓冲区（return stack buffer）的容量，返回开始预测失败。这对两种写法的影响相同。）
- **一次 throw 有大约 1.3 µs 的固定开销**：分配、构造 `std::runtime_error`、两个阶段、begin/end catch 以及释放。
- **每多一帧大约多 0.55–0.6 µs**（约为 (58.5 − 1.3) / 100）。每一帧都会被访问两次（每个阶段一次），每次访问都要找 FDE、执行它的 CFI 程序、解析它的 LSDA；在阶段二还要恢复寄存器、跳进 landing pad、再经 `_Unwind_Resume` 重新进入展开器。

所以穿过十帧的一次 throw，比同样路径上的错误码返回贵约 450–500 倍（约 6.9 µs 对 14 ns）：成功时*什么都不花*，失败时*花很多*。

时间花在哪里？对单线程循环执行深度 10 的 throw 做 `perf record`，按共享对象汇总：

| 共享对象 | CPU 时间占比 |
| --- | --- |
| `libgcc_s.so.1`（展开器） | 73.8% |
| `libstdc++.so`（personality、`__cxa_*`） | 18.8% |
| `libc.so.6`（malloc/free、memcpy） | 5.1% |
| `ld-linux-x86-64.so.2`（`_dl_find_object`） | 2.0% |

系统自带的 libgcc_s 没有符号，为了看到函数名，我把同一个程序静态链接（`-static`），这样会带入有符号的 libgcc 展开器：

| 函数（静态构建） | 占比 |
| --- | --- |
| `read_encoded_value_with_base`（解码 `DW_EH_PE_*` 指针） | 19.2% + 5.5% |
| `execute_cfa_program_specialized`（执行 CFI 字节码） | 16.4% |
| `_Unwind_Find_FDE`（PC → FDE 查找） | 13.3% |
| `uw_update_context_1`（计算调用者的寄存器） | 9.8% |
| `uw_install_context_1`（跳入 landing pad） | 9.8% |
| `uw_frame_state_for` | 9.2% |
| `__gxx_personality_v0` | 4.9% |

四分之三的开销来自通用的 DWARF 机制，而不是任何 C++ 特有的东西。奇怪的是，静态链接的版本反而*更慢*（深度 10 的 throw 约 9.3 µs，动态链接约 6.9 µs）；它的 FDE 查找走的是另一条路径，我没有继续深究。

由这些数字可以得出一条经验法则：如果一个函数正常耗时 *T*，以概率 *p* 抛出，那么 throw 会让它的平均开销增加约 *p* × (1.3 µs + 0.55 µs × 深度)。当 *T* = 10 µs、深度 10、*p* = 1% 时，增加 69 ns，不到 1%：用异常没问题。当 *T* = 50 ns（热路径上的解析器、一次哈希表查找）时，同样 1% 的失败率会让平均开销翻倍还多。异常适用于*相对两次异常之间所做的工作量而言*很罕见的错误，而不适用于紧密循环里的"没找到"。

## 7. 实验二：throw 能在多核上扩展吗？

2022 年，Thomas Neumann 在 WG21 论文 P2544《C++ exceptions are becoming more and more problematic》中指出：在多核机器上，异常吞吐量会随线程数增加而崩溃。在 GCC 11.2 下，一个失败率为 1% 的负载随着线程增加急剧变慢，根本原因是展开器用一把全局互斥锁保护它的对象列表（`dl_iterate_phdr` 路径和 libgcc 自己的帧注册表）。论文还讨论了语言层面的替代方案，例如 Herb Sutter 提出的基于值的异常（P0709）。

后来的进展主要是实现层面的修复，而不是语言改动：glibc 的 `_dl_find_object` 把加载器锁从常见路径上去掉了，libgcc 的 b-tree 则去掉了已注册（JIT）帧上的锁。Neumann 在 2024 年 12 月的后续文章中，用 GCC 14.2 在双路 EPYC 上测量，发现异常密集的代码现在能随核数扩展。他也指出还有一个缺口：当时 LLVM 的 libunwind 在其 `DwarfFDECache` 中仍使用全局锁，所以纯 LLVM 工具链（clang + libc++ + libunwind）仍可能争用，而大多数 Linux 发行版上的 clang 使用 libgcc，不受影响。

我在这台 8 vCPU 机器上跑了一个小规模版本：每个线程穿过十帧 throw 100,000 次；作为对照，每个线程运行一段长度相近（约 4.4 µs）、不触碰任何共享内存的纯 ALU 循环。如果 throw 能完美扩展，每次操作的耗时就应该随线程数增加保持不变。

| 线程数 | throw，每次 µs（3 次运行） | ALU 对照，每次 µs |
| --- | --- | --- |
| 1 | 6.76–7.39 | 4.13–4.40 |
| 2 | 6.93–8.29 | 4.17–4.60 |
| 4 | 7.40–10.39 | 4.22–4.54 |
| 8 | 7.28–11.49 | 4.48–5.04 |

在第一个实验程序的另一次运行中，8 个线程每秒完成 106 万次 throw，单线程为 14.4 万次：8 个 vCPU 上吞吐量是单线程的 7.4 倍，每次 throw 的耗时从 6.96 µs 变为 7.56 µs。方差比 ALU 对照大（throw 路径会分配内存、触碰多得多的缓存行，而且这台机器是共享的），但没有出现崩溃式下降。在 glibc 2.35+ 加 GCC 12+ 的 libgcc 上，普通程序的全局锁问题已经消失了。

我这个实验的第一版错得很有启发性：它在析构函数里用了一个所有线程共享的普通 `static volatile int` 计数器。8 线程时 throw 的耗时从约 6.8 µs 涨到 15–18.5 µs，看起来完全像是"展开器还有锁"。`perf` 显示 32% 的时间耗在 libgcc_s 中一条通过指针加载的指令上——加载的是间接槽位 `DW.ref.__gxx_personality_v0`，它位于可执行文件的数据段里，正好挨着我的计数器。每次析构都写计数器，每一帧的展开都从同一条缓存行读 personality 槽位，这条缓存行就在各个核之间来回弹跳。把计数器改成 `thread_local` 就解决了。在把异常扩展性问题归咎于运行时之前，先检查你自己的清理代码里有没有伪共享（false sharing）。

## 8. Rust panic：同一套机制，不同的用法

在默认的 `panic = "unwind"` 策略下，Rust 的 `panic!` 用的正是 Itanium 这一套机制：编译器生成 `.eh_frame` 和 LSDA，`Drop` 实现变成清理型 landing pad，标准库的 `rust_eh_personality` 是 personality 例程，逐帧前进由 libgcc_s（某些目标上是 LLVM libunwind）完成。Rust 的异常对象带有自己的 `exception_class`，因此 C++ 的 personality 会把它视为外来异常。

区别在于策略：

- **panic 不是用来处理错误的。**可恢复的错误用 `Result<T, E>` 和 `?`；panic 意味着 bug 或不变量被破坏。`std::panic::catch_unwind` 是为隔离边界准备的——线程池、插件宿主、FFI——并且要求闭包满足 `UnwindSafe`，这个标记 trait 会在 panic 之后可能观察到"改了一半"的共享可变状态时提醒你。
- **`Cargo.toml` 中的 `panic = "abort"`** 会去掉 landing pad 和 LSDA：panic 打印消息后调用 `abort()`。二进制更小，有时更快，`catch_unwind` 失效，panic 时也不会执行 `Drop`。许多嵌入式项目和部分服务端项目选择这样做。
- **panic hook 最先运行**，它打印消息，并在设置了 `RUST_BACKTRACE` 时用同一套表采集回溯——这往往是生产环境中一次 panic 最昂贵的部分。
- **FFI 边界。**过去，通过 `extern "C"` 函数从 Rust 展开到 C（或反过来）是未定义行为。Rust 1.71 增加了 `"C-unwind"` ABI，用于允许跨边界展开的函数；从 Rust 1.81 起，试图逃出 `extern "C"` 函数的 panic 会直接让进程 abort。

我用 `rustc -C opt-level=3` 测量了实验一的 Rust 版本：一条 `#[inline(never)]` 函数链，每帧持有一个实现了 `Drop` 的值，对比返回 `Err` 与 panic 后被 `catch_unwind` 捕获。panic hook 被替换成空闭包，以免把打印也算进去。

| 深度 | `Result::Err` 沿链返回 | `panic!` + `catch_unwind` |
| --- | --- | --- |
| 0 | 4.5–5.5 ns | 1.82–1.97 µs |
| 10 | 47.6–50.6 ns | 5.98–6.72 µs |
| 100 | 436–1,047 ns（多次运行间呈双峰） | 42.7–45.2 µs |

形状与 C++ 一致：约 1.9 µs 的固定开销（调用 hook、把载荷装箱成 `Box<dyn Any + Send>`、两个阶段），外加每帧约 0.4 µs。每帧开销与 C++ 在同一量级，因为是同一份 libgcc 代码在做同样的表解释。

## 9. Go：没有展开表的 panic、recover 与 defer

Go 的 panic 完全不使用 `.eh_frame`。运行时拥有自己的（可移动、可增长的）栈，通过链接器写进每个二进制的 **pclntab** 表知道每一帧的大小；它的调用约定也不会跨调用把值保存在被调用者保存寄存器里，所以跨过一帧比执行一段 CFI 程序简单得多。

Go 中的一次 `panic`：

1. 在 goroutine 上创建一条 `_panic` 记录，开始执行当前函数的延迟调用，然后逐帧执行调用者的延迟调用；
2. 如果某个延迟函数调用了 `recover()`，panic 被标记为已恢复；当这个延迟调用返回后，运行时让执行继续，就像注册这个 defer 的函数正常返回了一样（命名返回值保持当时的值）；
3. 如果没有延迟调用恢复它，运行时打印 panic 值和发生 panic 的 goroutine 的栈（设置 `GOTRACEBACK=all` 时打印所有 goroutine），并以状态码 2 退出。

defer 本身过去是由堆上或栈上分配的记录组成的链表，这让 `defer` 开销明显。Go 1.14 引入了 **open-coded defer**（设计文档 34481）：对 defer 不超过八个、且没有在循环里使用 defer 的函数，编译器会在每个返回点内联展开延迟调用，并用一个位掩码记录哪些 defer 处于激活状态。于是正常返回几乎不花钱。代价落在 panic 上：运行时必须为每一帧扫描函数元数据（`funcdata`）来找到这些 open-coded defer，这也是 panic 比返回慢的原因之一。

在 Go 1.27.3 中做同样的实验，每一帧都有一个给计数器加一的 `defer`：

| 深度 | 沿链返回 `error` | `panic` + `recover` |
| --- | --- | --- |
| 0 | 2.3–3.0 ns | 189–206 ns |
| 10 | 22.5–25.0 ns | 641–882 ns |
| 100 | 265–848 ns（多次运行间呈双峰） | 4.59–5.71 µs |

Go 的固定开销约 0.2 µs，每帧约 45–55 ns——每帧比 C++ 和 Rust 的 DWARF 展开便宜大约十倍，因为运行时遍历的是自己紧凑的表，而且不需要重建被调用者保存寄存器。但它仍然比返回 `error` 昂贵得多——在这几次运行中，深度 10 时是 26 到 39 倍——这与 Go 的官方建议一致：panic 用于程序员错误和真正的异常情况，凡是可预期的情况都用 `error` 值。在 worker goroutine 顶部放一个 `recover`，就是 Go 版的"在隔离边界上 `catch_unwind`"；`net/http` 对每个请求都这样做。

Go 还在 amd64 和 arm64 上保留了**帧指针**（amd64 从 Go 1.7 起），所以外部剖析器能廉价地遍历 Go 的栈；从 Go 1.21 起，执行追踪器（execution tracer）也改用帧指针展开、而不是基于 pclntab 的展开器，以降低开销。

## 10. 其他平台与 JVM

同一个问题被用不同的取舍解决过好几次：

- **Windows x64** 同样是表驱动的：每个非叶子函数在 `.pdata` 中都有一个 `RUNTIME_FUNCTION` 表项，指向 `.xdata` 中的 `UNWIND_INFO`，后者用一小组固定的操作描述序言，因此比通用的 DWARF CFI 更容易解释。C++ 异常建立在 SEH 之上；MSVC 把抛出的对象留在栈上，并把 `catch` 块作为 **funclet** 在栈顶执行，直到 `catch` 结束后才真正弹出原来的栈帧——每次 throw 都不需要堆分配，但占用的栈更多。
- **32 位 ARM** 使用 EHABI（`.ARM.exidx`/`.ARM.extab`，每个函数往往只有几个字节）；AArch64 又回到了 `.eh_frame`。**macOS** 对大多数函数使用 compact unwind（`__unwind_info`），其余函数退回 DWARF。
- **JVM** 不会为 Java 代码解释本地展开表。每个方法的 `Code` 属性里都有一张 `exception_table`，表项为（start_pc, end_pc, handler_pc, catch_type）（JVMS §4.7.3），思路与 LSDA 的调用点表相同。Java 异常的主要开销通常是 **`fillInStackTrace`**，它在异常*被构造*时记录整个调用栈。你可以用 `Throwable(String, Throwable, boolean, boolean writableStackTrace)` 构造函数创建廉价的控制流异常；而 HotSpot 默认开启的 `-XX:+OmitStackTraceInFastThrow` 会把频繁抛出的隐式异常（例如 `NullPointerException`）替换为一个预先分配、不带调用栈的实例——如果日志里出现没有调用栈的 NPE，就用 `-XX:-OmitStackTraceInFastThrow` 运行来找回它。

## 11. 给观察者用的栈展开：剖析器、帧指针、ORC 与 SFrame

剖析器、调试器、崩溃上报工具和 `backtrace()` 也要遍历栈，而且常常是在信号处理函数或内核里进行，这时遍历必须够快、不能分配内存，在内核中还不能在中断上下文里把用户页换入。

可选方案：

- **帧指针。**每个序言执行 `push rbp; mov rbp, rsp`，把栈变成一个链表。遍历它每帧只需几次加载，在任何上下文都能工作。代价是少一个通用寄存器，每次调用多两条指令；多年来编译器在 `-O2` 下默认 `-fomit-frame-pointer`。Fedora 38（2023 年）和 Ubuntu 24.04 LTS 用 `-fno-omit-frame-pointer` 重新构建了整个发行版，让系统级剖析开箱即用，并接受了一点代价：Canonical 估计在 64 位架构上大多数情况为 1–2%，并对 Python 解释器继续省略帧指针；Fedora 的提案则给出了用 GCC 编译内核慢 2.4%、CPython 基准跑分上 1–10% 的数据。Brendan Gregg 的《The Return of the Frame Pointers》（2024）总结了这场争论。
- **DWARF 栈拷贝。**`perf record --call-graph dwarf` 会为每个事件把一段用户栈（默认 8 KiB）和寄存器拷进记录文件，之后在 `perf report` 阶段用 libdw 或 libunwind 展开这份拷贝。它对没有帧指针的二进制也有效，但很重。
- **ORC** 是 Linux 内核在 x86-64 上自己的展开器（从 Linux 4.14 起）：`objtool` 在构建时生成简单的逐指令表（CFA 基址寄存器与偏移、上一个 `rbp` 的位置），因此内核可以不带帧指针构建，同时仍有可靠的调用栈。
- **SFrame**（"Simple Frame"）是 GNU 工具链的一种格式，把 ORC 的思路带到用户态：只记录恢复 CFA、帧指针和返回地址所需的最少信息，表格紧凑、解析快。汇编器可以用 `--gsframe` 生成它（binutils 2.41 起为第 2 版，binutils 2.46 为第 3 版）。内核的延迟式用户态展开基础设施——它会等到任务返回用户态时再展开，这样才能安全地把 `.sframe` 段换入内存——从 2025 年开始开发；到 2026 年，面向 perf 的基于 SFrame 的用户态展开器仍在内核邮件列表上迭代。在发行 `.sframe` 段的发行版上，它有望在不使用帧指针的情况下，提供和帧指针一样便宜的剖析。

**实验三**在这台机器上对比了前两种方案。同一个异常循环以 999 Hz 剖析，一次用 `--call-graph fp`（二进制用 `-fno-omit-frame-pointer` 构建），一次用 `--call-graph dwarf`：

| 模式 | 记录的栈事件数 | `perf.data` 大小 | 每个事件的字节数 |
| --- | --- | --- | --- |
| `--call-graph fp` | 698 | 81,077 | ~116 |
| `--call-graph dwarf` | 716 | 6,069,005 | ~8,476 |

在事件数相同的情况下，DWARF 模式写出的数据多了 75 倍，因为每个事件都带着一份 8 KiB 的用户栈拷贝。在生产环境的采集频率下、跨许多 CPU，这会变成每分钟数 GB 的数据，并在内核的拷贝路径上产生可观的开销——这就是持续剖析器更喜欢帧指针，或者喜欢在内核中直接解释 `.eh_frame`、无需拷贝栈的 eBPF 展开器的现实原因。DWARF 模式还会截断比拷贝更深的栈，而帧指针模式会在任何没带帧指针构建的库里丢帧——这正是发行版要把所有东西重新构建一遍的原因。

## 12. 生产环境的坑与检查清单

生产环境中的大多数栈展开 bug，都来自破坏了展开器假设的代码。

- **保留 `.eh_frame` 和 `PT_GNU_EH_FRAME`。**把它们删掉的体积优化流程会让异常直接调用 `std::terminate`，让 `pthread_cancel` 的清理无法执行，并让剖析器失效。
- **位于异常路径上的 C 代码需要 `-fexceptions`。**当 C++ 从一个由 C 调用的回调中抛出时（带 C++ 比较器的 `qsort`、基于回调的解析器），C 的栈帧有 CFI 却没有 landing pad；它们持有的资源会泄漏，`__attribute__((cleanup))` 也只有在用 `-fexceptions` 编译时才会执行。同理，用 `-fno-exceptions` 构建的代码会悄无声息地跳过自己的析构函数。
- **`catch (...)` 与线程取消。**在 glibc 上，吞掉 `pthread_cancel`/`pthread_exit` 强制展开的 `catch (...)` 会以 "exception not rethrown" abort；应当捕获 `abi::__forced_unwind` 并重新抛出。
- **跨 `extern "C"` 展开时要明确声明。**在 Rust 中有意识地使用 `extern "C-unwind"`；在 C++ 中，把被 C 调用的回调标为 `noexcept`，并在那里把异常转换为错误码。
- **信号处理函数里的 `backtrace()`。**它建立在 libgcc 之上，而 libgcc 在首次使用时才加载，可能调用 `malloc`；应在启动时先调用一次，并在崩溃处理函数中使用 `backtrace_symbols_fd`。
- **JIT 代码必须注册自己的帧**，使用 `__register_frame`（或 JIT 框架提供的等价接口），并在释放时注销；也不要 `dlclose` 一个可能有其他线程正在穿过其栈帧或使用其 personality 进行展开的库。
- **关注 throw 的频率。**统计 throw 次数（`bpftrace -e 'uprobe:/lib/x86_64-linux-gnu/libstdc++.so.6:__cxa_throw { @[ustack] = count(); }'`），把热路径上可预期的失败改成返回值（`std::expected`、`Result`、`error`）。
- **让未捕获的异常保持未捕获。**一个在顶层记录日志后退出的 `catch (...)`，会毁掉 `std::terminate` 本可以保留在 core 文件里的调用栈。
- **明确选择剖析策略**：全部开启帧指针、DWARF 栈拷贝，或者 eBPF/SFrame 展开器。混搭的配置会产生截断的调用栈，看起来就像应用自己的 bug。

## 总结

- 栈展开为 throw 与处理器之间的每一帧恢复栈指针和被调用者保存寄存器，并沿途执行清理。表驱动方案把逐指令的恢复规则放在 `.eh_frame` 中（CIE 和 FDE，其中的 CFI 字节码以 CFA 为基准），把逐调用点的动作放在 LSDA 中，因此正常路径不执行任何额外指令。
- PC 到 FDE 的查找经由 `.eh_frame_hdr`；找到所属的已加载对象过去要通过 `dl_iterate_phdr` 拿全局锁，现在使用 glibc 2.35 的无锁 `_dl_find_object`，JIT 帧则从 GCC 13 起放在无锁 b-tree 中。
- Itanium ABI 分两个阶段抛出——先由 personality 例程做只读搜索，再沿 landing pad 做清理——如果没有处理器，会在展开任何帧之前调用 `std::terminate`，从而在 core dump 中保留抛出点。
- 本文测得：不抛出时与错误码开销相同，而一次 C++ throw 约 1.3 µs 加每帧 0.55–0.6 µs（穿过十帧时约为错误码返回的 450–500 倍），其中四分之三是 libgcc 中通用的 DWARF 解码。throw 能扩展到 8 个线程；我遇到的唯一争用，是自己析构函数里的伪共享。
- Rust panic 共享同一套机制（约 1.9 µs 加每帧 0.4 µs），是为 bug 准备的；Go 由运行时驱动的 panic 每帧便宜约十倍，但在浅层调用时仍比返回 `error` 贵几十倍。
- 对剖析器而言，Fedora 和 Ubuntu 重新启用了帧指针；在我的实验中，DWARF 栈拷贝每个事件写出的数据多 75 倍；ORC 服务于内核，SFrame 则希望把同样的思路带到用户态。

## 参考资料

- [Itanium C++ ABI: Exception Handling](https://itanium-cxx-abi.github.io/cxx-abi/abi-eh.html) —— 两阶段模型、`_Unwind_*` API、personality 例程约定以及 `__cxa_*` 运行时
- DWARF Standards Committee，[DWARF Debugging Information Format Version 5](https://dwarfstd.org/doc/DWARF5.pdf)，§6.4 Call Frame Information
- Linux Foundation，[LSB Core: Exception Frames (.eh_frame, .eh_frame_hdr)](https://refspecs.linuxfoundation.org/LSB_5.0.0/LSB-Core-generic/LSB-Core-generic/ehframechpt.html)
- GCC 源码：[libgcc/unwind-dw2-fde-dip.c](https://github.com/gcc-mirror/gcc/blob/master/libgcc/unwind-dw2-fde-dip.c)（`_Unwind_Find_FDE`、`_dl_find_object` 路径）、[libgcc/unwind-dw2-btree.h](https://github.com/gcc-mirror/gcc/blob/master/libgcc/unwind-dw2-btree.h)（无锁的已注册帧）、[libsupc++/eh_personality.cc](https://github.com/gcc-mirror/gcc/blob/master/libstdc%2B%2B-v3/libsupc%2B%2B/eh_personality.cc)、[libsupc++/eh_alloc.cc](https://github.com/gcc-mirror/gcc/blob/master/libstdc%2B%2B-v3/libsupc%2B%2B/eh_alloc.cc)（紧急内存池与 `GLIBCXX_TUNABLES`）
- Jonathan Wakely，[libstdc++: Allow emergency EH alloc pool size to be tuned (PR68606)](https://www.mail-archive.com/gcc-patches@gcc.gnu.org/msg292731.html)
- Florian Weimer，[libgcc: Fix _Unwind_Find_FDE for missing unwind data with glibc 2.35](https://patchwork.sourceware.org/project/gcc/patch/877dap2h51.fsf@oldenburg.str.redhat.com/)；GNU C Library 手册，[Dynamic Linker Introspection](https://www.gnu.org/software/libc/manual/html_node/Dynamic-Linker-Introspection.html)（`_dl_find_object`）
- Thomas Neumann，[P2544R0: C++ exceptions are becoming more and more problematic](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2022/p2544r0.html)，2022；[C++ exception performance three years later](https://databasearchitects.blogspot.com/2024/12/c-exception-performance-three-years.html)，2024
- Herb Sutter，[P0709R4: Zero-overhead deterministic exceptions: Throwing values](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0709r4.pdf)
- Fangrui Song（MaskRay），[Stack unwinding](https://maskray.me/blog/2020-11-08-stack-unwinding)
- [LLVM libunwind](https://github.com/llvm/llvm-project/tree/main/libunwind)
- Rust：[std::panic::catch_unwind](https://doc.rust-lang.org/std/panic/fn.catch_unwind.html)、[Announcing Rust 1.71.0](https://blog.rust-lang.org/2023/07/13/Rust-1.71.0.html)（`C-unwind`）、[Announcing Rust 1.81.0](https://blog.rust-lang.org/2024/09/05/Rust-1.81.0.html)（`extern "C"` 中未捕获的 panic 会 abort）
- Go：[src/runtime/panic.go](https://github.com/golang/go/blob/master/src/runtime/panic.go)；Dan Scales、Keith Randall、Austin Clements，[Proposal: Low-cost defers through inline code (34481)](https://github.com/golang/proposal/blob/master/design/34481-opencoded-defers.md)
- Microsoft，[x64 exception handling](https://learn.microsoft.com/en-us/cpp/build/exception-handling-x64)
- Oracle，[JVM Specification, Chapter 4: The class File Format](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-4.html)（§4.7.3 `Code` 属性、`exception_table`）；[java.lang.Throwable](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Throwable.html)
- Linux man-pages，[backtrace(3)](https://man7.org/linux/man-pages/man3/backtrace.3.html)
- Linux 内核文档，[ORC unwinder](https://docs.kernel.org/arch/x86/orc-unwinder.html)；GNU Binutils，[The SFrame Format](https://sourceware.org/binutils/docs/sframe-spec.html)；LWN，[SFrame-based stack unwinding for the kernel](https://lwn.net/Articles/1029189/)
- Fedora，[Changes/fno-omit-frame-pointer](https://fedoraproject.org/wiki/Changes/fno-omit-frame-pointer)；Canonical，[Performance engineering on Ubuntu leaps forward with frame pointers by default in Ubuntu 24.04 LTS](https://ubuntu.com/blog/ubuntu-performance-engineering-with-frame-pointers-by-default)；Brendan Gregg，[The Return of the Frame Pointers](https://www.brendangregg.com/blog/2024-03-17/the-return-of-the-frame-pointers.html)
