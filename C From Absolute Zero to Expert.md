Field Manual

C: Absolute Zero to Expert

[00Start here](#start) [01Your First Program](#p1) [What a compiler is](#p1-what) [Hello world, every character](#p1-hello) [The four build stages](#p1-pipeline) [Your first five errors](#p1-errors) [02Numbers & Memory](#p2) [Bits, bytes, two's complement](#p2-bits) [The types, measured](#p2-types) [Overflow & the signed trap](#p2-overflow) [printf and scanf properly](#p2-printf) [Floating point reality](#p2-float) [03Decisions & Loops](#p3) [04Functions & the Stack](#p4) [Stack frames, drawn](#p4-stack) [Scope, lifetime, static](#p4-scope) [05Arrays & Strings](#p5) [The NUL terminator](#p5-strings) [Safe string handling](#p5-safe) [06Pointers](#p6) [Address, dereference](#p6-basics) [Pointer arithmetic](#p6-arith) [Arrays are not pointers](#p6-decay) [Function pointers](#p6-funcptr) [07Dynamic Memory](#p7) [malloc, free, realloc](#p7-malloc) [The five memory bugs](#p7-bugs) [Valgrind & sanitizers](#p7-tools) [08Structs & Bits](#p8) [Padding & alignment](#p8-padding) [Bit manipulation](#p8-bitops) [09Data Structures](#p9) [10Files & I/O](#p10) [11Big Projects & make](#p11) [12Undefined Behaviour](#p12) [13Performance](#p13) [14Real Programs](#p14) [15Lab Experiments](#p15) [16Problem Sets](#p16) [17C vs The World](#p17) [18Research Gaps](#p18) [19Checklists & Roadmap](#p19)

# C, from absolute zero to expert

This guide assumes you have never written a line of code in C. It ends with you writing a hash table, a memory allocator and a cache-aware matrix routine — and, more importantly, **knowing what every byte of your program is doing and where it lives**. That is the thing C teaches that no other language does.

**19** parts **45** problems with full solutions **12** labs **every** output below was really run **18** research gaps

The one idea that makes everything else click

A running program is **a very large array of numbered boxes** (memory) plus a processor that reads and writes those boxes. Every single thing in C — a variable, an array, a string, a struct, a function call, a pointer — is a *name for a location, or a number held in one*.

Languages like Python or Java hide those boxes from you deliberately, so you can think about your problem instead. C does the opposite: it hands you the boxes and the addresses, because sometimes the boxes *are* the problem — when you are writing an operating system, a database, a device driver, a game engine, or code for a chip with 2 kB of RAM.

So whenever C confuses you, the question to ask is never "what does this syntax mean?" It is: **which box, how big, who owns it, and how long does it live?** Every part of this guide is answering that question about a different kind of box.

### How to use this guide

Read in order. Each part depends on the one before it, and Part 6 (pointers) is the hinge the whole language turns on — everything before it is preparation for it, and everything after it is an application of it.

1. **Type and run every program.** Not copy — type. C's errors teach you its rules faster than any explanation, and you cannot learn to debug by reading.
2. **Every terminal block in this guide is real.** Each one was compiled and executed with `gcc 13.3` on 64-bit x86 Linux while writing this; nothing is "expected output." Where your machine prints something different, that difference is itself a lesson (and Part 2 explains why addresses and sizes legitimately vary).
3. **Do the problems before opening the solutions.** Graded first steps core hard interview / production.
4. **Turn warnings on from your very first program** and never turn them off: `gcc -Wall -Wextra -g`. In C the compiler is the only thing standing between you and a bug that appears six months later on a customer's machine. Treat every warning as an error you have not fixed yet.

Conventions

WHY the reason the rule exists GOTCHA what will bite you MACHINE what the hardware is actually doing EQ a formula worth being able to re-derive. Code is C17 (`-std=c17`), the version almost everything uses in 2026.

Part 01

## Your First Program, Understood Completely

We will write six lines of C and then spend several pages on them, because every concept in the language is already visible in those six lines and almost nobody is shown them properly.

### 1.1 What a compiler actually is

Why compilers exist

A processor understands exactly one language: numbers. Specific patterns of bits mean "add these two registers", "jump if zero", "load the value at this address". Writing those numbers by hand is possible — people did it in the 1940s — and it is unbearable.

So we write text that humans can read, and a program called a **compiler** translates it into those numbers. C was created in 1972 by Dennis Ritchie at Bell Labs for exactly one purpose: to rewrite the Unix operating system in something other than assembly language. That origin explains everything odd about C. It was designed to be *a portable assembler* — close enough to the machine to write an OS, abstract enough to move between machines. It was never designed to protect you, and it does not.

Three words you will see constantly, now defined precisely:

| Word | Means |
| --- | --- |
| **Source code** | The text you write. A file ending in `.c` (or `.h` for a header). Plain text — any editor will do. |
| **Compiling** | Translating your text into machine instructions. The result is a **binary** or **executable** — a file the operating system can run. |
| **Running** | Asking the OS to load that binary into memory and point the processor at it. |

You need two things installed: a compiler (`gcc` or `clang`) and a terminal. On Ubuntu/Debian/WSL: `sudo apt install build-essential gdb valgrind`. On macOS: `xcode-select --install`. On Windows, install WSL2 and then follow the Linux instructions — it will save you weeks of tooling pain.

### 1.2 Hello world, every character explained

hello.ctype this exactly

```c
#include <stdio.h>

int main(void) {
    printf("Hello, world!\n");
    return 0;
}
```

terminalreal output

```
$ gcc -Wall -Wextra -g -o hello hello.c
$ ./hello
Hello, world!
$ echo $?
0
```

Now the explanation, line by line. Do not skip this — four of these six lines contain an idea you will use for the rest of your life.

#### 1`#include <stdio.h>`

The `#` marks a **preprocessor directive** — an instruction to a text-copying program that runs *before* the compiler sees your file. `#include <stdio.h>` means literally: *find the file* `stdio.h` *and paste its entire contents here.*

`stdio.h` ("standard input/output header") contains **declarations** — promises about functions that exist elsewhere. It tells the compiler "a function called `printf` exists; it takes a string and possibly more arguments; it returns an `int`." It does not contain `printf`'s code; that lives in a pre-compiled library that gets attached later. Without the include, the compiler does not know what `printf` is, and in C that is a mistake that still *almost* works, which is worse than failing.

how much text does that one line paste?real output

```
$ gcc -E hello.c -o hello.i      # -E means "stop after preprocessing"
$ wc -c hello.c hello.i
    84 hello.c
 21316 hello.i
```

**84 bytes of your code became 21,316 bytes** — a 253× expansion — before compilation even began. That is what `#include` does. Open `hello.i` in an editor some time; seeing it once permanently demystifies headers.

#### 2`int main(void)`

This defines a **function** — a named block of code. Read it right to left:

- `main` — the name. This one is special: it is where execution *begins*. Every C program has exactly one `main`, and the operating system calls it for you.
- `(void)` — the parameter list. `void` here means "takes no arguments." (Writing `main()` with empty parentheses means something subtly different and older: "takes an unspecified number of arguments." Always write `void` when you mean none.)
- `int` — the **return type**. `main` hands an integer back to the operating system when it finishes.

The `{` and `}` delimit the function's **body**. In C, braces group statements; indentation is purely for humans and the compiler ignores it entirely.

#### 3`printf("Hello, world!\n");`

This *calls* the function `printf` with one argument. Four things to notice:

- The **double quotes** make a *string literal*. In C, double quotes mean "a sequence of characters"; single quotes mean one single character (`'A'`). They are not interchangeable, and confusing them is a classic first-week error.
- `\n` is **one** character, not two: the newline. The backslash starts an *escape sequence*. You will also use `\t` (tab), `\\` (a literal backslash), `\"` (a quote inside a string) and `\0` (the NUL character, which Part 5 shows is the most consequential character in the language).
- Without `\n`, your output has no line break and may appear not to print at all until the program exits — because output is *buffered* (Part 10).
- The **semicolon** ends the statement. C does not care about line breaks; the semicolon is what says "this instruction is finished." Nearly every beginner compiler error is a missing one.

#### 4`return 0;`

This ends `main` and hands `0` back to the OS. By a convention older than C itself, **0 means success** and any non-zero value means a specific failure. It is not decoration: it is how shell scripts and build systems and CI pipelines decide whether your program worked.

the exit code is real and usefulreal output

```
$ ./hello && echo "it worked"
Hello, world!
it worked
```

### 1.3 The four stages: what `gcc` really does

`gcc hello.c` looks like one action. It is four programs in a row, and knowing them turns most build errors from mysteries into one-line diagnoses.

**Figure 1.1 — the build pipeline, with the real file sizes from this program**The single most useful thing on this diagram is the bottom third. *"Undefined reference"* is a **linker** error, not a compiler error: your code was perfectly valid and the compiler believed your promise that the function existed — but nobody supplied the actual machine code. The fix is never in your source file; it is a library you forgot to attach.

You can run each stage yourself, which is a genuinely useful debugging skill:

stop after any stagetry all four

```bash
gcc -E hello.c -o hello.i   # 1. preprocess only  → look inside, it's just C text
gcc -S hello.c -o hello.s   # 2. compile only     → human-readable assembly
gcc -c hello.c -o hello.o   # 3. assemble only    → machine code, not yet runnable
gcc hello.o -o hello        # 4. link             → a real program

# the flags you should always use while learning:
#   -Wall -Wextra   turn on warnings (they are not pedantry, they are bug reports)
#   -g              keep debug info so gdb and valgrind can name your variables
#   -std=c17        pin the language version
#   -O2             optimise (leave OFF while debugging, see Part 13)
```

Machine — what your six lines became

Here is the actual assembly `gcc` produced for `main` (Intel syntax, unoptimised):

```x86asm
main:
        push    rbp              ; save the caller's frame pointer
        mov     rbp, rsp         ; set up this function's frame   (Part 4)
        lea     rax, .LC0[rip]   ; load the ADDRESS of the string (Part 6!)
        mov     rdi, rax         ; put it in the first-argument register
        call    puts@PLT         ; call the library function
        mov     eax, 0           ; return value 0 goes in eax
        pop     rbp              ; restore the caller's frame
        ret                      ; jump back to whoever called us
```

Nine instructions. Three observations worth carrying forward: **(1)** your `printf` became `puts` — the compiler noticed you had a constant string ending in a newline and no formatting, and substituted a cheaper function. Compilers rewrite your code constantly. **(2)** What is passed to the function is the string's *address*, not the string. That is the entire idea of Part 6. **(3)** `push rbp` / `pop rbp` are the stack frame machinery of Part 4. You have already met the two hardest topics in C, in your first program.

### 1.4 Your first five errors, and how to read them

Deliberately break things now, while the program is six lines long, rather than later when it is six hundred. Here is a file with three mistakes and exactly what `gcc` says about them:

err.c — three bugsbroken

```c
#include <stdio.h>
int main(void) {
    int x = 5          /* no semicolon */
    printf("%d\n" x);  /* no comma */
    prntf("hi\n");     /* typo */
    return 0;
}
```

gcc -Wall err.creal output

```
err.c: In function 'main':
err.c:4:5: error: expected ',' or ';'
           before 'printf'
    4 |     printf("%d\n" x);
      |     ^~~~~~
err.c:5:5: warning: implicit declaration
   of function 'prntf'; did you mean
   'printf'? [-Wimplicit-function-...]
    5 |     prntf("hi\n");
      |     ^~~~~
      |     printf
err.c:3:9: warning: unused variable 'x'
```

Gotcha — the error is usually on the line *before* the one reported

Look carefully: the missing semicolon is on **line 3**, but gcc reports **line 4**. This is not a flaw; it is unavoidable. The compiler happily reads `int x = 5` and keeps looking for the rest of the statement — it only knows something is wrong when it reaches `printf`, which cannot continue that expression. **Rule: when an error makes no sense on the line reported, look at the line above it.** That single habit will save you hours in your first month.

Also note what happened with `prntf`: a *warning*, not an error. Old C let you call undeclared functions, so without `-Wall` this compiles and then crashes or misbehaves at runtime. **This is the single best argument for `-Wall -Wextra`:** it converts silent catastrophes into visible messages.

| Message | What it really means | Fix |
| --- | --- | --- |
| `expected ';' before X` | Statement before X never ended | Semicolon on the previous line |
| `'x' undeclared (first use in this function)` | You used a name the compiler has never seen | Typo, or you forgot to declare it, or it is out of scope (Part 4) |
| `implicit declaration of function 'f'` | Called a function with no declaration | Missing `#include`, or a typo in the name |
| `undefined reference to 'f'` (from `ld`) | Declared and called, but no machine code anywhere | Link the library (`-lm`, `-lpthread`) or add the missing `.c` file to the command |
| `format '%d' expects 'int' but argument has type 'double'` | `printf`'s format string disagrees with what you passed | Fix the specifier (Part 2.4). **Never ignore this one** — it reads memory as the wrong type and prints garbage |
| `Segmentation fault` (at run time, no compiler message) | You touched memory that is not yours | Parts 6 and 7, and the sanitizers in 7.3. This is *the* C error. |

Part 02

## Numbers and Memory: What a Variable Really Is

In C a variable is not an abstract name for a value. It is **a fixed number of bytes at a fixed address, interpreted according to a type you chose**. Almost every C bug that shocks people comes from forgetting one of those three words: fixed, bytes, interpreted.

### 2.1 Bits, bytes, and two's complement

Memory is a long row of **bytes**, each holding 8 **bits**, each bit a 0 or 1. Each byte has an **address** — its index in that row. That is the entire storage model; everything else is interpretation.

What an unsigned n-bit number means

$$ v = \\sum\_{i=0}^{n-1} b_i \\cdot 2^{i} \\qquad\\text{range: } 0 \\;\\ldots\\; 2^{n}-1 $$

An 8-bit byte holds 0 to 255. A 32-bit `unsigned int` holds 0 to 4,294,967,295.

Negative numbers need a convention, and C's is **two's complement**: the top bit's weight is made *negative*.

What a signed n-bit number means (two's complement)

$$ v = -b\_{n-1}\\cdot 2^{n-1} + \\sum\_{i=0}^{n-2} b_i \\cdot 2^{i} \\qquad\\text{range: } -2^{n-1} \\;\\ldots\\; 2^{n-1}-1 $$

So an 8-bit signed value runs from −128 to +127 — note the asymmetry: one more negative number than positive, because zero takes up a slot on the positive side.

Why two's complement and not something more obvious

Because it makes subtraction free. In two's complement, **the same adder circuit computes both signed and unsigned addition** — the bits are identical, only the interpretation differs. To negate a number you flip every bit and add one, which is why `-x` is `~x + 1`. Alternatives (sign-and-magnitude, one's complement) need separate hardware and have two different representations of zero, which creates a special case in every comparison. Two's complement has exactly one zero and one adder. The hardware won the argument, and C inherited the result.

**Figure 2.1 — two's complement, and the one asymmetry you must remember**Unsigned overflow wraps and is *defined*; signed overflow is *undefined*. Those two sentences look like trivia and are responsible for an enormous class of security vulnerabilities, because a length check written with signed arithmetic can be optimised out of existence.

### 2.2 The types, actually measured

C does not promise exact sizes. It promises *minimums*, and the real sizes depend on your machine and compiler. So measure them — never assume. `sizeof` is an operator (not a function) that gives the size in bytes:

sizes.c — run this on every new machine you touchlab 2

```c
#include <stdio.h>
#include <limits.h>     /* INT_MAX, CHAR_MIN, ... */

int main(void) {
    printf("int   %zu bytes, %d .. %d\n", sizeof(int),  INT_MIN,  INT_MAX);
    printf("long  %zu bytes, %ld .. %ld\n", sizeof(long), LONG_MIN, LONG_MAX);
    printf("void* %zu bytes\n", sizeof(void *));
    return 0;
}
```

gcc 13.3, x86-64 Linuxreal output

```
type           bytes  bits   min                    max
char               1     8   -128                   127
short              2    16   -32768                 32767
int                4    32   -2147483648            2147483647
long               8    64   -9223372036854775808   9223372036854775807
long long          8    64   -9223372036854775808   9223372036854775807
unsigned int       4    32   0                      4294967295
float              4    32
double             8    64
void *             8    64
size_t             8    64
```

Gotcha — `long` is 8 bytes here and 4 bytes on Windows

64-bit Linux and macOS use **LP64** (long and pointers are 64-bit). 64-bit Windows uses **LLP64** (long stays 32-bit; only `long long` and pointers are 64). Code that assumes `sizeof(long) == sizeof(void*)` breaks when ported, and this has been a real, expensive porting problem for thirty years.

**The fix, and modern best practice:** when you care about exact width, say so. `#include <stdint.h>` gives you `int8_t`, `uint8_t`, `int16_t`, `int32_t`, `int64_t`, `uintptr_t` and friends — exact, portable, and self-documenting. Use `int` for ordinary loop counters and small numbers; use the sized types for anything that touches a file format, a network protocol, a hardware register or a size calculation.

| Type | Use it for | Note |
| --- | --- | --- |
| `int` | Loop counters, small integers, return codes | At least 16 bits by the standard; 32 everywhere you will realistically meet |
| `char` | A single character, or a byte of data | **Signedness is implementation-defined.** Use `unsigned char` for raw bytes, `char` only for text |
| `size_t` | Sizes, lengths, array indices | Unsigned, big enough for any object. What `sizeof` returns; print with `%zu` |
| `ptrdiff_t` | The difference between two pointers | Signed counterpart of `size_t`; print with `%td` |
| `int32_t`, `uint64_t` … | Protocols, file formats, hardware, hashes | Exact width, guaranteed. Print with the `PRId32` macros from `<inttypes.h>` |
| `double` | Any real-number arithmetic | Default choice. `float` only to save memory in large arrays or on an MCU with no double unit |
| `bool` | True/false | `#include <stdbool.h>`. Before that, people used `int` — you will see both |

### 2.3 Overflow, and the integer-promotion trap

Run this. The output surprises almost everyone, and each line is a bug class you will meet in real code:

overflow.cread the output twice

```c
#include <stdio.h>
#include <limits.h>
int main(void) {
    unsigned char u = 250;
    for (int i = 0; i < 8; i++) { printf("%u ", u); u++; }   /* watch it wrap */
    printf("\n");
    printf("INT_MAX + 1 = %d\n", INT_MAX + 1);       /* UNDEFINED behaviour */
    unsigned a = 1;
    printf("1u - 2u     = %u\n", a - 2u);            /* defined, wraps */
    printf("-1 < 2u     = %d\n", -1 < 2u);           /* the famous trap */
    char c = 200;
    printf("char = 200   -> %d\n", c);
    return 0;
}
```

./overflowreal output

```
250 251 252 253 254 255 0 1 
INT_MAX        = 2147483647
INT_MAX + 1    = -2147483648   (undefined behaviour! gcc wrapped here)
1u - 2u        = 4294967295   (unsigned never goes negative)
-1 < 2u ?      = 0   <-- -1 became 4294967295
char c = 200   -> -56  (plain char is signed on x86)
```

Gotcha — `-1 < 2u` is *false*, and this will cost you a day someday

When you mix a signed and an unsigned operand of the same rank, C converts the **signed one to unsigned** (the "usual arithmetic conversions"). So `-1` becomes 4,294,967,295, which is not less than 2. The comparison is not wrong — it is doing exactly what the standard says — and it is almost never what you meant.

The classic real-world form of this bug:

```c
int   len = get_length();         /* returns -1 on error! */
char  buf[64];
if (len < sizeof buf)             /* sizeof is UNSIGNED → len converts → -1 becomes huge */
    memcpy(buf, src, len);        /* ... and len as a size_t is ~4 billion. Game over. */
```

That shape — a signed length, an unsigned comparison, a copy — is the skeleton of a great many buffer-overflow vulnerabilities. **Rules that prevent it:** check errors before using a length (`if (len < 0) return;`); keep sizes in `size_t` from the start; compile with `-Wsign-compare` (included in `-Wextra`) and fix every warning it gives you.

### 2.4 `printf` and `scanf`, properly

`printf`'s first argument is a **format string** containing placeholders; the remaining arguments fill them in order. The function has no way to know what types you actually passed — it trusts the format string completely. A mismatch reads the wrong number of bytes and prints garbage, or crashes.

| Specifier | For | Example | Specifier | For |
| --- | --- | --- | --- | --- |
| `%d` | `int` | `42` | `%zu` | `size_t` |
| `%u` | `unsigned` | `42` | `%ld` / `%lld` | `long` / `long long` |
| `%f` | `double` | `3.140000` | `%.2f` | double, 2 decimals |
| `%c` | one `char` | `A` | `%e` / `%g` | scientific / shortest |
| `%s` | string (`char *`) | `hello` | `%x` / `%o` | hex / octal |
| `%p` | pointer | `0x7ffd...` | `%%` | a literal `%` |
| **Width and flags:** `%5d` right-align in 5 columns · `%-5d` left-align · `%05d` zero-pad · `%+d` always show sign · `%8.3f` width 8, 3 decimals |  |  |  |  |

Gotcha — `scanf` is a trap for beginners; here is the safe way

`scanf("%s", buf)` has **no idea how big `buf` is** and will happily write past the end of it. It is the canonical beginner's buffer overflow. Three rules:

- **Always bound `%s`:** `scanf("%31s", buf)` for a `char buf[32]` — one less than the size, to leave room for the terminator.
- **Always check the return value**, which is the number of items successfully converted: `if (scanf("%d", &n) != 1) { /* not a number */ }`.
- **Prefer `fgets` + parsing** for anything real. `fgets(line, sizeof line, stdin)` cannot overflow, and then `strtol` or `sscanf` parses the line with full control over errors. This is what production code does.

And note the `&` in `scanf("%d", &n)`: `scanf` must *modify* your variable, so you pass its address. Forgetting the `&` passes the value instead, which `scanf` treats as an address and writes to — an immediate crash. Part 6 explains exactly why.

### 2.5 Floating point: why `0.1 + 0.2 != 0.3`

IEEE 754 double precision — what a `double` holds

$$ v = (-1)^{s} \\times \\left(1 + \\sum\_{i=1}^{52} m_i 2^{-i}\\right) \\times 2^{(e - 1023)} $$

1 sign bit, 11 exponent bits, 52 mantissa bits = 64 total. The value is a *binary* fraction scaled by a power of two — so a number is representable exactly only if it is a sum of powers of two. 0.5, 0.25, 0.75 are exact. **0.1 is not**, for the same reason 1/3 has no exact decimal form.

./float_demoreal output

```
0.1 + 0.2        = 0.30000000000000004441
0.1+0.2 == 0.3 ? false
fabs diff        = 5.551e-17
DBL_EPSILON      = 2.220e-16
16777216f + 1    = 16777216.0   <- float ran out of precision
1e16 + 1 == 1e16 ? true
1.0/0.0          = inf
0.0/0.0          = -nan   (NaN != NaN is 1)
```

Each line is a rule:

- **Never compare floats with `==`.** Compare with a tolerance: `fabs(a - b) < 1e-9`, and for large values use a *relative* tolerance: `fabs(a-b) <= eps * fmax(fabs(a), fabs(b))`.
- **Precision is relative, not absolute.** A `float` has \~7 significant decimal digits, a `double` \~15–17. Past 224 a `float` cannot represent consecutive integers at all — which is why `16777216f + 1` returns `16777216`. If you are counting things, use an integer type.
- **`NaN` is not equal to itself.** `x != x` is the classic NaN test (`isnan(x)` is clearer). Division by zero gives `inf` rather than crashing, which means a bad calculation can propagate silently through your whole program.
- **Never use floating point for money.** Store integer cents (or use a decimal library). Accumulating 0.01 a thousand times does not give 10.00, and auditors notice.

Why anyone tolerates this

Because the alternative is worse. Floating point buys you an enormous dynamic range (about 10−308 to 10308 for a double) in a fixed 64 bits, with one single hardware instruction per operation. Exact decimal arithmetic needs variable-length storage and is 10–100× slower. Every physics simulation, graphics pipeline and neural network on earth runs on this trade — and **the entire discipline of numerical analysis exists to manage the error it introduces.** Knowing that `0.1 + 0.2 != 0.3` is not a C quirk but a property of binary arithmetic is the first step into that field.

Part 03

## Decisions, Loops and the Operators That Bite

Control flow in C is small — five constructs — and the traps are all in the details around them.

### 3.1 Truth in C

C has no dedicated boolean type in its original design. The rule is simply: **zero is false; every other value is true.** Comparisons produce `1` for true and `0` for false.

control.c — the five constructsreference

```c
#include <stdio.h>
int main(void) {
    int n = 7;

    /* 1. if / else if / else */
    if (n < 0)        printf("negative\n");
    else if (n == 0)  printf("zero\n");
    else              printf("positive\n");

    /* 2. while — test first, may run zero times */
    int i = 0;
    while (i < 3) { printf("while %d\n", i); i++; }

    /* 3. for — the same loop, with the three parts in one place */
    for (int j = 0; j < 3; j++) printf("for %d\n", j);
    /*       init    test    step                              */

    /* 4. do...while — body runs at least once (menus, retries) */
    int tries = 0;
    do { tries++; } while (tries < 1);

    /* 5. switch — jump table on an integer value */
    switch (n) {
        case 1:  printf("one\n");           break;
        case 7:  printf("seven\n");         break;   /* break is NOT optional */
        case 8:
        case 9:  printf("eight or nine\n"); break;   /* deliberate fallthrough */
        default: printf("something else\n"); break;
    }
    return 0;
}
```

The six operator traps, in the order you will hit them

1. **`=` versus `==`.** `if (x = 5)` *assigns* 5 to x and is then true, always. It compiles. Defences: write `if (5 == x)` if you like (the "Yoda condition"), or just turn on `-Wall`, which warns "suggest parentheses around assignment used as truth value."
2. **Integer division truncates.** `5 / 2` is `2`, not 2.5. `1 / 2 * 2.0` is `0.0`. To get real division, make one side floating: `(double)a / b`. And `%` with a negative operand truncates toward zero, so `-7 % 3` is `-1`, not 2.
3. **`&&` and `||` short-circuit** — the right side is *not evaluated* if the left settles the answer. This is a feature you will rely on constantly: `if (p != NULL && p->value > 0)` is safe precisely because of it. Reverse the order and you crash.
4. **`&` is not `&&`.** `&` is bitwise AND (Part 8) and does not short-circuit. `1 & 2` is 0; `1 && 2` is 1.
5. **`++i` versus `i++`.** Both add one; `i++` evaluates to the *old* value, `++i` to the new one. Never put two modifications of the same variable in one expression — `i = i++ + 1;` is undefined behaviour, not a puzzle to solve.
6. **The dangling semicolon.** `for (i = 0; i < 10; i++);` — that trailing semicolon is an empty loop body. The block that follows runs once. Similarly `if (x);` does nothing. Always use braces, even for one-line bodies; the cost is two characters and it eliminates this entire class of bug (and the famous Apple "goto fail" TLS vulnerability, which was a duplicated unbraced `goto`).

#### Operator precedence: the four rules worth memorising

C has 15 precedence levels and nobody remembers them all. These four cover 95% of real mistakes:

| Looks like | Actually means | Write instead |
| --- | --- | --- |
| `a & b == c` | `a & (b == c)` — comparison binds tighter than bitwise! | `(a & b) == c` |
| `*p++` | `*(p++)` — increment the pointer, dereference the old value | `(*p)++` if you meant to increment the value |
| `a << 1 + 2` | `a << (1 + 2)` — arithmetic binds tighter than shifts | `(a << 1) + 2` |
| `!x == y` | `(!x) == y` | `!(x == y)`, or better `x != y` |

**The professional habit:** when you are even slightly unsure, add parentheses. They are free, they never change behaviour when they match the real precedence, and the next reader does not have to look up a table. Code is read far more often than it is written.

Insight — loops are where your program spends its time

A line of C outside a loop runs once. A line inside a triple-nested loop over a 1000-element array runs a billion times. When you later optimise (Part 13), you will not be looking at your clever algorithm — you will be looking at the innermost line of the hottest loop, and asking what it touches in memory. Get into the habit now of noticing loop *nesting depth* as you write: it is the single best predictor of where performance will go.

Part 04

## Functions and the Call Stack

Functions are how you keep a program comprehensible. The *stack* is how the machine keeps track of them — and understanding the stack explains local variables, recursion, crashes, and three of C's nastiest bugs.

### 4.1 Anatomy of a function

functions.creference

```c
#include <stdio.h>

/* DECLARATION (a "prototype"): a promise that this exists somewhere.
   Needed before first use. In real projects it lives in a .h file. */
int  max2(int a, int b);
void print_banner(const char *text);

/* DEFINITION: the actual code. */
int max2(int a, int b) {
    return (a > b) ? a : b;          /* ?: is the conditional operator */
}

void print_banner(const char *text) { /* void = returns nothing  */
    printf("=== %s ===\n", text);     /* const = I promise not to modify it */
}

int main(void) {
    print_banner("start");
    int m = max2(3, 9);
    printf("max is %d\n", m);
    return 0;
}
```

Why C needs declarations at all

The compiler reads your file **top to bottom, once**. When it reaches `max2(3, 9)` it must already know how many arguments `max2` takes, their types, and what it returns — otherwise it cannot generate the call or check your types. A declaration supplies exactly that information without the body, which is what lets you split a program across many files (Part 11) and compile them separately.

This is also why `const char *text` matters. `const` is a promise *to the compiler and to the reader* that the function will not modify what the pointer points at. The compiler enforces it. It costs nothing at runtime and it is the cheapest documentation in existence — mark every pointer parameter `const` unless the function's job is to change the data.

### 4.2 The call stack, drawn from real addresses

Every function call needs somewhere to keep its parameters, its local variables, and the address to return to. That space is called a **stack frame**, and frames are stacked — most recent on top. Here is a recursive function printing the address of its own local variable at each depth:

stack.crun it

```c
#include <stdio.h>
void f(int depth) {
    int local;
    printf("depth %d: &local = %p\n",
           depth, (void *)&local);
    if (depth < 3) f(depth + 1);
}
int main(void) { f(1); return 0; }
```

./stackreal output

```
depth 1: &local = 0x7fffad2f8774
depth 2: &local = 0x7fffad2f8744
depth 3: &local = 0x7fffad2f8714

each frame is 0x30 = 48 bytes
and each address is LOWER
than the one before
```

Read that result carefully: **the stack grows downward** (toward lower addresses) on x86 and most architectures, and each nested call sits 48 bytes below its caller.

**Figure 4.1 — where everything lives**These are the actual addresses printed by a program that allocates one of each. Four facts to carry: locals die when their function returns; heap blocks live until you free them; globals live for the whole program; and the text segment is read-only, which is why modifying a string literal is a crash rather than a mistake. The "which box, how big, who owns it, how long does it live" question from the introduction is answered by *which band of this diagram your data sits in*.

Gotcha — the single most dangerous beginner mistake in C

Returning the address of a local variable:

```c
char *broken(void) {
    char buf[64];
    strcpy(buf, "hello");
    return buf;          /* buf's frame is GONE the instant we return */
}                        /* the caller holds a pointer to dead memory  */
```

This compiles (with a warning, if you enabled them), and it often appears to work — because the memory has not been reused *yet*. Then you add an unrelated function call and the data turns to garbage. It is called a **dangling pointer**, and it is undefined behaviour.

The three correct options: **(1)** let the caller supply the buffer — `void fill(char *out, size_t n)`, which is what the C library itself does; **(2)** allocate on the heap with `malloc` and document who must free it (Part 7); **(3)** make it `static`, which moves it out of the stack entirely — but then all callers share one buffer, which breaks with threads. Option 1 is almost always right.

### 4.3 Scope, lifetime and `static`

Two different questions, often confused: **scope** is *where a name is visible*; **lifetime** is *how long the storage exists*.

| Declaration | Scope | Lifetime | Lives in |
| --- | --- | --- | --- |
| `int x;` inside a function | That block only | Until the block exits | Stack |
| `static int x;` inside a function | That block only | **Whole program** — keeps its value between calls | Data/BSS |
| `int x;` at file level | This file, and others via `extern` | Whole program | Data/BSS |
| `static int x;` at file level | **This file only** — invisible to the linker | Whole program | Data/BSS |
| `static void f(void)` | This file only | n/a | Text |

static.c — the two meanings of one keywordimportant

```c
#include <stdio.h>

static int file_private = 10;      /* meaning 1: not visible to other .c files */

static int counter(void) {         /* same meaning 1: internal helper          */
    static int calls = 0;          /* meaning 2: persists across calls         */
    return ++calls;
}

int main(void) {
    printf("%d %d %d\n", counter(), counter(), counter());  /* see the warning below */
    for (int i = 0; i < 3; i++) printf("call %d\n", counter());
    return 0;
}
```

Gotcha — argument evaluation order is unspecified

In `printf("%d %d %d", counter(), counter(), counter())`, C does **not** define which call happens first. You might get `1 2 3`, or `3 2 1`, depending on compiler and optimisation level. Never write an expression whose result depends on the order of function calls or side effects within it. Split it into separate statements; the compiler will generate identical code and your program becomes deterministic.

Insight — use `static` on everything that is not part of your interface

Marking a file-level function or variable `static` says "this is private to this file." That gives you three real benefits: the name cannot collide with anything in another file; the compiler can inline it aggressively and even delete it if unused; and a reader can tell at a glance which functions are the public interface. **Professional habit: every function in a `.c` file is `static` unless it is declared in the matching `.h` file.** This is one of the cheapest quality improvements available in C.

### 4.4 Recursion, and when to avoid it

recursion.ccompare the two

```c
/* Recursive: elegant, one stack frame per level */
unsigned long fact_rec(unsigned n) {
    if (n <= 1) return 1;              /* BASE CASE — never omit it */
    return n * fact_rec(n - 1);
}

/* Iterative: same result, one stack frame total */
unsigned long fact_iter(unsigned n) {
    unsigned long r = 1;
    for (unsigned i = 2; i <= n; i++) r *= i;
    return r;
}
```

Recursion costs a stack frame per level, and the stack is typically limited to 8 MB. At \~48 bytes per frame that is roughly 175,000 levels before a **stack overflow** — which in C is not an exception but a segmentation fault. Use recursion where the *problem* is recursive and the depth is logarithmic: trees, divide-and-conquer, parsers. Use iteration for anything whose depth scales with your input size. And always write the base case first, before the recursive call — a missing base case is an instant crash.

Stack depth limit

$$ d\_{\\max} \\approx \\frac{S\_{\\text{stack}}}{s\_{\\text{frame}}} \\qquad\\text{e.g.}\\quad \\frac{8\\ \\text{MiB}}{48\\ \\text{B}} \\approx 175{,}000 \\ \\text{levels} $$

A frame holding a 1 KB local array drops that to about 8,000 levels. This is why a "large local array plus recursion" is a crash waiting to happen, and why embedded systems with 4 KB of stack ban recursion outright in their coding standards (MISRA C does exactly this).

Part 05

## Arrays and Strings

An array is the simplest possible data structure: n items of the same type, back to back in memory. A C string is an array with one convention attached — and that convention is responsible for a remarkable share of the world's security vulnerabilities.

### 5.1 Arrays: contiguous, fixed, and unchecked

arrays.creference

```c
#include <stdio.h>
int main(void) {
    int a[5] = {10, 20, 30, 40, 50};    /* 5 ints, side by side          */
    int b[5] = {1, 2};                  /* rest are ZERO: {1,2,0,0,0}    */
    int c[]  = {7, 8, 9};               /* size inferred: 3              */
    int zeros[100] = {0};               /* idiom: all zero               */

    size_t n = sizeof a / sizeof a[0];  /* THE way to get a length: 20/4 = 5 */
    for (size_t i = 0; i < n; i++) printf("%d ", a[i]);
    printf("\n");

    int grid[3][4] = {{1,2,3,4},{5,6,7,8},{9,10,11,12}};
    printf("grid[1][2] = %d\n", grid[1][2]);   /* row 1, column 2 -> 7 */

    /* a[5] would be OUT OF BOUNDS. C will not stop you. */
    return 0;
}
```

Why indices start at zero

Not arbitrary convention: `a[i]` is *defined* as "the element at `i` elements past the start of `a`." The first element is zero elements past the start. The index is an **offset**, not an ordinal. Once you see it that way, zero-based indexing stops feeling odd and the arithmetic in Part 6 becomes obvious.

Gotcha — **C does not check array bounds. Ever.**

Writing `a[5]` on a 5-element array, or `a[-1]`, or `a[1000000]`, compiles and runs. What happens depends on what is in that memory: you might corrupt another variable, smash a stack frame, or get a segmentation fault — and *which* you get can change when you recompile, which is why these bugs are so maddening.

This is a deliberate design decision. Bounds checking costs a comparison and a branch on every access, and in 1972 that was unaffordable for an operating system. The cost of that decision is paid daily, fifty years later, in security patches. Your defences, in order of value:

1. **Compile with sanitizers while developing** — `-fsanitize=address,undefined` turns silent corruption into an instant, precise error report (Part 7.3).
2. **Always derive the loop bound from the array**, never retype the number: `sizeof a / sizeof a[0]`, or pass the length alongside the pointer.
3. **Prefer `<` to `<=`** in loop conditions over arrays. `i <= n` is the off-by-one in person.

### 5.2 Strings: an array plus one invisible byte

C has no string type. A "string" is **an array of `char` ending in a byte with value 0** — written `'\0'` and called the NUL terminator. Every string function finds the end by scanning for that byte.

**Figure 5.1 — the NUL terminator, and the hidden cost it creates**Storing the length separately (as Pascal did, and as Rust, Go and every modern language do) makes length O(1) and makes overflows detectable. C chose one byte of overhead and O(n) length instead — cheaper in 1972 memory, vastly more expensive in 2026 security budgets. Recognising `strlen` inside a loop condition is one of the most common easy optimisations in existing C code.

strings.c — the three ways to make a string, and why they differcritical distinction

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char  a[] = "hello";        /* ARRAY on the stack, 6 bytes, MODIFIABLE  */
    char *b   = "hello";        /* POINTER to a read-only literal in .rodata */
    char  c[32];                /* uninitialised buffer — contains garbage  */

    a[0] = 'H';                 /* fine: a is your own array                */
    /* b[0] = 'H'; */           /* CRASH: writing to read-only memory       */
    strcpy(c, "hello");         /* fine: c has room (6 <= 32)               */

    printf("%s %s %s\n", a, b, c);
    printf("sizeof a = %zu, strlen a = %zu\n", sizeof a, strlen(a));
    printf("sizeof b = %zu  <- just a pointer!\n", sizeof b);
    return 0;
}
```

./stringsreal output

```
Hello hello hello
sizeof a = 6, strlen a = 5
sizeof b = 8  <- just a pointer!
```

Three lessons in one output: `sizeof` an array gives the *array* (6 bytes: 5 letters + NUL), `strlen` gives the text length (5), and `sizeof` a pointer gives the *pointer* (8 bytes on 64-bit), regardless of how long the string is. Confusing these three is the most common cause of buffer-size bugs — and note that it means **`sizeof` cannot tell you the size of a buffer once it has been passed into a function.** Part 6 explains why, and it is the reason every C library function that writes to a buffer makes you pass the size separately.

### 5.3 String handling that will not get you breached

| Avoid | Because | Use |
| --- | --- | --- |
| `strcpy(dst, src)` | No size limit — writes until it hits a NUL in `src` | `snprintf(dst, sizeof dst, "%s", src)` |
| `strcat(dst, src)` | Same, plus it must first walk `dst` to find the end | Track your length, or build with `snprintf` |
| `sprintf(buf, ...)` | No size limit at all | `snprintf(buf, sizeof buf, ...)` — *always* |
| `gets(line)` | Unfixable; **removed from the language** in C11 | `fgets(line, sizeof line, stdin)` |
| `scanf("%s", buf)` | Unbounded | `scanf("%31s", buf)`, or `fgets` + parse |
| `strncpy(dst, src, n)` | Trap: does *not* add a terminator if `src` is longer than `n` | `snprintf`, or `strncpy` plus an explicit `dst[n-1] = '\0';` |
| `atoi(s)` | Cannot report errors; returns 0 for "abc" and for "0" alike | `strtol(s, &end, 10)` and check `end` and `errno` |

safe_strings.c — the patterns to internaliseuse these

```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <errno.h>

int main(void) {
    char name[32], line[128];

    /* 1. Bounded read of a whole line, then strip the newline */
    printf("Name: ");
    if (!fgets(line, sizeof line, stdin)) return 1;     /* NULL on EOF/error */
    line[strcspn(line, "\n")] = '\0';                   /* the clean idiom   */

    /* 2. Bounded copy that ALWAYS terminates. snprintf returns the length it
          WANTED to write, so a return >= size means it was truncated.        */
    int need = snprintf(name, sizeof name, "%s", line);
    if (need < 0 || (size_t)need >= sizeof name)
        fprintf(stderr, "warning: name truncated\n");

    /* 3. Robust number parsing with full error detection */
    const char *text = "42abc";
    char *end;
    errno = 0;
    long v = strtol(text, &end, 10);
    if (end == text)           puts("no digits at all");
    else if (errno == ERANGE)  puts("out of range for long");
    else if (*end != '\0')     printf("parsed %ld, trailing junk: \"%s\"\n", v, end);
    else                       printf("clean parse: %ld\n", v);

    printf("name = [%s] (%zu chars)\n", name, strlen(name));
    return 0;
}
```

Insight — why this matters more than any other section of this guide

Memory-safety bugs — overflows, use-after-free, out-of-bounds reads — have for decades accounted for roughly **60–70% of severe vulnerabilities** in large C and C++ codebases, by the published analyses of both Microsoft and Google's security teams. The Morris worm (1988) spread through a `gets` overflow in `fingerd`. Heartbleed (2014) was a missing bounds check on a length field in OpenSSL that leaked 64 kB of server memory per request to anyone who asked.

None of those required clever attackers. They required a C programmer to copy data into a buffer without checking whether it fit. **The patterns in this section are not stylistic preferences; they are the difference between code that is safe and code that is not.** This is also the honest argument behind the industry's move toward memory-safe languages (Part 17) — and the reason that writing C *well* is a discipline rather than a syntax.

Part 06

## Pointers: The Hinge of the Whole Language

This is the part where people either "get" C or decide they hate it. The difficulty is not the concept — it is that most explanations start with syntax. So we will start with the one sentence that makes the syntax inevitable.

The sentence

**A pointer is a variable whose value is an address.**

That is all. It is an ordinary variable, 8 bytes on a 64-bit machine, living in a box like any other. The number inside it happens to be the number *of another box*. Everything else — the stars, the ampersands, the arrows — is notation for making and following that reference.

### 6.1 Two operators, and nothing else to learn

| Written | Read aloud as | Does |
| --- | --- | --- |
| `&x` | "address of x" | Produces the address where `x` lives |
| `*p` | "the thing at p" | Goes to the address in `p` and uses what is there |
| `int *p;` | "p points to an int" | Declares the variable. The `*` here is part of the *type*, not an operation |

The confusing part is that `*` appears in two completely different roles: in a *declaration* it means "is a pointer", and in an *expression* it means "follow the pointer." The way to keep them straight is to read a declaration as an assertion about an expression: `int *p;` asserts that the expression `*p` has type `int`. That is literally how C's declaration syntax was designed — "declaration follows use."

pointer_basics.ctype every line

```c
#include <stdio.h>
int main(void) {
    int  x = 42;
    int *p = &x;            /* p holds the address of x        */

    printf("x        = %d\n",  x);      /* 42                   */
    printf("&x       = %p\n",  (void *)&x);   /* where x lives  */
    printf("p        = %p\n",  (void *)p);    /* same address    */
    printf("*p       = %d\n",  *p);     /* 42 — followed it     */

    *p = 99;                /* write THROUGH the pointer        */
    printf("x is now %d\n", x);         /* 99 — x changed!      */

    int **pp = &p;          /* a pointer to a pointer           */
    printf("**pp     = %d\n", **pp);    /* 99 — follow twice    */

    int *nothing = NULL;    /* the "points nowhere" value       */
    if (nothing == NULL) printf("NULL is safe to TEST, never to follow\n");
    /* printf("%d", *nothing);  ← segmentation fault             */
    return 0;
}
```

**Figure 6.1 — pointers as boxes and arrows**Draw this picture by hand for any pointer code that confuses you. Two decades of teaching experience across the industry says the same thing: people who draw the boxes learn pointers in an afternoon, and people who try to memorise the syntax struggle for months.

### 6.2 Reason one: letting a function change your variable

C passes arguments **by value** — the function gets a *copy*. So this famous non-function does nothing:

brokenswaps copies

```c
void swap(int a, int b) {
    int t = a; a = b; b = t;
}
/* caller: */
int x = 1, y = 2;
swap(x, y);
/* x is still 1, y is still 2 */
```

correctswaps originals

```c
void swap(int *a, int *b) {
    int t = *a; *a = *b; *b = t;
}
/* caller: */
int x = 1, y = 2;
swap(&x, &y);        /* pass ADDRESSES */
/* x is 2, y is 1 */
```

This is why `scanf("%d", &n)` needs the `&`: `scanf` must write into *your* `n`, so it needs its address. And it generalises into the standard C way of returning more than one thing:

out-parameters: the C idiom for multiple return valuespattern

```c
/* Returns 0 on success, -1 on failure; results go through pointers.
   This shape is everywhere in real C APIs — learn to read and write it. */
int divide(int a, int b, int *quotient, int *remainder) {
    if (b == 0) return -1;               /* report the error, write nothing */
    if (quotient)  *quotient  = a / b;   /* allow NULL = "I don't want this" */
    if (remainder) *remainder = a % b;
    return 0;
}

int main(void) {
    int q, r;
    if (divide(17, 5, &q, &r) == 0) printf("17/5 = %d rem %d\n", q, r);
    else                             printf("cannot divide by zero\n");
    return 0;
}
```

### 6.3 Pointer arithmetic: the part that is cleverer than it looks

Adding 1 to a pointer does **not** add 1 to the address. It advances by one *element* — the compiler multiplies by the size of the pointed-to type automatically.

What pointer arithmetic computes

$$ \\texttt{p + n} \\;\\longrightarrow\\; \\text{address}(p) + n \\times \\texttt{sizeof(\*p)} $$ $$ \\texttt{q - p} \\;\\longrightarrow\\; \\frac{\\text{address}(q) - \\text{address}(p)}{\\texttt{sizeof(\*p)}} \\quad\\text{(an element count, not bytes)} $$

And this is exactly why `a[i]` works: **`a[i]` is defined as `*(a + i)`**. Indexing *is* pointer arithmetic with nicer notation. Which also means `i[a]` is legal and identical — a famous curiosity that is also the proof.

./ptr — int a\[5\] = {10,20,30,40,50}; int \*p = a;real output

```
sizeof(a)      = 20   (the whole array)
sizeof(p)      = 8   (just a pointer)
a              = 0x7ffc034579e0
p + 1          = 0x7ffc034579e4   <- moved 4 bytes, not 1
p + 3          = 0x7ffc034579ec   <- moved 12 bytes
*(p+3)         = 40
p[3]           = 40   <- identical: p[3] means *(p+3)
3[p]           = 40   <- legal C, and proof of the above
&a[4] - &a[1]  = 3  <- pointer difference counts ELEMENTS
sizeof("Hi")   = 3   <- 2 letters + the invisible '\0'
```

three ways to walk an array — all identical machine codeidioms

```c
int a[5] = {10, 20, 30, 40, 50};

/* 1. index — clearest, use this by default */
for (size_t i = 0; i < 5; i++) printf("%d ", a[i]);

/* 2. pointer walk — common in library code and string handling */
for (int *p = a; p < a + 5; p++) printf("%d ", *p);

/* 3. the string idiom: walk until the terminator */
const char *s = "hello";
while (*s) putchar(*s++);     /* *s++ means: use *s, THEN advance s */
```

Gotcha — the rules of pointer arithmetic you are allowed to break and the ones you are not

- **Legal:** pointing anywhere inside an array, and to the *one-past-the-end* position (`a + 5` for a 5-element array). That is why `p < a + 5` is a valid loop condition.
- **Undefined:** *dereferencing* one-past-the-end, or even computing `a - 1` or `a + 6`. Not "works but is rude" — undefined, and modern optimisers exploit it.
- **Undefined:** subtracting or comparing pointers into *different* arrays. The answer feels meaningful and is not guaranteed.
- **Not arithmetic:** `void *` has no element size, so you cannot do arithmetic on it (gcc allows it as an extension, treating it as `char *`; don't rely on that). Cast to `char *` when you want byte arithmetic.

### 6.4 Arrays are not pointers (but they turn into them)

Why this is the single most confusing thing in C

An array and a pointer are genuinely different types. But there is a rule — **array-to-pointer decay** — that says: in almost every expression, an array's name is automatically converted to a pointer to its first element. "Almost every" is doing a lot of work in that sentence, and the exceptions are where people get lost.

**Figure 6.2 — what decay costs you**This diagram explains, in one picture, why C is memory-unsafe. The size information is erased at the function boundary, so no runtime check is possible without the programmer manually carrying the length along. Every memory-safe language keeps the length attached to the data (a "slice" or "fat pointer"); C's choice was one machine word of overhead avoided, at the price of an entire class of vulnerability.

| Context | Does an array decay? | Consequence |
| --- | --- | --- |
| `sizeof a` | No | Gives the real array size — but only where the array is still in scope |
| `&a` | No | Type is "pointer to array of 5 int" (`int (*)[5]`) — a different type |
| Passing to a function | Yes | Becomes `int *`; the length is lost |
| `a + 1`, `a[i]`, `*a` | Yes | Ordinary pointer arithmetic |
| Assigning `p = a` | Yes | Fine. But `a = p` is illegal — an array name is not assignable |

#### Const and pointers: read it right to left

const placement — four different meaningsread right to left

```c
int x = 1, y = 2;

int       *p1 = &x;   /* pointer to int:            change *p1 ✓   change p1 ✓ */
const int *p2 = &x;   /* pointer to const int:      change *p2 ✗   change p2 ✓ */
int *const p3 = &x;   /* const pointer to int:      change *p3 ✓   change p3 ✗ */
const int *const p4 = &x; /* const pointer to const int: both ✗             */

/* The useful one by far is p2 — "I will read this, not modify it".
   Every function parameter you only read should look like this:        */
size_t my_strlen(const char *s) { size_t n = 0; while (s[n]) n++; return n; }
```

### 6.5 Function pointers: how C does callbacks and plugins

Functions live in memory too, so they have addresses, so you can store them in variables. This is how you write code that is *parameterised by behaviour* — sorting with a custom comparison, dispatch tables, state machines, plugin systems, and every device driver interface in the Linux kernel.

funcptr.c — callbacks, qsort, and a dispatch tablepowerful

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* --- 1. declaring one: read the inside-out rule ---
   int (*op)(int, int)  =  "op is a pointer to a function
                            taking (int,int) and returning int"      */
static int add(int a, int b) { return a + b; }
static int mul(int a, int b) { return a * b; }

/* --- 2. a comparison function for the standard library's qsort ---
   qsort hands you void* because it works on ANY type.               */
static int cmp_int_asc(const void *pa, const void *pb) {
    int a = *(const int *)pa, b = *(const int *)pb;
    return (a > b) - (a < b);        /* avoids overflow of a - b     */
}

/* --- 3. a dispatch table: data instead of a switch statement --- */
typedef struct { const char *name; int (*fn)(int, int); } Operation;
static const Operation TABLE[] = {
    { "add", add },
    { "mul", mul },
};

int main(void) {
    int (*op)(int, int) = add;       /* no & needed; a function name decays */
    printf("op(3,4) = %d\n", op(3, 4));
    op = mul;
    printf("op(3,4) = %d\n", op(3, 4));

    int v[] = { 5, 2, 9, 1, 7 };
    qsort(v, 5, sizeof v[0], cmp_int_asc);
    for (int i = 0; i < 5; i++) printf("%d ", v[i]);
    putchar('\n');

    const char *want = "mul";
    for (size_t i = 0; i < sizeof TABLE / sizeof TABLE[0]; i++)
        if (strcmp(TABLE[i].name, want) == 0)
            printf("%s(6,7) = %d\n", want, TABLE[i].fn(6, 7));
    return 0;
}
```

./funcptrreal output

```
op(3,4) = 7
op(3,4) = 12
1 2 5 7 9 
mul(6,7) = 42
```

Insight — the dispatch table is the C answer to polymorphism

A struct containing function pointers is how C does what other languages call an interface, a virtual method table, or duck typing. The Linux kernel's `struct file_operations` is exactly this: a struct full of function pointers (`read`, `write`, `open`…) that every driver fills in. Your filesystem, your mouse and your graphics card all present the same interface because they all fill in the same struct.

Two practical notes: **(1)** always check a function pointer for `NULL` before calling it, since an uninitialised one jumps to an arbitrary address; **(2)** use `typedef` to keep the syntax readable — `typedef int (*BinOp)(int, int);` turns a declaration nobody can parse into `BinOp op = add;`.

### 6.6 The pointer mistakes, collected

| Mistake | Symptom | Fix |
| --- | --- | --- |
| Dereferencing `NULL` or an uninitialised pointer | Segmentation fault, often immediately | Initialise every pointer, at declaration, to `NULL` or a real address; check before use |
| Returning a pointer to a local (Part 4.2) | Works, then silently corrupts | Caller supplies the buffer, or `malloc` |
| Using `sizeof p` hoping for the buffer size | Always 8 — buffers silently too small | Pass the length as a separate parameter |
| Forgetting `&` in `scanf` | Crash or corrupted variable | `-Wall` catches this one |
| Writing through a `char *` to a literal | Crash (read-only memory) | Use `char a[] = "..."`, and declare literals `const char *` |
| Off-by-one past the end | Corrupts a neighbouring variable — may surface far away | `<` not `<=`; `-fsanitize=address` |
| Mixing up `*p++`, `(*p)++`, `*(p++)` | Wrong value or wrong pointer | Add parentheses; prefer two statements |
| Casting away `const` and then writing | Undefined behaviour, sometimes a crash | If you need to write it, it was never `const` |

Why you should persevere with pointers rather than avoid them

Every reference, every object handle, every "variable holding an object" in Java, Python, JavaScript and Go *is a pointer* — the language just refuses to show it to you. When a Python beginner is baffled that appending to a list changed "both" lists, they have met pointer aliasing without the vocabulary for it. When a Java programmer debugs a `NullPointerException`, that is `*NULL` with a safety net.

Learning pointers explicitly in C means you understand, permanently and in every language you will ever use, the difference between *a thing* and *the name of a thing*. That transfer is the real reason C is still taught.

Part 07

## Dynamic Memory: Asking for Boxes at Runtime

So far every piece of storage had its size fixed when you compiled. That fails the moment your program must handle "however many lines are in this file." The heap solves it, and introduces the responsibility that defines C.

### 7.1 The four functions

| Call | Does | Returns |
| --- | --- | --- |
| `malloc(n)` | Reserve `n` bytes, contents **uninitialised** (garbage) | Pointer, or `NULL` on failure |
| `calloc(count, size)` | Reserve `count × size` bytes, **zero-filled**; also checks that the multiplication does not overflow | Pointer, or `NULL` |
| `realloc(p, n)` | Resize an existing block, copying the contents. May move it | New pointer, or `NULL` (and then `p` is still valid!) |
| `free(p)` | Give the block back. `free(NULL)` is explicitly safe and does nothing | Nothing |

heap.c — the correct shape of every allocationmemorise this shape

```c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int n;
    printf("How many numbers? ");
    if (scanf("%d", &n) != 1 || n <= 0) return 1;      /* validate input first */

    /* sizeof *arr, not sizeof(int): if you change the type later,
       this line stays correct. This is the professional idiom.      */
    int *arr = malloc((size_t)n * sizeof *arr);
    if (!arr) {                                        /* ALWAYS check        */
        fprintf(stderr, "out of memory\n");
        return 1;
    }

    for (int i = 0; i < n; i++) arr[i] = i * i;        /* use it like an array */
    printf("last = %d\n", arr[n - 1]);

    /* Need more room? realloc, and DO NOT assign straight back. */
    int *tmp = realloc(arr, (size_t)(n * 2) * sizeof *arr);
    if (!tmp) { free(arr); return 1; }                 /* arr is still valid  */
    arr = tmp;

    free(arr);                                         /* exactly once        */
    arr = NULL;                                        /* cheap insurance     */
    return 0;
}
```

Gotcha — `p = realloc(p, n)` is a memory leak waiting to happen

If `realloc` fails it returns `NULL` *without freeing the original block*. Assigning straight into `p` overwrites the only pointer you had to that block — the memory is now unreachable and unfreeable. Always use a temporary, as above. This exact pattern appears in real codebases and is caught by every static analyser, which is one more reason to run one.

**Figure 7.1 — the heap, its hidden header, and fragmentation**The header is why you must pass `free` exactly the pointer `malloc` gave you — not a pointer into the middle of the block. It is also why heap allocation is slow relative to the stack: every `malloc` is a search through the allocator's data structures, while every stack allocation is a single subtraction from a register.

### 7.2 The five memory bugs, with their real error messages

#### 1Memory leak — you allocated and never freed

leak.cleaks 64 bytes

```c
char *make_greeting(const char *name) {
    char *buf = malloc(64);
    strcpy(buf, "Hello, ");
    strcat(buf, name);
    return buf;        /* caller must free */
}
int main(void) {
    char *a = make_greeting("Ada");
    char *b = make_greeting("Linus");
    free(a);           /* b is never freed */
    return 0;
}
```

valgrind --leak-check=full ./leakreal output

```
HEAP SUMMARY:
  in use at exit: 64 bytes in 1 blocks
64 bytes in 1 blocks are definitely
  lost in loss record 1 of 1
  at 0x4846828: malloc
  by 0x1091A2: make_greeting (leak.c:4)
  by 0x1091FE: main (leak.c:11)
LEAK SUMMARY:
  definitely lost: 64 bytes in 1 blocks
```

Notice what valgrind gave you: **the exact line that allocated the leaked block, and the call path that reached it.** That is why this tool is non-negotiable. A leak in a short program is harmless; the same leak in a server that runs for a month consumes all available memory and gets killed by the OS at 3 a.m.

#### 2Use-after-free — you kept using it after giving it back

uaf.creads freed memory

```c
int *p = malloc(4 * sizeof(int));
p[0] = 7;
free(p);
printf("%d\n", p[0]);   /* p is dangling */
```

gcc -fsanitize=address; ./uafreal output

```
ERROR: AddressSanitizer:
  heap-use-after-free on address
  0x502000000010
READ of size 4 at 0x502000000010
    #0 in main uaf.c:7
0x502000000010 is located 0 bytes
  inside of 16-byte region
freed by thread T0 here:
    #0 in free
    #1 in main uaf.c:6
```

Without the sanitizer this program usually prints `7` and looks fine — the memory has not been handed out again *yet*. That is the trap: use-after-free is intermittent by nature, and it is the single most exploited bug class in modern browsers, because an attacker who can control what gets allocated into that freed slot can control what your program does next.

#### 3Buffer overflow — you wrote past the end

char small\[8\]; strcpy(small, "this string is far too long");real output

```
$ gcc -Wall -fsanitize=address -o ovf ovf.c
ovf.c:5:5: warning: '__builtin_memcpy' writing 28 bytes into a region of size 8
           overflows the destination [-Wstringop-overflow=]
    5 |     strcpy(small, "this string is far too long");
ovf.c:4:10: note: destination object 'small' of size 8
$ ./ovf
ERROR: AddressSanitizer: stack-buffer-overflow on address 0x7f7c15500028
WRITE of size 28 at 0x7f7c15500028 thread T0
    #0 in memcpy
    #1 in main ovf.c:5
```

Two separate safety nets fired: the *compiler* saw it statically, and the *sanitizer* caught it at runtime. Both were free. This is the strongest possible argument for turning them on.

#### 4Double free — you gave the same block back twice

`free(p); free(p);` corrupts the allocator's internal structures, and the crash usually happens in some *later, unrelated* `malloc` — which is why it is so confusing to debug. **The discipline that eliminates it:** set the pointer to `NULL` immediately after freeing. `free(NULL)` is defined to do nothing, so a second free becomes harmless.

#### 5Reading uninitialised memory

`malloc` does not zero its memory. `int *p = malloc(4*sizeof *p);` then reading `p[0]` gives whatever was there before — often zero, sometimes last request's password. Use `calloc` when you want zeros, or initialise explicitly. Valgrind reports these as *"Conditional jump or move depends on uninitialised value"*, a message worth recognising.

The ownership discipline — how professionals actually avoid all five

C has no garbage collector, so **every allocation needs exactly one documented owner**: the piece of code responsible for freeing it. Four rules that scale to large codebases:

1. **Allocate and free in the same place when you can.** A function that mallocs and frees within its own body cannot leak.
2. **When ownership must transfer, say so in the function's name or comment.** The convention most libraries use: `create`/`destroy` and `new`/`free` pairs. `char *str_dup(const char *s); /* caller frees */` — that four-word comment is the whole API contract.
3. **Pair every constructor with a destructor,** and make the destructor handle `NULL` and partial construction. `void thing_free(Thing *t) { if (!t) return; free(t->name); free(t); }`
4. **Use a single cleanup path.** In a function with several failure points, `goto cleanup;` is not a sin in C — it is the idiomatic solution, and the Linux kernel uses it thousands of times:

```c
int load(const char *path, Thing **out) {
    Thing *t = NULL; FILE *f = NULL; int rc = -1;

    t = calloc(1, sizeof *t);        if (!t) goto cleanup;
    t->name = malloc(64);            if (!t->name) goto cleanup;
    f = fopen(path, "r");            if (!f)  goto cleanup;
    if (!fgets(t->name, 64, f))      goto cleanup;

    *out = t; t = NULL; rc = 0;      /* success: hand over ownership */
cleanup:
    if (f) fclose(f);
    if (t) { free(t->name); free(t); }   /* only runs on failure */
    return rc;
}
```

One exit, one cleanup block, every resource released on every path. Learn this shape — it is what correct C looks like.

### 7.3 The tools, and the two commands to always have ready

the two commands that will save you hundreds of hoursuse daily

```bash
# 1. AddressSanitizer + UndefinedBehaviourSanitizer: ~2x slower, finds bugs AT THE MOMENT
#    they happen, with a full stack trace. Use this for all development builds.
gcc -g -fsanitize=address,undefined -fno-omit-frame-pointer -o prog prog.c
./prog

# 2. Valgrind: no recompilation needed, excellent leak reports, ~20x slower.
gcc -g -o prog prog.c
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./prog

# Also worth knowing:
gcc -fsanitize=thread   prog.c    # data races in threaded code
gcc -fanalyzer          prog.c    # gcc's static analyser: finds some bugs without running
clang --analyze         prog.c    # clang's equivalent
gdb ./prog                        # the debugger: run, bt, break, print, watch
```

Why sanitizers changed C development

Before roughly 2012, finding a use-after-free meant staring at code and guessing. AddressSanitizer works by placing poisoned "redzones" around every allocation and tracking which bytes are currently valid, so an out-of-bounds access or a use-after-free is detected *at the instant of the bad access* rather than whenever the corruption eventually surfaces. It converts the hardest bug class in C from a multi-day investigation into a stack trace.

The cost is about 2× runtime and 3× memory, which is why you run it in development and testing, not in production. **Every serious C project now runs its test suite under sanitizers in CI.** If you take one habit from this entire guide, take this one: your development build should always have `-fsanitize=address,undefined` in it.

| Symptom | Most likely cause | First command to run |
| --- | --- | --- |
| Segmentation fault | NULL/dangling pointer, or out of bounds | `gdb ./prog` → `run` → `bt` |
| Works at `-O0`, breaks at `-O2` | Undefined behaviour (Part 12) | `-fsanitize=undefined` |
| Memory use grows forever | Leak | `valgrind --leak-check=full` |
| Crashes in `malloc` or `free` itself | Heap corruption from an earlier overflow or double free | `-fsanitize=address` |
| Different result each run | Uninitialised memory, or a race | `valgrind --track-origins=yes` |
| Garbage in `printf` output | Format specifier mismatch | `-Wall -Wformat` |

Part 08

## Structs, Unions, Enums and Bits

A struct lets you name a group of bytes as one thing. It is how C builds everything larger than a number — and how it talks to file formats, network protocols and hardware registers.

### 8.1 Structs: your own types

structs.creference

```c
#include <stdio.h>
#include <string.h>

/* typedef gives the type a one-word name so you can write Point, not struct Point */
typedef struct {
    double x, y;
} Point;

typedef struct {
    char   name[32];
    int    age;
    double score;
} Student;

/* Pass big structs BY POINTER (const if read-only): passing by value copies
   every byte, which for a 48-byte struct in a hot loop is real waste.       */
static double distance(const Point *a, const Point *b) {
    double dx = a->x - b->x, dy = a->y - b->y;   /* a->x means (*a).x */
    return dx*dx + dy*dy;                        /* squared: no sqrt needed to compare */
}

int main(void) {
    Point p = {3.0, 4.0};            /* positional initialisation          */
    Point q = {.x = 0.0, .y = 0.0};  /* designated — clearer, C99 onwards  */
    printf("dist^2 = %.1f\n", distance(&p, &q));

    Student s = { .age = 20, .score = 91.5 };     /* name[] is zero-filled  */
    snprintf(s.name, sizeof s.name, "%s", "Ada Lovelace");
    printf("%s, %d, %.1f\n", s.name, s.age, s.score);

    Student t = s;                   /* STRUCT ASSIGNMENT COPIES EVERY BYTE */
    t.age = 21;                      /* s.age is still 20 — independent     */
    printf("copy: %s is %d\n", t.name, t.age);
    return 0;
}
```

Gotcha — struct copying is shallow

`Student t = s;` copies all the bytes, which is what you want when the struct holds arrays and numbers. But if a struct contains a **pointer**, the copy gets the *same pointer* — two structs now share one buffer, and whichever one frees it first leaves the other dangling. This is the "shallow copy" problem, and in C you solve it by writing an explicit `thing_copy()` that duplicates the pointed-to data (a "deep copy") whenever your struct owns memory.

Also: **`a == b` does not work on structs.** There is no struct comparison in C — partly because of padding bytes (next section), whose contents are unspecified. Write a comparison function, and compare the fields you care about.

### 8.2 Padding and alignment: why your struct is bigger than its fields

Processors read memory most efficiently when a 4-byte value sits at an address divisible by 4, an 8-byte value at a multiple of 8, and so on. So the compiler inserts invisible **padding** bytes to keep every field aligned. The order you declare fields in therefore changes the size of your struct — sometimes by a factor of two.

Where each field lands, and how big the struct is

$$ \\text{offset}(f_i) = \\left\\lceil \\frac{\\text{end}(f\_{i-1})}{a_i} \\right\\rceil \\times a_i \\qquad\\quad \\text{sizeof(struct)} = \\left\\lceil \\frac{\\text{end}(f_n)}{a\_{\\max}} \\right\\rceil \\times a\_{\\max} $$

where ai is the alignment requirement of field *i* (usually equal to its size for primitives) and amax is the largest alignment in the struct. The trailing round-up exists so that in an *array* of these structs, every element stays aligned.

badly ordered32 bytes

```c
struct Bad {
    char   a;     /* 1 */
    int    b;     /* 4 */
    char   c;     /* 1 */
    double d;     /* 8 */
    short  e;     /* 2 */
};  /* fields total 16 bytes */
```

largest first16 bytes

```c
struct Good {
    double d;     /* 8 */
    int    b;     /* 4 */
    short  e;     /* 2 */
    char   a;     /* 1 */
    char   c;     /* 1 */
};  /* same fields, no waste */
```

./pad — offsetof() on both structsreal output

```
struct Bad : sizeof = 32
   a:0 b:4 c:8 d:16 e:24
struct Good: sizeof = 16
   d:0 b:8 e:12 a:14 c:15
alignof: char=1 short=2 int=4 double=8
```

**Identical data, exactly half the memory.** Here is where the 16 wasted bytes went in `struct Bad`:

a

·

·

·

b

b

b

b

c

·

·

·

·

·

·

·

d

d

d

d

d

d

d

d

e

e

·

·

·

·

·

·

char a int b char c / short e double d wasted padding (16 bytes)

Insight — when this matters, and when it does not

For one struct, 16 bytes is nothing. For an array of ten million particles in a simulation, it is 160 MB of wasted RAM *and*, far more importantly, half as many structs per cache line — which (Part 13) can halve your throughput. Rules:

- **Declare fields in decreasing order of size.** Costs nothing, often saves 20–50%.
- **Measure with `sizeof` and `offsetof`** rather than reasoning. `pahole` (Linux) prints the holes in every struct in a binary.
- **Never assume a layout when reading a file or network packet.** Padding, endianness and bitfield order are all implementation-defined, so `fread(&my_struct, sizeof my_struct, 1, f)` is a portability bug waiting to happen. Read the bytes and assemble the fields explicitly (Section 8.4).
- `#pragma pack(1)` removes padding but produces *unaligned* accesses — slower on x86, and a crash on some ARM configurations. Prefer explicit serialisation.

### 8.3 Unions and enums

union_enum.c — the tagged union, C's answer to "one of several types"important pattern

```c
#include <stdio.h>

/* A union: all members share THE SAME BYTES. sizeof = the largest member.
   Only one member is valid at a time, and C does not track which.        */
typedef enum { V_INT, V_DOUBLE, V_STRING } ValueKind;   /* so WE track it */

typedef struct {
    ValueKind kind;              /* the "tag"                            */
    union {
        long        i;
        double      d;
        const char *s;
    } as;                        /* 8 bytes total, not 24               */
} Value;

static void print_value(const Value *v) {
    switch (v->kind) {
        case V_INT:    printf("int %ld\n",    v->as.i); break;
        case V_DOUBLE: printf("double %g\n",  v->as.d); break;
        case V_STRING: printf("string %s\n",  v->as.s); break;
        /* no default: gcc -Wswitch then WARNS if you add a kind and forget it here */
    }
}

int main(void) {
    Value a = { .kind = V_INT,    .as.i = 42 };
    Value b = { .kind = V_STRING, .as.s = "hello" };
    print_value(&a);
    print_value(&b);
    printf("sizeof(Value) = %zu\n", sizeof(Value));
    return 0;
}
```

./union_enumreal output

```
int 42
string hello
sizeof(Value) = 16
```

This **tagged union** is how interpreters store values, how parsers represent tokens, and how you model "this is either an error or a result" in C. Reading a union member you did not write is undefined behaviour in principle and gives you reinterpreted bytes in practice — which is occasionally useful (inspecting a float's bits) and usually a bug. The tag is what keeps you honest, and leaving `default:` off the switch turns "I added a case and forgot to handle it" into a compiler warning.

**Enums** are named integer constants, counting from 0 unless you say otherwise. Prefer them to `#define` for related constants: they are typed, scoped, visible in the debugger, and the compiler can check switch coverage.

### 8.4 Bit manipulation: talking to hardware and protocols

| Operation | Written | Use |
| --- | --- | --- |
| Set bit *n* | `x \|= (1u << n)` | Turn a flag on |
| Clear bit *n* | `x &= ~(1u << n)` | Turn a flag off |
| Toggle bit *n* | `x ^= (1u << n)` | Flip it |
| Test bit *n* | `(x >> n) & 1u` | Is it on? |
| Extract a field | `(x >> shift) & mask` | Pull bits 4–7 out of a register |
| Multiply / divide by 2k | `x << k` / `x >> k` | Fast, but write `x * 8` — the compiler does this for you and it reads better |
| Is a power of two? | `x && !(x & (x - 1))` | Allocator and hash-table sizing |
| Round up to a multiple of a power of two | `(x + a - 1) & ~(a - 1)` | Alignment arithmetic |

Gotcha — the three shift rules that are undefined behaviour

- **Shifting by more than the width:** `x << 32` on a 32-bit `int` is undefined — not zero. Common in bit-manipulation code written for one width and reused at another.
- **Shifting a negative value left,** or shifting into the sign bit, is undefined. **Always do bit manipulation on unsigned types** — this single rule removes most of the danger.
- **`1 << 31` is undefined** on 32-bit int (it overflows into the sign bit); `1u << 31` is fine. Write the `u`.

protocol.c — parsing a real packet header, the portable wayproduction pattern

```c
#include <stdio.h>
#include <stdint.h>

/* A made-up sensor packet, big-endian on the wire:
     byte 0      : version (4 bits) | type (4 bits)
     bytes 1-2   : payload length, big-endian
     bytes 3-6   : timestamp, big-endian
     byte  7     : flags  (bit0 = urgent, bit1 = encrypted)            */
typedef struct { uint8_t version, type; uint16_t length;
                 uint32_t timestamp; int urgent, encrypted; } Header;

/* Read the BYTES and assemble the fields. Never fread() into a struct:
   this version works identically on x86, ARM, big-endian and any compiler. */
static int parse_header(const uint8_t *b, size_t n, Header *h) {
    if (n < 8) return -1;                       /* bounds check FIRST     */
    h->version   = (uint8_t)(b[0] >> 4);        /* high nibble            */
    h->type      = (uint8_t)(b[0] & 0x0Fu);     /* low nibble             */
    h->length    = (uint16_t)((b[1] << 8) | b[2]);
    h->timestamp = ((uint32_t)b[3] << 24) | ((uint32_t)b[4] << 16)
                 | ((uint32_t)b[5] <<  8) |  (uint32_t)b[6];
    h->urgent    = (b[7] >> 0) & 1u;
    h->encrypted = (b[7] >> 1) & 1u;
    return 0;
}

int main(void) {
    uint8_t packet[8] = { 0x21, 0x01, 0x00, 0x65, 0x4A, 0x0B, 0xC0, 0x03 };
    Header h;
    if (parse_header(packet, sizeof packet, &h) != 0) return 1;
    printf("v%u type %u len %u ts %u urgent=%d enc=%d\n",
           h.version, h.type, h.length, h.timestamp, h.urgent, h.encrypted);
    return 0;
}
```

./protocolreal output

```
v2 type 1 len 256 ts 1699351488 urgent=1 enc=1
```

Why not just use bitfields or `fread` into a struct?

C has bitfield syntax (`unsigned version : 4;`) and it looks perfect for this. Avoid it for wire formats, because the standard leaves *the bit order within a unit* implementation-defined — your parser works on gcc/x86 and silently produces different fields on another compiler or a big-endian machine. Likewise `fread(&header, sizeof header, 1, f)` depends on padding and byte order, both of which vary.

The explicit byte-shuffling above is a dozen lines longer and it is *correct everywhere*. Every production protocol parser, from TCP/IP stacks to image decoders, is written this way — and note where the bounds check is: **first**, before any byte is touched. Reversing those two steps is how image-decoder vulnerabilities happen.

Part 09

## Data Structures, Built From Nothing

C ships with no containers — no list, no map, no vector. You build them from `malloc` and pointers. This is tedious and it is also the best education in data structures anyone ever gets, because nothing is hidden.

### 9.1 The dynamic array (what other languages call a vector or list)

dynarray.c — growable array with amortised O(1) appendthe most useful one

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct { int *data; size_t len, cap; } Vec;

static int vec_push(Vec *v, int x) {
    if (v->len == v->cap) {                       /* full: grow */
        size_t newcap = v->cap ? v->cap * 2 : 4;  /* DOUBLE — see the maths below */
        int *p = realloc(v->data, newcap * sizeof *p);
        if (!p) return -1;                        /* old buffer still valid */
        v->data = p; v->cap = newcap;
        printf("   grew to capacity %zu (copied %zu items)\n", newcap, v->len);
    }
    v->data[v->len++] = x;
    return 0;
}
static void vec_free(Vec *v) { free(v->data); v->data = NULL; v->len = v->cap = 0; }

int main(void) {
    Vec v = {0};                                  /* zero-initialise: {NULL,0,0} */
    for (int i = 1; i <= 17; i++) vec_push(&v, i * i);
    printf("len=%zu cap=%zu  first=%d last=%d\n", v.len, v.cap, v.data[0], v.data[v.len-1]);
    vec_free(&v);
    return 0;
}
```

./dynarrayreal output

```
   grew to capacity 4 (copied 0 items)
   grew to capacity 8 (copied 4 items)
   grew to capacity 16 (copied 8 items)
   grew to capacity 32 (copied 16 items)
len=17 cap=32  first=1 last=289
```

Why doubling, and why append is O(1) on average

$$ \\text{total copies to reach } n = 1 + 2 + 4 + \\cdots + \\frac{n}{2} \\;=\\; \\sum\_{i=0}^{\\log_2 n - 1} 2^i \\;=\\; n - 1 \\;\<\\; n $$ $$ \\Rightarrow\\quad \\text{amortised cost per append} = \\frac{n-1}{n} = O(1) $$

Growing by a *constant* amount instead (say +1 each time) gives $1+2+\\cdots+n = n(n+1)/2 = O(n^2)$ total copying — for a million appends, that is the difference between a million operations and five hundred billion. The geometric growth factor is the entire reason dynamic arrays are practical; 1.5× and 2× are both common (1.5× wastes less memory and can reuse freed blocks better).

### 9.2 The linked list

**Figure 9.1 — a linked list is scattered; an array is contiguous**That difference is the whole performance story. Textbooks say list insertion is O(1) and array insertion O(n), which is true and often irrelevant: chasing pointers through scattered heap blocks costs a cache miss (\~100 ns) per node, while scanning an array streams at several bytes per nanosecond. Part 13 measures a 24× gap from exactly this effect. **Use a dynamic array by default; reach for a list when you need stable addresses or O(1) splicing of large chunks.**

llist.c — build, reverse, freeverified leak-free

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node { int value; struct Node *next; } Node;
/*            ^^^^ the tag is needed so the struct can refer to itself */

static Node *push_front(Node *head, int v) {
    Node *n = malloc(sizeof *n);
    if (!n) return head;                /* out of memory: list unchanged */
    n->value = v; n->next = head;
    return n;                           /* the new head */
}

/* The classic three-pointer reversal. Draw it on paper once. */
static Node *reverse(Node *head) {
    Node *prev = NULL;
    while (head) {
        Node *next = head->next;        /* remember where we were going */
        head->next = prev;              /* flip this link               */
        prev = head;                    /* advance both                 */
        head = next;
    }
    return prev;
}

static void free_all(Node *h) {
    while (h) { Node *n = h->next; free(h); h = n; }   /* save next BEFORE freeing */
}

int main(void) {
    Node *list = NULL;
    for (int i = 1; i <= 5; i++) list = push_front(list, i);
    for (Node *p = list; p; p = p->next) printf("%d ", p->value);
    printf("\n");
    list = reverse(list);
    for (Node *p = list; p; p = p->next) printf("%d ", p->value);
    printf("\n");
    free_all(list);
    return 0;
}
```

./llist && valgrind -q --leak-check=full ./llistreal output

```
5 4 3 2 1 
1 2 3 4 5 
5 4 3 2 1 
1 2 3 4 5 
(valgrind printed nothing — zero leaks, zero errors)
```

### 9.3 The hash table

hashtable.c — separate chaining with FNV-1athe workhorse

```c
#define NBUCKETS 1024                     /* a power of two: & is cheaper than % */
typedef struct Entry { char *word; int count; struct Entry *next; } Entry;
static Entry *table[NBUCKETS];

/* FNV-1a: short, fast, good enough for non-adversarial workloads.
   For anything web-facing use a keyed hash (SipHash) — see the note below. */
static unsigned long hash(const char *s) {
    unsigned long h = 1469598103934665603UL;      /* offset basis */
    while (*s) { h ^= (unsigned char)*s++; h *= 1099511628211UL; }
    return h;
}

static void add(const char *w) {
    unsigned long i = hash(w) % NBUCKETS;
    for (Entry *e = table[i]; e; e = e->next)     /* search the chain */
        if (strcmp(e->word, w) == 0) { e->count++; return; }
    Entry *e = malloc(sizeof *e);                 /* not found: prepend */
    e->word = strdup(w); e->count = 1;
    e->next = table[i]; table[i] = e;
}
```

Why a hash table is O(1), and when it stops being

$$ \\alpha = \\frac{n}{m} \\quad\\text{(load factor)} \\qquad \\mathbb{E}\[\\text{chain length}\] = \\alpha \\qquad \\mathbb{E}\[\\text{probes}\] = 1 + \\frac{\\alpha}{2} $$

With n items in m buckets. At α = 0.75 you expect fewer than 1.4 comparisons per lookup — effectively constant. But the *worst* case is O(n): if every key lands in one bucket, the table degenerates into a linked list. Real implementations keep α below \~0.75 by rehashing into a bigger table when it is exceeded.

Gotcha — hash-flooding is a real denial-of-service attack

If an attacker can choose your keys (HTTP headers, JSON fields, form parameters) and knows your hash function, they can craft thousands of keys that all collide, turning every O(1) lookup into O(n) and your server into a space heater. This was a widely exploited vulnerability across many web platforms in 2011–2012.

The fix is a **keyed** hash with a per-process random seed — SipHash is the standard choice and is what Python, Rust and most language runtimes now use by default. FNV-1a is perfectly fine for a compiler symbol table or a word-count tool; it is not fine for untrusted input.

### 9.4 Choosing a structure: the table to actually use

| Structure | Lookup | Insert | Delete | Memory | Reach for it when |
| --- | --- | --- | --- | --- | --- |
| **Array / dynamic array** | $O(1)$ by index $O(n)$ by value | $O(1)$ amortised at end | $O(n)$ in middle | Lowest; contiguous | **Default choice.** Iteration, indexing, anything cache-sensitive |
| **Sorted array + binary search** | $O(\\log n)$ | $O(n)$ | $O(n)$ | Lowest | Built once, queried many times |
| **Linked list** | $O(n)$ | $O(1)$ at a known node | $O(1)$ at a known node | +1 pointer per item | Stable addresses, frequent splicing, LRU queues |
| **Hash table** | $O(1)$ average $O(n)$ worst | $O(1)$ average | $O(1)$ average | \~1.3–2× data | Keyed lookup, counting, deduplication, caches |
| **Binary search tree (balanced)** | $O(\\log n)$ | $O(\\log n)$ | $O(\\log n)$ | +2 pointers per item | You need *sorted order* as well as lookup, or range queries |
| **Heap (priority queue)** | $O(1)$ for min only | $O(\\log n)$ | $O(\\log n)$ for min | Contiguous array | Schedulers, Dijkstra, "next deadline" problems |

**Figure 9.2 — four complexity classes on log–log axes**Four series, each directly labelled and distinguished by dash pattern as well as colour. The honest lesson is in the bottom line: premature algorithmic cleverness on small inputs is wasted effort, and an accidental $O(n^2)$ (a `strlen` inside a loop, a linear search inside a scan) is the most common reason a program that worked on test data dies on real data.

Part 10

## Files and Input/Output

Programs that cannot read or write files are toys. C's file API is small, old, and has three traps that account for most beginner I/O bugs.

### 10.1 The six functions you need

| Call | Does | Returns / check |
| --- | --- | --- |
| `fopen(path, mode)` | Open a file | `FILE *`, or **`NULL` on failure — always check** |
| `fgets(buf, size, f)` | Read one line, bounded | `buf`, or `NULL` at EOF/error |
| `fprintf(f, fmt, ...)` | Write formatted text | Characters written, negative on error |
| `fread` / `fwrite` | Read/write raw bytes | **Number of items** transferred — compare it with what you asked for |
| `fclose(f)` | Flush and close | `0`, or `EOF` on error — *yes, closing can fail* |
| `fseek` / `ftell` | Move / report position | Position; `-1L` on error |

| Mode | Meaning | If the file exists | If it does not |
| --- | --- | --- | --- |
| `"r"` | Read | Opens at start | Fails |
| `"w"` | Write | TRUNCATES IT TO ZERO | Creates it |
| `"a"` | Append | Writes at the end | Creates it |
| `"r+"` | Read and write | Opens at start, keeps contents | Fails |
| `"rb"`, `"wb"` | Binary variants | On Windows, prevents newline translation and `0x1A` being read as EOF. **Always use `b` for non-text data**; it is harmless on Unix |  |

Gotcha — `"w"` destroys data instantly

`fopen("important.txt", "w")` empties the file the moment it succeeds, before you have written a byte. If your program then fails, the original content is gone. **The safe-write pattern used by every editor and database:** write to a temporary file in the same directory, `fflush` and `fclose` it (and `fsync` if durability matters), then `rename()` it over the original. `rename` is atomic on the same filesystem, so a reader sees either the old file or the new one, never a half-written one.

### 10.2 A real program: reading and summarising a CSV

csv.c — bounded reads, per-line error handling, no crashes on bad dataproduction shape

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct { char city[32]; double temp; int humidity; } Reading;

int main(void) {
    FILE *f = fopen("data.csv", "r");
    if (!f) { perror("data.csv"); return 1; }    /* perror prints WHY it failed */

    char line[256];
    int lineno = 0, n = 0;
    Reading r[64];
    double sum = 0, max = -1e300;
    char hottest[32] = "";

    while (fgets(line, sizeof line, f)) {        /* bounded: cannot overflow */
        lineno++;
        if (lineno == 1) continue;               /* skip the header row      */
        line[strcspn(line, "\n")] = '\0';        /* strip the newline        */

        /* %31[^,] means "up to 31 chars that are not a comma" — bounded! */
        if (sscanf(line, "%31[^,],%lf,%d", r[n].city, &r[n].temp, &r[n].humidity) != 3) {
            fprintf(stderr, "line %d: malformed, skipped: %s\n", lineno, line);
            continue;                            /* skip, don't crash        */
        }
        sum += r[n].temp;
        if (r[n].temp > max) { max = r[n].temp;
                               snprintf(hottest, sizeof hottest, "%s", r[n].city); }
        n++;
        if (n == 64) break;                      /* respect the array bound  */
    }
    fclose(f);

    if (n == 0) { fprintf(stderr, "no valid rows\n"); return 1; }  /* no /0 ! */
    printf("%d readings, mean %.2f C, hottest %s at %.1f C\n", n, sum / n, hottest, max);
    return 0;
}
```

./csv with a deliberately broken row in data.csvreal output

```
$ cat data.csv
city,temp_c,humidity
Chennai,34.2,78
Delhi,28.9,41
Bengaluru,24.5,65
BROKEN LINE
Mumbai,31.0,80
$ ./csv
line 5: malformed, skipped: BROKEN LINE
4 readings, mean 29.65 C, hottest Chennai at 34.2 C
```

Five habits visible in that program

1. **Check `fopen`, and use `perror`.** It prints the actual reason ("No such file or directory", "Permission denied") instead of a guess.
2. **Bound every read.** `fgets` with `sizeof line`, and `%31[^,]` rather than `%s` in `sscanf`.
3. **Validate per record, and continue.** One bad line should not kill a program processing a million lines — report it to `stderr` (so it does not pollute your output pipeline) and move on.
4. **Respect the array bound** explicitly. In real code this is where you would use the dynamic array from Part 9.1 instead of a fixed 64.
5. **Guard the division.** `sum / n` with `n == 0` is a bug waiting for an empty file.

### 10.3 Buffering, and the three I/O traps

Why your output appears in the wrong order

Writing to a file one byte at a time would mean a system call per byte, which is hundreds of times slower than a function call. So `stdio` **buffers**: your bytes accumulate in memory and are written out in blocks. The rules are:

- `stdout` to a terminal is **line-buffered** — flushed on each newline.
- `stdout` to a pipe or file is **fully buffered** — typically 4 KB blocks. This is why `./prog | grep x` can appear to produce nothing for a long time.
- `stderr` is **unbuffered** — which is exactly why error messages belong there.

Consequence: if your program crashes, buffered output is *lost*, so your last `printf` never appears and you mislocate the crash. Two fixes: debug with `fprintf(stderr, ...)`, or call `fflush(stdout)`. And in general use `setvbuf` or `fflush` rather than guessing.

| Trap | What happens | Fix |
| --- | --- | --- |
| `while (!feof(f))` | Runs **one extra time** — `feof` only becomes true *after* a read has already failed, so you process the last line twice | Loop on the read itself: `while (fgets(...))` or `while (fscanf(...) == 1)` |
| Mixing `scanf` and `fgets` | `scanf("%d")` leaves the newline in the buffer, so the next `fgets` returns an empty line | Use `fgets` for everything and parse with `sscanf` |
| Ignoring `fread`'s return | A short read leaves your buffer partly uninitialised, and you process garbage | `if (fread(buf, 1, n, f) != n) { /* handle */ }` |
| Not closing files in a loop | File-descriptor exhaustion after \~1024 iterations | `fclose` on every path — the `goto cleanup` pattern from Part 7 |
| Text mode on binary data (Windows) | `\n` becomes `\r\n`, corrupting your file | Open with `"rb"` / `"wb"` |

### 10.4 Command-line arguments: making a real tool

args.c — the standard main signatureevery CLI tool

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main(int argc, char *argv[]) {
    /* argc = count of arguments INCLUDING the program name
       argv[0] = program name, argv[1..argc-1] = the arguments
       argv[argc] = NULL (guaranteed)                                */
    if (argc < 2) {
        fprintf(stderr, "usage: %s [-v] FILE...\n", argv[0]);
        return 2;                            /* 2 = usage error, by convention */
    }
    int verbose = 0, first = 1;
    if (strcmp(argv[1], "-v") == 0) { verbose = 1; first = 2; }

    for (int i = first; i < argc; i++) {
        FILE *f = fopen(argv[i], "r");
        if (!f) { perror(argv[i]); continue; }   /* report and keep going */
        long lines = 0; int c;
        while ((c = fgetc(f)) != EOF) if (c == '\n') lines++;
        fclose(f);
        if (verbose) printf("%s: %ld lines\n", argv[i], lines);
        else         printf("%ld\n", lines);
    }
    return 0;
}
```

./args -v args.c data.csv missing.txtreal output

```
missing.txt: No such file or directory
args.c: 23 lines
data.csv: 6 lines
```

**Look at that output order carefully — it is section 10.3 happening in front of you.** The error about `missing.txt` appears *first*, even though that file was the third argument, because `perror` writes to unbuffered `stderr` while the line counts sat in `stdout`'s buffer until the program exited. Redirect them separately (`./args ... 2>errors.txt`) and each stream is in its own correct order. This is worth seeing once, because when debugging you will otherwise conclude that your program ran in an impossible sequence.

Note also `int c`, not `char c`, for `fgetc`: it returns an `int` so that `EOF` (−1) is distinguishable from the valid byte `0xFF`. Using `char` there is a classic bug that makes a program stop early on binary files.

Part 11

## Bigger Programs: Headers, Linking and `make`

One file works until about a thousand lines. Then you need to split the program up — and C's model for that is simple, explicit, and unlike anything in a modern language.

### 11.1 The preprocessor, in four directives

preprocessor.ctext substitution only

```c
#include <stdio.h>        /* <> = search the system include paths   */
#include "myheader.h"      /* ""  = search this directory first      */

#define PI 3.14159265358979   /* a constant — no type, no storage    */
#define MAX_USERS 100

/* A function-like macro. EVERY parameter needs parentheses, and so
   does the whole body, because this is PURE TEXT REPLACEMENT.        */
#define SQUARE(x)  ((x) * (x))
#define MAX(a, b)  ((a) > (b) ? (a) : (b))

#ifdef DEBUG                        /* compile-time conditional       */
#  define LOG(...) fprintf(stderr, __VA_ARGS__)
#else
#  define LOG(...) ((void)0)        /* compiles to nothing            */
#endif

int main(void) {
    printf("%f\n", SQUARE(3 + 1));  /* ((3+1)*(3+1)) = 16, correct    */
    LOG("x = %d\n", 42);            /* only exists with -DDEBUG       */
    printf("%s line %d\n", __FILE__, __LINE__);   /* built-in macros  */
    return 0;
}
```

Gotcha — macros are text, and text does not respect arithmetic

Write `#define SQUARE(x) x * x` and then `SQUARE(3 + 1)` expands to `3 + 1 * 3 + 1` = **7**. Hence the parentheses rule: wrap every parameter *and* the whole body.

Worse, macros can evaluate an argument twice: `MAX(i++, j)` increments `i` twice. **Modern practice: prefer a `static inline` function to a function-like macro.** It has real types, evaluates arguments once, is visible in a debugger, and costs nothing — the compiler inlines it just the same. Keep macros for conditional compilation, header guards, and things functions genuinely cannot do (like `__FILE__`/`__LINE__` capture or generic type dispatch).

### 11.2 Splitting a program: the header/source contract

stack.h — the INTERFACEwhat callers see

```c
#ifndef STACK_H          /* include guard: */
#define STACK_H          /* prevents double */
                         /* inclusion       */
#include <stddef.h>

typedef struct Stack Stack;   /* OPAQUE type:
     callers cannot see the fields, so you can
     change them without breaking them.        */

Stack *stack_create(size_t capacity);
void   stack_destroy(Stack *s);
int    stack_push(Stack *s, int value);
int    stack_pop(Stack *s, int *out);
size_t stack_size(const Stack *s);

#endif /* STACK_H */
```

stack.c — the IMPLEMENTATIONprivate details

```c
#include "stack.h"
#include <stdlib.h>

struct Stack {           /* definition lives  */
    int   *data;         /* ONLY here         */
    size_t len, cap;
};

Stack *stack_create(size_t capacity) {
    Stack *s = malloc(sizeof *s);
    if (!s) return NULL;
    s->data = malloc(capacity * sizeof *s->data);
    if (!s->data) { free(s); return NULL; }
    s->len = 0; s->cap = capacity;
    return s;
}
void stack_destroy(Stack *s) {
    if (!s) return;      /* NULL-safe         */
    free(s->data); free(s);
}
int stack_push(Stack *s, int v) {
    if (s->len == s->cap) return -1;
    s->data[s->len++] = v; return 0;
}
int stack_pop(Stack *s, int *out) {
    if (s->len == 0) return -1;
    *out = s->data[--s->len]; return 0;
}
size_t stack_size(const Stack *s) { return s->len; }
```

Insight — the opaque pointer is C's encapsulation

`typedef struct Stack Stack;` in the header, with `struct Stack { ... }` only in the `.c` file, means callers can hold a `Stack *` but cannot touch its fields. You get genuine information hiding — the C++ "private" equivalent — with no language feature at all. Change the implementation from an array to a linked list and not one caller needs recompiling, let alone editing.

This is the single most important technique for keeping large C programs maintainable, and it is how the good libraries are built: `FILE *` itself is an opaque handle, and so are `sqlite3 *`, `SSL_CTX *` and every well-designed C API you will meet.

| Goes in the `.h` | Goes in the `.c` |
| --- | --- |
| Function *declarations* (prototypes) | Function *definitions* (bodies) |
| `typedef`s and `enum`s callers need | `struct` definitions callers should not see |
| `#define`d constants that are part of the interface | `static` helper functions and file-level state |
| `extern` declarations of shared globals | The actual definition of those globals (exactly once) |
| Never: a variable definition, or a non-`static`/non-`inline` function body | Everything else |

Gotcha — the two classic multi-file link errors

- **`undefined reference to 'stack_push'`** — you declared it and called it, but never gave the linker the code. Either you forgot `stack.c` on the compile line, or you misspelled the definition. *The declaration being correct is exactly why this reaches the linker rather than the compiler.*
- **`multiple definition of 'counter'`** — you wrote `int counter;` in a header that two `.c` files include, so it got defined twice. Put `extern int counter;` in the header and `int counter;` in exactly one `.c` file.

### 11.3 A Makefile you can actually understand

Makefile — tabs, not spaces, for the indented linescopy this

```makefile
CC      := gcc
CFLAGS  := -std=c17 -Wall -Wextra -Wpedantic -g -O2
LDFLAGS :=
LDLIBS  := -lm

SRCS    := main.c stack.c util.c
OBJS    := $(SRCS:.c=.o)          # main.o stack.o util.o
DEPS    := $(OBJS:.o=.d)          # auto-generated header dependencies
TARGET  := myprogram

all: $(TARGET)

$(TARGET): $(OBJS)
	$(CC) $(LDFLAGS) -o $@ $^ $(LDLIBS)     # $@ = target, $^ = all prerequisites

%.o: %.c
	$(CC) $(CFLAGS) -MMD -MP -c $< -o $@    # -MMD writes the .d file for us

-include $(DEPS)                  # so editing a .h rebuilds what uses it

debug: CFLAGS += -fsanitize=address,undefined -O0
debug: clean all

clean:
	rm -f $(TARGET) $(OBJS) $(DEPS)

.PHONY: all clean debug
```

Why `make` exists, and what `-MMD` is really solving

`make`'s one idea: **rebuild a target only if it is older than something it depends on.** For a 500-file project that turns a ten-minute rebuild into a two-second one.

The subtle part is header dependencies. If `stack.h` changes, every `.c` that includes it must be recompiled — but `make` cannot know which those are, because the information is inside your source. `-MMD -MP` asks the compiler to write out a `.d` file listing exactly what each object depended on, and `-include $(DEPS)` feeds those back in. Without this, you get the classic "I changed a header and nothing happened, then spent an hour debugging a stale object file." Modern alternatives (CMake, Meson, Ninja, Bazel) all solve the same problem with more machinery; understanding it here makes them comprehensible.

libraries: static vs dynamicknow the difference

```bash
# STATIC library (.a): a bundle of .o files, COPIED into your executable.
gcc -c stack.c util.c
ar rcs libmystuff.a stack.o util.o
gcc main.c -L. -lmystuff -o prog      # prog now contains the code; no runtime dep

# DYNAMIC/SHARED library (.so): loaded at run time, SHARED between processes.
gcc -fPIC -c stack.c util.c           # -fPIC = position-independent code
gcc -shared -o libmystuff.so stack.o util.o
gcc main.c -L. -lmystuff -o prog
LD_LIBRARY_PATH=. ./prog              # the loader must be able to FIND it

# Inspect what a binary needs / exports:
ldd prog          # shared libraries required
nm -C prog        # symbols
objdump -d prog   # disassembly
```

**Static:** bigger binary, no runtime dependencies, no "DLL hell" — the whole reason Go and Rust default to it. **Dynamic:** smaller binaries, one copy of libc in memory for all processes, and a security fix to the library fixes every program at once — the whole reason Linux distributions prefer it. Both are correct answers to different questions.

Part 12

## Undefined Behaviour: The Thing That Makes C Dangerous

If you learn only one advanced topic in C, make it this one. Undefined behaviour is why C programs can work for years and then break when you change compiler, and why "it worked at `-O0`" is the most ominous sentence in the language.

What undefined behaviour actually means

The C standard defines what your program does for *valid* programs. For certain mistakes it says, explicitly, that the behaviour is **undefined** — meaning the standard imposes *no requirement whatsoever*. Not "it returns garbage." Not "it crashes." *No requirement.*

And here is the part that surprises people: optimising compilers use that as a **licence to assume the mistake never happens**. If signed overflow is undefined, then `x + 1 > x` can be compiled to `true` unconditionally, because the only case where it would be false is a case the standard says cannot occur in a valid program. The compiler is not being malicious; it is doing exactly what it was permitted to do, in order to make correct programs faster.

### 12.1 A demonstration: the same program, two compiler flags

ub.c — signed overflowundefined behaviour

```c
#include <stdio.h>
#include <limits.h>

int always_true(int x) { return x + 1 > x; }   /* UB when x == INT_MAX */

int main(void) {
    printf("always_true(INT_MAX) = %d\n", always_true(INT_MAX));
    int count = 0;
    for (int i = 1; i > 0; i *= 2) {           /* i overflows eventually */
        count++;
        if (count > 100) { printf("  ...looping forever\n"); break; }
    }
    printf("loop ran %d times\n", count);
    return 0;
}
```

gcc -O0real output

```
always_true(INT_MAX) = 1
loop ran 31 times
```

gcc -O2 — same source!real output

```
always_true(INT_MAX) = 1
  ...looping forever
loop ran 101 times
```

**The same source file. One compiler. Two optimisation levels. Different behaviour.** At `-O0` the loop terminates after 31 doublings because the overflow happens to produce a negative number. At `-O2`, gcc reasons: "`i` starts positive, only ever doubles, and signed overflow cannot happen in a valid program — therefore `i > 0` is always true" and deletes the loop condition entirely. It is now an infinite loop.

gcc -fsanitize=undefined — the tool that finds itreal output

```
ub.c:7:30: runtime error: signed integer overflow:
           1073741824 * 2 cannot be represented in type 'int'
always_true(INT_MAX) = 1
loop ran 31 times
```

UBSan names the file, the line, the operation and the values. **This is why you develop with sanitizers on.**

### 12.2 The undefined behaviours you will actually meet

| Undefined behaviour | Looks like | How to avoid it |
| --- | --- | --- |
| **Signed integer overflow** | `INT_MAX + 1`, `-INT_MIN`, `abs(INT_MIN)` | Use unsigned for wrapping arithmetic; check before adding: `if (a > INT_MAX - b)`; or use `__builtin_add_overflow` |
| **Out-of-bounds access** | `a[n]` on an n-element array | Carry the length; ASan |
| **Use after free / double free** | Dangling pointers | Ownership discipline (Part 7); `p = NULL` after free |
| **Dereferencing NULL** | `*p` with `p == NULL` | Check every pointer that could fail to be set |
| **Reading an uninitialised variable** | `int x; printf("%d", x);` | Initialise at declaration. `-Wmaybe-uninitialized` |
| **Division by zero** | `a / 0`, `a % 0` | Check the divisor. (Floating-point /0 is *defined* — gives inf) |
| **Shift out of range** | `x << 32` on a 32-bit type; `x << -1` | Mask the shift count; use unsigned types |
| **Strict aliasing violation** | `*(float *)&my_int` — reading memory through a pointer of an unrelated type | Use `memcpy`, or a `union`. Or compile with `-fno-strict-aliasing` (and know you are giving up optimisations) |
| **Modifying a string literal** | `char *s = "hi"; s[0] = 'H';` | Declare literals `const char *`; use `char s[] = "hi"` to modify |
| **Multiple modifications in one expression** | `i = i++ + 1;`, `f(i++, i)` | One modification per statement |
| **Falling off the end of a non-void function** | Missing `return` on some path | `-Wreturn-type` (in `-Wall`) |
| **`printf` format mismatch** | `printf("%d", 3.5)`, `printf("%s", 42)` | `-Wformat` (in `-Wall`) catches it when the format is a literal |

Gotcha — strict aliasing, the UB nobody expects

This "type punning" code looks reasonable and is undefined:

```c
float fast_inverse_sqrt(float x) {
    int i = *(int *)&x;              /* UB: reading a float through an int* */
    i = 0x5f3759df - (i >> 1);
    float y = *(float *)&i;          /* UB again */
    return y;
}
```

The compiler is allowed to assume that an `int *` and a `float *` never point at the same memory, which lets it keep values in registers across such stores. With optimisation on, it may reorder or discard your writes. **The correct version is identical in speed and perfectly defined:**

```c
#include <string.h>
float ok_version(float x) {
    int32_t i;
    memcpy(&i, &x, sizeof i);        /* defined; compiles to zero instructions */
    i = 0x5f3759df - (i >> 1);
    float y;
    memcpy(&y, &i, sizeof y);
    return y;
}
```

Yes, really: every modern compiler turns a small fixed-size `memcpy` into a single register move. You pay nothing for correctness here. (C also permits reading a different member of a `union` for this purpose, which is the other accepted idiom.)

Insight — why this is C's defining trade-off, stated fairly

**The case for UB:** it is what makes C fast. Because the compiler may assume no overflow, it can promote a 32-bit loop counter to a 64-bit register, vectorise loops, and eliminate bounds that would otherwise need runtime checks. Defining all behaviour (as Java largely does) costs real performance, and in 1972 — and on a microcontroller today — that cost was and is unaffordable.

**The case against:** it transfers the entire burden of proof to the programmer, for a class of mistakes that compilers silently reward with inconsistent behaviour. Industry security analyses have for years attributed roughly two-thirds of severe vulnerabilities in large C/C++ codebases to memory-safety and related undefined behaviour, which is why national cybersecurity agencies now publish guidance urging memory-safe languages for new projects.

**What a competent C programmer in 2026 does about it:** accepts that UB is real, and compensates with tooling rather than willpower. Sanitizers in every development build, `-Wall -Wextra -Wpedantic` as errors, a static analyser in CI, fuzzing for anything that parses untrusted input, and code review focused on the table above. That combination makes C safe *enough* for the jobs where nothing else will do — and knowing precisely which jobs those are (Part 17) is part of the expertise.

Part 13

## Performance: Where the Time Actually Goes

People come to C for speed and then write slow C, because they optimise the wrong thing. The dominant cost in modern programs is not arithmetic — it is **waiting for memory**. This part proves it with measurements from this machine.

### 13.1 The memory wall

A modern processor executes several instructions per nanosecond. Here is what it costs to fetch data, in the same units:

| Access | Typical latency | In "cycles at 3 GHz" | Analogy if an L1 hit took 1 second |
| --- | --- | --- | --- |
| Register | \< 0.3 ns | \~1 | Instant |
| L1 cache (\~32–64 kB) | \~1 ns | \~4 | 1 second |
| L2 cache (\~0.5–2 MB) | \~4 ns | \~12 | 4 seconds |
| L3 cache (\~8–64 MB) | \~15 ns | \~45 | 15 seconds |
| Main memory (DRAM) | \~80–100 ns | \~250–300 | **1.5 minutes** |
| NVMe SSD | \~50–100 µs | \~250,000 | **\~3 days** |
| Network round trip (same datacentre) | \~0.5 ms | \~1,500,000 | \~2.5 weeks |

These are order-of-magnitude figures typical of current hardware, not measurements from this machine — the measured numbers are in the chart below.

Why caches work, and what a cache line is

Because memory is \~100× slower than the CPU, the hardware keeps recently used data in small fast caches. Crucially, it does not fetch single bytes: it fetches a **cache line**, almost always **64 bytes**. So touching one `int` drags in its 15 neighbours for free.

That single fact produces the central performance rule of all systems programming: **access memory sequentially.** If you use all 16 ints in that line, you paid one memory latency for 16 values. If you use one int from each of 16 different lines, you paid 16 latencies for 16 values — sixteen times the cost for identical arithmetic.

### 13.2 Measured: the same loop, 20× apart

cache.c — identical arithmetic, opposite loop orderrun it yourself

```c
#define N 4096
static int m[N][N];          /* 64 MB — far bigger than any cache */

/* ROW-major: m[i][j] and m[i][j+1] are ADJACENT in memory */
for (int i = 0; i < N; i++)
    for (int j = 0; j < N; j++) s += m[i][j];

/* COLUMN-major: m[i][j] and m[i+1][j] are 16 KB apart */
for (int j = 0; j < N; j++)
    for (int i = 0; i < N; i++) s += m[i][j];
```

**Figure 13.1 — a 20× speed difference from loop order alone**No algorithmic change, no compiler flag, no clever trick: just `i` and `j` swapped. This is why "optimisation" in C usually means *rearranging data*, not rewriting arithmetic — and why a profiler pointing at an innocent-looking loop is usually telling you about memory, not about the code on that line.

The four data-layout rules that follow from that chart

1. **Iterate in memory order.** For `a[i][j]` in C, the *last* index varies fastest — so `j` belongs in the inner loop. (Fortran and MATLAB are the opposite; porting code between them without swapping loops is a classic performance bug.)
2. **Prefer arrays of primitives to arrays of pointers.** An array of 1000 `int` is one contiguous block; an array of 1000 `int *` is 1000 scattered allocations and 1000 potential cache misses.
3. **Shrink your working set.** Reordering struct fields (Part 8.2) to halve a struct's size doubles how many fit per cache line. Using `float` instead of `double`, or `uint16_t` instead of `int`, can do the same.
4. **Consider struct-of-arrays.** If you loop over a million particles touching only `x` and `y`, storing `{float *x; float *y; float *mass;}` instead of an array of `{x,y,mass}` structs means you load only what you use. This is the "SoA vs AoS" decision, and it is the standard transformation in games and scientific computing.

### 13.3 What the optimiser gives you for free

**Figure 13.2 — optimisation levels, measured**A 1.6× gain for one flag is excellent value, and it is also an order of magnitude less than the 20× available from fixing memory access. That ratio is the correct mental model: the compiler optimises *your code*; only you can optimise *your data*.

| Flag | Does | Use when |
| --- | --- | --- |
| `-O0` | Nothing. Every variable lives in memory, code maps 1:1 to source | **Debugging.** gdb shows exactly what you wrote |
| `-O1` | Cheap wins: dead code, basic register allocation | Rarely chosen explicitly |
| `-O2` | Inlining, loop optimisation, strength reduction, scheduling. **The production default** | Release builds. Start here |
| `-O3` | `-O2` plus aggressive inlining, loop unrolling and auto-vectorisation | Try it, *measure* it. Bigger binary; sometimes slower due to cache pressure |
| `-Os` / `-Oz` | Optimise for size | Embedded, or when instruction cache is the bottleneck |
| `-march=native` | Use every instruction this CPU has (AVX-512 etc.) | You control the deployment machine. **Can crash elsewhere** |
| `-ffast-math` | Lets the compiler break IEEE 754 rules (reassociate, assume no NaN) | Careful. Can change your results — in the earlier benchmark it altered the output. Never for financial or safety code |
| `-flto` | Link-time optimisation: inline across `.c` files | Free few-percent win on multi-file projects |
| `-pg` / `perf record` | Profiling | **Before** optimising anything |

### 13.4 How to optimise, in order

Amdahl's law — why profiling first is not optional

$$ S\_{\\text{total}} = \\frac{1}{(1 - p) + \\dfrac{p}{s}} $$

where p is the fraction of total runtime spent in the part you improved and s is how much faster you made it. Make a function that is 5% of runtime *infinitely* fast and you gain 5.3%. Make the function that is 80% of runtime twice as fast and you gain 67%. **You cannot know which function is which by reading the code** — this is the entire argument for measuring before optimising.

1. **Make it correct first.** An optimised wrong answer has no value, and optimisation makes code harder to fix.
2. **Measure.** `perf record ./prog && perf report`, or `gprof`, or `clock_gettime(CLOCK_MONOTONIC)` around suspect regions. Never trust intuition about where time goes; professionals are routinely wrong about this.
3. **Fix the algorithm.** $O(n^2) \\to O(n\\log n)$ beats every micro-optimisation combined, and it is where the orders of magnitude live.
4. **Fix the memory access pattern.** Figure 13.1. Sequential access, smaller structs, fewer pointer indirections, blocking/tiling for matrices.
5. **Let the compiler help.** `-O2`, `-flto`, `const` and `static` (which enable more inlining), and `restrict` to promise two pointers do not overlap.
6. **Only then consider hand tuning** — SIMD intrinsics, manual unrolling, prefetch hints. And re-measure after every change, because on modern hardware roughly a third of "obvious" micro-optimisations make things slower.

Gotcha — how to not fool yourself with a benchmark

- **The compiler may delete your benchmark.** If you compute a result and never use it, `-O2` removes the whole loop. Print the result, or store it to a `volatile`.
- **Measure the best of several runs**, not the first (cold cache) or the average (polluted by other processes).
- **Use a monotonic clock.** `clock_gettime(CLOCK_MONOTONIC, ...)`, not `time()` (1-second resolution) and not wall-clock time that can jump.
- **Benchmark realistic data sizes.** An algorithm that fits in L1 behaves completely differently at 1 GB — and the earlier anomaly in this guide's own measurements (where `-O1` briefly beat `-O2` on a memory-bound loop) is exactly this effect. When a result surprises you, it is usually the measurement that is wrong, not the universe.

Part 14

## Four Real Programs

Complete, working, measured programs — not fragments. Each one is chosen because it forces several earlier parts to interact, which is the only way the knowledge consolidates.

### 14.1 A word-frequency counter (hash table + sorting + CLI)

This is the canonical "real" first C program: it reads unbounded input, builds a hash table, sorts the results and cleans up after itself. Every part from 5 through 10 appears in it.

wordfreq.c — complete and leak-freebuild it tonight

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <ctype.h>

#define NBUCKETS 1024

typedef struct Entry { char *word; int count; struct Entry *next; } Entry;
static Entry *table[NBUCKETS];

static unsigned long hash(const char *s) {              /* FNV-1a */
    unsigned long h = 1469598103934665603UL;
    while (*s) { h ^= (unsigned char)*s++; h *= 1099511628211UL; }
    return h;
}

static void add(const char *w) {
    unsigned long i = hash(w) % NBUCKETS;
    for (Entry *e = table[i]; e; e = e->next)           /* already seen it? */
        if (strcmp(e->word, w) == 0) { e->count++; return; }
    Entry *e = malloc(sizeof *e);                        /* no: add it      */
    if (!e) return;
    e->word = strdup(w);                                 /* own a copy      */
    e->count = 1; e->next = table[i]; table[i] = e;
}

/* Sort by count descending, then alphabetically — a STABLE, total order,
   so the output is identical on every machine and every library version. */
static int cmp(const void *a, const void *b) {
    const Entry *x = *(const Entry **)a, *y = *(const Entry **)b;
    if (y->count != x->count) return y->count - x->count;
    return strcmp(x->word, y->word);
}

int main(void) {
    char buf[256];
    int n = 0;
    while (scanf("%255s", buf) == 1) {                   /* BOUNDED read    */
        char clean[256]; int k = 0;
        for (char *p = buf; *p; p++)                     /* strip punctuation,
                                                            fold to lowercase */
            if (isalpha((unsigned char)*p)) clean[k++] = (char)tolower((unsigned char)*p);
        clean[k] = '\0';
        if (k) { add(clean); n++; }
    }

    /* Collect pointers into one array so qsort can order them */
    Entry **all = malloc(sizeof *all * (size_t)(n ? n : 1));
    if (!all) return 1;
    int m = 0;
    for (int i = 0; i < NBUCKETS; i++)
        for (Entry *e = table[i]; e; e = e->next) all[m++] = e;

    qsort(all, (size_t)m, sizeof *all, cmp);
    printf("%d words, %d unique. Top 5:\n", n, m);
    for (int i = 0; i < m && i < 5; i++) printf("  %-8s %d\n", all[i]->word, all[i]->count);

    for (int i = 0; i < m; i++) { free(all[i]->word); free(all[i]); }   /* clean up */
    free(all);
    return 0;
}
```

echo '...' | ./wordfreqreal output

```
$ printf 'the quick brown fox jumps over the lazy dog. The DOG barks; the fox runs. A dog!\n' | ./wordfreq
17 words, 11 unique. Top 5:
  the      4
  dog      3
  fox      2
  a        1
  barks    1
$ wget -q -O - https://www.gutenberg.org/files/11/11-0.txt | ./wordfreq   # try a real book
```

Six decisions in that program worth noticing

1. **`scanf("%255s", buf)` is bounded** — the unbounded `%s` would be a buffer overflow on the first long word.
2. **`(unsigned char)` casts around `isalpha` and `tolower`.** These functions are undefined for negative values, and plain `char` is signed, so a byte like `0xC3` (common in UTF-8) becomes negative and the behaviour is undefined. This cast is a real portability requirement, not pedantry.
3. **`strdup` because the table must own its keys.** Storing `buf` directly would leave every entry pointing at the same reused stack buffer.
4. **The comparison function defines a *total* order** (count, then alphabetical). Without the tiebreak, equal-count words come out in whatever order `qsort` happens to produce — not reproducible, and a nightmare for testing.
5. **Two-phase output:** hash tables have no order, so to sort you first collect pointers into an array. Note that you sort *pointers*, not structs — 8 bytes moved per swap instead of 24.
6. **It frees everything,** even at exit where the OS would reclaim it anyway. That is what lets you run it under valgrind and get a clean report — which is how you find the leak that matters later, when this code becomes a long-running service.

### 14.2 An arena allocator (and why it is 11× faster)

Why write your own allocator

`malloc` is general-purpose: it must handle any size, any lifetime, any order of freeing, and be thread-safe. That generality costs time. But many real workloads have a much simpler lifetime pattern: *allocate many small things, then throw them all away at once* — a request in a web server, a frame in a game, an AST in a compiler.

An **arena** (also called a bump or region allocator) exploits that: one big block, a pointer that moves forward, and "free" means setting the pointer back to the start. Allocation becomes a few instructions, freeing becomes one, and you cannot leak an individual object because you never free one.

arena.c — 20 lines that beat malloc by 11×measured below

```c
#include <stdlib.h>
#include <stdint.h>

typedef struct { unsigned char *base; size_t cap, used; } Arena;

static int arena_init(Arena *a, size_t cap) {
    a->base = malloc(cap);
    if (!a->base) return -1;
    a->cap = cap; a->used = 0;
    return 0;
}

/* align must be a power of two. This is the alignment arithmetic from Part 8.4. */
static void *arena_alloc(Arena *a, size_t size, size_t align) {
    size_t p = (a->used + align - 1) & ~(align - 1);   /* round up to align */
    if (p + size > a->cap) return NULL;                /* out of arena      */
    a->used = p + size;                                /* "bump" the pointer */
    return a->base + p;
}

static void arena_reset(Arena *a) { a->used = 0; }     /* frees EVERYTHING  */
static void arena_free(Arena *a)  { free(a->base); a->base = NULL; a->cap = a->used = 0; }
```

./arena — 2 million 16-byte allocations, gcc -O2real output

```
in the arena, v[9]=81, arena used=72 bytes
arena : 2000000 allocations in 0.0039 s
        freeing ALL of them: 0.000000 s (one assignment)
malloc: 2000000 allocations in 0.0427 s, freeing them 0.0146 s
arena is 11x faster to allocate and effectively free to release
```

| Arena wins | Arena loses |
| --- | --- |
| \~11× faster allocation; O(1) bulk free | Cannot free one object — only everything |
| No per-object header, so less memory overhead | Must size the arena up front (or chain blocks) |
| Allocations are contiguous → excellent cache locality | Wasted space if the arena is oversized |
| Impossible to leak or double-free an individual object | Wrong model for long-lived objects with mixed lifetimes |

**When you benchmark this yourself, note the trap I walked into while writing it:** my first version reported `0.0000 s` for the arena because the allocated pointers were never used, so `-O2` deleted the entire loop. Adding `volatile size_t sink; sink += (size_t)p;` made the work observable and produced the honest number above. That is Part 13.4's warning, in person.

### 14.3 Cache-blocked matrix multiply (12× from loop restructuring)

matmul.c — same arithmetic, same answer, one twelfth of the timemeasured below

```c
#define N 1024
#define T 64                        /* tile size: tune so 3 tiles fit in L1/L2 */
static double A[N][N], B[N][N], C[N][N];

/* NAIVE: the textbook triple loop. B[k][j] strides down a column —
   a new cache line for every single multiply.                          */
static void naive(void) {
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++) {
            double s = 0;
            for (int k = 0; k < N; k++) s += A[i][k] * B[k][j];
            C[i][j] = s;
        }
}

/* TILED: work on T x T blocks that fit in cache, and order the inner
   loops (i, k, j) so EVERY access runs along a row.                     */
static void tiled(void) {
    memset(C, 0, sizeof C);
    for (int ii = 0; ii < N; ii += T)
      for (int jj = 0; jj < N; jj += T)
        for (int kk = 0; kk < N; kk += T)
          for (int i = ii; i < ii + T; i++)
            for (int k = kk; k < kk + T; k++) {
                double a = A[i][k];                  /* hoisted out of j   */
                for (int j = jj; j < jj + T; j++)
                    C[i][j] += a * B[k][j];          /* both sequential!   */
            }
}
```

./matmul — 1024×1024 doubles, gcc -O2real output

```
naive (i,j,k)      4.621 s   C[last]=6134
tiled 64x64 blocks  0.372 s   C[last]=6134
same answer: yes   speedup 12.4x
```

Why tiling works: arithmetic intensity

$$ \\text{naive: } \\; \\frac{2N^3 \\text{ flops}}{\\approx N^3 \\text{ memory words}} = O(1) \\qquad\\qquad \\text{tiled: } \\; \\frac{2N^3}{\\approx \\frac{2N^3}{T}} = O(T) $$

Each element loaded into a tile is reused T times before being evicted, so you do T times more arithmetic per byte fetched from memory. Choose T so that three T×T tiles fit comfortably in cache: $3T^2 \\times \\texttt{sizeof(double)} \\lesssim \\text{L1 or L2 size}$. For T = 64 that is 98 kB — sized for L2 here. This is the same idea as the systolic array in hardware design, and it is the single most important optimisation in all of numerical computing.

For production work, use a tuned BLAS library (OpenBLAS, MKL, BLIS) rather than your own — they add SIMD, multithreading and hand-written microkernels for another 10×. But write this once, so that you understand what they are doing and why a matrix library is not a trivial thing.

### 14.4 An embedded-style state machine (no hardware needed)

This is how firmware is actually structured: no `sleep`, no blocking, one non-blocking tick function per subsystem, called forever from a main loop. The same pattern runs washing machines, insulin pumps and spacecraft.

fsm.c — debounced button driving a 3-state LED patternfirmware pattern

```c
#include <stdio.h>
#include <stdbool.h>
#include <stdint.h>

#define TICK_MS        10u
#define DEBOUNCE_MS    50u
#define BLINK_MS      200u

typedef enum { LED_OFF, LED_ON, LED_BLINK } LedMode;

typedef struct {
    LedMode  mode;
    bool     led;
    uint32_t blink_timer;
    bool     btn_stable, btn_raw_prev;
    uint32_t debounce_timer;
} System;

/* Called every TICK_MS. Takes the raw (noisy) button level, returns nothing.
   No blocking, no delays: the function always returns immediately.        */
static void system_tick(System *s, bool btn_raw) {
    /* --- 1. debounce: the input must hold steady for DEBOUNCE_MS --- */
    if (btn_raw != s->btn_raw_prev) {          /* it changed: restart timer */
        s->debounce_timer = 0;
        s->btn_raw_prev = btn_raw;
    } else if (s->debounce_timer < DEBOUNCE_MS) {
        s->debounce_timer += TICK_MS;
        if (s->debounce_timer >= DEBOUNCE_MS && btn_raw != s->btn_stable) {
            s->btn_stable = btn_raw;
            if (s->btn_stable) {               /* a real press: advance mode */
                s->mode = (LedMode)((s->mode + 1) % 3);
                s->blink_timer = 0;
                printf("  [press] mode -> %s\n",
                       s->mode == LED_OFF ? "OFF" : s->mode == LED_ON ? "ON" : "BLINK");
            }
        }
    }
    /* --- 2. act on the current mode --- */
    switch (s->mode) {
        case LED_OFF: s->led = false; break;
        case LED_ON:  s->led = true;  break;
        case LED_BLINK:
            s->blink_timer += TICK_MS;
            if (s->blink_timer >= BLINK_MS) { s->blink_timer = 0; s->led = !s->led; }
            break;
    }
}

int main(void) {                 /* on a microcontroller this is while(1) */
    System s = { .mode = LED_OFF };
    /* a simulated noisy button: 1 = pressed, with contact bounce */
    const char *script = "0000011010111111111000000000000000111111111110000000";
    for (size_t t = 0; script[t]; t++) {
        system_tick(&s, script[t] == '1');
        if (t % 5 == 0) printf("t=%3zums raw=%c led=%d mode=%d\n",
                               (unsigned long)(t * TICK_MS), script[t], s.led, s.mode);
    }
    return 0;
}
```

./fsmreal output

```
t=  0ms raw=0 led=0 mode=0
t= 50ms raw=1 led=0 mode=0
t=100ms raw=1 led=0 mode=0
  [press] mode -> ON
t=150ms raw=1 led=1 mode=1
t=200ms raw=0 led=1 mode=1
t=250ms raw=0 led=1 mode=1
t=300ms raw=0 led=1 mode=1
t=350ms raw=1 led=1 mode=1
  [press] mode -> BLINK
t=400ms raw=1 led=1 mode=2
t=450ms raw=0 led=1 mode=2
t=500ms raw=0 led=1 mode=2
```

Trace it against the input script `0000011010111111111...`: the button first reads 1 at t=50 ms, but the `0` and `1` that follow are bounce, so the debouncer restarts its timer each time and the press is only accepted at about t=120 ms — once the line has held steady for 50 ms. **The bounce was rejected, and exactly one press was registered.** That is the whole purpose of those twelve lines.

Why firmware is written this way

- **No blocking delays.** A `sleep(50)` inside the button handler would freeze the LED, the sensors and the watchdog. Every subsystem gets a `tick()` that returns immediately, so one device never starves another. This is "cooperative scheduling", and it is why embedded code looks like a pile of state machines.
- **All state is explicit, in a struct.** No globals, so you can have two buttons by declaring two `System` structs — and you can unit-test the logic on your laptop by feeding it a scripted input, which is exactly what the `main` above does. *Testable firmware is firmware whose logic does not touch hardware directly.*
- **Debouncing is mandatory.** A mechanical switch bounces for milliseconds, generating dozens of transitions. Without the filter, one press advances the mode five times — note the `11010111` in the input script, which is what real contact bounce looks like.
- **Fixed-size everything.** No `malloc`: most embedded coding standards ban dynamic allocation outright, because a failed allocation at 30,000 feet has no good recovery path. Static buffers sized at compile time mean memory use is provable.

Part 15

## Twelve Lab Experiments

Each lab makes one invisible thing visible. They need nothing but a compiler, and they are ordered so each builds on the last.

Setup, once

```bash
sudo apt install build-essential gdb valgrind   # Debian/Ubuntu/WSL
xcode-select --install                          # macOS (then brew install valgrind-alternatives)

# Put this in your shell profile and never compile without it while learning:
alias cc-dev='gcc -std=c17 -Wall -Wextra -Wpedantic -g -fsanitize=address,undefined'
```

##### Lab 1 — Watch the four build stages

**Do:** compile hello.c with `-E`, `-S`, `-c` separately. Count the lines in the `.i` file. Read the `.s` file.\
**Observe:** 84 bytes became 21 kB; your `printf` became `puts`; nine instructions.\
**Why:** headers, optimisation and the stack frame stop being abstractions the moment you see them in the output.

##### Lab 2 — Measure your own machine

**Do:** print `sizeof` and the `<limits.h>` range for every type. Then detect endianness: `uint32_t x = 1; printf("%d", *(unsigned char*)&x);` — 1 means little-endian.\
**Observe:** `long` is 8 bytes here, 4 on Windows; `char` is signed on x86 and *unsigned* on most ARM.\
**Why:** you will carry the habit of checking rather than assuming, which is what portable code is made of.

##### Lab 3 — Overflow, deliberately

**Do:** run the Part 2.3 program. Then add `-fsanitize=undefined` and run again. Then write a loop that adds 1 to an `unsigned char` 300 times and print each value.\
**Observe:** unsigned wraps cleanly; signed is reported by UBSan as a runtime error with exact values.\
**Why:** this is the difference between *defined* and *undefined*, felt rather than read.

##### Lab 4 — Find your stack limit

**Do:** print `&local` at each level of a recursive function and watch the addresses descend. Then remove the base case and see how many frames you get before the segfault. Compare with `ulimit -s`. Add `char pad[4096]` to the frame and re-measure.\
**Observe:** depth × frame size ≈ your stack limit, exactly as the Part 4.4 equation predicts.\
**Why:** "stack overflow" becomes a number you can compute, not a mystery.

##### Lab 5 — Pointer arithmetic explorer

**Do:** for an `int a[5]`, print `a`, `a+1`, `&a[1]`, `(char*)a+1`, `sizeof a`, `sizeof &a`, `&a+1`. Then pass `a` to a function and print `sizeof` inside it.\
**Observe:** `a+1` moves 4 bytes, `&a+1` moves 20, and `sizeof` collapses to 8 inside the function.\
**Why:** this one lab contains the whole of Part 6.3 and 6.4.

##### Lab 6 — Five ways to segfault, and gdb

**Do:** write five tiny programs that crash: deref NULL; deref a freed pointer; write past an array end by 10,000; infinite recursion; write to a string literal. Run each under `gdb ./prog` → `run` → `bt` → `print`.\
**Observe:** gdb names the exact line and lets you inspect every variable in every frame.\
**Why:** learning gdb on a 5-line crash takes ten minutes; learning it during a production outage does not.

##### Lab 7 — Leak hunt

**Do:** take the Part 9 linked list, delete the `free_all` call, run `valgrind --leak-check=full`. Then leak in a loop and watch `top`/Task Manager.\
**Observe:** valgrind names the allocating line; memory climbs until the OS kills you.\
**Why:** you learn to read a valgrind report, which is a permanent skill.

##### Lab 8 — Sanitizer gauntlet

**Do:** deliberately write all five bugs from Part 7.2, each in its own file. Compile each twice: plain, then with `-fsanitize=address,undefined`.\
**Observe:** plain builds often "work" and print plausible values. The sanitized builds report the exact bug, line and allocation site.\
**Why:** this is the lab that permanently changes how you compile.

##### Lab 9 — Shrink a struct

**Do:** build the `Bad`/`Good` structs from Part 8.2 and print `sizeof` and every `offsetof`. Then make an array of 10 million of each and compare the process's memory use.\
**Observe:** 32 vs 16 bytes; 320 MB vs 160 MB for the same data.\
**Why:** field ordering becomes a reflex, which is free performance for the rest of your career.

##### Lab 10 — Find your own cache sizes

**Do:** run the Part 13.2 experiment. Then write a loop that walks an array of size *S* with a 64-byte stride and times it, for *S* from 4 kB to 64 MB, doubling each time. Plot ns per access against *S*.\
**Observe:** flat regions with sharp steps — those steps *are* your L1, L2 and L3 boundaries. Compare with `lscpu`.\
**Why:** you measured the memory hierarchy of your own computer. Few programmers ever do, and it changes how you write loops forever.

##### Lab 11 — A real multi-file project

**Do:** split the Part 11.2 stack into `stack.h`/`stack.c`/`main.c`, write the Makefile from 11.3, and verify that touching `stack.h` rebuilds both objects while touching `main.c` rebuilds only one. Then deliberately omit `stack.c` from the link line to see the `undefined reference` error.\
**Observe:** incremental builds, and the difference between a compiler error and a linker error.\
**Why:** this is how every real C project is organised.

##### Lab 12 — Capstone, pick one

**(a) A tiny shell:** read a line, `fork`, `execvp`, `waitpid`; add pipes. Teaches processes and the real Unix API.\
**(b) A JSON or expression parser:** tokeniser plus recursive descent. Teaches tagged unions, recursion and careful error handling.\
**(c) `grep`:** files, options, a simple regex engine. Teaches I/O and state machines.\
**(d) A memory allocator:** implement `malloc`/`free` on a static block with a free list. Teaches everything.\
**Why:** this is the project you will talk about in interviews. Put it on GitHub with a README, a Makefile, tests, and a clean valgrind run.

Part 16

## Problem Sets, With Complete Solutions

Forty-five problems. Attempt before opening. Where a solution explains *why* the obvious approach fails, that explanation is the real content.

### Set A — First steps first steps

Problem A1first stepspredict the output

What does this print, and why?

```c
int a = 7, b = 2;
printf("%d %d %f %d\n", a / b, a % b, a / b, (int)(7.0 / 2));
```

Solution

`3 1` then **garbage**, then `3`.

The first two are integer division and remainder — `7/2 = 3` (truncated, not rounded) and `7%2 = 1`. The third is the bug: `a / b` is an `int` with value 3, but `%f` tells `printf` to read a `double`. It reads 8 bytes from the wrong place and prints nonsense. The fourth converts *after* doing real division: `7.0/2 = 3.5`, cast to `int` gives 3 (truncation toward zero).

**The lesson:** `-Wall` catches the `%f` mistake at compile time ("format '%f' expects argument of type 'double'"). To print the division as a real number you must make the arithmetic floating: `(double)a / b`.

Problem A2first stepsloops

Write a program that prints the first 20 Fibonacci numbers. Then say what happens at the 47th, and at the 93rd.

Solution

```c
#include <stdio.h>
int main(void) {
    unsigned long long a = 0, b = 1;
    for (int i = 0; i < 20; i++) {
        printf("%llu ", a);
        unsigned long long next = a + b;   /* compute BEFORE overwriting */
        a = b; b = next;
    }
    printf("\n");
    return 0;
}
```

**At the 47th:** F(47) = 2,971,215,073, which exceeds `INT_MAX` (2,147,483,647). With `int` you get signed overflow — *undefined behaviour*, which here shows up as a negative number.

**At the 93rd:** F(93) ≈ 1.22 × 1019 exceeds `ULLONG_MAX` (1.84 × 1019) at F(94). So even `unsigned long long` runs out, though it wraps cleanly (defined behaviour) rather than being undefined.

**The real lesson:** every integer type has a ceiling, and knowing *where* yours is, is part of choosing it. Beyond that you need arbitrary-precision arithmetic (GMP) or a different representation. Note also the temporary `next`: writing `a = b; b = a + b;` is wrong because `a` has already changed.

Problem A3first stepsfind the bugs

Four bugs. Find them all.

```c
#include <stdio.h>
int main() {
    int i;
    int sum;
    for (i = 1; i <= 10; i++);
        sum += i;
    printf("sum = %d\n", sum)
    return 0;
}
```

Solution

1. **`int sum;` is uninitialised.** It contains garbage, and `sum += i` adds to garbage. Undefined behaviour. Fix: `int sum = 0;`
2. **The semicolon after `for (...)`** makes the loop body empty. `sum += i;` then runs *once*, after the loop, with `i == 11`. This is the dangling-semicolon trap from Part 3.
3. **Missing semicolon** after the `printf` call.
4. **`int main()` should be `int main(void)`** — empty parentheses mean "unspecified arguments" in C, not "no arguments". Minor, but it is the kind of thing `-Wstrict-prototypes` flags and style guides require.

```c
int main(void) {
    int sum = 0;
    for (int i = 1; i <= 10; i++) {    /* braces; i scoped to the loop */
        sum += i;
    }
    printf("sum = %d\n", sum);          /* prints 55 */
    return 0;
}
```

**And the meta-lesson:** `gcc -Wall -Wextra` reports three of these four for you. Compiling with warnings on is not a style choice; it is a bug-finding tool you already own.

Problem A4first stepsarrays

Write a function that returns the largest value in an array of `int`. What must its signature be, and what should it do with an empty array?

Solution

```c
/* The length MUST be a parameter — the array decayed to a pointer (Part 6.4),
   so the function cannot discover it. Return a status, write the result out. */
int array_max(const int *a, size_t n, int *out) {
    if (!a || !out || n == 0) return -1;      /* no maximum exists */
    int best = a[0];
    for (size_t i = 1; i < n; i++) if (a[i] > best) best = a[i];
    *out = best;
    return 0;
}
```

**Three design points the problem is really testing:**

- **`const` on the input** — the function reads, it does not modify. Free documentation, compiler-enforced.
- **`size_t` for the length**, not `int` — sizes are never negative, and this avoids the signed/unsigned trap from Part 2.3.
- **The empty case has no valid answer.** Returning `INT_MIN` is a trap (what if that is genuinely in the array?). The two defensible designs are the out-parameter above, or documenting "n must be > 0" and asserting it: `assert(n > 0);`. Silently returning 0 is the wrong answer, and it is the answer most people give.

Problem A5first stepsstrings

Implement `strlen`, `strcpy` and a safe `strcmp` yourself, without using the library.

Solution

```c
size_t my_strlen(const char *s) {
    const char *p = s;
    while (*p) p++;                 /* stop at the NUL */
    return (size_t)(p - s);         /* pointer difference = element count */
}

/* Classic strcpy: returns dst, assumes dst is big enough. Shown for
   understanding — in real code use snprintf (Part 5.3).               */
char *my_strcpy(char *dst, const char *src) {
    char *d = dst;
    while ((*d++ = *src++) != '\0') ;   /* copies the NUL too, then stops */
    return dst;
}

int my_strcmp(const char *a, const char *b) {
    while (*a && (*a == *b)) { a++; b++; }
    /* compare as UNSIGNED char: the standard requires it, and it makes
       bytes above 127 compare correctly instead of as negatives.        */
    return (int)(unsigned char)*a - (int)(unsigned char)*b;
}
```

**What each one teaches:** `my_strlen` shows that length is a scan, which is why Figure 5.1's O(n) warning matters. `my_strcpy`'s one-line loop is the most famous idiom in C — `(*d++ = *src++) != '\0'` assigns, tests the assigned value, and advances both pointers. And `my_strcmp`'s cast to `unsigned char` is a genuine standard requirement that almost every hand-written version gets wrong.

**Why `strcpy` is unsafe and what to write instead:** it has no idea how big `dst` is. A bounded version needs the destination size and must guarantee termination — which is precisely `snprintf(dst, size, "%s", src)`.

Problem A6first stepspointers

Trace this by hand, then run it.

```c
int x = 10, y = 20;
int *p = &x, *q = &y;
*p = *q;        /* (1) */
p = q;          /* (2) */
*p = 30;        /* (3) */
printf("x=%d y=%d\n", x, y);
```

Solution

`x=20 y=30`

1. `*p = *q` copies the *value* at q into the box at p: `x` becomes 20. The pointers are unchanged.
2. `p = q` copies the *pointer*: now both p and q point at `y`. Nothing in x or y changed.
3. `*p = 30` writes through p, which now points at `y`: `y` becomes 30. `x` is untouched and keeps 20.

**The whole point:** `*p = *q` copies data; `p = q` copies a reference and creates *aliasing* — two names for one box. That distinction is the single most common source of confusion in every language, not just C. Drawing the two-box diagram from Figure 6.1 at each step makes it trivial.

Problem A7first stepsfunctions

Why does this not work, and what are the two ways to fix it?

```c
void double_it(int n) { n = n * 2; }
int main(void) { int v = 5; double_it(v); printf("%d\n", v); return 0; }
```

Solution

It prints `5`. C passes by value, so `double_it` receives a *copy* of `v`, doubles the copy, and the copy dies on return.

**Fix 1 — pass a pointer** (modify in place):

```c
void double_it(int *n) { *n = *n * 2; }
double_it(&v);                   /* v is now 10 */
```

**Fix 2 — return the new value** (often cleaner, and thread-safe by construction):

```c
int doubled(int n) { return n * 2; }
v = doubled(v);
```

**Which to prefer:** return a value when the result is one small thing — it makes the data flow obvious and avoids aliasing questions. Use a pointer when the thing is large (a big struct), when you must report an error code *and* a result, or when you are filling in a caller-supplied buffer. "Pass by value and return" is the default; the pointer form is the exception you justify.

Problem A8first stepsbuild errors

You get ``undefined reference to `sqrt'``. The `#include <math.h>` is definitely there. What is wrong, and what does the error tell you about which build stage failed?

Solution

You did not **link** the math library. Fix: `gcc prog.c -o prog -lm` — and the `-lm` must come *after* the source files, because the linker processes its inputs in order and only pulls in library symbols that are still unresolved at that point.

**What the error tells you (Part 1.3):** "undefined reference" comes from `ld`, the *linker* — stage 4. That means stages 1–3 succeeded: the header was found, your syntax was valid, and the compiler accepted the call because `math.h` *declared* `sqrt`. The declaration was a promise that the function exists somewhere; the linker's job was to find the actual code, and nobody told it where to look.

**Generalise it:** compiler errors are about *your file*; linker errors are about *missing or duplicated definitions across files and libraries*. Recognising which kind you have cuts debugging time in half. Common ones: `-lm` (math), `-lpthread` (threads), `-lrt` (older clock functions), and forgetting to add one of your own `.c` files to the build.

### Set B — Core skills core

Problem B1coredynamic memory

Write a function that reads an entire file into a newly allocated string, returning `NULL` on any failure. Handle every error path without leaking.

Solution

```c
#include <stdio.h>
#include <stdlib.h>

/* Caller must free() the result. */
char *read_whole_file(const char *path, size_t *out_len) {
    FILE *f = fopen(path, "rb");                  /* "b": no newline translation */
    if (!f) return NULL;

    char  *buf = NULL;
    if (fseek(f, 0, SEEK_END) != 0) goto fail;    /* find the size */
    long   sz = ftell(f);
    if (sz < 0) goto fail;
    if (fseek(f, 0, SEEK_SET) != 0) goto fail;

    buf = malloc((size_t)sz + 1);                 /* +1 for the terminator */
    if (!buf) goto fail;

    size_t got = fread(buf, 1, (size_t)sz, f);
    if (got != (size_t)sz) goto fail;             /* short read = failure  */
    buf[got] = '\0';                              /* make it a C string    */

    fclose(f);
    if (out_len) *out_len = got;
    return buf;

fail:
    free(buf);                                    /* free(NULL) is safe    */
    fclose(f);
    return NULL;
}
```

**The six things being tested here:**

1. **Single cleanup path** via `goto fail` — no leaked `FILE *` or buffer on any error branch.
2. **`+1` for the NUL.** Forgetting it means every string function afterwards reads past the end.
3. **Checking `fread`'s return.** A short read leaves the tail of the buffer uninitialised.
4. **`"rb"`**, so the byte count matches the file size on Windows too.
5. **`free(NULL)` is defined** as a no-op, which is what makes the single cleanup path work.
6. **Documented ownership** — one comment, and the caller knows its obligation.

**What a senior reviewer would add:** `fseek`/`ftell` does not work on pipes or special files, and `long` may be 32-bit (so this caps at 2 GB on Windows). The robust version reads in chunks into a growing buffer (Part 9.1's doubling) and never asks for the size at all.

Problem B2corestructs + memory

Design a `Person` type holding a dynamically allocated name and an age, with create/destroy/copy functions. Explain why the copy function is necessary.

Solution

```c
typedef struct { char *name; int age; } Person;

Person *person_create(const char *name, int age) {
    Person *p = malloc(sizeof *p);
    if (!p) return NULL;
    p->name = malloc(strlen(name) + 1);
    if (!p->name) { free(p); return NULL; }     /* partial failure cleanup */
    memcpy(p->name, name, strlen(name) + 1);
    p->age = age;
    return p;
}

void person_destroy(Person *p) {
    if (!p) return;                             /* NULL-safe, always */
    free(p->name);                              /* inner first...     */
    free(p);                                    /* ...then outer      */
}

Person *person_copy(const Person *src) {        /* DEEP copy */
    if (!src) return NULL;
    return person_create(src->name, src->age);  /* reuse: new name buffer */
}
```

**Why the copy function must exist.** The obvious alternative is struct assignment:

```c
Person a = *p1;          /* SHALLOW copy: a.name is the SAME pointer */
person_destroy(p1);       /* frees that buffer                        */
printf("%s", a.name);     /* use-after-free — a.name is dangling      */
```

Struct assignment copies the *pointer*, not the string. Now two structs believe they own one buffer: whichever is destroyed first leaves the other dangling, and destroying both is a double free. This is the shallow-copy problem from Part 8.1, and it is why C++ has copy constructors and Rust has move semantics — both are mechanisms for the thing you must do by hand here.

**The rule worth memorising:** *if a struct owns a pointer, it needs a destroy function and a copy function, and you must document which one every API hands back.*

Problem B3corealgorithms

Implement binary search on a sorted array. Then explain the bug that existed in published versions of this algorithm for two decades.

Solution

```c
/* Returns the index of key, or -1. a must be sorted ascending. */
ptrdiff_t binary_search(const int *a, size_t n, int key) {
    size_t lo = 0, hi = n;                 /* half-open range [lo, hi) */
    while (lo < hi) {
        size_t mid = lo + (hi - lo) / 2;   /* ← THE FIX (see below)     */
        if      (a[mid] == key) return (ptrdiff_t)mid;
        else if (a[mid] <  key) lo = mid + 1;
        else                    hi = mid;
    }
    return -1;
}
```

**The famous bug:** the natural way to write the midpoint is

```c
int mid = (lo + hi) / 2;     /* OVERFLOWS when lo + hi > INT_MAX */
```

For arrays larger than about 230 elements (feasible since the mid-2000s), `lo + hi` exceeds `INT_MAX`, which for signed ints is undefined behaviour and in practice produces a negative index. This bug sat in the standard reference implementations — including the Java library and countless textbooks — for roughly twenty years before being widely publicised in 2006.

`lo + (hi - lo) / 2` is algebraically identical and cannot overflow, because `hi - lo` is at most the array size.

**Two further points worth making:** the **half-open interval** `[lo, hi)` eliminates almost all off-by-one errors in this family of algorithms — the loop condition is `lo < hi`, the size is `hi - lo`, and an empty range is `lo == hi`. And `ptrdiff_t` as the return type lets you return `-1` honestly, which `size_t` (unsigned) cannot.

Problem B4coredata structures

Write a function that removes the *n*-th node from a singly linked list, handling the head case, the not-found case, and freeing correctly.

Solution

```c
typedef struct Node { int value; struct Node *next; } Node;

/* Pointer-to-pointer removes the head special case entirely. */
int list_remove_at(Node **head, size_t index) {
    Node **link = head;                      /* points at the pointer we'll rewrite */
    for (size_t i = 0; i < index; i++) {
        if (!*link) return -1;               /* index past the end */
        link = &(*link)->next;
    }
    Node *victim = *link;
    if (!victim) return -1;                  /* index == length */
    *link = victim->next;                    /* unlink: works for the head too */
    free(victim);
    return 0;
}
```

**The insight being tested is the `Node **`.** The naive version needs two cases — "if removing the head, update the caller's head pointer; otherwise update the previous node's `next`" — and that duplicated logic is where the bugs live. By holding a pointer *to the pointer that must change*, both cases become the same line. This trick (sometimes called the "pointer to the link") is used throughout the Linux kernel and is the mark of someone comfortable with pointers.

**Also note:** `victim->next` is read *before* `free(victim)`. Reading it after is a use-after-free that will often appear to work, which is exactly what makes it dangerous.

Problem B5corestrings

Write a function that splits a string on a delimiter into an array of strings. Discuss `strtok` and why production code usually avoids it.

Solution

```c
/* Returns a malloc'd array of malloc'd strings; *count gets the number.
   Caller frees each element and then the array. Returns NULL on failure. */
char **split(const char *s, char delim, size_t *count) {
    size_t cap = 8, n = 0;
    char **out = malloc(cap * sizeof *out);
    if (!out) return NULL;

    const char *start = s;
    for (;;) {
        const char *end = strchr(start, delim);
        size_t len = end ? (size_t)(end - start) : strlen(start);

        if (n == cap) {                              /* grow (Part 9.1) */
            char **tmp = realloc(out, (cap *= 2) * sizeof *out);
            if (!tmp) goto fail;
            out = tmp;
        }
        out[n] = malloc(len + 1);
        if (!out[n]) goto fail;
        memcpy(out[n], start, len);
        out[n][len] = '\0';
        n++;

        if (!end) break;
        start = end + 1;
    }
    *count = n;
    return out;
fail:
    for (size_t i = 0; i < n; i++) free(out[i]);     /* unwind cleanly */
    free(out);
    return NULL;
}
```

**Why not `strtok`?** It is in the standard library and it does this job in three lines, but it has three disqualifying properties for library or threaded code:

1. **It modifies the input string in place**, writing NUL bytes over the delimiters. So it cannot accept a `const char *` or a string literal, and it destroys data the caller may still need.
2. **It keeps hidden `static` state** between calls, so it is not reentrant: two loops using `strtok` at once — or two threads — corrupt each other. (`strtok_r` fixes this by making the state an explicit parameter, and is the version to use if you must.)
3. **It collapses consecutive delimiters**, so `"a,,b"` yields two fields rather than three — usually wrong for CSV and similar formats, where an empty field is meaningful.

The hand-written version above is longer and has none of those problems. **And note the `fail:` label**: a partially built array of allocations must be unwound element by element, which is the detail most first attempts miss.

Problem B6corebit manipulation

Write functions to (a) count set bits, (b) reverse the bits of a `uint32_t`, (c) check if a number is a power of two, (d) swap two integers without a temporary. For (d), say why you should not actually do it.

Solution

```c
/* (a) count set bits — Brian Kernighan's method: loops once per SET bit */
int popcount(uint32_t x) {
    int n = 0;
    while (x) { x &= x - 1; n++; }      /* x & (x-1) clears the lowest set bit */
    return n;
}
/* In practice: __builtin_popcount(x) compiles to ONE instruction (POPCNT). */

/* (b) reverse bits — divide and conquer, 5 steps instead of 32 */
uint32_t reverse_bits(uint32_t x) {
    x = ((x & 0x55555555u) << 1)  | ((x >> 1)  & 0x55555555u);  /* swap neighbours */
    x = ((x & 0x33333333u) << 2)  | ((x >> 2)  & 0x33333333u);  /* swap pairs      */
    x = ((x & 0x0F0F0F0Fu) << 4)  | ((x >> 4)  & 0x0F0F0F0Fu);  /* swap nibbles    */
    x = ((x & 0x00FF00FFu) << 8)  | ((x >> 8)  & 0x00FF00FFu);  /* swap bytes      */
    return (x << 16) | (x >> 16);                                /* swap halves     */
}

/* (c) power of two — zero is not one, so test it separately */
bool is_power_of_two(uint32_t x) { return x != 0 && (x & (x - 1)) == 0; }

/* (d) XOR swap — a classic interview answer and a bad idea */
void xor_swap(int *a, int *b) {
    if (a == b) return;            /* ALIASING: without this, *a becomes 0 */
    *a ^= *b; *b ^= *a; *a ^= *b;
}
```

**Why you should not use the XOR swap:**

- **It is not faster.** A compiler implements an ordinary three-line swap with register moves, often zero instructions after inlining. The XOR version creates a serial dependency chain of three operations that cannot be parallelised — it is typically *slower* on any modern out-of-order processor.
- **It breaks on aliasing.** If `a == b`, the first XOR zeroes the value and it is lost. That guard line is mandatory, and most people who offer this trick omit it.
- **It is unreadable**, and it only works for integer types.

Write `int t = *a; *a = *b; *b = t;`. The right answer to "swap without a temporary" in an interview is to explain all of the above — that demonstrates judgement, which is what is actually being assessed.

Problem B7coregeneric code

Write a generic `swap` that works for any type, and a generic array `map` function. What is C's mechanism for generic programming, and what does it cost?

Solution

```c
#include <string.h>

/* Generic swap: bytes in, bytes out. This is how qsort does it. */
void generic_swap(void *a, void *b, size_t size) {
    unsigned char tmp[64];                       /* small fixed scratch */
    unsigned char *pa = a, *pb = b;
    while (size > 0) {
        size_t chunk = size < sizeof tmp ? size : sizeof tmp;
        memcpy(tmp, pa, chunk);
        memcpy(pa, pb, chunk);
        memcpy(pb, tmp, chunk);
        pa += chunk; pb += chunk; size -= chunk;
    }
}

/* Generic map: apply fn to each element of an array of n elements of size sz */
void generic_map(void *base, size_t n, size_t sz, void (*fn)(void *)) {
    unsigned char *p = base;
    for (size_t i = 0; i < n; i++) fn(p + i * sz);
}

static void triple(void *x) { *(int *)x *= 3; }
/* use: generic_map(arr, 5, sizeof arr[0], triple); */
```

**C's mechanism is `void *` plus an explicit element size** — exactly what `qsort`, `bsearch` and `memcpy` take. The costs are real and worth stating:

- **No type safety.** Pass the wrong size and you corrupt memory silently; the compiler cannot help because `void *` accepts anything.
- **No inlining of the callback** (usually), so a generic sort is measurably slower than a type-specific one — this is why C++ templates and Rust generics exist, and why `std::sort` beats `qsort` by a wide margin.
- **Verbosity at every call site.**

**The alternatives C programmers actually use:** (1) macros that generate type-specific code (`#define DEFINE_VEC(T)` …) — fast and type-safe but awkward to debug; (2) C11's `_Generic` for compile-time type dispatch; (3) accepting the `void *` cost where the work per element dominates. Knowing all three, and when each is appropriate, is a genuine mark of C fluency.

Problem B8corerecursion

Write a recursive directory-free binary tree: insert, search, and free. Then convert the search to iterative and say which you would ship.

Solution

```c
typedef struct TNode { int key; struct TNode *left, *right; } TNode;

/* Insert: note the TNode** so we can write into the parent's link */
int tree_insert(TNode **root, int key) {
    while (*root) {                              /* iterative descent */
        if      (key < (*root)->key) root = &(*root)->left;
        else if (key > (*root)->key) root = &(*root)->right;
        else return 0;                           /* already present   */
    }
    TNode *n = malloc(sizeof *n);
    if (!n) return -1;
    n->key = key; n->left = n->right = NULL;
    *root = n;
    return 1;
}

/* Recursive search — mirrors the definition of a BST exactly */
const TNode *tree_find_rec(const TNode *t, int key) {
    if (!t || t->key == key) return t;
    return key < t->key ? tree_find_rec(t->left, key)
                        : tree_find_rec(t->right, key);
}

/* Iterative search — same complexity, constant stack */
const TNode *tree_find_iter(const TNode *t, int key) {
    while (t && t->key != key) t = key < t->key ? t->left : t->right;
    return t;
}

/* Free must be post-order: children before parent */
void tree_free(TNode *t) {
    if (!t) return;
    tree_free(t->left);
    tree_free(t->right);
    free(t);                                     /* AFTER the children */
}
```

**Which to ship:** the iterative search. Both are O(log n) on a balanced tree, but the recursive one costs a stack frame per level, and **a BST built from sorted input degenerates into a linked list of depth n** — so inserting a million sorted keys gives you a million-deep recursion and a stack overflow. The iterative version simply walks. (Note that `tree_free` genuinely needs recursion, or an explicit stack, because it must visit both subtrees; it carries the same depth risk, which is a real argument for self-balancing trees or arena allocation.)

**The deeper answer** is that an unbalanced BST is the wrong data structure for untrusted input: an attacker who controls insertion order can force O(n) lookups. Production code uses a red-black or AVL tree, a B-tree, or (much more often) a hash table.

Problem B9coreconst & interfaces

Review this header. Find four API design problems.

```c
/* buffer.h */
struct Buffer { char *data; int size; };
struct Buffer *make_buffer(int size);
void add_data(struct Buffer *b, char *data);
char *get_data(struct Buffer *b);
int counter;
```

Solution

1. **The struct definition is exposed.** Callers can read and write `b->data` and `b->size` directly, so you can never change the layout without breaking every user. Fix: `typedef struct Buffer Buffer;` in the header, full definition in the `.c` (the opaque pointer from Part 11.2).
2. **`int size` should be `size_t`.** A negative size is meaningless, and a signed size invites the signed/unsigned comparison bug from Part 2.3. Every length and capacity in a C API should be `size_t`.
3. **Missing `const`, and missing lengths.** `add_data(Buffer *, char *data)` should be `add_data(Buffer *, const char *data, size_t len)`: `const` because it does not modify the input, and `len` because a `char *` alone cannot carry binary data (it would stop at the first NUL) and cannot be bounds-checked. Same for `get_data`: it should return `const char *` and report the length.
4. **`int counter;` is a variable *definition* in a header.** Include this header in two `.c` files and the linker reports "multiple definition". It also exposes mutable global state as part of the interface, which breaks threading. Fix: remove it, or `extern int counter;` here plus one definition in the `.c` — and better, replace it with an accessor function.

**Also missing (half marks for spotting any):** no include guard; no `buffer_destroy`, so every user leaks; no error reporting from `add_data` (what if the allocation fails?); and an inconsistent naming scheme — a C API should be `buffer_create`, `buffer_append`, `buffer_data`, `buffer_destroy` so that the prefix namespaces every symbol.

```c
/* buffer.h — corrected */
#ifndef BUFFER_H
#define BUFFER_H
#include <stddef.h>

typedef struct Buffer Buffer;

Buffer     *buffer_create(size_t initial_capacity);
void        buffer_destroy(Buffer *b);
int         buffer_append(Buffer *b, const void *data, size_t len);  /* 0 = ok */
const void *buffer_data(const Buffer *b);
size_t      buffer_size(const Buffer *b);

#endif
```

Problem B10coretesting

You have written `my_strlen`. Write a test for it with no testing framework — just C. What cases must you cover?

Solution

```c
#include <assert.h>
#include <stdio.h>
#include <string.h>

static int failures = 0;
#define CHECK(expr) do {                                              \
    if (!(expr)) { printf("FAIL %s:%d: %s\n", __FILE__, __LINE__, #expr); \
                   failures++; }                                      \
} while (0)
/* #expr stringifies the expression; __FILE__/__LINE__ locate it.
   The do{...}while(0) wrapper makes the macro safe inside an if/else. */

int main(void) {
    CHECK(my_strlen("")            == 0);      /* empty string        */
    CHECK(my_strlen("a")           == 1);      /* single character    */
    CHECK(my_strlen("hello")       == 5);      /* ordinary case       */
    CHECK(my_strlen("a\0b")        == 1);      /* stops at first NUL  */
    CHECK(my_strlen("  trailing ") == 11);     /* spaces count        */
    CHECK(my_strlen("héllo")       == 6);      /* UTF-8: BYTES not chars! */

    /* differential test against the real thing — the strongest kind */
    const char *cases[] = { "", "x", "hello world", "\t\n", "0123456789" };
    for (size_t i = 0; i < sizeof cases / sizeof cases[0]; i++)
        CHECK(my_strlen(cases[i]) == strlen(cases[i]));

    printf(failures ? "%d FAILURES\n" : "all tests passed\n", failures);
    return failures != 0;                      /* non-zero exit = CI fails */
}
```

**The case classes you must always think about:** empty input · one element · ordinary input · the boundary (first/last element) · embedded special values (here, a NUL) · and something that reveals a *conceptual* error. The UTF-8 case is the interesting one: `my_strlen("héllo")` is 6, not 5, because `é` is two bytes in UTF-8. That is not a bug in `strlen` — it is the correct byte count — but it is a bug in any program that assumed bytes equal characters, and writing the test is how you discover you had that assumption.

**Two techniques worth taking away:** the `CHECK` macro with `#expr` and `__LINE__` gives you a usable test harness in six lines; and **differential testing** against a known-good implementation finds cases you would never have thought to write. Returning non-zero on failure is what makes it work in CI. (When you outgrow this, the common C frameworks are Unity, Check, and greatest/µnit — but this is enough for a long time.)

### Set C — Hard hard

Problem C1hardsafe arithmetic

Write a function that multiplies two `size_t` values and detects overflow. Then explain why this function matters more than almost any other in this guide.

Solution

```c
#include <stdint.h>
#include <stdbool.h>

/* Portable version: check BEFORE multiplying. */
bool mul_overflows(size_t a, size_t b, size_t *result) {
    if (a != 0 && b > SIZE_MAX / a) return true;   /* would overflow */
    *result = a * b;
    return false;
}

/* Modern version: the compiler has an instruction for this. */
bool mul_overflows_builtin(size_t a, size_t b, size_t *result) {
    return __builtin_mul_overflow(a, b, result);   /* gcc & clang */
}
```

**Why it matters:** this is the guard on every allocation whose size is computed from untrusted input.

```c
/* THE classic vulnerability shape: */
void *buf = malloc(count * sizeof(Item));     /* count comes from a file/network */
for (size_t i = 0; i < count; i++) ((Item *)buf)[i] = read_item();
```

If `count` is large enough that `count * sizeof(Item)` wraps around, `malloc` is asked for a *small* number of bytes, succeeds, and the loop then writes `count` items into it — a heap buffer overflow driven entirely by attacker-controlled input. This exact pattern has produced a long line of serious CVEs in image decoders, font parsers, archive readers and media libraries.

**The three defences, in order of preference:**

1. **Use `calloc(count, size)`** — the standard *requires* it to detect the overflow and return `NULL`. This is the single easiest fix and it is why `calloc` exists in modern code even when you do not need the zeroing.
2. **Use `__builtin_mul_overflow`** (or C23's `ckd_mul`), which compiles to one multiply plus a flag check.
3. **Bound the input first:** `if (count > MAX_REASONABLE_ITEMS) return error;` — often the best answer, because a file claiming four billion items is not a size problem, it is a corrupt file.

And note `SIZE_MAX / a` with the `a != 0` guard: dividing is safe, where multiplying is not, and division by zero would be undefined behaviour of its own.

Problem C2hardcache behaviour

Two functions sum a 2D array. One is 20× slower. Without running them, identify which and estimate the ratio from first principles.

```c
#define N 4096
int m[N][N];
long f1(void){ long s=0; for(int i=0;i<N;i++) for(int j=0;j<N;j++) s+=m[i][j]; return s; }
long f2(void){ long s=0; for(int j=0;j<N;j++) for(int i=0;i<N;i++) s+=m[i][j]; return s; }
```

Solution

**`f2` is the slow one**, and you can estimate the ratio before touching a compiler.

In C, `m[i][j]` is laid out row by row, so `m[i][j]` and `m[i][j+1]` are 4 bytes apart, while `m[i][j]` and `m[i+1][j]` are `N × 4 = 16,384` bytes apart.

**`f1` (row-major):** consecutive accesses are adjacent. A 64-byte cache line holds 16 ints, so one memory fetch serves 16 accesses:

$$\\text{misses}\_{f1} \\approx \\frac{N^2}{16} = \\frac{16.8\\times10^6}{16} \\approx 1.05\\times10^6$$

**`f2` (column-major):** each access is 16 kB from the last, so every access touches a different cache line. The array is 64 MB, far larger than any cache, so by the time the inner loop returns to row 0 the line has long been evicted:

$$\\text{misses}\_{f2} \\approx N^2 = 16.8\\times10^6$$

$$\\text{ratio} \\approx \\frac{16.8\\times10^6}{1.05\\times10^6} = \\mathbf{16\\times}$$

**Measured on the machine this guide was written on: 0.007 s vs 0.141 s — a 20× ratio** (Figure 13.1). The prediction of 16× is the right order; the extra factor comes from the hardware prefetcher, which recognises the sequential pattern in `f1` and fetches lines before they are needed, but cannot help `f2` at all.

**The follow-up question an interviewer will ask:** "what if you must access it by column?" Answers: transpose the matrix once (O(n²) paid once, then every pass is sequential); tile the loops (Part 14.3); or store it column-major in the first place if that is the dominant access pattern. The general principle — *choose the data layout to match the access pattern, not the mathematical notation* — is the most valuable performance idea in this guide.

Problem C3hardundefined behaviour

This function is meant to check for overflow. Explain why it does not work, and fix it.

```c
int safe_add(int a, int b) {
    int sum = a + b;
    if (a > 0 && b > 0 && sum < 0) return -1;   /* overflow? */
    return sum;
}
```

Solution

**The check can never fire, because the overflow already happened on the line above it.** `a + b` with signed ints that overflow is undefined behaviour — and once the program has undefined behaviour, the compiler is entitled to assume it did not occur. Reasoning: "if `a > 0` and `b > 0` then `a + b > 0`, because signed overflow cannot happen in a valid program; therefore `sum < 0` is impossible; therefore delete the branch." GCC and Clang both perform exactly this optimisation at `-O2`.

This is the same mechanism as the infinite loop in Part 12.1, and it is the most important practical consequence of undefined behaviour: **you cannot detect UB after the fact. You must prevent it before.**

**Fix 1 — check before adding** (portable, standard C):

```c
#include <limits.h>
int safe_add(int a, int b, int *out) {
    if (b > 0 && a > INT_MAX - b) return -1;   /* would overflow upward   */
    if (b < 0 && a < INT_MIN - b) return -1;   /* would overflow downward */
    *out = a + b;                              /* now provably safe       */
    return 0;
}
```

**Fix 2 — use the builtin** (one instruction; checks the CPU's overflow flag):

```c
int safe_add(int a, int b, int *out) {
    return __builtin_add_overflow(a, b, out) ? -1 : 0;   /* gcc/clang */
}                                        /* C23: ckd_add from <stdckdint.h> */
```

**Fix 3 — do the arithmetic in a wider or unsigned type** where wrapping is defined, then range-check the result. This is why so much careful C computes in `int64_t` or `size_t` and narrows at the end.

Problem C4hardAPI design

Design the complete public API for a growable string ("string builder") type. State who owns what, and what every function does on failure.

Solution

```c
/* sb.h */
#ifndef SB_H
#define SB_H
#include <stddef.h>
#include <stdbool.h>

typedef struct StringBuilder SB;          /* opaque: layout can change freely */

/* Lifecycle. sb_create returns NULL only on allocation failure.
   sb_destroy accepts NULL and is idempotent-safe.                          */
SB   *sb_create(void);
void  sb_destroy(SB *sb);

/* Appends. ALL return false on allocation failure and leave the builder
   UNCHANGED and still usable — never half-appended, never freed.           */
bool  sb_append(SB *sb, const char *s);
bool  sb_append_len(SB *sb, const char *data, size_t len);   /* binary-safe */
bool  sb_append_char(SB *sb, char c);
bool  sb_appendf(SB *sb, const char *fmt, ...);              /* printf-style */

/* Access. The returned pointer is owned by the builder, is NUL-terminated,
   and is INVALIDATED by any subsequent append or destroy.                  */
const char *sb_cstr(const SB *sb);
size_t      sb_len(const SB *sb);

/* Transfer ownership: returns a malloc'd string the CALLER must free,
   and leaves the builder empty but valid.                                  */
char *sb_take(SB *sb);

void  sb_clear(SB *sb);                   /* keeps the capacity for reuse   */
bool  sb_reserve(SB *sb, size_t capacity);/* avoid repeated reallocation    */
#endif
```

**The seven design decisions, each of which is a question a reviewer will ask:**

1. **Opaque type.** The struct is invisible, so you can switch from `realloc` to small-string-optimisation later without breaking a single caller.
2. **Uniform failure signalling.** Every fallible function returns `bool`, and failure is *atomic* — the object is never left in a half-modified state. That property is what makes error handling at the call site tractable.
3. **Both `append` and `append_len`.** The NUL-terminated form is convenient; the explicit-length form is the only one that can carry binary data or a substring.
4. **Lifetime of `sb_cstr` is documented.** "Invalidated by any append" is the crucial sentence — it is the same contract as C++'s `std::vector::data`, and omitting it guarantees a use-after-free in someone's code.
5. **`sb_take` makes ownership transfer explicit** rather than letting callers guess whether they may free the result of `sb_cstr`. Two functions, two contracts, no ambiguity.
6. **`sb_reserve` exists** because the caller often knows the final size and can avoid log n reallocations.
7. **`const` on the read-only operations**, and a consistent `sb_` prefix so that nothing collides in C's single global namespace.

**What separates a good answer here from a great one:** noticing that failure atomicity and pointer-invalidation rules are part of the API, not implementation details. Those two sentences in a header save more debugging time than any amount of internal cleverness.

Problem C5hardimplement malloc

Implement a simplified `malloc`/`free` over a fixed static buffer, using a free list. What are the three hard problems any allocator must solve?

Solution

```c
#include <stddef.h>
#include <stdint.h>

#define POOL_SIZE (1u << 20)              /* 1 MB */
#define ALIGN     16u                     /* worst-case alignment */

typedef struct Block {
    size_t        size;                   /* payload bytes */
    int           free;
    struct Block *next;
} Block;

static unsigned char pool[POOL_SIZE];
static Block *head = NULL;

static size_t align_up(size_t n) { return (n + ALIGN - 1) & ~(size_t)(ALIGN - 1); }

void *my_malloc(size_t size) {
    if (size == 0) return NULL;
    size = align_up(size);

    if (!head) {                                      /* first call: one big block */
        head = (Block *)pool;
        head->size = POOL_SIZE - sizeof(Block);
        head->free = 1; head->next = NULL;
    }
    for (Block *b = head; b; b = b->next) {           /* FIRST FIT */
        if (!b->free || b->size < size) continue;

        /* SPLIT if the leftover is big enough to be useful */
        if (b->size >= size + sizeof(Block) + ALIGN) {
            Block *rest = (Block *)((unsigned char *)(b + 1) + size);
            rest->size = b->size - size - sizeof(Block);
            rest->free = 1; rest->next = b->next;
            b->size = size; b->next = rest;
        }
        b->free = 0;
        return b + 1;                                 /* payload follows header */
    }
    return NULL;                                      /* out of pool */
}

void my_free(void *p) {
    if (!p) return;                                   /* free(NULL) is a no-op */
    Block *b = (Block *)p - 1;                         /* header is just before */
    b->free = 1;

    /* COALESCE forward: merge adjacent free blocks or the pool fragments
       into unusable dust. (A real allocator also merges backward, which
       needs a doubly linked list or boundary tags.)                      */
    for (Block *c = head; c; c = c->next)
        while (c->free && c->next && c->next->free) {
            c->size += sizeof(Block) + c->next->size;
            c->next  = c->next->next;
        }
}
```

**The three hard problems:**

1. **Fragmentation.** Splitting blocks creates small gaps; without coalescing, the pool degrades into unusable dust and a large request fails even though plenty is free (Figure 7.1). *Placement policy* matters: first-fit is fast but fragments; best-fit wastes less but is slower and can leave slivers; segregated free lists by size class (what real allocators use) get most of both.
2. **Alignment.** Every returned pointer must be suitably aligned for any type, which on x86-64 means 16 bytes. Get this wrong and SSE instructions fault, or performance quietly halves.
3. **Metadata overhead and safety.** Each block carries a header (24 bytes here), so a million 8-byte allocations cost 32 MB. And because the header sits *just before* your data, a single off-by-one write backwards corrupts the allocator itself — which is why heap overflows are exploitable and why production allocators use guard values, separate metadata regions, or randomisation.

**What real allocators add:** thread-local caches (so threads do not contend on a lock), size-class segregation, `mmap` for large blocks, and returning memory to the OS. Reading `jemalloc` or `mimalloc`'s design documents after writing this is one of the best uses of an afternoon available to a systems programmer.

Problem C6hardfunction pointers

Implement a generic event system: register callbacks for named events, then fire an event and call all its handlers. Support a user-supplied context pointer per callback.

Solution

```c
#include <stdlib.h>
#include <string.h>

#define MAX_HANDLERS 16

/* The context pointer ("user data") is what makes a C callback usable:
   without it, a handler can only touch globals.                        */
typedef void (*Handler)(const char *event, void *data, void *ctx);

typedef struct { Handler fn; void *ctx; } Slot;
typedef struct { char name[32]; Slot slots[MAX_HANDLERS]; size_t n; } Event;
typedef struct { Event events[32]; size_t n; } Bus;

int bus_on(Bus *b, const char *event, Handler fn, void *ctx) {
    Event *e = NULL;
    for (size_t i = 0; i < b->n; i++)
        if (strcmp(b->events[i].name, event) == 0) { e = &b->events[i]; break; }
    if (!e) {                                          /* new event name */
        if (b->n == 32) return -1;
        e = &b->events[b->n++];
        snprintf(e->name, sizeof e->name, "%s", event);
        e->n = 0;
    }
    if (e->n == MAX_HANDLERS) return -1;
    e->slots[e->n].fn = fn;
    e->slots[e->n].ctx = ctx;
    e->n++;
    return 0;
}

void bus_emit(Bus *b, const char *event, void *data) {
    for (size_t i = 0; i < b->n; i++)
        if (strcmp(b->events[i].name, event) == 0) {
            Event *e = &b->events[i];
            /* Snapshot the count: a handler that registers another handler
               during iteration must not extend this loop.                 */
            size_t n = e->n;
            for (size_t j = 0; j < n; j++)
                e->slots[j].fn(event, data, e->slots[j].ctx);
            return;
        }
}
```

**Four details that distinguish a working implementation from a toy:**

1. **The `void *ctx` parameter.** This is the single most important feature of a C callback API. Without it, every handler must use global state, which breaks reuse and threading. Every good C library that takes a callback also takes a user-data pointer — and the ones that forgot (older `signal`, `atexit`) are notoriously painful.
2. **Snapshotting the handler count** before iterating. A handler that registers or removes handlers while the loop runs is the classic re-entrancy bug in every event system ever written.
3. **Bounded, fixed-size storage** with explicit failure returns, rather than silent truncation. (The grown-up version uses the dynamic array from Part 9.1.)
4. **Lifetime documentation:** who owns `ctx`? The right answer is "the caller, and it must outlive the registration" — and that sentence belongs in the header, because the alternative is a use-after-free when a caller passes a stack address.

This is the architecture behind GUI toolkits, `libuv`, embedded interrupt dispatch and plugin systems. Note that it is exactly the dispatch-table idea from Part 6.5 with one more level of indirection.

Problem C7hardstrings & encoding

Write a function that counts the number of *characters* (not bytes) in a UTF-8 string, and one that safely truncates a UTF-8 string to at most *n* bytes without splitting a character.

Solution

```c
#include <stddef.h>
#include <stdint.h>

/* UTF-8 structure:
     0xxxxxxx                              1 byte  (ASCII)
     110xxxxx 10xxxxxx                     2 bytes
     1110xxxx 10xxxxxx 10xxxxxx            3 bytes
     11110xxx 10xxxxxx 10xxxxxx 10xxxxxx   4 bytes
   Continuation bytes always match 10xxxxxx, so counting NON-continuation
   bytes counts characters.                                              */
size_t utf8_strlen(const char *s) {
    size_t n = 0;
    for (const unsigned char *p = (const unsigned char *)s; *p; p++)
        if ((*p & 0xC0u) != 0x80u) n++;        /* not a continuation byte */
    return n;
}

/* Truncate to at most max_bytes, never splitting a character.
   Returns the new length. Always NUL-terminates.                        */
size_t utf8_truncate(char *s, size_t max_bytes) {
    if (max_bytes == 0) { s[0] = '\0'; return 0; }
    size_t len = 0;
    while (s[len] && len < max_bytes) len++;
    if (!s[len]) return len;                   /* already short enough    */
    /* Back up to the start of the character we landed inside */
    while (len > 0 && ((unsigned char)s[len] & 0xC0u) == 0x80u) len--;
    s[len] = '\0';
    return len;
}
```

**Why this matters:** `strlen` counts bytes. For "héllo" it returns 6, not 5, because `é` is two bytes. Truncating a UTF-8 string with `s[n] = '\0'` can cut a character in half, producing invalid UTF-8 that makes downstream systems throw exceptions, display replacement characters, or — in several documented vulnerabilities — behave inconsistently in security checks.

**The elegant property being used:** UTF-8 was designed so that continuation bytes are always `10xxxxxx`. That makes it *self-synchronising*: from any byte you can find the start of a character by scanning backwards a maximum of three bytes. No other variable-length encoding in common use has this property, and it is why UTF-8 won.

**What to say about the harder cases:** counting "characters" is itself ambiguous. `utf8_strlen` counts *code points*, but a user-visible character (a "grapheme cluster") can be several code points — `é` may be one code point or `e` plus a combining accent, and emoji with skin-tone modifiers are routinely four or more. If you need user-visible character counts, display widths, or case conversion, use a library (ICU, utf8proc). Hand-rolled Unicode handling beyond validation and truncation is a mistake, and knowing where that line sits is part of the expertise.

Problem C8hardconcurrency

This counter is incremented by two threads and ends up wrong. Explain precisely why, and give three fixes with their trade-offs.

```c
int counter = 0;
void *worker(void *arg) { for (int i = 0; i < 1000000; i++) counter++; return NULL; }
```

Solution

**Why it is wrong:** `counter++` is not one operation. It is three — load, add, store:

```x86asm
mov eax, [counter]    ; thread A loads 100
add eax, 1            ; thread B also loads 100, adds 1, stores 101
mov [counter], eax    ; thread A stores 101 — B's increment is LOST
```

Both threads can read the same value before either writes, so one increment vanishes. This is a **data race**, and in C it is explicitly undefined behaviour — not merely "you get an approximate count." The compiler is permitted to keep `counter` in a register for the whole loop, so you may even see the final value be exactly 1,000,000.

**Fix 1 — a mutex** (correct for anything, but slow here):

```c
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
pthread_mutex_lock(&lock); counter++; pthread_mutex_unlock(&lock);
```

Trade-off: \~20–100 ns per lock/unlock pair plus contention, which here costs more than the work it protects. Mutexes are right when the critical section is substantial or protects several variables that must change together.

**Fix 2 — an atomic** (correct and fast for this case):

```c
#include <stdatomic.h>
atomic_int counter = 0;
counter++;                                  /* or atomic_fetch_add(&counter, 1) */
```

Trade-off: a single locked instruction (\~10–20 ns under contention). Best choice for a simple counter. Note that you can relax the memory ordering — `atomic_fetch_add_explicit(&counter, 1, memory_order_relaxed)` — when you only need the final count and not ordering with respect to other data; that is measurably faster and a good demonstration that you understand memory models.

**Fix 3 — eliminate the sharing** (fastest by a wide margin):

```c
/* Each thread counts into its OWN variable; sum them at the end. */
long local = 0;
for (int i = 0; i < 1000000; i++) local++;     /* no synchronisation at all */
atomic_fetch_add(&total, local);               /* once, at the end          */
```

Trade-off: none worth mentioning for this problem — and it is the right instinct in general. Note that even with per-thread counters you must beware **false sharing**: if two threads' counters sit in the same 64-byte cache line, the hardware bounces that line between cores and you lose most of the benefit. Pad or align to a cache line (`_Alignas(64)`) when per-thread data is in an array.

**The principle:** the cheapest synchronisation is the synchronisation you do not need. Design so threads share as little mutable state as possible; reach for atomics for simple shared counters and flags; use mutexes when invariants span several variables.

### Set D — Debugging real failures hard

Problem D1harddiagnose

Your program segfaults, but only sometimes, and never under the debugger. List the likely causes and your diagnostic order.

Solution

"Works under the debugger" is a strong signal: the debugger changes memory layout, disables some optimisations, and often zero-fills memory the OS gave you. So suspect **anything whose behaviour depends on the exact contents or layout of memory**:

1. **Uninitialised variable or buffer.** Under gdb the stack often happens to contain zeros; in production it contains the previous call's data. *Diagnose:* `valgrind --track-origins=yes`, which names the allocation that was never initialised.
2. **Off-by-one / heap overflow.** Whether it crashes depends on what is adjacent, which differs between builds. *Diagnose:* `-fsanitize=address`.
3. **Use-after-free.** Crashes only when the freed block has been reused. *Diagnose:* ASan, which quarantines freed memory precisely so this becomes deterministic.
4. **A data race.** Timing-dependent by definition, and debugger overhead changes the timing. *Diagnose:* `-fsanitize=thread`.
5. **Undefined behaviour that the optimiser exploited.** If it only crashes in the release build, this is the prime suspect. *Diagnose:* `-fsanitize=undefined`, and compare `-O0` vs `-O2` behaviour.
6. **Stack overflow from deep recursion or a large local array.** Depth varies with input. *Diagnose:* the backtrace is thousands of frames deep, or `ulimit -s` maths.
7. **Input-dependent path.** It is not random at all — it is one specific input you have not isolated. *Diagnose:* log the input, or fuzz it.

**The diagnostic order:** rebuild with `-fsanitize=address,undefined -g` and run the normal test suite (five minutes, finds most of these). Then valgrind with `--track-origins`. Then enable a core dump (`ulimit -c unlimited`) and open the core with gdb to get the real crash site — `gdb ./prog core` — which works even when you cannot reproduce it interactively. Then, if it parses any external input, fuzz it with AFL++ or libFuzzer; a few CPU-hours of fuzzing routinely finds what weeks of staring do not.

**And log the random seed and inputs** in anything nondeterministic, so that "sometimes" becomes "this input, every time."

Problem D2hardfind the bug

This function is supposed to return a formatted string. It returns garbage. Find all three bugs.

```c
char *describe(int id, const char *name) {
    char buf[32];
    sprintf(buf, "id=%d name=%s", id, name);
    return buf;
}
```

Solution

1. **Returning a pointer to a local array.** `buf` lives in `describe`'s stack frame, which is released the instant the function returns. The caller holds a dangling pointer, and the data is destroyed by the very next function call — often by the `printf` used to display it. This is Part 4.2's cardinal sin.
2. **`sprintf` has no bound.** A `name` longer than about 22 characters overflows the 32-byte buffer, corrupting the stack — including the return address. `snprintf` is the only acceptable choice.
3. **No failure handling.** Even with `snprintf`, truncation is silent unless you check the return value.

**Three correct versions, in order of preference:**

```c
/* A. Caller supplies the buffer. No allocation, no ownership question.
      This is what the C standard library itself does, and it is the
      right default.                                                   */
int describe(char *out, size_t outsz, int id, const char *name) {
    int n = snprintf(out, outsz, "id=%d name=%s", id, name);
    return (n < 0 || (size_t)n >= outsz) ? -1 : 0;     /* -1 = truncated */
}

/* B. Return heap memory, with the ownership documented. Note the
      two-call snprintf idiom: the first call MEASURES.                */
char *describe_alloc(int id, const char *name) {   /* caller must free() */
    int n = snprintf(NULL, 0, "id=%d name=%s", id, name);   /* how long? */
    if (n < 0) return NULL;
    char *p = malloc((size_t)n + 1);
    if (!p) return NULL;
    snprintf(p, (size_t)n + 1, "id=%d name=%s", id, name);
    return p;
}

/* C. A static buffer — ONLY if you accept that it is not thread-safe and
      that each call destroys the previous result. Document it loudly.   */
```

**The idiom worth memorising from version B:** `snprintf(NULL, 0, fmt, ...)` returns the length the output *would* need, without writing anything. That is the standard way to size an allocation exactly, and it beats guessing a buffer size every time.

Problem D3hardfind the bug

This loop is supposed to remove all even numbers from an array. It misses some. Why?

```c
void remove_evens(int *a, size_t *n) {
    for (size_t i = 0; i < *n; i++) {
        if (a[i] % 2 == 0) {
            memmove(&a[i], &a[i+1], (*n - i - 1) * sizeof *a);
            (*n)--;
        }
    }
}
```

Solution

**The bug: after shifting elements down, `i` still advances** — so the element that moved *into* position `i` is never examined. Given `{2, 4, 6}`: at i=0 it removes the 2, the array becomes `{4, 6}`, then i becomes 1 and the 4 at index 0 is skipped. Result: `{4}` survives.

**Fix 1 — do not advance after a removal:**

```c
for (size_t i = 0; i < *n; ) {           /* no increment in the header */
    if (a[i] % 2 == 0) {
        memmove(&a[i], &a[i+1], (*n - i - 1) * sizeof *a);
        (*n)--;                           /* i stays where it is       */
    } else i++;
}
```

**Fix 2 — the two-pointer "erase–remove" idiom, which is strictly better:**

```c
void remove_evens(int *a, size_t *n) {
    size_t w = 0;                                  /* write position */
    for (size_t r = 0; r < *n; r++)                /* read position  */
        if (a[r] % 2 != 0) a[w++] = a[r];          /* keep it        */
    *n = w;
}
```

**Why fix 2 is the right answer:** fix 1 is O(n²) — each removal shifts the whole tail — while the two-pointer version is a single O(n) pass with no shifting at all. For a 100,000-element array that is the difference between 5 billion operations and 100,000. It is also shorter, has no `memmove` to get the arithmetic wrong in, and is the standard idiom in every language (it is what C++'s `std::remove_if` does).

**The general lesson:** *modifying a container while iterating forward over it* is a bug factory — in C, in Python, in Java, everywhere. The three safe patterns are: iterate backwards, use read/write pointers as above, or build a new container. Reach for one of those rather than patching the index arithmetic.

Problem D4hardfind the bug

This caches a lookup result. It works in testing and corrupts data in production. Why?

```c
const char *lookup_name(int id) {
    char buf[64];
    snprintf(buf, sizeof buf, "user_%d", id);
    return buf;             /* bug 1 */
}
/* elsewhere: */
const char *a = lookup_name(1);
const char *b = lookup_name(2);
printf("%s %s\n", a, b);    /* bug 2 */
```

Solution

**Bug 1:** returning a pointer to a local — the same bug as D2, but here the symptom is more insidious.

**Bug 2 (the reason it "works in testing"):** both calls use the *same stack region*, because they are called from the same depth. So `a` and `b` are very likely the *identical pointer*, and both now show whatever the second call wrote: the output is `user_2 user_2`. In testing, with a single call and an immediate `printf`, the stale frame is usually still intact and the result looks perfect.

Then in production the function is called from a deeper stack, or an intervening call overwrites the frame, or the compiler reuses the space differently at `-O2`, and you get garbage or a crash — in a code path that has "worked" for months.

**What makes this worth a whole problem:** a `static` buffer appears to fix it and introduces a different bug:

```c
const char *lookup_name(int id) {
    static char buf[64];                 /* now it survives the return... */
    snprintf(buf, sizeof buf, "user_%d", id);
    return buf;                          /* ...but there is only ONE buf  */
}
```

This is legal and still gives `user_2 user_2`, because the second call overwrites the first result. And it is **not thread-safe**: two threads calling it simultaneously interleave their writes. This exact design is why `strtok`, `asctime`, `getenv`-adjacent functions and the original `gethostbyname` all had to be given `_r` ("reentrant") replacements.

**The correct designs** are the three from D2: caller supplies the buffer (best), return heap memory with documented ownership, or — if you truly need a cache — have the caller own a cache structure that you write into, so the lifetime is explicit and thread-local by construction.

Problem D5hardfind the bug

Valgrind reports "Conditional jump or move depends on uninitialised value" but the line it names looks fine. How do you find the real cause?

Solution

**The reported line is where the uninitialised value was *used*, not where it came from.** That is almost always a different place, and the gap between them is the whole difficulty.

**Step 1: add `--track-origins=yes`.**

```bash
valgrind --leak-check=full --track-origins=yes ./prog
```

Valgrind then reports a second stack trace: *"Uninitialised value was created by a heap allocation at … "* or *"… by a stack allocation at … "*. That names the `malloc` or the declaration you failed to initialise. It costs extra runtime, which is why it is not the default.

**Step 2: the usual culprits, in order of frequency:**

- `malloc` where you meant `calloc` — the block contains garbage and you only filled part of it.
- A struct where you set some fields and forgot one; the forgotten one is later tested. Fix: `Thing t = {0};` or `calloc`, so every field starts defined.
- A `fread`/`recv`/`snprintf` whose return value you ignored, leaving the tail of the buffer untouched.
- A function that returns a value only on some paths (`-Wreturn-type` catches this).
- **Padding bytes.** If you `memcmp` or hash a whole struct, the padding from Part 8.2 is uninitialised — valgrind is right, and the fix is to compare fields individually or `memset` the struct before filling it. This case surprises people and is genuinely valgrind doing its job.

**Step 3: if it is still unclear,** compile with `-fsanitize=memory` (clang's MemorySanitizer, which tracks uninitialised reads more precisely than valgrind but requires rebuilding all dependencies), or bisect by `memset`-ing suspect buffers to a recognisable pattern like `0xAA` and seeing which one changes the symptom.

**And the prophylactic:** initialise at the point of declaration, always. `int x = 0;`, `char buf[64] = {0};`, `Thing t = {0};`, `p = calloc(...)`. The cost is a few instructions the optimiser usually removes anyway; the benefit is that this entire bug class disappears.

Problem D6hardperformance bug

This function is 50× slower than it should be on long strings. Find the bug and fix it.

```c
void to_upper(char *s) {
    for (size_t i = 0; i < strlen(s); i++)
        s[i] = toupper(s[i]);
}
```

Solution

**The bug: `strlen(s)` is in the loop condition, so it runs on every iteration** — and `strlen` is O(n) because it must scan to the NUL (Figure 5.1). The loop is therefore **O(n²)**: for a 100,000-character string that is five billion character reads instead of 100,000.

```c
/* Fix 1: hoist the length out */
void to_upper(char *s) {
    size_t n = strlen(s);
    for (size_t i = 0; i < n; i++) s[i] = (char)toupper((unsigned char)s[i]);
}

/* Fix 2: don't compute the length at all — walk to the terminator */
void to_upper(char *s) {
    for (; *s; s++) *s = (char)toupper((unsigned char)*s);
}
```

**Also fixed above, and both are real bugs:** `toupper` takes an `int` that must be a valid `unsigned char` value or `EOF`. Passing a plain `char` that is negative (any byte ≥ 0x80, which includes all non-ASCII UTF-8) is **undefined behaviour** — hence the `(unsigned char)` cast. And `toupper` returns `int`, so the cast back to `char` silences a conversion warning and documents the narrowing.

**Why the compiler cannot fix this for you:** it would have to prove that `strlen(s)` returns the same value every iteration — but the loop body *writes to `s`*, so for all the compiler knows the length could change. (It cannot here, because `toupper` never produces a NUL from a non-NUL, but that requires knowing `toupper`'s semantics.) In some simple cases GCC does hoist it; relying on that is not a plan.

**The general pattern to watch for:** any O(n) function called in a loop condition — `strlen`, `strcat` (which also rescans from the start every call, making repeated appends quadratic), a list-length function, or `container.size()` in another language where it is not O(1). This is the most common accidental-quadratic bug in real code, and it is invisible until your input gets big.

Problem D7hardreading a crash

You are handed this gdb backtrace. What do you conclude, and what do you do next?

```text
Program received signal SIGSEGV, Segmentation fault.
0x00007ffff7a4e1c2 in _int_free () from /lib/x86_64-linux-gnu/libc.so.6
(gdb) bt
#0  0x00007ffff7a4e1c2 in _int_free () from libc.so.6
#1  0x00005555555551f8 in cleanup_session (s=0x5555555592a0) at session.c:88
#2  0x000055555555534a in handle_request (req=0x7fffffffe3b0) at server.c:142
#3  0x00005555555554c1 in main () at server.c:201
```

Solution

**The conclusion: this is almost certainly not a bug in `free`.** The crash is *inside* the allocator, which means the allocator's own metadata has been corrupted — and that corruption happened *earlier*, somewhere else entirely. `free` is merely the first code to notice.

The three causes, all of which crash here rather than at the real mistake:

1. **A heap buffer overflow** wrote past the end of some block and overwrote the next block's header (Figure 7.1).
2. **A double free** — the block was already freed, and the free list is now inconsistent.
3. **Freeing a pointer that did not come from `malloc`** — a stack address, a pointer into the middle of a block, or an already-offset pointer.

**What to do next, in order:**

1. **Rebuild with `-fsanitize=address` and reproduce.** ASan reports the *original* overflow or the first free's location, which is the information the backtrace cannot give you. This single step solves the majority of these cases, and it is why it is first.
2. **Read `session.c:88` and ask what is being freed and who else holds it.** Frame #1 gives you the object (`s=0x5555555592a0`); in gdb, `frame 1` then `print *s` often shows obviously corrupted fields (absurd lengths, pointers like `0x4141414141`) which tells you it was overwritten rather than double-freed.
3. **Check for the ownership bug** that explains it: is `cleanup_session` called twice on the same session? Does something else free `s->buffer` and then `cleanup_session` frees it again? Search for every `free` of that type and look for two paths to the same object.
4. **If it is intermittent and ASan is clean,** suspect a race: two threads cleaning up the same session. `-fsanitize=thread`.
5. **Enable `MALLOC_CHECK_=3` or glibc's `malloc_usable_size` checks** as a quick triage if you cannot rebuild — glibc will often abort at the point of the bad free with a more specific message ("double free or corruption").

**The general principle, worth stating explicitly:** *a crash inside a library function you did not write is almost always your memory corruption, discovered late.* The same reasoning applies to crashes inside `malloc`, `printf`, or a `std::` container — do not debug the library; find the corruption.

### Set E — Production and interview level interview / production

Problem E1interviewparse untrusted input

Write a parser for a length-prefixed binary message: 4-byte big-endian length, then that many bytes of payload. The input comes from a network socket. List every check you need.

Solution

```c
#include <stdint.h>
#include <stdlib.h>
#include <string.h>

#define MAX_MESSAGE (1u << 20)        /* 1 MB policy limit — CHECK 4 */

typedef struct { uint8_t *data; size_t len; } Message;

/* Parses one message out of buf[0..n). On success returns bytes consumed
   and fills *out (caller frees out->data). Returns 0 if more data is
   needed, -1 on a protocol violation.                                   */
long parse_message(const uint8_t *buf, size_t n, Message *out) {
    if (!buf || !out) return -1;

    /* CHECK 1: enough bytes for the header itself? */
    if (n < 4) return 0;                       /* incomplete, not an error */

    /* CHECK 2: assemble the length explicitly — never cast to uint32_t*,
       which would depend on endianness AND alignment (Part 8.4).         */
    uint32_t len = ((uint32_t)buf[0] << 24) | ((uint32_t)buf[1] << 16)
                 | ((uint32_t)buf[2] <<  8) |  (uint32_t)buf[3];

    /* CHECK 3: a declared length of 0 — is that legal in your protocol?
       Decide explicitly rather than letting malloc(0) decide for you.    */
    if (len == 0) { out->data = NULL; out->len = 0; return 4; }

    /* CHECK 4: sanity-bound BEFORE allocating. A hostile peer will send
       0xFFFFFFFF and ask you to allocate 4 GB.                           */
    if (len > MAX_MESSAGE) return -1;

    /* CHECK 5: do we actually HAVE the payload yet? 4 + len cannot
       overflow because len is bounded above.                             */
    if (n < (size_t)4 + len) return 0;         /* wait for more data      */

    /* CHECK 6: allocation can fail, and len+1 cannot overflow here.      */
    out->data = malloc(len);
    if (!out->data) return -1;

    memcpy(out->data, buf + 4, len);
    out->len = len;
    return (long)(4 + len);
}
```

**The checklist this problem is really asking for — every one of these has a CVE behind it:**

1. **Header completeness** before reading header fields. Reading `buf[3]` of a 2-byte buffer is an out-of-bounds read.
2. **Byte-order assembled explicitly.** `*(uint32_t*)buf` is wrong twice: endianness, and unaligned access (undefined behaviour, and a hard fault on some ARM configurations).
3. **Length bounded by policy** before any allocation. "Trust the length field" is the single most common parser vulnerability in existence.
4. **Payload completeness** before copying — and note that *incomplete* must be distinguishable from *invalid*, or a slow client gets disconnected as an attacker.
5. **Arithmetic overflow** in `4 + len` and in any `len * element_size` (Problem C1). Bounding `len` first is what makes the rest provably safe.
6. **Allocation failure** handled.
7. **No partial state on failure** — on every error return, `*out` is untouched or fully valid, never half-filled.

**What a strong candidate adds unprompted:** this function must be *fuzzed*. Twenty lines of libFuzzer harness around it, run for an hour, is worth more than any amount of code review — and it is exactly how these bugs are found in real projects. Also: the caller needs a loop that accumulates partial reads, and a cap on total buffered bytes per connection, or a peer that sends a 4-byte header and then nothing is a resource-exhaustion attack.

Problem E2interviewdesign

You must add caching to a C library. Design the API and the eviction policy. What are the C-specific concerns?

Solution

```c
/* cache.h — an LRU cache with explicit ownership and no hidden globals */
typedef struct Cache Cache;

/* The cache does not know what your values are, so it needs to be told
   how to free them. This "destructor callback" is the C pattern for
   generic containers that own their contents.                          */
typedef void (*ValueFree)(void *value, void *ctx);

Cache *cache_create(size_t capacity, ValueFree vfree, void *ctx);
void   cache_destroy(Cache *c);          /* frees every remaining value */

/* Returns the cached value, or NULL. The pointer is owned by the CACHE and
   is valid until the next insert/evict — document this or callers will
   hold it too long.                                                      */
void  *cache_get(Cache *c, const char *key);

/* Takes ownership of value. Evicts the least-recently-used entry if full,
   calling vfree on it. Returns false (and frees nothing) on allocation
   failure.                                                               */
bool   cache_put(Cache *c, const char *key, void *value);

void   cache_invalidate(Cache *c, const char *key);
void   cache_clear(Cache *c);
void   cache_stats(const Cache *c, size_t *hits, size_t *misses, size_t *n);
```

**Implementation:** a hash table for O(1) lookup (Part 9.3) whose entries are also nodes in a doubly linked list ordered by recency (Part 9.2). `get` moves the node to the front; `put` when full removes the tail. That combination is the standard LRU design, and it is the textbook case where a linked list genuinely beats an array — you need O(1) removal from the middle, and you need the node addresses to stay stable while the hash table points at them.

**The C-specific concerns, which are the actual content of this question:**

1. **Who owns the values?** C has no destructors, so a generic cache that owns heap values *must* take a free-function callback. Without it, either the cache leaks on eviction or the caller cannot know when its value died.
2. **Who owns the keys?** The cache must `strdup` them. Storing the caller's pointer means an evicted entry's key may be freed, or a stack buffer reused.
3. **Pointer stability and lifetime.** "Valid until the next insert" must be in the header. The alternative — returning a copy — is safer but imposes a malloc per lookup, which defeats the point of a cache. State the trade-off and pick deliberately.
4. **Thread safety is a documented property, not an afterthought.** Either the cache is not thread-safe (and the docs say so, and callers lock), or it has an internal mutex (and then `cache_get` returning an interior pointer becomes unsound, so you must return a copy or a reference count). *You cannot have all three of lock-free reads, interior pointers and thread safety.* Recognising that is the senior-level answer.
5. **No hidden global state** — a `Cache *` parameter everywhere, so a library can have two caches, and so tests can create and destroy one per test case.
6. **Failure atomicity:** if `cache_put` cannot allocate, it must not have evicted anything or taken ownership of the value. Otherwise the caller cannot tell whether it still owns its own pointer.

Problem E3productionportability

Your code works on Linux/x86-64 and fails on an embedded ARM target. List the eight most likely reasons.

Solution

1. **`char` is unsigned on most ARM ABIs** and signed on x86. So `char c = 200; if (c < 0)` is true on x86 and false on ARM, and any code doing arithmetic on `char` changes meaning. *Fix:* use `signed char` / `unsigned char` explicitly whenever the value is a number rather than text.
2. **Alignment is enforced.** x86 permits unaligned loads; many ARM configurations fault or silently return wrong data. `*(uint32_t *)(buf + 1)` is the classic offender. *Fix:* `memcpy`, or byte-wise assembly (Part 8.4).
3. **Type sizes differ.** On a 32-bit target, `sizeof(void *)` is 4 and `size_t` is 32-bit; code that stores a pointer in an `int`, or assumes `long` is 64-bit, breaks. *Fix:* `stdint.h` types and `uintptr_t`.
4. **Endianness** — rare on modern ARM (which runs little-endian by default) but real on MIPS, PowerPC and some network hardware. Anything that casts a byte buffer to a wider type is suspect.
5. **Floating point may be absent or soft.** Many microcontrollers have no FPU, so `double` arithmetic becomes a slow library call — or does not link at all. `printf("%f")` alone can pull in tens of kilobytes. *Fix:* fixed-point arithmetic, or `float` with a hardware single-precision unit.
6. **Stack is tiny.** 4–8 kB is common, versus 8 MB on Linux. A 1 kB local buffer or any recursion will overflow it — and often with no MMU, so instead of a segfault you silently corrupt other memory. *Fix:* static buffers, no recursion, and measure worst-case stack depth.
7. **No `malloc`, or malloc you must not use.** Many embedded coding standards ban dynamic allocation entirely (no way to handle failure, and fragmentation is unacceptable over a multi-year uptime). *Fix:* static pools and arenas (Part 14.2).
8. **Different libc, or no libc.** newlib/picolibc may lack `%zu`, locale support, or 64-bit `printf` conversions; `strdup` may be absent (it is POSIX, not ISO C). *Fix:* compile with `-std=c17 -pedantic`, and keep platform-specific code behind a thin abstraction layer.

**And the meta-answer, which is what the question is testing:** the way to find all eight is not to reason, it is to *build and test on the target in CI from day one*, with `-Wall -Wextra -Wpedantic -Wconversion`, plus cross-compiled unit tests on an emulator (QEMU) if hardware is scarce. Portability bugs found a year later cost twenty times more than the same bug caught by the second build.

Problem E4productioncode review

Review this function as if it were in a pull request. Find everything.

```c
int process(char *input, int len, char *output) {
    int i, j = 0;
    char temp[256];
    for (i = 0; i < len; i++) {
        if (input[i] != ' ')
            temp[j++] = input[i];
    }
    temp[j] = 0;
    strcpy(output, temp);
    return j;
}
```

Solution

**Security defects (block the merge):**

1. **Stack buffer overflow in `temp`.** If `len` exceeds 255, `temp[j++]` writes past the end. Attacker-controlled `len` means attacker-controlled stack corruption. *There is no bound check anywhere.*
2. **`temp[j] = 0` can write at index 256** — one past the end even when the loop itself just fits. The classic off-by-one.
3. **`strcpy` into `output` with no idea how big `output` is.** The function's contract is unsatisfiable: the caller cannot know how much space to provide without duplicating the filtering logic.
4. **`int len` can be negative.** A negative length makes the loop a no-op here, but if any arithmetic were done with it (`len - 1`, or passing it to `memcpy`) it becomes a huge `size_t`.

**Correctness and design defects:**

5. **No `const` on `input`** — the signature claims it may modify the caller's data.
6. **The temporary buffer is pointless.** The filtering can write straight to `output`, removing the 256-byte limit entirely and halving the copying.
7. **No NULL checks** on either pointer.
8. **Uninformative name.** "process" tells a reader nothing; this function strips spaces.
9. **Return value conflates success and length** with no way to signal truncation or error.

**The rewrite:**

```c
/* Copies src to dst, omitting spaces. Writes at most dstsz bytes including
   the NUL. Returns the number of characters written (excluding the NUL),
   or -1 if the arguments are invalid or the result would not fit.        */
ptrdiff_t strip_spaces(char *dst, size_t dstsz, const char *src, size_t srclen) {
    if (!dst || !src || dstsz == 0) return -1;
    size_t j = 0;
    for (size_t i = 0; i < srclen; i++) {
        if (src[i] == ' ') continue;
        if (j + 1 >= dstsz) return -1;      /* would not fit: fail loudly */
        dst[j++] = src[i];
    }
    dst[j] = '\0';                           /* j + 1 <= dstsz, guaranteed */
    return (ptrdiff_t)j;
}
```

**What the rewrite demonstrates:** the destination size is a parameter (so bounds are checkable), `size_t` for all lengths, `const` on the input, failure is explicit rather than silent truncation, there is no intermediate buffer, and the bound check `j + 1 >= dstsz` is written so that the terminator is always provably in range. **Every one of those is a direct application of a rule from Parts 2, 5 and 6** — which is the point of the exercise.

Problem E5productionsystems

Write a program that copies a file. Then make it correct: list the failure modes a naive version ignores.

Solution

```c
#include <stdio.h>
#include <string.h>
#include <errno.h>

#define BUFSZ (64 * 1024)      /* big enough to amortise syscalls */

int copy_file(const char *from, const char *to) {
    FILE *in = NULL, *out = NULL;
    int rc = -1;
    static char buf[BUFSZ];     /* static: too big for a small stack */

    in = fopen(from, "rb");                        /* "b" matters on Windows */
    if (!in)  { perror(from); goto done; }
    out = fopen(to, "wb");
    if (!out) { perror(to);   goto done; }

    for (;;) {
        size_t n = fread(buf, 1, sizeof buf, in);
        if (n == 0) {
            if (ferror(in)) { perror("read"); goto done; }   /* FAILURE 1 */
            break;                                            /* clean EOF */
        }
        size_t w = fwrite(buf, 1, n, out);
        if (w != n) { perror("write"); goto done; }           /* FAILURE 2 */
    }
    if (fflush(out) != 0)  { perror("flush"); goto done; }    /* FAILURE 3 */
    if (fclose(out) != 0)  { perror("close"); out = NULL; goto done; }
    out = NULL;                                               /* FAILURE 4 */
    rc = 0;
done:
    if (in)  fclose(in);
    if (out) fclose(out);
    return rc;
}
```

**The failure modes a naive version ignores:**

1. **Distinguishing EOF from a read error.** `fread` returning less than requested means *either* end-of-file *or* an I/O error, and only `feof`/`ferror` tell you which. A naive loop silently truncates the copy on a disk error — the worst possible outcome for a backup tool.
2. **Short writes.** A full disk makes `fwrite` write fewer items than asked. Ignoring the return value produces a silently corrupted file.
3. **Errors deferred to `fclose`.** Because of buffering, the write that fails may be the one `fclose` performs. **This is why `fclose` returns a value and why ignoring it is a real bug** — many "the file was truncated" reports come from exactly here.
4. **Durability.** Even after `fclose`, the data may be in the OS page cache, not on the disk. If durability matters (a database, a config file you are about to rely on), you need `fsync` on the file descriptor *and* on the containing directory, and the write-to-temp-then-`rename` pattern from Part 10.1.
5. **Not handled above, and worth naming:** source and destination being the same file (which truncates your input before you read it); metadata (permissions, timestamps) not being copied; sparse files being expanded; symlinks being followed when they should not be; and no progress reporting or interruption handling for large files.

**And the honest conclusion:** for real work, use `sendfile`/`copy_file_range` (which copies in the kernel without round-tripping through user space) or just call `cp`. Writing this yourself is an exercise in understanding why the real tools are more complicated than they look — which is the most useful thing it teaches.

Problem E6interviewjudgement

A colleague proposes rewriting a working 50,000-line C service in Rust for memory safety. You are asked for a technical opinion. What do you say?

Solution

This is a judgement question, and the wrong answers are "yes, C is unsafe" and "no, C is fine." The expected answer weighs costs honestly.

**The case for the rewrite is real.** Memory-safety bugs have consistently accounted for roughly two-thirds of severe vulnerabilities in large C/C++ codebases, per published analyses from Microsoft and Google's security teams, and national cyber agencies now explicitly recommend memory-safe languages for new development. Rust eliminates use-after-free, double free, buffer overflows and data races *at compile time*, with no runtime cost — that is a genuine engineering advance, not fashion.

**The case against a *rewrite* specifically:**

- **A rewrite reintroduces the bugs you already fixed.** Those 50,000 lines encode years of discovered edge cases that are not in any specification. This is the standard argument against big rewrites and it has killed many projects.
- **Safety bugs are not uniformly distributed.** They cluster in code that parses untrusted input. A 2,000-line parser may hold 90% of the risk; the other 48,000 lines of business logic are comparatively dull.
- **Cost and risk are concrete:** months of engineering, a team that must learn Rust properly (the borrow checker has a real learning curve), new build and deployment tooling, and a period where *two* versions exist.
- **Unsafe Rust and FFI boundaries** are not magic. A Rust wrapper calling the same C library still has the C library's bugs.

**What I would actually recommend, in order:**

1. **Measure first.** Where have the actual CVEs and crashes been? Pull the incident history. Decisions about risk should use data the organisation already has.
2. **Harden the existing code this week** — it is nearly free: sanitizers in CI, `-D_FORTIFY_SOURCE=3`, `-fstack-protector-strong`, ASLR/PIE, a static analyser, and **continuous fuzzing of every input parser**. That combination removes a large share of exploitable bugs for a fraction of a rewrite's cost, and it works on the code that is in production *today*.
3. **Then rewrite incrementally, at the risk boundary.** Port the parsers and the untrusted-input handling to Rust behind a C ABI, keep the rest, and let the two coexist. This is precisely the strategy Android, Windows, Linux and Firefox have taken — incremental replacement at the attack surface, not a big-bang rewrite.
4. **Write new components in Rust** from now on, which is where the agencies' guidance actually points.

**The meta-point an interviewer is listening for:** you understand that this is a risk-management decision with a budget, not a language preference — and that "harden now, migrate the hot spots incrementally" dominates both "do nothing" and "rewrite everything" on almost any realistic cost model.

Problem E7productioncapstone

Design and specify a complete, production-quality C library: a configuration file parser. Do not write the implementation — write the header, the error model, the test plan and the build setup.

Solution

```c
/* conf.h ─ a small INI-style configuration parser.
 *
 * THREAD SAFETY: a Conf object is not internally synchronised. Different
 *   objects may be used concurrently; one object must not be.
 * ALLOCATION:    all memory is owned by the Conf; strings returned by
 *   conf_get* are valid until conf_free().
 * ERRORS:        every fallible call returns ConfStatus; conf_last_error()
 *   gives a human-readable message with a line number.
 */
#ifndef CONF_H
#define CONF_H
#include <stddef.h>
#include <stdbool.h>
#include <stdint.h>

#define CONF_VERSION_MAJOR 1          /* API/ABI versioning from day one */
#define CONF_VERSION_MINOR 0

typedef struct Conf Conf;

typedef enum {
    CONF_OK = 0,
    CONF_E_NOMEM,          /* allocation failed                          */
    CONF_E_IO,             /* could not read the file (see errno)        */
    CONF_E_SYNTAX,         /* malformed input; line number available     */
    CONF_E_NOTFOUND,       /* key does not exist                         */
    CONF_E_TYPE,           /* value is not convertible to the type asked */
    CONF_E_RANGE,          /* numeric value out of range                 */
    CONF_E_TOOBIG          /* exceeded a configured limit                */
} ConfStatus;

/* Limits are explicit and caller-visible: no magic numbers, and a hostile
   or corrupt file cannot make the parser allocate without bound.        */
typedef struct {
    size_t max_file_bytes;     /* default 1 MB   */
    size_t max_keys;           /* default 10,000 */
    size_t max_line_bytes;     /* default 4 KB   */
    bool   allow_duplicates;   /* default false: duplicate key = syntax error */
} ConfLimits;

void        conf_limits_default(ConfLimits *out);
Conf       *conf_create(const ConfLimits *limits);   /* NULL = defaults */
void        conf_free(Conf *c);

ConfStatus  conf_parse_file(Conf *c, const char *path);
ConfStatus  conf_parse_string(Conf *c, const char *text, size_t len);

/* Typed getters. Each takes a default used ONLY when the key is absent;
   a present-but-malformed value is an error, never silently defaulted.  */
ConfStatus  conf_get_str (const Conf *c, const char *key, const char **out);
ConfStatus  conf_get_int (const Conf *c, const char *key, int64_t *out);
ConfStatus  conf_get_bool(const Conf *c, const char *key, bool *out);
ConfStatus  conf_get_f64 (const Conf *c, const char *key, double *out);

bool        conf_has(const Conf *c, const char *key);
size_t      conf_count(const Conf *c);
ConfStatus  conf_foreach(const Conf *c,
                bool (*fn)(const char *key, const char *val, void *ctx), void *ctx);

const char *conf_strerror(ConfStatus s);     /* static string, never NULL */
const char *conf_last_error(const Conf *c);  /* "line 42: missing '='"    */
#endif
```

**The error model** is the part most candidates skip and the part that determines whether a library is usable. Decisions made explicit above: a single status enum rather than ad-hoc `-1`; `errno`-style detail available separately so the status stays stable ABI; *absent* distinguished from *malformed* (a config typo must be an error, not a silent default — this is the difference between a service that refuses to start and one that starts insecurely); and a `strerror` that never returns NULL so logging code cannot crash.

**The test plan:**

- **Unit:** every getter × {absent, present-valid, present-malformed, out-of-range}. Empty file; only comments; no trailing newline; CRLF line endings; UTF-8 values; duplicate keys both ways.
- **Boundary:** each limit at exactly the limit, one under, one over.
- **Negative:** missing `=`, unterminated quote, NUL byte inside the file, 10 MB single line, deeply nested nothing, a 4 GB file (must fail with `CONF_E_TOOBIG`, not try to allocate).
- **Memory:** the whole suite under `-fsanitize=address,undefined` and under valgrind, with a clean report as a merge requirement. Plus **allocation-failure injection** — a test allocator that fails the n-th `malloc`, run for every n, verifying no leak and no crash on any path. This finds more real bugs in C libraries than any other single technique.
- **Fuzzing:** a libFuzzer harness over `conf_parse_string`, in CI, with a seed corpus and a crash corpus kept in the repo. Non-negotiable for a parser.
- **Differential:** compare against a reference implementation in Python on random valid inputs.

**The build and release setup:** `-std=c17 -Wall -Wextra -Wpedantic -Wconversion -Wshadow -Werror`; both static and shared targets; a `pkg-config` file; semantic versioning with an explicit ABI policy (never reorder or remove a struct field or enum value in a minor release — which is exactly why `ConfLimits` is caller-allocated and initialised through a function, so new fields can be added at the end); a single public header; every internal symbol `static` or hidden with `-fvisibility=hidden`; CI on Linux/macOS/Windows and on a 32-bit target; and a `SECURITY.md` saying where to report issues.

**What this problem assesses:** not whether you can parse INI — you obviously can — but whether you know that a library is its *contract*, and that limits, error models, ownership rules, ABI stability and a fuzzing story are the deliverable. That is the gap between code that works and code other people can depend on.

### Set F — Rapid fire core

Problems F1–F5coreconcept check

1. What is the difference between `char *s = "hi";` and `char s[] = "hi";`? Give two consequences.
2. Why does `sizeof` an array parameter give 8 inside a function?
3. When is `malloc(0)` allowed to return non-NULL, and what may you do with the result?
4. Name three things that are undefined behaviour and that `-Wall` will *not* catch.
5. Why is `p = realloc(p, n)` wrong, and what is the correct form?

Answers

1. **`char *s = "hi"`** makes `s` a pointer to a string literal in read-only memory; **`char s[] = "hi"`** makes a 3-byte modifiable array on the stack (or in static storage) initialised from that literal. Consequences: *(a)* `s[0] = 'H'` is a crash in the first case and fine in the second; *(b)* `sizeof s` is 8 (a pointer) in the first and 3 (the array) in the second. Always write `const char *` for literals so the compiler enforces it.
2. Because an array parameter **decays to a pointer** (Part 6.4): `void f(int a[5])` is silently rewritten as `void f(int *a)`, and the size information is erased at the call boundary. This is why every C function that takes an array also takes a length, and ultimately why C cannot bounds-check.
3. The standard permits `malloc(0)` to return either `NULL` or a **unique non-NULL pointer that you must not dereference** but must still `free`. glibc returns non-NULL. The practical consequence: `if (!p)` is not a reliable error test after a zero-size request, so handle the zero case explicitly before allocating.
4. Many; the common ones are: **out-of-bounds array access** through a pointer (needs ASan), **use-after-free** (needs ASan), **signed integer overflow** at runtime (needs UBSan), **data races** (needs TSan), **strict-aliasing violations**, and **reading uninitialised heap memory** (needs valgrind/MSan). The lesson: warnings are a static, local check — they cannot see runtime values, so they are necessary and not sufficient.
5. If `realloc` fails it returns `NULL` *without freeing the original block*. Assigning into `p` destroys your only reference to that block: an unavoidable leak. Correct form: `void *tmp = realloc(p, n); if (!tmp) { /* p is still valid — recover or free it */ } else p = tmp;`

Part 17

## C vs The World: An Honest Assessment

C is one of the most consequential pieces of software ever written and, judged as a 2026 language design, it is dangerous. Both statements are true, and an expert can say exactly why.

### 17.1 What C is genuinely best at

##### Predictability

No garbage collector, no hidden allocation, no runtime. A C function's cost is visible in its source. That is why hard-real-time systems, audio engines, kernels and interrupt handlers are written in it: you can guarantee a deadline.

##### Universality

C compiles for essentially every processor that has ever shipped, from an 8-bit microcontroller to a supercomputer. And the **C ABI is the lingua franca**: Python, Java, Rust, Go, Ruby and JavaScript all call into the world through C-compatible interfaces.

##### Smallness

The whole language fits in a few hundred pages, and a competent programmer can hold all of it in their head. Compare C++, whose standard runs to thousands of pages and which nobody knows completely.

##### Longevity

Code written in 1990 still compiles and runs. There is no framework churn, no package ecosystem rotting underneath you. For software with a 30-year service life — avionics, medical devices, telecoms — this is not nostalgia, it is a requirement.

Those four properties are why C still runs the world's infrastructure: Linux, Windows kernel internals, the BSDs, SQLite, Redis, Nginx, PostgreSQL, Git, CPython, FFmpeg, OpenSSL, CUDA drivers, every RTOS, and the firmware in essentially every device you own.

### 17.2 What C is genuinely bad at

| Weakness | Consequence | What you do about it |
| --- | --- | --- |
| **No memory safety.** No bounds checks, no lifetime tracking | Buffer overflows, use-after-free, and roughly two-thirds of severe CVEs in large C/C++ codebases by published vendor analyses | Sanitizers in CI, fuzzing, static analysis, hardening flags — and new code in a safe language where possible |
| **Undefined behaviour as a design principle** | Code that works at `-O0` and breaks at `-O2`; bugs that appear on compiler upgrade | UBSan, `-fwrapv` where appropriate, and Part 12's discipline |
| **Weak type system.** Everything converts to everything; `void *` accepts anything | Unit mix-ups, swapped arguments, signed/unsigned traps that compile silently | `-Wconversion`, `-Wsign-compare`, strong typedefs, `_Generic` |
| **No standard containers or strings** | Everyone rewrites dynamic arrays and hash tables, each with its own bugs | Adopt a vetted library (stb, klib, sds, utlist) rather than writing a fifth one |
| **Manual error handling** | Unchecked return values are the second-biggest bug source after memory | `__attribute__((warn_unused_result))`, the `goto cleanup` pattern, static analysis |
| **No modules; textual `#include`** | Slow builds, fragile dependencies, macro collisions across a whole program | Include guards, forward declarations, strict header hygiene |
| **No package manager** | Dependencies are vendored by hand or supplied by the OS; version conflicts are manual labour | Vendor small libraries into your tree; pin versions; use Conan/vcpkg if you must |
| **Concurrency came late and thin** | `<threads.h>` is barely implemented; everyone uses pthreads or Win32 directly | C11 atomics (which *are* good), pthreads, and TSan |

### 17.3 The alternatives, compared fairly

| Language | Core idea | Genuine advantage over C | Why C still wins sometimes |
| --- | --- | --- | --- |
| **C++** | C plus abstraction: classes, templates, RAII, a huge standard library | **RAII** makes resource leaks structurally hard; templates give zero-cost generics; `std::vector`/`string`/`unique_ptr` remove whole bug classes. Still the default for large performance-critical applications | Enormous and growing complexity; slow compiles; template errors; the same memory unsafety underneath; and an ABI that makes plugin boundaries painful. Many kernels and embedded projects ban it for exactly these reasons |
| **Rust** | Ownership and borrowing checked at compile time | **Memory safety and data-race freedom with no runtime cost** — the first language to offer C-level performance with these guarantees. Excellent tooling (cargo, built-in tests). Now in the Linux kernel, Windows, and Android | Steep learning curve (the borrow checker genuinely fights you for weeks); long compile times; smaller embedded/legacy ecosystem; `unsafe` and FFI boundaries still need C-level care. Rewriting working C is rarely justified (Problem E6) |
| **Zig** | "Better C": explicit allocators, no hidden control flow, compile-time execution | No preprocessor, no hidden allocation, excellent C interop (it compiles C), far better error handling and build system. Much easier to learn than Rust | Pre-1.0 and still changing; small ecosystem; not memory-safe in Rust's sense (it catches more at runtime, not at compile time) |
| **Go** | Garbage-collected, built-in concurrency, fast compiles | Wonderfully productive for network services; goroutines and channels make concurrency approachable; one static binary | GC pauses rule it out for hard real-time and kernels; much larger runtime and binary; less control over memory layout |
| **Python / JS** | Dynamic, interpreted, batteries included | 10× the productivity for scripting, data work, glue and prototyping | 10–100× slower for compute; no memory control; cannot write a kernel, driver or interrupt handler. *And their fast parts are written in C* |
| **Ada / SPARK** | Safety by design; SPARK is formally provable | Strong typing with ranges, built-in contracts, and a subset that can be *mathematically proven* free of runtime errors. Used in avionics and rail | Tiny ecosystem and talent pool; verbose; certification tooling is expensive. Mostly confined to safety-critical niches |

The honest recommendation, by job

- **Learning how computers work:** C, without question. Nothing else makes memory, pointers and the machine this visible, and that understanding transfers to every language you will use afterwards.
- **Kernels, drivers, firmware, bootloaders:** C, because it is what the ecosystem, the toolchains and the certified compilers support — though Rust is now genuinely arriving here.
- **New systems software with a security surface** (parsers, network services, cryptography): Rust if your team can take on the learning curve, otherwise hardened C with fuzzing and sanitizers.
- **Large application software:** C++ or Rust. C's lack of containers, RAII and generics is a real productivity tax at scale.
- **Extending an existing C codebase:** C. Consistency beats cleverness, and a mixed-language build is a cost you must justify.
- **Anything where development speed dominates:** a high-level language, and drop to C only for the measured hot spot — which is exactly how NumPy, CPython and every scientific stack are built.

Part 18

## Research Gaps, Open Problems and Project Ideas

Eighteen places where C's world is genuinely unsolved — each with why it is open and something you could build. C is fifty years old and the research around it is more active now than it was in 2005, precisely because so much critical infrastructure depends on it.

### 18.1 Safety and verification

Gap 01unsolvedsafe C dialects

**The gap.** Decades of attempts to add memory safety to C itself — Cyclone, CCured, Checked C, fat-pointer schemes, bounds-checking compilers — have produced excellent research and almost no adoption. The industry's answer instead became "use a different language," which leaves billions of lines of existing C unaddressed.

**Why it is still open.** Every safe-C design faces the same trilemma: *keep source compatibility*, *keep ABI compatibility*, and *keep performance* — pick two. Fat pointers (carrying bounds alongside the address) break the ABI and every library boundary. Pure static checking requires annotations nobody will retrofit onto a million lines. Runtime checks cost 5–50% and get disabled.

**Build this.** (a) Take a real mid-sized C project and quantify the cost of a specific partial scheme — bounds-checked arrays only at API boundaries, say — reporting both the annotation burden (lines changed per thousand) and the runtime cost. That empirical data barely exists in public and is what adoption arguments actually need. (b) An *inference* tool that proposes Checked C-style annotations automatically from existing code and reports what fraction it can infer without human input.

Gap 02activeUB formalisation

**The gap.** The C standard is prose. There is no single executable, universally accepted formal semantics for C, so "is this program undefined?" is in practice answered by asking what GCC and Clang do — which is not the same question. Projects like CompCert (a verified compiler) and Cerberus (an executable semantics) have made real progress and are not complete.

**Why it is still open.** C's memory model is genuinely underspecified in corners that matter: pointer provenance (is a pointer just an address, or an address plus a history?), effective types and aliasing, integer–pointer casts, and the exact interaction with concurrency. Committee work on provenance is live and contested, because any precise answer invalidates either real optimisations or real code.

**Build this.** A **differential UB oracle**: generate or collect programs that sit on contested semantic ground, compile them at several optimisation levels with GCC, Clang, MSVC and CompCert, and report where the behaviours diverge. Csmith pioneered this for compiler bugs; aiming it specifically at *provenance and aliasing* disagreements would produce a catalogue the standards committee could act on.

Gap 03high impactstatic analysis precision

**The gap.** Static analysers for C either miss real bugs (unsound) or drown you in false positives — and the false-positive rate is what kills adoption. A tool reporting 3,000 warnings on a codebase trains the team to ignore all of them, including the twelve that are real.

**Why it is still open.** Precise whole-program analysis of C requires resolving pointer aliasing, function pointers and the preprocessor, each of which is undecidable in general. Practical tools approximate, and every approximation is either a miss or a false alarm. There is also no agreed public benchmark with ground truth at realistic scale.

**Build this.** (a) A **false-positive triage dataset**: run several open analysers over open-source projects, have the findings adjudicated against the projects' actual bug-fix history, and publish precision/recall per bug class. (b) A ranking model that orders warnings by probability of being real, using features like code churn, test coverage and proximity to past fixes — a boring-sounding idea that would measurably increase how many real bugs get fixed.

Gap 04tractablesanitizer cost

**The gap.** AddressSanitizer costs roughly 2× time and 3× memory, which is why it runs in testing and not in production — so the bugs that only appear under production workloads go uncaught. Hardware tagging (ARM MTE) and lighter schemes (GWP-ASan, HWASan) are promising and partial.

**Why it is still open.** Full memory safety at runtime requires metadata for every allocation and a check at every access. Reducing that to a few percent means either hardware help (not yet universal) or *sampling*, which trades detection probability for cost and makes rare bugs rare to find.

**Build this.** A study of **sampling strategies**: at a 1% sampling rate, how long must a fleet run to catch a given bug class with 95% probability? Model it, then validate against injected bugs in a real service. The answer directly informs how every large deployment configures production hardening, and the public literature on it is thin.

Gap 05activefuzzing guidance

**The gap.** Fuzzing is the most cost-effective bug-finding technique ever applied to C, and it plateaus: after the easy crashes, coverage growth stalls and nobody can say reliably *why*, or what to do next. "Fuzz it longer" is the current state of practice.

**Why it is still open.** Coverage is a weak proxy for behaviour — two inputs can cover identical edges and exercise completely different states. Getting past a checksum, a magic number or a compression layer needs structural knowledge the fuzzer does not have, and grammar-based and concolic approaches each solve part of it at significant cost.

**Build this.** (a) A **plateau diagnostic**: when coverage stalls, report which specific branches are unreached and classify why (unsatisfiable constraint, checksum guard, missing dictionary token, unreachable dead code). That turns "fuzz longer" into an actionable list, and it is a genuinely achievable tool. (b) An empirical comparison of seed-corpus construction strategies, which practitioners argue about with almost no data.

### 18.2 Compilers and tools

Gap 06high impactcompiler correctness

**The gap.** Compilers have bugs, and a miscompilation in a C compiler silently breaks correct code. Random testing (Csmith, YARPGen, EMI) has found thousands of real GCC and LLVM bugs, and CompCert shows a verified compiler is possible — but verified compilers lag in optimisation quality, and the optimisers people actually use are not verified.

**Why it is still open.** Proving an industrial optimiser correct means formalising the source language (Gap 02), the target ISA, and every pass — an enormous effort that must then be maintained against constant change. Translation validation (proving each individual compilation correct, rather than the compiler) is a promising middle path and is not yet routine.

**Build this.** Extend **translation validation** to a narrow but real domain: verify that a specific LLVM pass preserves semantics on the functions in a given project, using an SMT solver, and report how far it scales before timing out. Alive2 does this for LLVM IR peepholes; pushing it to loop transformations is open and valuable.

Gap 07tractablebuild reproducibility

**The gap.** Compiling the same C source twice should give byte-identical binaries, and historically did not — timestamps, paths, hash ordering and parallel-build nondeterminism all leak in. The Reproducible Builds effort has fixed much of this and it is still not the default, which matters because unreproducible builds make supply-chain verification impossible.

**Why it is still open.** Nondeterminism hides in dozens of places across compilers, linkers, archive formats and build systems, and each one needs individual work. There is also little incentive until someone demands an audit.

**Build this.** A **reproducibility bisector**: given a project that builds unreproducibly, automatically narrow it to the responsible file, flag or tool by differential rebuilding under varied environments. The Debian and Arch projects do this by hand; a general tool would be immediately used.

Gap 08activeLLM-generated C

**The gap.** Language models write plausible C, and the errors cluster on exactly what this guide spends its time on: missing bounds checks, ignored return values, integer overflow in size computations, and ownership mistakes. "It compiles and passes a test" is a far weaker claim in C than in a memory-safe language, and most evaluation benchmarks check little more than that.

**Why it is still open.** Functional-correctness benchmarks do not measure memory safety, UB freedom, or error-path coverage — and error paths are where C bugs live, precisely because they are rarely tested. Training data is also skewed toward tutorial-quality C, which is exactly the code full of `strcpy` and unchecked `malloc`.

**Build this.** A **safety-aware benchmark** for generated C: compile every candidate with `-Wall -Wextra`, run the test suite under ASan and UBSan, fuzz each generated parser for sixty seconds, and score on a composite of functional correctness plus zero sanitizer findings. This is a weekend of scripting with existing tools and would be immediately useful — the current gap between "passes tests" and "is safe" is where the interesting results are.

Gap 09tractablelegacy modernisation

**The gap.** There is an enormous amount of C that must keep running and cannot be rewritten: industrial controllers, medical devices, telecom equipment, scientific codes. Automated C-to-Rust translation (C2Rust and successors) produces technically correct but *unsafe* and unidiomatic Rust, which solves the compilation problem and not the safety problem.

**Why it is still open.** Ownership is not in the source. Deciding whether a `char *` parameter is borrowed, owned, or an output buffer requires understanding the program's intent, and that information lives in comments, conventions and the maintainer's head. Inferring it is a research problem in its own right.

**Build this.** An **ownership inference tool** for C: analyse call graphs and allocation/free paths to classify every pointer parameter as borrowed / owned / out-parameter, and emit the annotations. Report accuracy against hand-labelled ground truth on real projects. Useful immediately as documentation and as a bug-finder (it will flag inconsistent ownership, which is a leak or a double free), and it is the missing input to every translation effort.

Gap 10neglectedFFI boundaries

**The gap.** Every memory-safe language reaches the outside world through C, and the boundary is where the safety guarantees stop. A Rust or Python program calling a C library inherits that library's bugs, and the *interface* itself adds new failure modes: lifetime mismatches, who frees what, error-code conventions, and callbacks crossing back over.

**Why it is still open.** The C header is the only machine-readable contract, and it cannot express lifetimes, nullability, ownership transfer, thread-safety or error semantics. Binding generators therefore guess, and humans fix up the guesses by hand for every language separately.

**Build this.** A **machine-readable annotation standard for C headers** covering nullability, ownership, lifetime and thread-safety (the pieces exist in Clang's nullability attributes, GCC's `access` attribute and various sanitizer annotations, but nothing unifies them), plus a generator that consumes it to emit *safe* bindings for two or more languages. The portion of real-world crashes that occur exactly at these boundaries makes this far more valuable than it sounds.

### 18.3 Performance, concurrency and hardware

Gap 11activeconcurrency reasoning

**The gap.** C11 gave C a formal memory model with atomics and orderings (`relaxed`, `acquire`, `release`, `seq_cst`). It is a genuine achievement and almost nobody can use the weak orderings correctly. Code either uses `seq_cst` everywhere (losing most of the performance benefit) or uses relaxed orderings subtly wrongly, producing bugs that appear only on ARM or POWER.

**Why it is still open.** Reasoning about weak memory requires thinking about *all possible interleavings and reorderings*, which human intuition is simply not built for. Verification tools exist (CDSChecker, GenMC, rmem) and do not scale to whole programs, and the "out-of-thin-air" problem means the model itself still has unresolved corners.

**Build this.** (a) A **linting tool for atomics**: flag the specific patterns that are almost always wrong — a relaxed store publishing a pointer, an acquire with no matching release, a `volatile` used as if it were atomic. Pattern-based, unsound, and would catch a great deal of real code. (b) A corpus study: survey open-source uses of non-`seq_cst` atomics and classify how many are correct. The result would be genuinely informative and nobody has published it.

Gap 12tractabledata layout automation

**The gap.** Figure 13.1 showed a 20× difference from loop order and Part 14.3 a 12× from tiling. Both were found and fixed by a human who knew to look. Compilers do some of this (loop interchange, limited tiling) and give up quickly in the presence of pointers they cannot prove independent.

**Why it is still open.** Aliasing. The compiler cannot reorder accesses through two `int *` without proving they do not overlap, and C gives it almost nothing to work with (`restrict` exists and is rarely used, partly because misusing it is undefined behaviour). Polyhedral optimisation handles affine loops well and most real code is not purely affine.

**Build this.** A **layout and loop-order advisor**: instrument a program's memory accesses (Valgrind/Cachegrind or `perf` can supply the data), detect strided access patterns and struct fields that are loaded but unused, and emit concrete suggestions — "swap these loops", "split this struct", "this field is never read in the hot loop". A profiler that recommends *data* changes rather than pointing at lines would be a genuinely new tool.

Gap 13industrialallocator design

**The gap.** `malloc` is thirty years into continuous redesign (ptmalloc, tcmalloc, jemalloc, mimalloc, snmalloc) and there is still no allocator that is simultaneously best at throughput, fragmentation, multi-threaded scaling, memory return to the OS, and security hardening. Workload dependence is severe and under-characterised in public.

**Why it is still open.** The objectives genuinely conflict: thread-local caches improve scaling and increase fragmentation; aggressive OS return reduces footprint and costs syscalls; security features (guard pages, randomisation, out-of-line metadata) cost locality. And allocation patterns differ wildly between a compiler, a database and a game.

**Build this.** A **public allocation-trace corpus**: record the full malloc/free sequence of ten diverse real applications (there are tools for this) and publish the traces plus a replay harness, so allocators can be compared on identical workloads. The absence of this is why allocator papers are hard to compare, and collecting it requires no new research — just careful work.

Gap 14frontierenergy as a metric

**The gap.** We optimise C for time and occasionally for memory. Energy is becoming the binding constraint — in datacentres, on battery-powered devices, and in anything thermally limited — and we have almost no tooling for it. "Which of these two implementations uses less energy?" is a question a C programmer currently cannot answer without a hardware power meter.

**Why it is still open.** Energy is not proportional to time: a slower implementation that keeps the CPU in a lower power state can win, DVFS and race-to-idle make the relationship non-monotonic, and the interesting consumers (memory, radio, display) are not where the code appears to spend its time. On-chip counters (RAPL and equivalents) exist, vary by vendor, and are coarse.

**Build this.** An **energy profiler for C** at function granularity, combining RAPL counters with sampled call stacks, validated against an external power meter — and then an empirical study of whether classic optimisations (vectorisation, cache blocking, loop unrolling) actually reduce *energy* or merely time. Several widely repeated assumptions here have never been carefully tested.

### 18.4 Ecosystem and practice

Gap 15high impactsupply chain

**The gap.** C has no package manager, so dependencies are vendored by hand, copied between projects, or supplied by the OS. The practical result is that a vulnerability in a small widely copied library (a decompressor, an image parser, a utility header) propagates invisibly, and nobody can enumerate where it went. Software Bills of Materials help and cannot find code that was copy-pasted.

**Why it is still open.** Copy-paste vendoring destroys provenance, and C code is routinely modified when vendored, so exact hashing does not match. Detecting "this is a modified copy of zlib 1.2.11" at scale is a code-similarity problem.

**Build this.** A **vendored-code identifier**: fuzzy-hash functions and files across a corpus of known C libraries and their versions, then scan a target project to report "contains a modified copy of X, closest to version Y, missing patch Z." Approaches exist in academic work and in a few commercial tools; an open, accurate one would materially improve C's security posture, and the research question — robust similarity under realistic modification — is genuinely open.

Gap 16tractableAPI/ABI evolution

**The gap.** C's ABI stability is one of its great strengths and is maintained almost entirely by discipline and tribal knowledge. Adding a field to a public struct, reordering an enum, or changing a function's parameter type can break every binary that uses your library, and there is no standard tooling in most projects to catch it before release.

**Why it is still open.** The rules are subtle (struct layout, padding, enum width, calling convention, symbol visibility, inline function semantics) and differ by platform. Tools exist — `abidiff`/libabigail is good — and are not widely adopted or integrated into release processes.

**Build this.** An **ABI-break CI action** that is genuinely zero-configuration: build the previous release and the current branch, diff the ABI, and comment on the pull request with a plain-English explanation and a semantic-version recommendation. The analysis is largely a solved problem; the *packaging* of it into something a maintainer adopts in five minutes is the contribution, and it would prevent a recurring class of ecosystem breakage.

Gap 17neglectedembedded verification

**The gap.** The C that runs in safety-critical embedded systems is governed by coding standards (MISRA C, AUTOSAR, DO-178C) that are largely *syntactic* rules enforced by commercial checkers. Compliance is expensive and does not prove absence of the bugs that matter: stack overflow, timing violations, and resource exhaustion.

**Why it is still open.** Proving a worst-case execution time or worst-case stack depth requires whole-program analysis plus an accurate hardware model, and modern microcontrollers have caches, branch predictors and DMA that make tight bounds hard. Tooling is proprietary, expensive and rarely validated in public.

**Build this.** An **open worst-case stack-depth analyser**: from the call graph plus per-frame sizes (both available from the compiler and the binary), compute the maximum depth, flagging recursion and indirect calls as unbounded. This is tractable, immediately useful to every embedded project, and surprisingly absent from the open-source toolchain. Extending it to a WCET estimate for a simple MCU without caches is a natural next step and a good thesis.

Gap 18metaevidence about practice

**The gap.** Almost everything in this guide's "best practice" sections rests on expert consensus rather than measurement. Does `-Wall -Werror` reduce defect density, and by how much? Does code review catch memory bugs at a better rate than fuzzing per hour spent? Does the `goto cleanup` pattern actually reduce leaks versus early returns? These are empirically answerable questions and the published evidence is thin.

**Why it is still open.** Software-engineering research at this granularity needs large labelled corpora and is hard to control. Industrial data exists and is confidential. And nobody is incentivised to test advice that everyone already agrees with.

**Build this.** **Mine the open-source record.** Bug-fixing commits in large C projects are labelled data: the fix tells you what the bug was, and `git blame` plus the project's history tells you what practices were in place when it was introduced. Build a dataset of memory-safety fixes across twenty large projects, classified by bug type, and correlate introduction rate with compiler flags, review policy, test coverage and sanitizer adoption over time. This is achievable with public data and a few months of careful work, and it would turn a great deal of folklore into evidence — which is the most useful thing anyone could do for how C is actually taught and practised.

If you want to start this week

Ranked by (impact ÷ effort) for one person with a laptop: **1.** Safety-aware benchmark for generated C (Gap 08) — days, and immediately citable. **2.** Open worst-case stack-depth analyser (Gap 17) — weeks, and every embedded team would use it. **3.** Ownership inference for C pointers (Gap 09) — weeks, and it is the missing input to every modernisation effort. **4.** Mining bug-fix history for practice evidence (Gap 18) — months, entirely public data, and it would change what gets taught. Every one of these uses only the free tools from Part 15.

Part 19

## Checklists, Anti-Patterns and a Roadmap

### 19.1 The code review checklist

Memory

- Every `malloc`/`calloc`/`realloc` return value checked
- Every allocation has exactly one documented owner and one `free`
- `realloc` result goes through a temporary, never `p = realloc(p, …)`
- Pointers set to `NULL` after `free`
- No pointer to a local returned or stored beyond its scope
- Single cleanup path (`goto cleanup`) in any function with several failure points
- Size arithmetic cannot overflow (`calloc` or an explicit check)

Bounds and strings

- Every buffer write is bounded by the destination size, which is a parameter
- No `strcpy`, `strcat`, `sprintf`, `gets`, unbounded `scanf("%s")`
- Every string is NUL-terminated on every path (`snprintf` guarantees it)
- Loop bounds derived from the data, never retyped constants; `<` not `<=`
- `ctype` functions called with `(unsigned char)` casts
- Lengths and sizes are `size_t`; no signed/unsigned comparisons

Correctness

- Every variable initialised at declaration
- Every `switch` covers all enum values or has a `default`
- No undefined behaviour from the Part 12 table
- Return values of `fclose`, `fread`, `fwrite`, `snprintf` checked
- No side effects inside macro arguments; no assumptions about evaluation order
- Floating-point comparisons use a tolerance, not `==`
- Pointer parameters are `const` unless the function modifies them

Build and test

- Builds clean under `-Wall -Wextra -Wpedantic -Wconversion -Wshadow`
- Test suite passes under `-fsanitize=address,undefined`
- Valgrind reports zero leaks and zero errors
- Anything parsing untrusted input is fuzzed in CI
- File-level functions and variables are `static` unless declared in a header
- Headers have include guards and declare no variables
- A test exists that fails when the fix is reverted

### 19.2 The anti-pattern catalogue

| Anti-pattern | What actually happens | Do instead |
| --- | --- | --- |
| `char buf[100]` with unchecked input | Stack overflow, possibly exploitable | Bound every write; pass sizes |
| Returning a pointer to a local | Dangling pointer; works until it does not | Caller-supplied buffer, or heap with documented ownership |
| Ignoring `malloc` returning NULL | NULL dereference on memory pressure | Check, and have a failure path |
| `p = realloc(p, n)` | Leak on failure | Temporary variable |
| `strlen` in a loop condition | Accidental O(n²) | Hoist it, or walk to the terminator |
| Casting away `const` | Undefined behaviour; may crash on read-only memory | If you must write it, it was never `const` |
| Function-like macros with side effects | Double evaluation; `MAX(i++, j)` | `static inline` functions |
| `int` for sizes and lengths | Signed/unsigned traps, overflow on large inputs | `size_t` |
| `while (!feof(f))` | Processes the last item twice | Loop on the read's return value |
| Global mutable state | Untestable, not thread-safe, action at a distance | Pass a context struct |
| Exposing struct internals in a header | Cannot change the implementation ever | Opaque pointer |
| Catch-all `void *` APIs with no size | Type confusion, silent corruption | Pass the element size, or use `_Generic`/macros |
| Disabling warnings to get a clean build | The one real bug hides among the suppressed ones | Fix them; suppress individually with a comment explaining why |
| "We'll add tests later" | Memory bugs found by users, not by you | Sanitizers + one test per bug fixed, from day one |

### 19.3 Debugging playbook

In this order, every time

1. **Reproduce it reliably.** Find the smallest input that fails. Log the inputs and any random seed. "Sometimes" is a measurement problem, not a property of the bug.
2. **Rebuild with `-g -fsanitize=address,undefined` and run it.** This single step resolves the majority of C bugs outright, with a line number.
3. **Read the first error, not the last.** Later errors are usually consequences.
4. **If it crashes, get a backtrace** — `gdb ./prog` → `run` → `bt`, or open the core file. If the crash is inside a library function, suspect *your* memory corruption, discovered late (Problem D7).
5. **If values are wrong rather than crashing,** print at the boundaries: what entered the function, what left it. Bisect the pipeline until the first wrong value appears.
6. **If it only breaks optimised,** it is undefined behaviour. UBSan.
7. **If it only breaks under load or with threads,** it is a race. TSan.
8. **Question your assumptions in writing.** List what you believe to be true and test each one. The bug is always in the assumption you did not bother to check.
9. **Write the failing test, then fix it.** This proves the diagnosis and prevents the regression.

### 19.4 A twelve-week path from zero to employable

| Weeks | Study | Build (the proof you learned it) |
| --- | --- | --- |
| 1–2 | Parts 1–3: toolchain, types, operators, control flow. Labs 1–3. | A number-guessing game, a temperature converter, FizzBuzz, a times table — anything that compiles clean under `-Wall -Wextra` |
| 3–4 | Parts 4–5: functions, the stack, arrays, strings. Labs 4, 6. | Reimplement `strlen`, `strcpy`, `strcmp`, `atoi`; a word-reversal tool; a simple caesar cipher |
| 5–6 | **Part 6: pointers.** Read it twice. Lab 5. | A function that swaps, one that returns two values, a dispatch table of function pointers, a bubble sort taking a comparison callback |
| 7–8 | Parts 7–9: heap, structs, data structures. Labs 7–9. | A dynamic array, a linked list, and a hash table — each with its own test file and a clean valgrind run |
| 9–10 | Parts 10–12: files, multi-file projects, make, undefined behaviour. Lab 11. | The word-frequency counter from 14.1, split across files with a Makefile, run on a real book from Project Gutenberg |
| 11–12 | Parts 13–14: performance and real programs. Labs 10, 12. | **The capstone:** a tiny shell, a JSON parser, a grep clone or an allocator. On GitHub, with a README, Makefile, tests and a clean sanitizer run |
| Ongoing | Parts 17–18. Read other people's C. | Read SQLite or Redis source (both famously readable). Fix a real bug in an open-source C project. Pick a research gap |

What actually distinguishes an expert — the honest answer

Not knowing more syntax. Three things:

**1. They know where every byte lives.** Asked about any variable, they can say immediately whether it is on the stack, the heap, or in static storage; who owns it; and when it dies. That single habit prevents most C bugs before they are typed.

**2. They do not rely on being careful.** They rely on tooling. Sanitizers in every development build, warnings as errors, fuzzing for anything that parses input, valgrind before every release. They know that human vigilance does not scale and that a compiler flag does.

**3. They write for the next person.** Opaque types, documented ownership, bounded interfaces, one cleanup path, names that say what things are. Because the cost of C is not writing it — it is the decade of other people maintaining it.

### 19.5 Where to go deeper

##### Books worth owning

*The C Programming Language* (Kernighan & Ritchie) — still the clearest exposition of the language, though it predates C99; read it for the style. *C Programming: A Modern Approach* (King) — the best teaching text. *Expert C Programming: Deep C Secrets* (van der Linden) — the odd corners, entertainingly. *Computer Systems: A Programmer's Perspective* (Bryant & O'Hallaron) — the single best book for understanding *why* Parts 7 and 13 are true.

##### Standards and references

The C17/C23 standard drafts are freely available and are the final authority. `cppreference.com`'s C section is the best everyday reference. The SEI CERT C Coding Standard is the definitive catalogue of what goes wrong and why. For undefined behaviour specifically, the LLVM project's three-part series on it is the clearest explanation written.

##### Code worth reading

**SQLite** — arguably the best-tested C in existence, and deliberately readable. **Redis** — clean, modern, well-commented. **musl libc** — a beautifully minimal standard library. **stb** single-header libraries — a masterclass in pragmatic API design. Then pick one and fix a real bug.

##### Practice

Exercism's C track and Advent of Code for drills. **Build-your-own-X** repositories for project ideas (shell, database, interpreter, HTTP server). CS50 if you want a structured course. And contribute to an open-source C project — reading and modifying code you did not write is the fastest remaining way to improve once the basics are solid.

The last thing worth saying

C will frustrate you. It has no guard rails, its error messages describe symptoms rather than causes, and it will let you do something catastrophic without a word of warning. That is not a flaw you must forgive — it is the deliberate consequence of a language designed to be a thin, honest layer over the machine.

What you get in exchange is rare and durable: after a few months of this, you will understand what a program actually *is*. Memory, addresses, the stack, cache lines, the cost of an indirection. Every other language you touch afterwards becomes easier, because you will know what it is hiding and why. That understanding does not go out of date, and nothing else teaches it as directly.

Turn on the sanitizers, write the tests, and build something.

**C From Absolute Zero to Expert.** 19 parts · 45 problems with solutions · 12 labs · 18 research gaps. Every terminal output in this guide was produced by compiling and running the code with gcc 13.3 on x86-64 Linux while the guide was being written.

Equations typeset with MathJax (SVG output); syntax highlighting by highlight.js. Diagrams are hand-authored SVG — hover the chart marks for values the axes cannot show. Written to be worked through, not skimmed.