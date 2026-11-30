---
title: "How Dynamic Linking Really Works: ELF Relocations, PLT/GOT, Lazy Binding, Symbol Interposition and RELRO"
tag: performance
description: What the Linux dynamic loader does between execve and main, how the PLT and GOT turn an unknown address into an indirect jump, how lazy binding and BIND_NOW differ, why a shared library calls its own functions through the PLT (ELF symbol interposition), how -fvisibility=hidden, -fno-semantic-interposition and -Bsymbolic remove that cost, what copy relocations, symbol versioning, IFUNC, DT_RELR and dlopen scopes do, how RELRO hardens the GOT and how the xz backdoor abused it, and a set of reproducible experiments on x86-64 with GCC 14 and glibc 2.41
date: "2026-11-30T11:40:00.000Z"
---

## Goal

Every C, C++, Rust or Python program on a typical Linux system runs code that was not in its own file. `printf` lives in `libc.so.6`, OpenSSL lives in `libcrypto.so.3`, and the program only finds out where they are after the kernel has mapped them at addresses chosen by ASLR. Something has to connect a `call printf` in the executable to the real `printf` in memory, and it has to do this without writing to the program's code pages, which are shared between every process that maps the same file.

That something is the dynamic loader (`ld.so`), and the data structures it uses — relocations, the Global Offset Table (GOT) and the Procedure Linkage Table (PLT) — explain a surprising number of real engineering issues:

- why a shared library calls its own non-static functions through an indirect jump, and why CPython got up to 30% faster by changing one compiler flag;
- why `LD_PRELOAD` can replace `malloc` in a binary you did not build;
- why upgrading a library that changed the size of an exported array can silently corrupt results until the application is relinked;
- why a binary built on a new distribution fails on an older one with `GLIBC_2.34 not found`;
- why `-Wl,-z,relro,-z,now` is a standard hardening flag, and how the 2024 xz backdoor still managed to rewrite a GOT entry in `sshd`.

This article covers:

1. What happens between `execve` and `main`.
2. Relocations and the GOT: how position-independent code reaches data it cannot address directly.
3. The PLT and lazy binding, step by step in a disassembly.
4. Symbol lookup, the global scope and ELF symbol interposition.
5. Removing the interposition tax: visibility, `-fno-semantic-interposition`, `-Bsymbolic`, `-fno-plt`.
6. Copy relocations and why exported data is an ABI hazard.
7. Symbol versioning, IFUNC and glibc-hwcaps.
8. Startup cost: relative relocations, `DT_RELR`, prelink, static linking.
9. `dlopen`, `RTLD_LOCAL`/`RTLD_GLOBAL` and `RTLD_DEEPBIND`.
10. RELRO, `BIND_NOW` and the xz backdoor.
11. Trade-offs and a checklist.

All outputs below come from one x86-64 Linux machine with GCC 14.2.0, GNU ld 2.44 and glibc 2.41 (Debian 13). Addresses, relocation counts and timings will differ on other systems; the mechanisms will not.

## 1. From execve to main

When the kernel executes an ELF file that has a `PT_INTERP` program header, it does not jump to the program's entry point. It maps the program, maps the interpreter named in `PT_INTERP` (on x86-64 glibc systems, `/lib64/ld-linux-x86-64.so.2`), and starts the interpreter. Our toy program shows the header:

```text
$ readelf -lW app | grep -A1 INTERP
  INTERP   0x000394 0x0000000000000394 0x0000000000000394 0x00001c 0x00001c R 0x1
      [Requesting program interpreter: /lib64/ld-linux-x86-64.so.2]
```

The loader then:

1. **Loads dependencies.** It reads the `DT_NEEDED` entries of the program's dynamic section and, breadth-first, of each loaded library. Each name is searched in order: `DT_RPATH` (only if there is no `DT_RUNPATH`), `LD_LIBRARY_PATH` (ignored in secure-execution mode, for example set-user-ID programs), `DT_RUNPATH` (which applies only to that object's direct dependencies), the `/etc/ld.so.cache`, and finally the default directories.
2. **Builds the link map**, a list of loaded objects in load order. This order becomes the default symbol search scope.
3. **Applies relocations** for every object, dependencies first, which fills in addresses that were unknown at link time.
4. **Applies RELRO**: re-protects the parts of each object that only needed to be writable during relocation as read-only.
5. **Runs initializers** (`DT_INIT`, `DT_INIT_ARRAY`, C++ static constructors) of dependencies before the objects that depend on them, then jumps to the program's entry point, which eventually calls `main`.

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

`$ORIGIN` expands to the directory containing the object, which is how relocatable application bundles find their private libraries without `LD_LIBRARY_PATH`.

## 2. Relocations and the GOT

Code in a shared library, and in a position-independent executable (PIE, the default on most current distributions), must work at whatever address it is loaded. On x86-64 it reaches its own code and data with RIP-relative addressing, because the distance between two parts of the same object is fixed at link time. What it cannot know is the address of a symbol in *another* object, or of its own exported symbols if those might be replaced (section 4).

The solution is one level of indirection. The linker reserves a pointer-sized slot for each such symbol in the **Global Offset Table**, a data area inside the object, and the code loads the address from that slot with a RIP-relative load. The loader fills the slot at startup by processing a **dynamic relocation**. Code pages stay read-only and shareable; only the GOT page, which is private per process, is written.

The relocations in our library:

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

The three types that dominate real binaries:

| Type | Meaning | Needs symbol lookup? |
| --- | --- | --- |
| `R_X86_64_RELATIVE` | "Add the load base to this value." Used for pointers inside the object (vtables, function-pointer tables, string tables). | No |
| `R_X86_64_GLOB_DAT` | "Write the address of symbol S into this GOT slot." Used for data and for address-taken functions. | Yes |
| `R_X86_64_JUMP_SLOT` | "Write the address of function S into this PLT GOT slot." Can be deferred (lazy binding). | Yes |

And the code in `foo` that increments `counter` goes through the GOT slot at `0x3fd0` named by the `GLOB_DAT` relocation:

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

Note the last call: `helper` is defined in the same file, three lines above `foo`, and is still called through the PLT. Section 4 explains why.

## 3. The PLT and lazy binding

Function calls could also go through the GOT (`call *slot(%rip)`), but the traditional System V design adds a small stub per function, the **Procedure Linkage Table** entry, so that a call site can remain a plain direct `call` and so that resolution can be deferred until the first call. The x86-64 stubs in our executable:

```text
0000000000001020 <printf@plt-0x10>:                  PLT0
    1020:  push   0x2fca(%rip)        # 3ff0 <_GLOBAL_OFFSET_TABLE_+0x8>    GOT[1]: link_map of this object
    1026:  jmp    *0x2fcc(%rip)       # 3ff8 <_GLOBAL_OFFSET_TABLE_+0x10>   GOT[2]: resolver in ld.so

0000000000001040 <foo@plt>:
    1040:  jmp    *0x2fc2(%rip)       # 4008 <foo@Base>                     GOT slot for foo
    1046:  push   $0x1                                                      index of foo's JUMP_SLOT relocation
    104b:  jmp    1020 <_init+0x20>                                         go to PLT0
```

With lazy binding (glibc's default unless the object or the environment asks otherwise):

1. At load time the loader does **not** look `foo` up. It only adjusts the slot at `0x4008` so that it points back to `foo@plt+6`, the `push`.
2. The first `call foo@plt` jumps through the slot, lands on `push $0x1`, then jumps to PLT0, which pushes the object's `link_map` and jumps to `_dl_runtime_resolve`.
3. The resolver uses the index to find relocation number 1 in `.rela.plt`, looks up `foo` in the symbol scope, **writes the real address into the GOT slot**, and jumps to `foo`.
4. Every later call executes one indirect `jmp` through the now-filled slot.

You can watch this happen. `LD_DEBUG=bindings` prints each symbol binding, and the program writes to stderr around its first call:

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

In lazy mode `foo` and `helper` are bound in the middle of `main`, at their first call; the second `foo(2)` produces no output because the slot is already filled. With `LD_BIND_NOW=1`, or when an object is linked with `-Wl,-z,now` (which sets `DF_BIND_NOW` / `DF_1_NOW` in the dynamic section), all bindings happen before `main`.

Trade-offs of lazy binding:

- **For it:** programs that link against large libraries but call a small part of them pay only for what they use. This mattered more when startup was dominated by symbol lookup in big C++ libraries.
- **Against it:** the first call to each function takes a detour through the resolver, which makes latency less predictable; a missing symbol is reported only when the call happens (possibly hours into a run) rather than at startup; and the PLT GOT must stay writable for the life of the process, which is exactly what attackers want (section 10).

## 4. Symbol lookup and ELF interposition

When the loader resolves `foo`, it does not search "the library that provided `foo` at link time". It walks the **global scope**: the executable, then its dependencies in load order (with any `LD_PRELOAD` objects inserted right after the executable), and takes the **first** definition it finds. Each object's `DT_GNU_HASH` table, with a Bloom filter in front of it, lets the loader reject most objects without touching their symbol tables, which is why GNU hash replaced the original SysV `DT_HASH` for lookup speed.

"First definition wins" is the ELF **symbol interposition** rule, and it is deliberate. It is what makes these work:

- `LD_PRELOAD=libjemalloc.so ./server` replaces `malloc` everywhere, including inside libc's own callers that go through the PLT.
- Profilers, sanitizers' runtime libraries and `fakeroot`-style tools wrap libc functions.
- An executable can override a library default by defining a function with the same name.

A minimal `malloc` counter that uses `dlsym(RTLD_NEXT, ...)` to forward to the next definition in the search order:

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

(A production interposer has to handle `dlsym` itself allocating, `calloc` during early startup, and thread safety. The point here is only the lookup order.)

For security, `ld.so` ignores `LD_PRELOAD` entries containing a slash in secure-execution mode and only preloads set-user-ID libraries from standard directories, so this cannot be used to inject code into a set-user-ID program.

### The price: calls to yourself

The interposition rule has a consequence that is easy to miss. Because any exported function in a shared library *might* be replaced by an earlier definition, the compiler cannot assume that `helper` called from `foo` is the `helper` in the same file. Under the default `-fPIC` model it must:

- call `helper` through the PLT, and
- **not inline** `helper` into `foo`, because inlining would bypass a possible interposer.

We can prove the rule is real by defining a different `helper` in the executable:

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

The executable did not even need `-rdynamic`: the linker exports `helper` from the executable because a shared library it links against references that name.

## 5. Removing the interposition tax

There are four common tools, and they differ in what they change and where.

**`-fvisibility=hidden` plus explicit exports.** Hidden symbols are not in the dynamic symbol table at all, so nothing can interpose them and the compiler is free to call and inline them directly. Only the API is marked `__attribute__((visibility("default")))` (or listed in a version script).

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

The library has zero `JUMP_SLOT` relocations and exports exactly one symbol. Smaller dynamic symbol tables also mean faster lookups and a cleaner ABI. This is the approach Ulrich Drepper's *How To Write Shared Libraries* recommends, and it is the best option when you control the source.

**`-fno-semantic-interposition` (GCC 5+).** A compiler flag that lets the compiler assume exported functions defined in the same translation unit will not be interposed. Symbols stay exported, but calls can be direct and inlined. Data still goes through the GOT, as the output below shows, because the flag is about code generation, not about the linker's binding.

**`-Wl,-Bsymbolic` / `-Wl,-Bsymbolic-functions`.** Linker options that bind references to symbols defined inside the library to those definitions at link time. `-Bsymbolic` does it for functions and data, `-Bsymbolic-functions` only for functions. Unlike the compiler flag, the linker cannot inline, but it turns PLT calls into direct calls and GOT loads into `lea`.

**`-fno-plt`.** Not about interposition at all: it replaces `call foo@plt` with `call *foo@GOTPCREL(%rip)`, an indirect call through a GOT slot that is resolved at load time. It removes the PLT stub and lazy binding; the call stays indirect.

The same `foo.c` built six ways (instructions of `foo` that touch `counter` or `helper`, and the relocations that remain):

| Build | `counter++` | call to `helper` | relocations for them |
| --- | --- | --- | --- |
| default `-fPIC` | GOT load | `call helper@plt` | `GLOB_DAT counter`, `JUMP_SLOT helper` |
| `-fno-semantic-interposition` | GOT load | inlined | `GLOB_DAT counter` |
| `-Wl,-Bsymbolic` | `lea` (direct) | `call helper` (direct) | none |
| `-Wl,-Bsymbolic-functions` | GOT load | `call helper` (direct) | `GLOB_DAT counter` |
| `-fno-plt` | GOT load | `call *GOT(%rip)` | `GLOB_DAT counter`, `GLOB_DAT helper` |
| `-Wl,-z,now` | GOT load | `call helper@plt` | `GLOB_DAT counter`, `JUMP_SLOT helper` (bound at startup) |

How much does it cost? A small benchmark: `run(n)` in a shared library calls `step(i)` (`return x * 3 + 1`) 500 million times. Best of 5 runs, three repetitions:

| Build of the library | Code in `run` | ns per iteration |
| --- | --- | --- |
| default `-fPIC` | `call step@plt` | 1.53 – 1.56 |
| `-fno-semantic-interposition` with `step` marked `noinline` | `call step` | 0.90 – 1.01 |
| `-fno-semantic-interposition` | `step` inlined | 0.34 – 0.36 |

The PLT indirection itself is a fraction of a nanosecond per call on this CPU. The larger loss is that the compiler cannot inline, which also blocks the optimizations that inlining enables. That is the story behind the CPython numbers: the Python 3.10 "What's New" notes that building with `-fno-semantic-interposition` speeds up the interpreter built with `--enable-shared` by up to 30%, and Red Hat's write-up on Python 3.8 in RHEL 8.2 reports the same order of improvement. An interpreter's core is one large shared library full of small exported functions calling each other — the worst case for interposition.

Which one to choose:

- **New library:** `-fvisibility=hidden` and an explicit export list. It fixes performance, ABI surface and lookup cost at once.
- **Existing library with a huge exported surface:** `-fno-semantic-interposition` is a low-risk first step; it keeps exports and only gives up interposing *intra-library* calls.
- **`-Bsymbolic`** changes semantics for data too and interacts badly with copy relocations (section 6) and with C++ code that relies on one unique address for `typeinfo` or inline variables; prefer `-Bsymbolic-functions` (or LLD's `-Bsymbolic-non-weak-functions`) if you go this way.
- Any of these means `LD_PRELOAD` can no longer intercept calls *inside* the library. Calls *into* the library from other objects still go through the normal lookup.

## 6. Copy relocations: exported data is an ABI hazard

Look again at `app`'s relocations:

```text
0000000000004020  0000000800000005 R_X86_64_COPY          0000000000004020 counter + 0
```

The executable's `main` reads `counter` with a direct RIP-relative load:

```text
    106e:  mov    0x2fac(%rip),%edx        # 4020 <counter@@Base>
```

Executables have traditionally been compiled assuming that every variable they reference is in the executable itself (non-PIC code had no GOT indirection for data, and GCC keeps that assumption for PIE on x86-64 for speed). To make that work for a variable defined in a shared library, the linker allocates space for `counter` in the executable's `.bss` and emits `R_X86_64_COPY`. At startup the loader copies the library's initial value into that space, and the library's own GOT entry for `counter` is then bound to the executable's copy. Everyone uses one address — the executable's.

The size of the copy is fixed **when the executable is linked**. If a later version of the library grows the variable, the executable still reserves only the old size:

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

The loader prints a warning, but the program keeps running with a wrong answer, and the library reads past the end of the copied object. Compiling the executable with GCC's `-mno-direct-extern-access` (x86, GCC 12+; Clang spells it `-fno-direct-access-external-data`) makes it go through the GOT instead, and the same upgrade gives the right result:

```text
$ readelf -rW usetable_nocopy | grep table
0000000000003fc8  0000000500000006 R_X86_64_GLOB_DAT      0000000000000000 table + 0
$ ./usetable_nocopy               # linked against v1, run against v2
table[0]=1 table_sum()=36
```

The general lesson is in every guide to library ABI: **do not export variables**, especially arrays or structs whose size may change. Export functions (`get_table()`, `table_len()`) instead. Copy relocations are also why "protected" visibility for data has a long history of toolchain bugs; MaskRay's article on copy relocations covers the details.

## 7. Symbol versioning, IFUNC and glibc-hwcaps

### Symbol versioning

glibc keeps old behavior available to old binaries by attaching versions to symbols. The dynamic symbol table of glibc 2.41 has, for example:

```text
$ readelf --dyn-syms -W /lib/x86_64-linux-gnu/libc.so.6 | grep -E ' (memcpy|realpath|pthread_create)@'
   851: 0000000000041180  1988 FUNC    GLOBAL DEFAULT   15 realpath@@GLIBC_2.3
   852: 000000000015fc40    33 FUNC    GLOBAL DEFAULT   15 realpath@GLIBC_2.2.5
  1482: 0000000000092ab0  3902 FUNC    GLOBAL DEFAULT   15 pthread_create@GLIBC_2.2.5
  1484: 0000000000092ab0  3902 FUNC    GLOBAL DEFAULT   15 pthread_create@@GLIBC_2.34
  2831: 00000000000adc70    40 FUNC    GLOBAL DEFAULT   15 memcpy@GLIBC_2.2.5
  2833: 00000000000a67c0   273 IFUNC   GLOBAL DEFAULT   15 memcpy@@GLIBC_2.14
```

`@@` marks the default version that new links bind to; `@` marks versions kept only for binaries linked earlier. `memcpy@GLIBC_2.2.5` exists because old binaries relied on `memcpy` behaving like `memmove` for overlapping buffers; the newer `memcpy@@GLIBC_2.14` does not promise that. `pthread_create@@GLIBC_2.34` appeared when libpthread was merged into libc.

Our trivial `app` already requires a recent glibc:

```text
$ objdump -T app | grep -E 'printf|libc_start'
0000000000000000      DF *UND*  0000000000000000 (GLIBC_2.34) __libc_start_main
0000000000000000      DF *UND*  0000000000000000 (GLIBC_2.2.5) printf
```

That is the "`version GLIBC_2.34 not found`" error you see when a binary built on a newer distribution runs on an older one. Versioning gives backward compatibility (old binaries on new glibc), never forward compatibility. The practical fixes are building on the oldest distribution you support (the approach of Python's manylinux images), shipping a container, or linking statically.

### IFUNC

`memcpy@@GLIBC_2.14` above has type `IFUNC`. An indirect function's symbol points to a **resolver**, and the loader calls that resolver during relocation to choose an implementation, typically based on CPU features. The chosen address is written into the GOT, so later calls cost the same as any other PLT call. You can write one:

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

IFUNC resolvers run very early, before the object's own initializers and possibly before other libraries are relocated. That is why they must be simple, and why they were such a useful hiding place for the xz backdoor (section 10).

### glibc-hwcaps

IFUNC selects per function. Since glibc 2.33, the loader can also select **whole libraries** per CPU level: if `glibc-hwcaps/x86-64-v3/` exists in a library directory and the CPU supports the x86-64-v3 level of the psABI, libraries there are preferred. Distributions use this to ship AVX2-optimized builds of selected libraries without dropping support for older CPUs.

## 8. Startup cost

The loader's work at startup is roughly: map objects, then apply relocations, where symbolic relocations (`GLOB_DAT`, non-lazy `JUMP_SLOT`) need a hash lookup across the scope and relative relocations need only an addition. `LD_DEBUG=statistics` reports both counts:

```text
$ LD_DEBUG=statistics git --version
number of relocations: 114
number of relative relocations: 4898
...
$ LD_DEBUG=statistics python3 --version
number of relocations: 146
number of relative relocations: 334
```

For PIE executables and C++ libraries with vtables, relative relocations usually outnumber symbolic ones by a wide margin: `git` here has about 43 times more. Each costs little at runtime, but in the classic `RELA` format each one takes 24 bytes on disk and in memory.

### DT_RELR

`DT_RELR`, supported since glibc 2.36 and generated by GNU ld with `-z pack-relative-relocs` (binutils 2.38+; LLD has its own support), encodes relative relocations as an address followed by bitmaps of which following words also need relocation. A library with 2,000 pointers to its own data:

| Link option | `.rela.dyn` | `.relr.dyn` | file size |
| --- | --- | --- | --- |
| default | 48,168 bytes (2,007 `RELA` entries) | — | 134,856 bytes |
| `-Wl,-z,pack-relative-relocs` | 96 bytes | 272 bytes | 89,872 bytes |

The ld manual notes that when linking against glibc, the output then requires the `GLIBC_ABI_DT_RELR` symbol version, so such binaries need glibc 2.36 or newer.

### Prelink is gone

`prelink` used to pre-compute load addresses and relocations so the loader could skip them. ASLR made fixed addresses undesirable, and glibc 2.35 announced the end of prelink support and removed `LD_TRACE_PRELINKING` and `LD_USE_LOAD_BIAS`. Today's levers are fewer exported symbols (section 5), fewer libraries, `DT_RELR`, and avoiding long `LD_LIBRARY_PATH` or `RUNPATH` searches.

### Static linking

The same "hello" program built three ways on this machine:

| Build | Size | Median fork+exec+wait from Python `subprocess.run` |
| --- | --- | --- |
| dynamic (PIE) | 15,952 bytes | ~474 µs |
| `-static` | 758,448 bytes | ~317 µs |
| `-static-pie` | 795,832 bytes | ~314 µs |

The timing includes Python's own `subprocess` overhead, so only the difference (roughly 150 µs per process here) is meaningful, and it matters only for workloads that spawn many short processes. Static linking also has costs that do not show in a table: every binary carries its own copy of libc, security fixes require rebuilding every program, glibc's NSS (`getpwnam`, some DNS configurations) and `iconv` still try to `dlopen` modules, and LGPL obligations apply. This is why the static-binary world mostly uses musl, and why ecosystems pick different defaults: Go links Go code statically and whether the result depends on libc depends on cgo; Rust links crates statically but `*-linux-gnu` targets still link glibc dynamically, while `*-linux-musl` targets produce static executables.

## 9. dlopen and symbol scopes

Plugins loaded at runtime with `dlopen` do not have to join the global scope. Two plugins that both define `name()` and an exported `whoami()` that calls it:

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

With `RTLD_GLOBAL`, plugin A's `name` enters the global scope and is found first when plugin B's `whoami` calls `name` through its PLT, so plugin B silently runs plugin A's code. `RTLD_LOCAL` (the default for `dlopen` on glibc) keeps each plugin's symbols out of the global scope. `RTLD_DEEPBIND` makes a library search its own symbols before the global scope, which helps with conflicts but breaks interposition of things like `malloc` for that library, which is why sanitizers and some allocators warn against it. The cleanest fix is again `-fvisibility=hidden` in the plugins.

Python's `ctypes.CDLL` uses `RTLD_LOCAL` by default for the same reason; the `mode=RTLD_GLOBAL` option exists for libraries that are designed to provide symbols to later ones.

## 10. RELRO, BIND_NOW and the xz backdoor

The GOT is a table of function pointers at a known offset from the code. If an attacker gets a write primitive, overwriting a GOT entry redirects the next call to that function — a classic exploitation technique. **RELRO** (relocation read-only) limits the window:

- The linker (`-z relro`, the default on many distributions) groups data that only needs to be written during relocation (`.got`, `.dynamic`, `.init_array`, `.data.rel.ro`) into a `PT_GNU_RELRO` segment. After relocation, the loader `mprotect`s it read-only.
- With **partial RELRO** (lazy binding), the `.got.plt` slots for functions must stay writable, because the resolver writes them on first call. In our `app`, `PT_GNU_RELRO` covers `0x3db0`–`0x4000`, while the `JUMP_SLOT` slots at `0x4000` and `0x4008` are outside it.
- With **full RELRO** (`-z relro -z now`), every slot is resolved at startup and the whole GOT is made read-only. In the `-z now` build of our library, the `JUMP_SLOT` for `helper` moved to `0x3fd0`, inside the RELRO segment (`0x3e08`–`0x4000`).

Full RELRO plus `-fno-plt` is what many hardened distribution packages use. The cost is resolving every imported function at startup.

RELRO protects the GOT *after* relocation. The xz backdoor (CVE-2024-3094), found by Andres Freund in March 2024, attacked *during* relocation. As described in his oss-security report and later analyses by Kaspersky and LWN:

- On distributions that patched OpenSSH to link `libsystemd` for service notification, `sshd` indirectly loaded `liblzma`.
- The backdoor replaced liblzma's IFUNC resolvers `crc32_resolve` and `crc64_resolve`. Because `sshd` was built with `-Wl,-z,now`, those resolvers ran during startup relocation, and liblzma's symbols were resolved before many of `sshd`'s own.
- From inside the resolver, it parsed in-memory symbol tables and installed an `rtld-audit` hook into the dynamic loader. When the loader bound `RSA_public_decrypt` for `sshd`, the backdoor rewrote that `.got.plt` entry to point to its own code. This was possible because RELRO had not yet been applied.
- Freund noted that with `LD_BIND_NOT=1`, which tells the loader not to update the GOT, the backdoor did not appear to work.

The lesson is not that IFUNC, `-z now` or RELRO are bad: they were the mechanisms working as designed. Any code in any library in the process runs with the loader's privileges during startup. Dependency count is attack surface.

## 11. Trade-offs and a checklist

| Decision | Option A | Option B | What decides it |
| --- | --- | --- | --- |
| Binding time | Lazy: fast startup when few imports are used | `-z now`: predictable latency, missing symbols fail at startup, full RELRO | Long-running services and anything security-sensitive: `-z now` |
| Calls inside a library | Default: interposable, PLT, no inlining | Hidden visibility / `-fno-semantic-interposition` / `-Bsymbolic-functions` | Whether anyone needs to `LD_PRELOAD` inside your library (usually no) |
| Call sites | PLT stub + lazy resolution | `-fno-plt`: one indirect call through GOT | Combined with `-z now` in hardened builds |
| Exported data | Copy relocation in executable | Accessor functions, or GOT access via `-mno-direct-extern-access` | Any public variable whose size might change |
| Distribution | Dynamic: shared pages, security updates in one place | Static: no loader, no version skew, larger files, rebuild for every fix | Short-lived CLI tools and containers vs system packages |
| Plugins | `RTLD_LOCAL` | `RTLD_GLOBAL` / `RTLD_DEEPBIND` | Plugins with overlapping symbol names need `RTLD_LOCAL` and hidden visibility |

Checklist for a shared library you own:

- Compile with `-fvisibility=hidden` and export the API explicitly; add a version script if you need versioned symbols.
- If you cannot do that yet, add `-fno-semantic-interposition`, and benchmark.
- Do not export variables; export functions.
- Link with `-Wl,-z,relro,-z,now`; consider `-Wl,-z,pack-relative-relocs` if your minimum glibc is 2.36.
- Check `readelf -d` (NEEDED, RUNPATH, FLAGS), `readelf -rW` (counts of `JUMP_SLOT`, `GLOB_DAT`, `COPY`), and `readelf --dyn-syms` (what you export) in CI.
- When debugging, use `LD_DEBUG=libs` (search paths), `LD_DEBUG=bindings` (who resolved to whom), `LD_DEBUG=statistics` (relocation counts), and `ldd` only on binaries you trust, since it may run the program's loader.

## Summary

- The dynamic loader maps dependencies, applies relocations, applies RELRO, runs initializers and only then reaches `main`. Code stays read-only and shared; per-process addresses live in the GOT.
- A PLT entry is an indirect jump through a GOT slot. With lazy binding the slot first points back into the PLT so the resolver can fill it on the first call; `-z now` fills every slot at startup.
- Symbols are looked up in load order and the first definition wins. This makes `LD_PRELOAD` possible and forces a shared library to call its own exported functions through the PLT without inlining. Here that made a tight loop 1.53 ns per iteration instead of 0.34 ns when inlined.
- Hidden visibility removes the cost at the source; `-fno-semantic-interposition` and `-Bsymbolic(-functions)` remove it with flags. CPython reports up to 30% from the compiler flag alone.
- Copy relocations fix a variable's size into the executable at link time; growing an exported array silently broke results until the executable was relinked or compiled for GOT access.
- Symbol versions give backward but not forward compatibility; IFUNC and glibc-hwcaps choose implementations per CPU; `DT_RELR` cut relative relocation metadata from 48 KB to 368 bytes in the example.
- Full RELRO closes the writable GOT after startup. The xz backdoor shows that code running inside the loader during relocation is still fully trusted.

## References

- Ulrich Drepper, [How To Write Shared Libraries](https://www.akkadia.org/drepper/dsohowto.pdf)
- [System V Application Binary Interface, AMD64 Architecture Processor Supplement](https://gitlab.com/x86-psABIs/x86-64-ABI) (x86-64 psABI: relocation types, PLT/GOT, microarchitecture levels)
- Linux man-pages: [ld.so(8)](https://man7.org/linux/man-pages/man8/ld.so.8.html), [dlopen(3)](https://man7.org/linux/man-pages/man3/dlopen.3.html), [dlsym(3)](https://man7.org/linux/man-pages/man3/dlsym.3.html), [rtld-audit(7)](https://man7.org/linux/man-pages/man7/rtld-audit.7.html)
- glibc [NEWS](https://sourceware.org/git/?p=glibc.git;a=blob_plain;f=NEWS) (2.33 glibc-hwcaps, 2.35 prelink removal, 2.36 DT_RELR) and the [GNU IFUNC wiki page](https://sourceware.org/glibc/wiki/GNU_IFUNC)
- GNU ld manual, [Command-line Options](https://sourceware.org/binutils/docs/ld/Options.html) (`-z now`, `-z relro`, `-z pack-relative-relocs`, `-Bsymbolic`)
- GCC manual, [Code Gen Options](https://gcc.gnu.org/onlinedocs/gcc/Code-Gen-Options.html) (`-fno-plt`, `-fno-semantic-interposition`, `-fvisibility`) and [x86 Options](https://gcc.gnu.org/onlinedocs/gcc/x86-Options.html) (`-mno-direct-extern-access`)
- Fangrui Song (MaskRay), [All about Procedure Linkage Table](https://maskray.me/blog/2021-09-19-all-about-procedure-linkage-table), [-fno-semantic-interposition](https://maskray.me/blog/2021-05-09-fno-semantic-interposition), [Copy relocations, canonical PLT entries and protected visibility](https://maskray.me/blog/2021-01-09-copy-relocations-canonical-plt-entries-and-protected)
- Ian Lance Taylor, [Linkers](https://www.airs.com/blog/archives/38) (20-part series)
- [What's New In Python 3.10](https://docs.python.org/3/whatsnew/3.10.html) (Optimizations: `-fno-semantic-interposition`) and Tomas Orsava, Victor Stinner, Petr Viktorin, [Red Hat Enterprise Linux 8.2 brings faster Python 3.8 run speeds](https://developers.redhat.com/blog/2020/06/25/red-hat-enterprise-linux-8-2-brings-faster-python-3-8-run-speeds)
- Andres Freund, [backdoor in upstream xz/liblzma leading to ssh server compromise](https://www.openwall.com/lists/oss-security/2024/03/29/4), oss-security, 2024; [How the XZ backdoor works](https://lwn.net/Articles/967192/), LWN; Kaspersky, [XZ backdoor story, part 1](https://securelist.com/xz-backdoor-story-part-1/112354/)
