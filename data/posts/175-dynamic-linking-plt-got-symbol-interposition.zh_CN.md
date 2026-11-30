---
title: "动态链接到底如何工作：ELF 重定位、PLT/GOT、延迟绑定、符号插入与 RELRO"
tag: performance
description: 从 execve 到 main 之间 Linux 动态加载器做了什么；PLT 与 GOT 如何把一个未知地址变成一次间接跳转；延迟绑定与 BIND_NOW 有何区别；为什么共享库调用自己的函数也要走 PLT（ELF 符号插入）；-fvisibility=hidden、-fno-semantic-interposition 与 -Bsymbolic 如何消除这笔开销；复制重定位、符号版本、IFUNC、DT_RELR 与 dlopen 作用域分别做什么；RELRO 如何加固 GOT，xz 后门又是如何利用它的；以及一组在 x86-64、GCC 14、glibc 2.41 上可复现的实验
date: "2026-11-30T11:40:00.000Z"
---

## 目标

在一台典型的 Linux 机器上，每个 C、C++、Rust 或 Python 程序都在运行不属于它自己文件的代码。`printf` 在 `libc.so.6` 里，OpenSSL 在 `libcrypto.so.3` 里，而程序要等内核按 ASLR 选好的地址把它们映射进来之后，才知道它们在哪儿。必须有某个东西把可执行文件里的 `call printf` 连接到内存中真正的 `printf`，而且不能改写程序的代码页——这些页在所有映射同一文件的进程之间是共享的。

这个东西就是动态加载器（`ld.so`）。它用到的数据结构——重定位、全局偏移表（GOT）和过程链接表（PLT）——能解释相当多真实的工程问题：

- 为什么共享库调用自己的非 static 函数也要经过一次间接跳转，以及为什么 CPython 改一个编译选项就快了最多 30%；
- 为什么 `LD_PRELOAD` 能替换一个不是你构建的二进制里的 `malloc`；
- 为什么升级一个改变了导出数组大小的库，会在应用重新链接之前悄悄算出错误结果；
- 为什么在新发行版上构建的二进制在旧发行版上报 `GLIBC_2.34 not found`；
- 为什么 `-Wl,-z,relro,-z,now` 是标准加固选项，以及 2024 年的 xz 后门为何依然能改写 `sshd` 的一个 GOT 表项。

本文会讲到：

1. 从 `execve` 到 `main` 之间发生了什么。
2. 重定位与 GOT：位置无关代码如何访问它无法直接寻址的数据。
3. PLT 与延迟绑定，在反汇编里一步步看。
4. 符号查找、全局作用域与 ELF 符号插入。
5. 消除“插入税”：可见性、`-fno-semantic-interposition`、`-Bsymbolic`、`-fno-plt`。
6. 复制重定位，以及为什么导出数据是 ABI 隐患。
7. 符号版本、IFUNC 与 glibc-hwcaps。
8. 启动开销：相对重定位、`DT_RELR`、prelink、静态链接。
9. `dlopen`、`RTLD_LOCAL`/`RTLD_GLOBAL` 与 `RTLD_DEEPBIND`。
10. RELRO、`BIND_NOW` 与 xz 后门。
11. 权衡与检查清单。

下文所有输出都来自同一台 x86-64 Linux 机器：GCC 14.2.0、GNU ld 2.44、glibc 2.41（Debian 13）。在其他系统上，地址、重定位数量和耗时会不同，但机制不会变。

## 1. 从 execve 到 main

当内核执行一个带 `PT_INTERP` 程序头的 ELF 文件时，它并不直接跳到程序入口。它映射程序本身，再映射 `PT_INTERP` 指定的解释器（在 x86-64 glibc 系统上是 `/lib64/ld-linux-x86-64.so.2`），然后启动解释器。我们的小程序里可以看到这个头：

```text
$ readelf -lW app | grep -A1 INTERP
  INTERP   0x000394 0x0000000000000394 0x0000000000000394 0x00001c 0x00001c R 0x1
      [Requesting program interpreter: /lib64/ld-linux-x86-64.so.2]
```

随后加载器会：

1. **加载依赖。** 读取程序动态段里的 `DT_NEEDED` 项，并按广度优先读取每个已加载库的 `DT_NEEDED`。每个名字按如下顺序查找：`DT_RPATH`（仅当没有 `DT_RUNPATH` 时）、`LD_LIBRARY_PATH`（在安全执行模式下被忽略，例如 set-user-ID 程序）、`DT_RUNPATH`（只作用于该对象的直接依赖）、`/etc/ld.so.cache`，最后是默认目录。
2. **构建 link map**，即按加载顺序排列的已加载对象列表。这个顺序就是默认的符号查找作用域。
3. **对每个对象应用重定位**，先处理依赖，把链接时未知的地址填进去。
4. **应用 RELRO**：把每个对象中只在重定位期间需要可写的部分重新保护为只读。
5. **运行初始化函数**（`DT_INIT`、`DT_INIT_ARRAY`、C++ 静态构造函数），依赖先于依赖它的对象，然后跳到程序入口，最终调用 `main`。

```c
/* foo.c -> libfoo.so */
int counter = 0;
int helper(int x) { return x * 2; }
int foo(int x) { counter++; return helper(x) + 1; }

/* main.c -> app */
#include <stdio.h>
extern int counter;
int foo(int);
int main(void) {
    int r = foo(20);
    printf("foo(20)=%d counter=%d\n", r, counter);
    return 0;
}
```

```bash
gcc -O2 -fPIC -shared -o libfoo.so foo.c
gcc -O2 -o app main.c -L. -lfoo -Wl,-rpath,'$ORIGIN'
```

```text
$ readelf -d app | grep -E 'NEEDED|RUNPATH|FLAGS'
 0x0000000000000001 (NEEDED)             Shared library: [libfoo.so]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
 0x000000000000001d (RUNPATH)            Library runpath: [$ORIGIN]
 0x000000006ffffffb (FLAGS_1)            Flags: PIE
```

`$ORIGIN` 会展开为该对象所在的目录，可重定位的应用包正是靠它在不设置 `LD_LIBRARY_PATH` 的情况下找到自带的私有库。

## 2. 重定位与 GOT

共享库中的代码，以及位置无关可执行文件（PIE，目前大多数发行版的默认）中的代码，必须在任意加载地址下都能工作。在 x86-64 上，它用 RIP 相对寻址访问自己的代码和数据，因为同一对象内两部分之间的距离在链接时就固定了。它无法知道的是*另一个*对象中符号的地址，以及它自己导出、但可能被替换的符号的地址（第 4 节）。

解决办法是加一层间接。链接器在 **全局偏移表（GOT）**——对象内部的一块数据区——中为每个这样的符号预留一个指针大小的槽位，代码用 RIP 相对加载从槽位里取地址。加载器在启动时处理一条 **动态重定位** 来填写这个槽位。代码页保持只读、可共享；只有每个进程私有的 GOT 页会被写入。

我们这个库里的重定位：

```text
$ readelf -rW libfoo.so
Relocation section '.rela.dyn' at offset 0x3b8 contains 8 entries:
    Offset             Info             Type               Symbol's Value  Symbol's Name + Addend
0000000000003e30  0000000000000008 R_X86_64_RELATIVE                         1100
...
0000000000003fd0  0000000700000006 R_X86_64_GLOB_DAT      0000000000004014 counter + 0
...
Relocation section '.rela.plt' at offset 0x478 contains 1 entry:
0000000000004000  0000000600000007 R_X86_64_JUMP_SLOT     0000000000001110 helper + 0
```

真实二进制中最常见的三种类型：

| 类型 | 含义 | 需要符号查找吗？ |
| --- | --- | --- |
| `R_X86_64_RELATIVE` | “把加载基址加到这个值上。”用于对象内部的指针（虚表、函数指针表、字符串表）。 | 不需要 |
| `R_X86_64_GLOB_DAT` | “把符号 S 的地址写进这个 GOT 槽位。”用于数据和被取地址的函数。 | 需要 |
| `R_X86_64_JUMP_SLOT` | “把函数 S 的地址写进这个 PLT 对应的 GOT 槽位。”可以推迟（延迟绑定）。 | 需要 |

`foo` 中递增 `counter` 的代码，就是经由 `GLOB_DAT` 重定位指向的 `0x3fd0` 处 GOT 槽位完成的：

```text
0000000000001120 <foo>:
    1120:  sub    $0x8,%rsp
    1124:  mov    0x2ea5(%rip),%rax        # 3fd0 <counter-0x44>   load &counter from the GOT
    112b:  addl   $0x1,(%rax)                                      counter++
    112e:  call   1030 <helper@plt>                                call own function via PLT
    1133:  add    $0x8,%rsp
    1137:  add    $0x1,%eax
    113a:  ret
```

注意最后那次调用：`helper` 就定义在同一个文件里、`foo` 上面三行，却仍然通过 PLT 调用。第 4 节会解释原因。

## 3. PLT 与延迟绑定

函数调用其实也可以直接走 GOT（`call *slot(%rip)`），但传统的 System V 设计为每个函数加了一小段桩代码，即 **过程链接表（PLT）** 表项，这样调用点可以保持为普通的直接 `call`，解析也可以推迟到第一次调用时。我们可执行文件中的 x86-64 桩代码：

```text
0000000000001020 <printf@plt-0x10>:                  PLT0
    1020:  push   0x2fca(%rip)        # 3ff0 <_GLOBAL_OFFSET_TABLE_+0x8>    GOT[1]: link_map of this object
    1026:  jmp    *0x2fcc(%rip)       # 3ff8 <_GLOBAL_OFFSET_TABLE_+0x10>   GOT[2]: resolver in ld.so

0000000000001040 <foo@plt>:
    1040:  jmp    *0x2fc2(%rip)       # 4008 <foo@Base>                     GOT slot for foo
    1046:  push   $0x1                                                      index of foo's JUMP_SLOT relocation
    104b:  jmp    1020 <_init+0x20>                                         go to PLT0
```

在延迟绑定下（glibc 的默认行为，除非对象本身或环境变量另有要求）：

1. 加载时，加载器**不**查找 `foo`，只把 `0x4008` 处的槽位调整为指回 `foo@plt+6`，也就是那条 `push`。
2. 第一次 `call foo@plt` 通过槽位跳转，落到 `push $0x1`，再跳到 PLT0；PLT0 压入该对象的 `link_map`，跳到 `_dl_runtime_resolve`。
3. 解析器用这个下标找到 `.rela.plt` 中的第 1 条重定位，在符号作用域中查找 `foo`，**把真实地址写进 GOT 槽位**，然后跳到 `foo`。
4. 之后的每次调用都只执行一次经由已填好槽位的间接 `jmp`。

这个过程可以直接观察到。`LD_DEBUG=bindings` 会打印每一次符号绑定，程序在第一次调用前后各向 stderr 写一行：

```c
int foo(int);
int main(void) {
    write(2, "main: before first foo()\n", 25);
    int r = foo(1);
    write(2, "main: after first foo()\n", 24);
    foo(2);
    return r == 3 ? 0 : 1;
}
```

```text
$ LD_DEBUG=bindings ./lazy                      # lazy binding (default)
binding file ./lazy [0] to /lib/x86_64-linux-gnu/libc.so.6 [0]: normal symbol `write' [GLIBC_2.2.5]
main: before first foo()
binding file ./lazy [0] to ./libfoo.so [0]: normal symbol `foo'
binding file ./libfoo.so [0] to ./libfoo.so [0]: normal symbol `helper'
main: after first foo()

$ LD_BIND_NOW=1 LD_DEBUG=bindings ./lazy        # resolve everything before main
binding file ./libfoo.so [0] to ./libfoo.so [0]: normal symbol `helper'
binding file ./lazy [0] to /lib/x86_64-linux-gnu/libc.so.6 [0]: normal symbol `write' [GLIBC_2.2.5]
binding file ./lazy [0] to ./libfoo.so [0]: normal symbol `foo'
main: before first foo()
main: after first foo()
```

延迟模式下，`foo` 和 `helper` 在 `main` 执行到一半、第一次被调用时才绑定；第二次 `foo(2)` 没有任何输出，因为槽位已经填好了。设置 `LD_BIND_NOW=1`，或者对象用 `-Wl,-z,now` 链接（会在动态段中设置 `DF_BIND_NOW` / `DF_1_NOW`）时，所有绑定都在 `main` 之前完成。

延迟绑定的取舍：

- **支持它的理由：** 链接了大型库但只用到其中一小部分的程序，只为自己用到的部分付费。在启动时间主要花在大型 C++ 库符号查找上的年代，这一点更重要。
- **反对它的理由：** 每个函数的第一次调用都要绕道解析器，延迟变得不那么可预测；缺失的符号要到真正调用时才报错（可能在运行数小时之后），而不是在启动时；而且 PLT 对应的 GOT 必须在进程整个生命周期内保持可写，这正是攻击者想要的（第 10 节）。

## 4. 符号查找与 ELF 符号插入

加载器解析 `foo` 时，并不是去“链接时提供 `foo` 的那个库”里找。它遍历 **全局作用域**：先是可执行文件，然后是按加载顺序排列的依赖（任何 `LD_PRELOAD` 对象都插在可执行文件之后），取找到的**第一个**定义。每个对象的 `DT_GNU_HASH` 表前面有一个 Bloom 过滤器，让加载器不用翻符号表就能排除大多数对象，这也是 GNU hash 在查找速度上取代最初 SysV `DT_HASH` 的原因。

“第一个定义获胜”就是 ELF 的 **符号插入（symbol interposition）** 规则，而且是有意为之。正是它让下面这些成为可能：

- `LD_PRELOAD=libjemalloc.so ./server` 在所有地方替换 `malloc`，包括 libc 内部经由 PLT 调用它的地方。
- 性能分析器、sanitizer 的运行时库以及 `fakeroot` 这类工具包装 libc 函数。
- 可执行文件可以通过定义同名函数来覆盖库的默认实现。

一个最小的 `malloc` 计数器，用 `dlsym(RTLD_NEXT, ...)` 转发到查找顺序中的下一个定义：

```c
#define _GNU_SOURCE
#include <dlfcn.h>
#include <stddef.h>
#include <stdio.h>
#include <unistd.h>

static size_t calls;
static void *(*real_malloc)(size_t);

void *malloc(size_t n) {
    if (!real_malloc) real_malloc = (void *(*)(size_t))dlsym(RTLD_NEXT, "malloc");
    calls++;
    return real_malloc(n);
}

__attribute__((destructor)) static void report(void) {
    char buf[64];
    int len = snprintf(buf, sizeof buf, "malloc calls: %zu\n", calls);
    write(2, buf, len);
}
```

```text
$ LD_PRELOAD=./libcountmalloc.so git --version > /dev/null
malloc calls: 68
$ LD_PRELOAD=./libcountmalloc.so python3 -c pass
malloc calls: 2283
```

（生产级的插入库还要处理 `dlsym` 自身分配内存、启动早期的 `calloc` 以及线程安全等问题。这里只想说明查找顺序。）

出于安全考虑，`ld.so` 在安全执行模式下会忽略含斜杠的 `LD_PRELOAD` 项，并且只从标准目录预加载设置了 set-user-ID 位的库，所以不能借此向 set-user-ID 程序注入代码。

### 代价：调用自己

插入规则有一个容易被忽略的后果。因为共享库里任何导出函数都*可能*被更早的定义替换，编译器不能假设 `foo` 调用的 `helper` 就是同一文件里的那个 `helper`。在默认的 `-fPIC` 模型下，它必须：

- 通过 PLT 调用 `helper`，并且
- **不能**把 `helper` 内联进 `foo`，因为内联会绕过可能存在的插入者。

在可执行文件里定义另一个 `helper`，就能证明这条规则真实存在：

```c
/* main2.c */
int foo(int);
int helper(int x) { return x * 100; }   /* same name as the library's helper */
int main(void) { printf("foo(20)=%d\n", foo(20)); return 0; }
```

```text
default library:                      foo(20)=2001   (the executable's helper won: 20*100+1)
-fno-semantic-interposition library:  foo(20)=41     (the library's own helper: 20*2+1)
-Wl,-Bsymbolic library:               foo(20)=41
```

可执行文件甚至不需要 `-rdynamic`：因为它链接的共享库引用了 `helper` 这个名字，链接器会自动把可执行文件中的 `helper` 导出。

## 5. 消除“插入税”

常用的工具有四个，它们改变的东西和发生作用的位置各不相同。

**`-fvisibility=hidden` 加显式导出。** 隐藏符号根本不在动态符号表里，没有东西能插入它们，编译器可以直接调用并内联。只有 API 用 `__attribute__((visibility("default")))` 标记（或写进版本脚本）。

```c
#define API __attribute__((visibility("default")))
int counter_hidden = 0;                       /* hidden */
int helper(int x) { return x * 2; }           /* hidden */
API int foo(int x) { counter_hidden++; return helper(x) + 1; }
```

```text
0000000000001110 <foo>:
    1110:  addl   $0x1,0x2ef5(%rip)        # 400c <counter_hidden>   direct, no GOT
    1117:  lea    0x1(%rdi,%rdi,1),%eax                              helper inlined: 2x+1
    111b:  ret
```

这个库没有任何 `JUMP_SLOT` 重定位，只导出一个符号。更小的动态符号表也意味着更快的查找和更干净的 ABI。这正是 Ulrich Drepper 在 *How To Write Shared Libraries* 中推荐的做法，只要你能控制源码，它就是最佳选择。

**`-fno-semantic-interposition`（GCC 5+）。** 一个编译器选项，允许编译器假设同一翻译单元中定义的导出函数不会被插入。符号仍然导出，但调用可以是直接的、可以内联。数据仍然经过 GOT（见下表），因为这个选项只影响代码生成，不影响链接器的绑定。

**`-Wl,-Bsymbolic` / `-Wl,-Bsymbolic-functions`。** 链接器选项，在链接时把库内部对库内定义符号的引用直接绑定到这些定义上。`-Bsymbolic` 作用于函数和数据，`-Bsymbolic-functions` 只作用于函数。与编译器选项不同，链接器无法内联，但它能把 PLT 调用变成直接调用，把 GOT 加载变成 `lea`。

**`-fno-plt`。** 它与插入无关：它把 `call foo@plt` 替换为 `call *foo@GOTPCREL(%rip)`，即经由一个在加载时解析的 GOT 槽位做间接调用。它去掉了 PLT 桩和延迟绑定，但调用仍是间接的。

同一个 `foo.c` 用六种方式构建（`foo` 中涉及 `counter` 或 `helper` 的指令，以及剩下的相关重定位）：

| 构建方式 | `counter++` | 对 `helper` 的调用 | 相关重定位 |
| --- | --- | --- | --- |
| 默认 `-fPIC` | GOT 加载 | `call helper@plt` | `GLOB_DAT counter`、`JUMP_SLOT helper` |
| `-fno-semantic-interposition` | GOT 加载 | 已内联 | `GLOB_DAT counter` |
| `-Wl,-Bsymbolic` | `lea`（直接） | `call helper`（直接） | 无 |
| `-Wl,-Bsymbolic-functions` | GOT 加载 | `call helper`（直接） | `GLOB_DAT counter` |
| `-fno-plt` | GOT 加载 | `call *GOT(%rip)` | `GLOB_DAT counter`、`GLOB_DAT helper` |
| `-Wl,-z,now` | GOT 加载 | `call helper@plt` | `GLOB_DAT counter`、`JUMP_SLOT helper`（启动时绑定） |

代价有多大？一个小基准：共享库中的 `run(n)` 调用 `step(i)`（`return x * 3 + 1`）5 亿次。每次取 5 轮中的最好值，共重复三次：

| 库的构建方式 | `run` 中的代码 | 每次迭代 ns |
| --- | --- | --- |
| 默认 `-fPIC` | `call step@plt` | 1.53 – 1.56 |
| `-fno-semantic-interposition`，`step` 标记为 `noinline` | `call step` | 0.90 – 1.01 |
| `-fno-semantic-interposition` | `step` 被内联 | 0.34 – 0.36 |

在这颗 CPU 上，PLT 间接本身每次调用只占不到一纳秒。更大的损失是编译器不能内联，也就无法做内联之后才能做的那些优化。这就是 CPython 那组数字背后的故事：Python 3.10 的 “What's New” 提到，用 `-fno-semantic-interposition` 构建后，以 `--enable-shared` 构建的解释器最多快 30%；Red Hat 关于 RHEL 8.2 中 Python 3.8 的文章也报告了同一量级的提升。解释器的核心是一个巨大的共享库，里面满是互相调用的小型导出函数——这正是符号插入的最坏情况。

如何选择：

- **新库：** `-fvisibility=hidden` 加显式导出列表。它一次性解决性能、ABI 暴露面和查找开销。
- **导出面很大的现有库：** `-fno-semantic-interposition` 是低风险的第一步；导出保持不变，只是放弃了插入*库内部*调用的能力。
- **`-Bsymbolic`** 对数据也改变语义，与复制重定位（第 6 节）以及依赖 `typeinfo` 或 inline 变量地址唯一性的 C++ 代码配合不佳；如果要走这条路，优先用 `-Bsymbolic-functions`（或 LLD 的 `-Bsymbolic-non-weak-functions`）。
- 以上任何一种都意味着 `LD_PRELOAD` 不再能拦截库*内部*的调用。其他对象调用*进入*这个库时，仍然走正常的查找。

## 6. 复制重定位：导出数据是 ABI 隐患

再看一遍 `app` 的重定位：

```text
0000000000004020  0000000800000005 R_X86_64_COPY          0000000000004020 counter + 0
```

可执行文件的 `main` 用一条直接的 RIP 相对加载读取 `counter`：

```text
    106e:  mov    0x2fac(%rip),%edx        # 4020 <counter@@Base>
```

可执行文件传统上编译时假设它引用的每个变量都在可执行文件自身中（非 PIC 代码访问数据没有 GOT 间接；为了速度，GCC 在 x86-64 的 PIE 上也保留了这个假设）。为了让这对定义在共享库中的变量也成立，链接器在可执行文件的 `.bss` 中为 `counter` 分配空间，并生成 `R_X86_64_COPY`。启动时加载器把库中的初始值复制到这块空间，库自己对 `counter` 的 GOT 项随后也被绑定到可执行文件中的副本。所有人使用同一个地址——可执行文件里的那个。

副本的大小在**链接可执行文件时**就固定了。如果库的新版本把变量变大，可执行文件预留的仍然是旧大小：

```c
/* v1 */ int table[4] = {1,2,3,4};
/* v2 */ int table[8] = {1,2,3,4,5,6,7,8};
int table_len(void) { return sizeof table / sizeof table[0]; }
int table_sum(void) { int s = 0; for (int i = 0; i < table_len(); i++) s += table[i]; return s; }
```

```text
$ ./usetable                      # linked and run against v1
table[0]=1 table_sum()=10
$ ./usetable                      # same binary, library replaced with v2
./usetable: Symbol `table' has different size in shared object, consider re-linking
table[0]=1 table_sum()=10         # should be 36; the library sums 8 ints from a 4-int copy
```

加载器打印了一条警告，但程序继续运行并给出错误答案，而且库读到了复制对象的末尾之外。用 GCC 的 `-mno-direct-extern-access`（x86，GCC 12+；Clang 中写作 `-fno-direct-access-external-data`）编译可执行文件，会让它改为经过 GOT 访问，同样的升级就能得到正确结果：

```text
$ readelf -rW usetable_nocopy | grep table
0000000000003fc8  0000000500000006 R_X86_64_GLOB_DAT      0000000000000000 table + 0
$ ./usetable_nocopy               # linked against v1, run against v2
table[0]=1 table_sum()=36
```

所有关于库 ABI 的指南里都有这条通用教训：**不要导出变量**，尤其是大小可能变化的数组或结构体。改为导出函数（`get_table()`、`table_len()`）。复制重定位也是数据的 “protected” 可见性长期以来工具链 bug 不断的原因；MaskRay 关于复制重定位的文章讲了细节。

## 7. 符号版本、IFUNC 与 glibc-hwcaps

### 符号版本

glibc 通过给符号附加版本，让旧二进制继续获得旧行为。例如 glibc 2.41 的动态符号表中有：

```text
$ readelf --dyn-syms -W /lib/x86_64-linux-gnu/libc.so.6 | grep -E ' (memcpy|realpath|pthread_create)@'
   851: 0000000000041180  1988 FUNC    GLOBAL DEFAULT   15 realpath@@GLIBC_2.3
   852: 000000000015fc40    33 FUNC    GLOBAL DEFAULT   15 realpath@GLIBC_2.2.5
  1482: 0000000000092ab0  3902 FUNC    GLOBAL DEFAULT   15 pthread_create@GLIBC_2.2.5
  1484: 0000000000092ab0  3902 FUNC    GLOBAL DEFAULT   15 pthread_create@@GLIBC_2.34
  2831: 00000000000adc70    40 FUNC    GLOBAL DEFAULT   15 memcpy@GLIBC_2.2.5
  2833: 00000000000a67c0   273 IFUNC   GLOBAL DEFAULT   15 memcpy@@GLIBC_2.14
```

`@@` 标记新链接会绑定的默认版本；`@` 标记只为早先链接的二进制保留的版本。`memcpy@GLIBC_2.2.5` 之所以存在，是因为旧二进制依赖 `memcpy` 在缓冲区重叠时表现得像 `memmove`；更新的 `memcpy@@GLIBC_2.14` 不再保证这一点。`pthread_create@@GLIBC_2.34` 则是 libpthread 并入 libc 时出现的。

我们这个最简单的 `app` 已经要求较新的 glibc：

```text
$ objdump -T app | grep -E 'printf|libc_start'
0000000000000000      DF *UND*  0000000000000000 (GLIBC_2.34) __libc_start_main
0000000000000000      DF *UND*  0000000000000000 (GLIBC_2.2.5) printf
```

这就是在新发行版上构建的二进制在旧发行版上运行时出现 “`version GLIBC_2.34 not found`” 的原因。版本机制提供向后兼容（旧二进制跑在新 glibc 上），从不提供向前兼容。实际的解决办法是在你要支持的最老发行版上构建（Python manylinux 镜像就是这么做的）、交付容器，或者静态链接。

### IFUNC

上面的 `memcpy@@GLIBC_2.14` 类型是 `IFUNC`。间接函数的符号指向一个 **解析函数（resolver）**，加载器在重定位期间调用它来选择具体实现，通常依据 CPU 特性。选中的地址写进 GOT，所以之后的调用与普通 PLT 调用开销相同。你也可以自己写一个：

```c
static int add_generic(int a, int b) { return a + b; }
static int add_avx2(int a, int b)    { return a + b; }
static int (*resolve_add(void))(int, int) {
    __builtin_cpu_init();
    return __builtin_cpu_supports("avx2") ? add_avx2 : add_generic;
}
int add(int, int) __attribute__((ifunc("resolve_add")));
```

```text
$ ./ifunc
add(2,3)=5 via avx2
$ readelf -rW ifunc | grep IRELATIVE
0000000000005000  0000000000000025 R_X86_64_IRELATIVE                        2530
```

IFUNC 解析函数运行得非常早，早于对象自己的初始化函数，甚至可能早于其他库完成重定位。这就是为什么它们必须足够简单，也是为什么它们成了 xz 后门绝佳的藏身之处（第 10 节）。

### glibc-hwcaps

IFUNC 按函数选择。从 glibc 2.33 开始，加载器还能按 CPU 级别选择**整个库**：如果某个库目录下存在 `glibc-hwcaps/x86-64-v3/`，且 CPU 支持 psABI 定义的 x86-64-v3 级别，就优先使用那里的库。发行版借此为部分库提供 AVX2 优化版本，同时不放弃对老 CPU 的支持。

## 8. 启动开销

加载器在启动时的工作大致是：映射对象，然后应用重定位。其中符号重定位（`GLOB_DAT`、非延迟的 `JUMP_SLOT`）需要在整个作用域内做哈希查找，相对重定位只需要一次加法。`LD_DEBUG=statistics` 会报告这两类数量：

```text
$ LD_DEBUG=statistics git --version
number of relocations: 114
number of relative relocations: 4898
...
$ LD_DEBUG=statistics python3 --version
number of relocations: 146
number of relative relocations: 334
```

对 PIE 可执行文件和带虚表的 C++ 库来说，相对重定位通常远多于符号重定位：这里的 `git` 大约多 43 倍。每条在运行时开销很小，但在经典的 `RELA` 格式下，每条在磁盘和内存中都占 24 字节。

### DT_RELR

`DT_RELR` 自 glibc 2.36 起得到支持，GNU ld 用 `-z pack-relative-relocs` 生成（binutils 2.38+；LLD 有自己的支持）。它把相对重定位编码为一个地址，加上若干位图，标出其后哪些字也需要重定位。一个含 2000 个指向自身数据指针的库：

| 链接选项 | `.rela.dyn` | `.relr.dyn` | 文件大小 |
| --- | --- | --- | --- |
| 默认 | 48,168 字节（2,007 条 `RELA`） | — | 134,856 字节 |
| `-Wl,-z,pack-relative-relocs` | 96 字节 | 272 字节 | 89,872 字节 |

ld 手册指出，与 glibc 链接时，输出会依赖 `GLIBC_ABI_DT_RELR` 符号版本，所以这样的二进制需要 glibc 2.36 或更新版本。

### prelink 已成历史

`prelink` 曾经预先计算加载地址和重定位，让加载器可以跳过它们。ASLR 使固定地址变得不可取，glibc 2.35 宣布终止对 prelink 的支持，并移除了 `LD_TRACE_PRELINKING` 和 `LD_USE_LOAD_BIAS`。如今能用的手段是：更少的导出符号（第 5 节）、更少的库、`DT_RELR`，以及避免冗长的 `LD_LIBRARY_PATH` 或 `RUNPATH` 搜索。

### 静态链接

同一个 “hello” 程序在这台机器上的三种构建：

| 构建方式 | 大小 | 从 Python `subprocess.run` 执行 fork+exec+wait 的中位耗时 |
| --- | --- | --- |
| 动态（PIE） | 15,952 字节 | ~474 µs |
| `-static` | 758,448 字节 | ~317 µs |
| `-static-pie` | 795,832 字节 | ~314 µs |

耗时包含 Python 自身 `subprocess` 的开销，所以只有差值（这里每个进程大约 150 µs）有意义，而且只对大量启动短命进程的负载才重要。静态链接还有表格里看不到的代价：每个二进制都带一份自己的 libc，修复安全漏洞需要重新构建每个程序，glibc 的 NSS（`getpwnam`、某些 DNS 配置）和 `iconv` 仍会尝试 `dlopen` 模块，另外还有 LGPL 义务。这就是为什么静态二进制世界大多使用 musl，也是为什么各生态默认选择不同：Go 静态链接 Go 代码，结果是否依赖 libc 取决于 cgo；Rust 静态链接各个 crate，但 `*-linux-gnu` 目标仍动态链接 glibc，而 `*-linux-musl` 目标默认生成静态可执行文件。

## 9. dlopen 与符号作用域

运行时通过 `dlopen` 加载的插件不一定要加入全局作用域。两个插件都定义了 `name()`，以及一个调用它的导出函数 `whoami()`：

```c
/* plug_a.c */  const char *name(void) { return "plugin-a"; }
                const char *whoami(void) { return name(); }
/* plug_b.c */  const char *name(void) { return "plugin-b"; }
                const char *whoami(void) { return name(); }
```

```text
RTLD_LOCAL : a->whoami()=plugin-a  b->whoami()=plugin-b
RTLD_GLOBAL: a->whoami()=plugin-a  b->whoami()=plugin-a
RTLD_GLOBAL a, then b with RTLD_DEEPBIND: b->whoami()=plugin-b
```

使用 `RTLD_GLOBAL` 时，插件 A 的 `name` 进入全局作用域；插件 B 的 `whoami` 经由 PLT 调用 `name` 时会先找到它，于是插件 B 悄悄执行了插件 A 的代码。`RTLD_LOCAL`（glibc 上 `dlopen` 的默认值）让每个插件的符号不进入全局作用域。`RTLD_DEEPBIND` 让库优先查找自己的符号，再查全局作用域，这有助于解决冲突，但会破坏对该库的 `malloc` 等函数的插入，所以 sanitizer 和一些分配器会对它发出警告。最干净的解决办法依然是在插件中使用 `-fvisibility=hidden`。

出于同样的原因，Python 的 `ctypes.CDLL` 默认使用 `RTLD_LOCAL`；`mode=RTLD_GLOBAL` 选项留给那些本就设计为向后续库提供符号的库。

## 10. RELRO、BIND_NOW 与 xz 后门

GOT 是一张函数指针表，与代码的偏移量是已知的。攻击者一旦获得写原语，改写一个 GOT 表项就能劫持对该函数的下一次调用——这是经典的利用手法。**RELRO**（relocation read-only，重定位后只读）缩小了这个窗口：

- 链接器（`-z relro`，许多发行版的默认）把只需在重定位期间写入的数据（`.got`、`.dynamic`、`.init_array`、`.data.rel.ro`）归入一个 `PT_GNU_RELRO` 段。重定位完成后，加载器用 `mprotect` 把它设为只读。
- 在 **部分 RELRO**（延迟绑定）下，函数对应的 `.got.plt` 槽位必须保持可写，因为解析器在第一次调用时要写它们。在我们的 `app` 中，`PT_GNU_RELRO` 覆盖 `0x3db0`–`0x4000`，而位于 `0x4000` 和 `0x4008` 的 `JUMP_SLOT` 槽位在它之外。
- 在 **完全 RELRO**（`-z relro -z now`）下，每个槽位都在启动时解析，整个 GOT 都被设为只读。在我们库的 `-z now` 构建中，`helper` 的 `JUMP_SLOT` 移到了 `0x3fd0`，落在 RELRO 段（`0x3e08`–`0x4000`）之内。

完全 RELRO 加 `-fno-plt` 是许多加固的发行版软件包所采用的配置，代价是启动时要解析每一个导入函数。

RELRO 保护的是重定位*之后*的 GOT。xz 后门（CVE-2024-3094）由 Andres Freund 于 2024 年 3 月发现，它攻击的是重定位*期间*。根据他在 oss-security 上的报告以及 Kaspersky 和 LWN 后来的分析：

- 在那些给 OpenSSH 打补丁、使其链接 `libsystemd` 以发送服务通知的发行版上，`sshd` 会间接加载 `liblzma`。
- 后门替换了 liblzma 的 IFUNC 解析函数 `crc32_resolve` 和 `crc64_resolve`。由于 `sshd` 用 `-Wl,-z,now` 构建，这些解析函数在启动重定位期间运行，而且 liblzma 的符号比 `sshd` 自身的许多符号更早被解析。
- 它在解析函数内部解析内存中的符号表，并向动态加载器安装了一个 `rtld-audit` 钩子。当加载器为 `sshd` 绑定 `RSA_public_decrypt` 时，后门把该 `.got.plt` 表项改写为指向自己的代码。之所以能做到，是因为此时 RELRO 还没有生效。
- Freund 指出，设置 `LD_BIND_NOT=1`（告诉加载器不要更新 GOT）时，后门似乎无法工作。

教训并不是 IFUNC、`-z now` 或 RELRO 不好：它们都在按设计工作。进程中任何一个库里的任何代码，在启动期间都以加载器的权限运行。依赖数量就是攻击面。

## 11. 权衡与检查清单

| 决策 | 选项 A | 选项 B | 取决于 |
| --- | --- | --- | --- |
| 绑定时机 | 延迟：只用到少量导入时启动快 | `-z now`：延迟可预测，缺失符号在启动时失败，完全 RELRO | 长期运行的服务和任何安全敏感的程序：`-z now` |
| 库内部调用 | 默认：可插入、走 PLT、不能内联 | 隐藏可见性 / `-fno-semantic-interposition` / `-Bsymbolic-functions` | 是否有人需要对库内部做 `LD_PRELOAD`（通常没有） |
| 调用点 | PLT 桩 + 延迟解析 | `-fno-plt`：经 GOT 的一次间接调用 | 在加固构建中与 `-z now` 搭配 |
| 导出数据 | 可执行文件中的复制重定位 | 访问器函数，或通过 `-mno-direct-extern-access` 走 GOT | 任何大小可能变化的公开变量 |
| 分发方式 | 动态：共享内存页，安全更新集中一处 | 静态：没有加载器、没有版本错配，文件更大，每次修复都要重建 | 短命 CLI 工具和容器 vs 系统软件包 |
| 插件 | `RTLD_LOCAL` | `RTLD_GLOBAL` / `RTLD_DEEPBIND` | 符号名可能重叠的插件需要 `RTLD_LOCAL` 和隐藏可见性 |

你维护的共享库的检查清单：

- 用 `-fvisibility=hidden` 编译并显式导出 API；需要带版本的符号时加一个版本脚本。
- 如果暂时做不到，加上 `-fno-semantic-interposition`，并做基准对比。
- 不要导出变量；导出函数。
- 用 `-Wl,-z,relro,-z,now` 链接；如果最低支持的 glibc 是 2.36，考虑 `-Wl,-z,pack-relative-relocs`。
- 在 CI 中检查 `readelf -d`（NEEDED、RUNPATH、FLAGS）、`readelf -rW`（`JUMP_SLOT`、`GLOB_DAT`、`COPY` 的数量）和 `readelf --dyn-syms`（你导出了什么）。
- 排查问题时用 `LD_DEBUG=libs`（搜索路径）、`LD_DEBUG=bindings`（谁绑定到了谁）、`LD_DEBUG=statistics`（重定位数量）；`ldd` 只对你信任的二进制使用，因为它可能会运行程序的加载器。

## 总结

- 动态加载器先映射依赖、应用重定位、应用 RELRO、运行初始化函数，然后才到达 `main`。代码保持只读、共享；每个进程各自的地址放在 GOT 中。
- PLT 表项就是一次经由 GOT 槽位的间接跳转。在延迟绑定下，槽位起初指回 PLT，让解析器在第一次调用时填写；`-z now` 则在启动时填好所有槽位。
- 符号按加载顺序查找，第一个定义获胜。这让 `LD_PRELOAD` 成为可能，也迫使共享库通过 PLT、且不能内联地调用自己的导出函数。在这里，这让一个紧凑循环每次迭代耗时 1.53 ns，而内联后是 0.34 ns。
- 隐藏可见性从源头消除这笔开销；`-fno-semantic-interposition` 和 `-Bsymbolic(-functions)` 用选项消除它。CPython 报告仅靠这个编译选项就提升了最多 30%。
- 复制重定位在链接时就把变量大小固化进可执行文件；导出数组变大后，结果悄悄出错，直到可执行文件重新链接或改为经 GOT 访问编译。
- 符号版本提供向后兼容，不提供向前兼容；IFUNC 和 glibc-hwcaps 按 CPU 选择实现；在示例中 `DT_RELR` 把相对重定位元数据从 48 KB 降到了 368 字节。
- 完全 RELRO 在启动后封闭可写的 GOT。xz 后门表明，重定位期间在加载器内部运行的代码依然被完全信任。

## 参考文献

- Ulrich Drepper, [How To Write Shared Libraries](https://www.akkadia.org/drepper/dsohowto.pdf)
- [System V Application Binary Interface, AMD64 Architecture Processor Supplement](https://gitlab.com/x86-psABIs/x86-64-ABI)（x86-64 psABI：重定位类型、PLT/GOT、微架构级别）
- Linux man-pages：[ld.so(8)](https://man7.org/linux/man-pages/man8/ld.so.8.html)、[dlopen(3)](https://man7.org/linux/man-pages/man3/dlopen.3.html)、[dlsym(3)](https://man7.org/linux/man-pages/man3/dlsym.3.html)、[rtld-audit(7)](https://man7.org/linux/man-pages/man7/rtld-audit.7.html)
- glibc [NEWS](https://sourceware.org/git/?p=glibc.git;a=blob_plain;f=NEWS)（2.33 glibc-hwcaps、2.35 移除 prelink、2.36 DT_RELR）以及 [GNU IFUNC wiki 页面](https://sourceware.org/glibc/wiki/GNU_IFUNC)
- GNU ld 手册，[Command-line Options](https://sourceware.org/binutils/docs/ld/Options.html)（`-z now`、`-z relro`、`-z pack-relative-relocs`、`-Bsymbolic`）
- GCC 手册，[Code Gen Options](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html)（`-fno-plt`、`-fno-semantic-interposition`、`-fvisibility`）与 [x86 Options](https://gcc.gnu.org/onlinedocs/gcc/x86-Options.html)（`-mno-direct-extern-access`）
- Fangrui Song（MaskRay），[All about Procedure Linkage Table](https://maskray.me/blog/2021-09-19-all-about-procedure-linkage-table)、[-fno-semantic-interposition](https://maskray.me/blog/2021-05-09-fno-semantic-interposition)、[Copy relocations, canonical PLT entries and protected visibility](https://maskray.me/blog/2021-01-09-copy-relocations-canonical-plt-entries-and-protected)
- Ian Lance Taylor, [Linkers](https://www.airs.com/blog/archives/38)（20 篇系列文章）
- [What's New In Python 3.10](https://docs.python.org/3/whatsnew/3.10.html)（Optimizations：`-fno-semantic-interposition`），以及 Tomas Orsava、Victor Stinner、Petr Viktorin，[Red Hat Enterprise Linux 8.2 brings faster Python 3.8 run speeds](https://developers.redhat.com/blog/2020/06/25/red-hat-enterprise-linux-8-2-brings-faster-python-3-8-run-speeds)
- Andres Freund, [backdoor in upstream xz/liblzma leading to ssh server compromise](https://www.openwall.com/lists/oss-security/2024/03/29/4)，oss-security，2024；[How the XZ backdoor works](https://lwn.net/Articles/967192/)，LWN；Kaspersky，[XZ backdoor story, part 1](https://securelist.com/xz-backdoor-story-part-1/112354/)
