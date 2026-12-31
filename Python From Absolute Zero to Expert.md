Field Manual

Python: Absolute Zero to Expert

[00Start here](#start) [01Your First Program](#p1) [How Python runs your code](#p1-run) [Hello world, dissected](#p1-hello) [Reading a traceback](#p1-errors) [02Names and Objects](#p2) [Labels, not boxes](#p2-labels) [Mutability & aliasing](#p2-mutable) [is vs ==](#p2-is) [03The Built-in Types](#p3) [04Control Flow](#p4) [05Functions & Scope](#p5) [Arguments, fully](#p5-args) [LEGB and closures](#p5-legb) [06Data Structures](#p6) [Choosing one (measured)](#p6-choose) [Comprehensions](#p6-comp) [07Iterators & Generators](#p7) [08Classes & the Data Model](#p8) [Dunder methods](#p8-dunder) [Dataclasses](#p8-dataclass) [Inheritance & MRO](#p8-mro) [09Errors & Context](#p9) [10Modules & Environments](#p10) [11Files, JSON, Encodings](#p11) [12Type Hints](#p12) [13Testing & Debugging](#p13) [14Performance](#p14) [Why Python is slow](#p14-why) [The seven fixes](#p14-fixes) [15Concurrency & the GIL](#p15) [16Real Programs](#p16) [17Lab Experiments](#p17) [18Problem Sets](#p18) [19Python vs The World](#p19) [20Research Gaps](#p20) [21Checklists & Roadmap](#p21)

# Python, from absolute zero to expert

Python is the easiest language to start and one of the easiest to use *badly*, because the things it hides — objects, references, the interpreter loop, the GIL — are exactly the things that decide whether your program is correct and whether it finishes this century. This guide shows you what is behind the curtain, from your first `print` to writing code that runs 160,000× faster.

**21** parts **45** problems with full solutions **12** labs **every** output below was really run **18** research gaps

The one idea that makes everything else click

In most languages a variable is a **box** that holds a value. In Python a variable is a **label stuck onto an object**. The object lives somewhere on its own; the name is just a sticky note pointing at it. Assignment never copies a value — it moves a sticky note.

That one sentence explains: why two lists can change together without you touching the second one, why `is` and `==` are different, why a default argument remembers things between calls, why passing a list into a function lets the function change it, and why `+=` does something different for a list than for an integer.

Every confusing Python moment reduces to the same two questions: **which object is this name pointing at, and can that object be changed?** Part 2 answers them, and everything after that is applied consequences.

### How to use this guide

Read in order the first time. Parts 1–9 are the language; 10–13 are what turns scripts into software; 14–15 are the parts that separate people who use Python from people who are trusted with it in production.

1. **Type and run everything.** Python's REPL means you can test any claim in this guide in four seconds. Do that — especially when you disagree with it.
2. **Every terminal block here is real.** Each one was executed with **CPython 3.13** on 64-bit Linux while this guide was written. Timings came from the same two-core machine, so treat the *ratios* as the lesson and the absolute numbers as a snapshot.
3. **Attempt the problems before opening the solutions.** Graded first steps core hard interview / production.
4. **Install nothing yet.** Parts 1–9 need only Python itself. Part 10 explains virtual environments properly, which is the right moment to start installing things — doing it earlier is how people end up with a broken system Python.

Conventions

WHY the reason the rule exists GOTCHA what will bite you UNDER THE HOOD what CPython is really doing EQ a formula worth being able to re-derive. Code targets Python 3.10+ and uses modern syntax (`list[int]`, `match`, `|` unions) where it helps.

Part 01

## Your First Program, and What Actually Happens

Python is famously friendly at the surface. Underneath it is a compiler and a virtual machine, and knowing that from day one explains almost everything that will later surprise you.

### 1.1 How Python runs your code

Why there is more going on than "Python reads your file line by line"

People are told Python is "interpreted," which suggests it reads each line and does it. That is not what happens. Python **compiles your whole file first**, into instructions for a virtual machine, and then a loop executes those instructions. This is why a syntax error on line 400 stops the program before line 1 runs, and why Python can tell you about an indentation mistake without executing anything.

Guido van Rossum began Python in 1989 as a scripting language for a distributed OS project, explicitly prioritising *readability and programmer time* over machine time. Every design decision follows from that choice — including the ones that make it slow (Part 14), which were deliberate trades, not oversights.

**Figure 1.1 — the real pipeline, with real bytecode**The instructions shown are the actual output of `dis.dis()` on CPython 3.13 for that function. Two things to carry forward: a `SyntaxError` comes from step 2 and means nothing ran; everything else — `NameError`, `TypeError`, `ZeroDivisionError` — comes from step 4 and means your program was running when it failed.

### 1.2 Hello world, dissected

hello.pytype this

```python
print("Hello, world!")
```

terminalreal output

```
$ python3 hello.py
Hello, world!
$ python3 -c "print('or straight from the command line')"
or straight from the command line
$ python3
>>> 2 + 2          # the REPL: type, press Enter, see the answer
4
>>> name = "Ada"
>>> f"hello {name}"
'hello Ada'
>>> exit()
```

One line, and already four ideas worth naming:

- **`print` is a function**, and the parentheses are a function call. In Python 2 it was a statement (`print "x"`) — if you find old code that looks like that, it is from before 2008 and will not run.
- **The double quotes make a string.** Single and double quotes are identical in Python; pick one and be consistent (most projects use double, because the `black` formatter does).
- **No semicolon, no braces, no `main`.** A Python file *is* the program; it runs top to bottom. Indentation, not braces, defines blocks — which is enforced by the language, not a style guide.
- **The REPL is part of the toolkit, not a toy.** Experienced Python programmers keep one open permanently to check what a function returns. `dir(x)` lists what an object can do and `help(x)` prints its documentation — those two work on everything, forever.

### 1.3 Reading a traceback — the most useful skill in week one

Python's error messages are unusually good, and almost everyone reads them wrong. Here is a real one from a three-function program:

python3 tb.pyreal output

```
Traceback (most recent call last):
  File "/home/claude/tb.py", line 12, in <module>
    print(report("scores.txt"))
          ~~~~~~^^^^^^^^^^^^^^
  File "/home/claude/tb.py", line 9, in report
    scores = load_scores(path)
  File "/home/claude/tb.py", line 3, in load_scores
    return [int(line) for line in f]
            ~~~^^^^^^
ValueError: invalid literal for int() with base 10: 'ninety\n'
```

How to read it, in four steps

1. **Read the LAST line first.** `ValueError: invalid literal for int() ... 'ninety\n'` tells you the type of problem *and* the offending value. Nine times out of ten this one line is the whole answer.
2. **Read the SECOND-TO-LAST frame next.** "Most recent call last" means the bottom frame is where it broke: line 3, inside `load_scores`. Beginners read the top and go hunting in the wrong function.
3. **Use the `^^^^` markers.** Since 3.11 Python underlines the exact sub-expression that failed — here `int(line)`, not the whole comprehension. That is a genuinely large improvement and it is free.
4. **Read upward only to understand *how you got there*.** The frames above are the call chain: `<module>` → `report` → `load_scores`. Useful when the same function is called from several places.

| Exception | Means | Usual cause |
| --- | --- | --- |
| `SyntaxError` / `IndentationError` | It never ran at all | Missing `:` or `)`, mixed tabs and spaces, mismatched indentation |
| `NameError` | No such name | Typo, or using a variable before assigning it, or a scope mistake (Part 5) |
| `TypeError` | Wrong kind of object | `"3" + 4`, calling something that is not a function, wrong argument count |
| `ValueError` | Right type, impossible value | `int("ninety")`, unpacking the wrong number of items |
| `AttributeError` | Object has no such attribute | Typo in a method name — or the object is `None` when you expected something |
| `KeyError` / `IndexError` | Not in the dict / out of range | Missing key; off-by-one; empty sequence |
| `ZeroDivisionError` | Divided by zero | An empty collection reaching an average (see below) |
| `ImportError` / `ModuleNotFoundError` | Cannot find the module | Not installed, wrong virtual environment, or a name clash with your own file (Part 10) |

Gotcha — the error is often *downstream* of the real mistake

The very same program, run on an **empty** input file, fails completely differently:

```text
  File "/home/claude/tb.py", line 6, in average
    return sum(scores) / len(scores)
           ~~~~~~~~~~~~^~~~~~~~~~~~~
ZeroDivisionError: division by zero
```

Nothing is wrong with `average`. The mistake is that nobody decided what "the average of no scores" should mean. Python faithfully reports where the impossible arithmetic happened, which is one function away from where the thinking went missing. **When a traceback points at code that looks obviously correct, ask what the caller handed it** — that is the habit that turns a 30-minute hunt into a 30-second one.

Part 02

## Names and Objects: The Hinge of the Whole Language

If you understand this part completely, most "weird Python behaviour" you will ever meet becomes obvious. If you skip it, you will be puzzled for years. It is twenty minutes of reading.

### 2.1 A variable is a label, not a box

Why Python works this way

In a language like C, `int x = 5` reserves four bytes somewhere and writes 5 into them; `y = x` copies those bytes into another four. In Python, `x = 5` creates (or finds) **an object** that represents 5, and makes the name `x` refer to it. `y = x` does not copy anything — it points a second name at the same object.

This is what makes Python's uniformity possible: every value, from an integer to a function to a class to a module, is an object with the same kind of header, so every name can refer to any of them and every container can hold any of them. The price is the indirection, which is a large part of why Python is slower than C — and the benefit is that you can write `sorted(things, key=len)` without the language having to know in advance what `things` contains.

**Figure 2.1 — the picture to draw whenever Python surprises you**Assignment with `=` always moves a label. Methods like `.append()` and index assignment like `d[k] = v` always change an object. Those are two completely different operations that look similar on the page, and telling them apart is the single most valuable habit in Python.

aliasing, demonstratedreal output

```
a is b        -> True      (same object)
a after b.append(4) -> [1, 2, 3, 4]
c = a[:] ; a is c -> False  (a copy: different object)
```

### 2.2 Mutable or immutable: the property that decides everything

| Immutable — cannot be changed | Mutable — can be changed in place |
| --- | --- |
| `int`, `float`, `complex`, `bool` | `list` |
| `str` | `dict` |
| `tuple` (but see the gotcha) | `set` |
| `frozenset`, `bytes`, `range` | `bytearray`, most of your own classes |
| **Consequences:** only immutable objects can be dict keys or set members (because a hash must not change). Immutable objects are safe to share between functions and threads. Mutable objects are the ones that cause action at a distance. |  |

what a function can and cannot do to your datarun this

```python
def rebind(items):
    items = items + [99]        # NEW list, rebinds the LOCAL name only
    return items

def mutate(items):
    items.append(99)            # changes the object the caller can see

original = [1, 2]
rebind(original)                # original is untouched
mutate(original)                # original now has 99 in it
```

./m14.pyreal output

```
  after rebind(original): [1, 2]   <- unchanged
  after mutate(original): [1, 2, 99]  <- changed!
```

**This is the answer to "does Python pass by value or by reference?"** Neither, exactly: it passes the *reference* by value. The function gets its own name pointing at your object. Rebinding that name cannot affect you; mutating the object can.

Gotcha — `+=` means two different things

the same operator, two behavioursreal output

```
  list:  a += [3]  -> a=[1, 2, 3]  b=[1, 2, 3]   b changed too
  int:   x += 1    -> x=2      y=1       y unchanged

  tuple: t[0] += [3] raised TypeError: 'tuple' object does not support item assignment
         ...and yet t is now ([1, 2, 3], 'frozen')  <- the append HAPPENED first
```

For a **mutable** object, `+=` calls `__iadd__` and modifies in place — so every other name pointing at it sees the change. For an **immutable** one there is no in-place option, so it computes a new object and rebinds. Same syntax, opposite semantics.

The tuple case is the famous one, and it is worth understanding rather than memorising: `t[0] += [3]` is `t[0] = t[0].__iadd__([3])`. The `__iadd__` succeeds (the inner list *is* mutable, so the append happens), and then the assignment back into the tuple fails. **You get an exception and the mutation.** The lesson is not "avoid this trick" — it is that `x[i] += y` is always a read, an operation, and a write, and any of the three can fail independently.

### 2.3 `is` versus `==`, settled

`==` asks "do these have the same value?" — it calls `__eq__`, which your classes can define. `is` asks "are these literally the same object?" — it compares identity and nothing can override it.

identity is an implementation detailreal output

```
256 computed twice:  == True   is True
257 computed twice:  == True   is False

two equal lists:     == True   is False
```

Why 256 and 257 behave differently, and the rule that follows

CPython pre-creates one object for every integer from −5 to 256, because small integers are used constantly. Ask for 256 twice and you get the same cached object; ask for 257 twice and you get two. **This is an implementation detail** — the range has changed before, other Python implementations differ, and the compiler may also share equal constants inside a single file, which can make `257 is 257` print `True` when written as literals on one line.

So the rule is absolute and simple: **use `==` for values. Use `is` only for `None`, `True`, `False`, and sentinel objects you created yourself.** Writing `if x is None:` is correct and idiomatic; writing `if x is 0:` is a bug that happens to work today.

### 2.4 The three traps that follow directly from all this

traps.py — every Python programmer meets these threelearn them now

```python
# TRAP 1 — the mutable default argument
def add_item(item, basket=[]):        # [] is created ONCE, when def runs
    basket.append(item)
    return basket
add_item("apple")                     # ['apple']
add_item("pear")                      # ['apple', 'pear']  <- the SAME list

def add_ok(item, basket=None):        # the fix, used everywhere in real code
    if basket is None:
        basket = []
    basket.append(item)
    return basket

# TRAP 2 — late binding in closures
fns = [lambda: i for i in range(3)]
[f() for f in fns]                    # [2, 2, 2]  -- not [0, 1, 2]
fns = [lambda i=i: i for i in range(3)]   # fix: bind NOW via a default
[f() for f in fns]                    # [0, 1, 2]

# TRAP 3 — multiplication copies references, not objects
grid = [[0] * 3] * 3                  # THREE references to ONE row
grid[0][0] = 9                        # changes all three "rows"
grid = [[0] * 3 for _ in range(3)]    # fix: build each row separately
```

./traps.pyreal output

```
  add_item('apple')  -> ['apple']
  add_item('pear')   -> ['apple', 'pear']   <- the SAME list!
  fixed: add_ok('apple') -> ['apple'], add_ok('pear') -> ['pear']

  [f() for f in fns] -> [2, 2, 2]   <- all 2!
  with default arg   -> [0, 1, 2]

  [[0]*3]*3 then grid[0][0]=9 -> [[9, 0, 0], [9, 0, 0], [9, 0, 0]]
  [[0]*3 for _ in range(3)]   -> [[9, 0, 0], [0, 0, 0], [0, 0, 0]]

  after shallow['tags'].append('b'): orig=['a', 'b'] deep=['a']
```

Why these are not arbitrary gotchas

Each one is the direct consequence of a rule you now know, which is why learning the model beats memorising the list:

- **Default arguments** are evaluated once, when the `def` statement executes — because a function is an object, and its defaults are attributes stored on it. (Check for yourself: `add_item.__defaults__`.) A mutable default is therefore shared state attached to the function.
- **Closures capture the variable, not its value** — the lambda holds a reference to the *name* `i`, and by the time you call it the loop has finished and `i` is 2. Since Python 3, a comprehension has its own scope, but `i` still has one final value.
- **`[x] * 3` copies the reference three times**, exactly like `b = a` did. For immutable contents (`[0] * 3`) you never notice; for mutable contents you have three labels on one object.
- **Shallow copy** (`copy.copy`, `list(x)`, `x[:]`, `dict(x)`) duplicates the container but *not* what it contains. Use `copy.deepcopy` when the contents are mutable and must be independent — and know that it is slow and chokes on cycles and file handles, so a hand-written copy is often better.

Part 03

## The Built-in Types

Python has a small set of built-in types that do almost everything. Knowing their costs — in memory and in time — is what separates code that scales from code that works on the test data.

### 3.1 Numbers, and the one place Python beats C

numbers.pyreference

```python
a = 42                  # int   — ARBITRARY precision, no overflow, ever
b = 3.14                # float — a C double underneath (IEEE 754, 64-bit)
c = 2 + 3j              # complex — built into the language
d = True                # bool — a subclass of int: True == 1 is True

print(2 ** 1000)        # a 302-digit number. No special library needed.
print(7 / 2)            # 3.5    — '/' is ALWAYS float division
print(7 // 2)           # 3      — '//' is floor division
print(-7 // 2)          # -4     — floors toward MINUS infinity, not zero
print(7 % 3, -7 % 3)    # 1 2    — the result takes the DIVISOR's sign
print(divmod(7, 2))     # (3, 1) — both at once
print(round(2.5), round(3.5))   # 2 4 — banker's rounding, to EVEN
```

Why Python integers never overflow

A Python `int` is not a machine word. It is an object holding a variable-length array of digits, so it grows as needed until you run out of memory. `2 ** 1000` is exact; in C that would silently wrap or require a library.

The cost is size and speed: the real sizes on this machine are **28 bytes for 0, 32 bytes for 230, and 68 bytes for 2300** — against 8 bytes for a C `long` — and arithmetic goes through function calls rather than one CPU instruction. That is a deliberate trade: correctness by default, and *if* you need machine-speed numbers you reach for `numpy` (Part 14), which gives you fixed-width types and the overflow behaviour that comes with them.

**Floats are a different story** and the rules are the same as every other language's, because it is the same hardware: `0.1 + 0.2 != 0.3`, never compare with `==`, use `math.isclose(a, b)`, and **never use floats for money** — use `decimal.Decimal` or integer cents. And note `round`'s banker's rounding above: it rounds halves to the nearest *even* number, which is the statistically unbiased choice and surprises everyone once.

### 3.2 Strings

strings.py — the methods worth knowing by heartreference

```python
s = "  Hello, World!  "
s.strip()            # 'Hello, World!'   — whitespace off both ends
s.lower()            # '  hello, world!  '
s.replace("l", "L")  # every occurrence
s.split(",")         # ['  Hello', ' World!  ']
"-".join(["a","b"])  # 'a-b'   <- the way to build strings (Part 14)
s.startswith("  H")  # True
"World" in s         # True    <- substring test
s.find("World")      # 9, or -1 if absent (.index raises instead)

name, n = "Ada", 3
f"{name} has {n} items"          # f-strings: the modern way
f"{n:>5}|{n:05}|{3.14159:.2f}"   # '    3|00003|3.14'
f"{name=}"                       # "name='Ada'"  <- superb for debugging

text = """a multi-line
string"""
"abc"[0], "abc"[-1], "abc"[1:], "abc"[::-1]   # 'a' 'c' 'bc' 'cba'
```

Gotcha — strings are immutable, and that has two consequences

`s[0] = "h"` is a `TypeError`. Every "modifying" method returns a **new** string, so `s.strip()` on its own line does nothing useful — you must write `s = s.strip()`. This catches everyone once.

The second consequence is a performance trap that is subtler than the textbooks say, and Part 14 measures it: building a string by repeated `+=` in a loop is sometimes linear and sometimes **quadratic**, depending on whether anything else happens to reference the string. Use `"".join(parts)` and the question never arises.

### 3.3 The containers, with their real costs

| Type | Written | Ordered? | Mutable? | Duplicates? | Lookup by | Use it for |
| --- | --- | --- | --- | --- | --- | --- |
| `list` | `[1, 2, 3]` | Yes | Yes | Yes | Index O(1) Value O(n) | An ordered collection you will change. **The default.** |
| `tuple` | `(1, 2, 3)` | Yes | No | Yes | Index O(1) | A fixed record; a dict key; returning several values |
| `dict` | `{"a": 1}` | Insertion order | Yes | Keys unique | Key O(1) | Lookup by name. The most important type in Python |
| `set` | `{1, 2, 3}` | No | Yes | No | Membership O(1) | Deduplication; fast "is it in there?"; set algebra |
| `frozenset` | `frozenset({1})` | No | No | No | Membership O(1) | A set used as a dict key or set member |

sys.getsizeof — bytes, measuredreal output

```
  int 0               28        list []             56
  int 2**30           32        list [1,2,3]        88
  int 2**300          68        tuple ()            40
  float               24        tuple (1,2,3)       64
  str ''              41        dict {}             64
  str 'hello'         46        dict 1 key         184
  bool                28        set()              216

  list(range(1000))   8056 + 28000 for the ints it points at
  tuple(range(1000))  8040
  array('i', 1000)    4200
  numpy int32 x1000   4000 (data only)
```

**Figure 3.1 — where Python's memory goes**The blue segment is the container; the red is the objects it points at. A tuple saves a few bytes on the container and nothing on the contents, because it holds the same pointers to the same objects. Only `array` and `numpy` escape the per-object header by storing raw machine integers contiguously — which is also why they are faster: the CPU can stream them, and no pointer is chased.

Read that table again — it explains Python's memory appetite

A list of 1000 small integers costs **8 KB for the list of pointers plus 28 KB for the integer objects** — about 36 bytes per number. The same data as a numpy array is **4 KB**, a 9× difference, because numpy stores raw machine integers side by side instead of pointers to objects.

That single fact drives most Python performance work: *Python's containers hold references to objects, and each object carries a header*. When data is large and uniform, moving it into numpy (or `array.array`, or a database) is not an optimisation detail — it is the difference between fitting in memory and not. When data is small or heterogeneous, the overhead is irrelevant and lists and dicts are exactly right.

Note also `sys.getsizeof` is **shallow**: it reports the container, not what it contains. That is why the list line above has to add the integers separately.

Part 04

## Control Flow, the Pythonic Way

The constructs are few and take ten minutes. The idioms are what make code recognisably good or bad, and they take longer — so they are the focus here.

### 4.1 The constructs

control.pyreference

```python
n = 7

if n < 0:
    print("negative")
elif n == 0:                      # 'elif', not 'else if'
    print("zero")
else:
    print("positive")

print("even" if n % 2 == 0 else "odd")      # conditional expression

for item in ["a", "b", "c"]:                # iterate the ITEMS, not indices
    print(item)

while n > 0:
    n -= 1
    if n == 3:
        continue                  # skip to the next iteration
    if n == 1:
        break                     # leave the loop entirely
else:
    print("only runs if the loop was NOT broken out of")

match command.split():            # 3.10+: structural pattern matching
    case ["quit"]:                print("bye")
    case ["move", direction]:     print(f"moving {direction}")
    case ["add", *items]:         print(f"adding {len(items)} items")
    case _:                       print("unknown")
```

### 4.2 Truthiness

Every object can be used in a boolean context. These are **falsy**; everything else is truthy:

`False` · `None` · `0`, `0.0`, `0j` · `""` · `[]` · `()` · `{}` · `set()` · `range(0)` · and any object whose `__bool__` or `__len__` says so.

Gotcha — `if x:` and `if x is not None:` are different tests

```python
def process(items=None, count=0):
    if not items:          # TRUE for None AND for the empty list []
        ...                # is "no argument given" the same as "an empty list"?
    if items is None:      # TRUE only for None — usually what you meant
        ...
    if not count:          # TRUE for 0 — but 0 may be a perfectly valid count!
        ...
```

This is the most common silent bug in otherwise clean Python. The rule: **use truthiness when "empty" and "missing" should behave the same, and `is None` when they should not.** For numbers that can legitimately be zero, always test `is None` explicitly.

### 4.3 The loop idioms that mark fluent Python

what beginners writeworks, but no

```python
for i in range(len(items)):
    print(items[i])

i = 0
for item in items:
    print(i, item); i += 1

for i in range(len(a)):
    print(a[i], b[i])

found = False
for x in items:
    if x == target: found = True
if found: ...

result = []
for x in items:
    result.append(x * 2)

i = len(items) - 1
while i >= 0:
    print(items[i]); i -= 1
```

what to write insteadidiomatic

```python
for item in items:
    print(item)

for i, item in enumerate(items):
    print(i, item)

for x, y in zip(a, b):          # add strict=True (3.10+)
    print(x, y)                 # to catch length mismatches

if target in items:             # and use a set if items is big
    ...


result = [x * 2 for x in items]


for item in reversed(items):
    print(item)
```

| Tool | Does | Example |
| --- | --- | --- |
| `enumerate(xs, start=0)` | Index and item together | `for i, x in enumerate(xs, 1):` |
| `zip(a, b, strict=True)` | Walk several sequences in step | `dict(zip(keys, values))` |
| `reversed(xs)` / `sorted(xs, key=…)` | Backwards / ordered, without mutating | `sorted(words, key=len, reverse=True)` |
| `any(…)` / `all(…)` | Short-circuiting existence tests | `if any(x < 0 for x in xs):` |
| `sum`, `min`, `max` with `key=` | Aggregate without a loop | `max(people, key=lambda p: p.age)` |
| `itertools.pairwise / chain / groupby` | Sliding pairs, flatten, group runs | `for a, b in pairwise(xs):` |
| `for…else` | `else` runs if no `break` happened | Search loops: `else: raise NotFound` |

Why this matters beyond style

These are not merely prettier. `for item in items` works on *anything iterable* — a list, a file, a generator, a database cursor, an infinite stream — while `range(len(items))` requires something with a length and indexing, which silently rules out the lazy, memory-efficient options in Part 7. Writing the idiomatic form keeps your code working when the data stops fitting in memory, which is usually the moment you most need it to.

They are also faster: `enumerate` and `zip` are C-level iterators, and the comprehension form of a loop avoids a method lookup and a function call per item.

Part 05

## Functions, Arguments and Scope

Python's function syntax is flexible enough that most people only ever learn a third of it — and the other two thirds are where library design lives.

### 5.1 Arguments, completely

args.py — every parameter kind, in the order they must appearreference

```python
def example(pos_only, /, normal, *args, kw_only, extra=None, **kwargs):
    #        ^^^^^^^^  ^   ^^^^^^  ^^^^^  ^^^^^^^  ^^^^^^^^^^  ^^^^^^^^
    #        1         2   3       4      5        6           7
    ...

# 1. positional-only: callers cannot use this name. Before the '/'.
# 2. the '/' marker (3.8+) ends the positional-only group.
# 3. normal: may be passed positionally or by name.
# 4. *args: collects any extra positional arguments into a TUPLE.
# 5. keyword-only: everything after *args MUST be passed by name.
# 6. a default value: evaluated ONCE at def time (Part 2.4!).
# 7. **kwargs: collects any extra keyword arguments into a DICT.

def connect(host, port=5432, *, timeout=30, retries=3):
    """The '*' forces timeout and retries to be named at the call site."""
    ...

connect("db.example.com", 5432, timeout=5)      # clear
connect("db.example.com", 5432, 5)              # TypeError — and that is GOOD

# Unpacking at the CALL site is the mirror image:
args   = ("db.example.com", 5432)
kwargs = {"timeout": 5, "retries": 1}
connect(*args, **kwargs)
```

Why keyword-only arguments are a design tool, not decoration

`connect("host", 5432, 5, 3)` is unreadable at the call site and, worse, *silently breaks* if you ever reorder the parameters. Putting a bare `*` in the signature forces every optional setting to be named, which makes calls self-documenting and makes future reordering safe.

The convention in well-designed Python libraries is: **the one or two arguments that *are* the subject go positionally; everything that modifies behaviour is keyword-only.** Look at `sorted(iterable, *, key=None, reverse=False)` or `open(file, mode="r", *, encoding=None)` — the standard library does exactly this, and it is the clearest signal of a thoughtfully designed API.

### 5.2 Scope: the LEGB rule

**Figure 5.1 — LEGB, and the `UnboundLocalError` it explains**The rule people miss is that scope is decided *statically, for the whole function*: if a name is assigned anywhere in a function, it is local everywhere in that function. This is why reading a global and then assigning to it in the same function raises an error on the *read*.

### 5.3 Functions are objects — and that is the foundation of a lot of Python

first_class.pythe mechanism behind decorators

```python
def shout(text): return text.upper() + "!"

f = shout                      # a name pointing at a function object
f("hi")                        # 'HI!'
shout.author = "me"            # you can even attach attributes to it

def apply_twice(fn, value):    # functions can be ARGUMENTS
    return fn(fn(value))
apply_twice(shout, "hi")       # 'HI!!'

def make_multiplier(n):        # ...and RETURN VALUES
    def multiply(x):           # a CLOSURE: it captures n
        return x * n
    return multiply
triple = make_multiplier(3)
triple(10)                     # 30
triple.__closure__[0].cell_contents    # 3 — you can see the captured value

# A decorator is just: take a function, return a replacement.
import functools, time
def timed(fn):
    @functools.wraps(fn)       # keeps the name/docstring of the original
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        try:
            return fn(*args, **kwargs)
        finally:               # 'finally' so it still reports on an exception
            print(f"{fn.__name__} took {(time.perf_counter()-start)*1000:.2f} ms")
    return wrapper

@timed                         # exactly the same as: slow = timed(slow)
def slow(n):
    return sum(range(n))
```

the decorator in actionreal output

```
>>> slow(1_000_000)
slow took 10.36 ms
499999500000
```

Four decorators from the standard library worth knowing today

- **`@functools.cache`** (or `@lru_cache(maxsize=N)`) — memoises results by arguments. On a naive recursive Fibonacci this guide measured **fib(32): 174.5 ms → 0.005 ms, a 33,808× speed-up**, by turning exponential recursion into linear. Requires hashable arguments and a pure function.
- **`@property`** — makes a method look like an attribute, so you can add validation later without changing any caller (Part 8).
- **`@staticmethod` / `@classmethod`** — a function that lives in a class but takes no instance, or takes the class itself (the usual way to write alternative constructors).
- **`@functools.wraps`** — use it in *every* decorator you write. Without it the wrapped function loses its name, docstring and signature, which breaks documentation tools, debuggers and `help()`.

Part 06

## Data Structures: Choosing Right Is Worth 160,000×

This part contains the single highest-value measurement in the guide. It is not an exaggeration or a micro-benchmark: it is the difference between a program that returns and one that does not.

### 6.1 The measurement

The question is the most ordinary one imaginable: *is this value in this collection?* Here is the cost, measured on the same machine, for a list and for a set, as the collection grows:

timeit: \`target in collection\`real output

```
       n    list (us)   set (us)  dict (us)   speedup
     100         0.42     0.0233     0.0247       18x
    1000         3.96     0.0273     0.0289      145x
   10000        40.10     0.0276     0.0287     1451x
  100000       447.48     0.0275     0.0293    16280x
 1000000      4498.44     0.0277     0.0296   162431x
```

**Figure 6.1 — why this is the most valuable chart in the guide**Two series, directly labelled. The shape is the lesson: the red line climbs by exactly one decade for each decade of *n* (that is what O(n) looks like on log–log axes) while the green line is flat. **Converting one `list` to a `set` is the most common large speed-up available in real Python code**, and it is usually a one-character change.

Why a set is O(1): hashing

$$ \\text{index} = \\operatorname{hash}(x) \\bmod m, \\qquad \\alpha = \\frac{n}{m}, \\qquad \\mathbb{E}\[\\text{probes}\] \\approx \\frac{1}{1-\\alpha} $$

Instead of comparing against every element, Python computes the item's hash and jumps straight to a slot. CPython keeps the load factor α below about ⅔ by growing the table, so the expected number of probes stays near 1 *regardless of n*. The costs are that items must be hashable (immutable), order is not preserved in a set, and memory is roughly 2–3× a list's.

Gotcha — where the O(1) promise breaks

- **Building the set costs O(n).** Converting inside a loop — `if x in set(items)` — rebuilds it every iteration and is *slower* than the list. Hoist it: `lookup = set(items)` once, outside.
- **Only hashable items.** `{[1,2]}` is a `TypeError` because lists are mutable. Use tuples, or `frozenset`.
- **A bad `__hash__` degrades to O(n).** If you define `__eq__` on a class you must define `__hash__` to match, or hashing breaks in subtle ways (Part 8).
- **Hash randomisation** is on by default for strings (`PYTHONHASHSEED`), which protects against hash-flooding denial-of-service attacks — and means set iteration order can differ between runs. Never rely on it.

### 6.2 Dictionaries, the type Python is built out of

dicts.py — the methods that remove most loopshigh value

```python
d = {"a": 1, "b": 2}

d["c"] = 3                       # add or overwrite
d.get("z")                       # None instead of KeyError
d.get("z", 0)                    # a default
d.setdefault("list", []).append(1)      # get-or-create, in one step
d.pop("a", None)                 # remove and return, no error if missing
d | {"d": 4}                     # 3.9+: merge into a NEW dict
{**d, "d": 4}                    # the same, older syntax

for key, value in d.items():     # the right way to loop a dict
    ...
{v: k for k, v in d.items()}     # invert it

from collections import Counter, defaultdict
Counter("mississippi").most_common(2)   # [('i', 4), ('s', 4)]
groups = defaultdict(list)
for word in words:
    groups[len(word)].append(word)      # no "if key not in" needed

# Sorting a dict by value — the idiom worth memorising
top = sorted(d.items(), key=lambda kv: kv[1], reverse=True)[:5]
```

Under the hood — dicts are everywhere, not just in your code

Module namespaces, class attributes, instance attributes, keyword arguments and local variables at module level are all dictionaries. `obj.x` is (approximately) `obj.__dict__["x"]`. This is why dict performance was optimised so hard, and why `__slots__` — which replaces an instance's dict with a fixed array — saves measurable memory: in this guide's measurement, **100,000 objects went from 12.8 MB to 8.8 MB, a 1.5× reduction**, and attribute access gets faster too.

Since Python 3.7, dictionaries **preserve insertion order** as a language guarantee (it was an implementation accident in 3.6). That is why `dict` has largely replaced `OrderedDict` — though the latter still exists for its `move_to_end` and order-sensitive equality.

### 6.3 Comprehensions

comprehensions.pyuse these constantly

```python
squares   = [x*x for x in range(10)]                    # list
evens     = [x for x in range(20) if x % 2 == 0]        # with a filter
labels    = [("even" if x%2==0 else "odd") for x in xs] # expression first
pairs     = [(x, y) for x in "ab" for y in (1, 2)]      # nested loops
flat      = [item for row in grid for item in row]      # flatten
lookup    = {word: len(word) for word in words}         # dict comprehension
unique    = {len(w) for w in words}                     # set comprehension
lazy      = (x*x for x in range(10**9))                 # GENERATOR: no memory

# Readability limit: if it needs more than about two clauses, write the loop.
# This is clever and bad:
result = [y for x in data if x for y in x.values() if y not in seen]
```

Why comprehensions are preferred — three real reasons

1. **They state intent.** `[x*2 for x in items]` says "a new list, each item doubled" in one glance; the loop form makes the reader verify there is no hidden `break` or extra side effect.
2. **They are faster.** The comprehension avoids a `.append` attribute lookup and method call per item; CPython builds the list with a dedicated instruction.
3. **They scope their variable.** The loop variable does not leak into the surrounding function (it did in Python 2, and caused real bugs).

The counterweight: a comprehension with two filters, two loops and a conditional expression is *worse* than the loop it replaces. The test is not "can this be a comprehension?" but "will the next reader get it in one pass?"

Part 07

## Iterators and Generators: Python's Best Idea

This is the feature that lets Python process a 50 GB file on a laptop, and the one that most self-taught programmers never fully pick up. It is also only two methods deep.

### 7.1 The iterator protocol

What `for x in thing` actually does

There is no magic and no special-casing of lists. `for` does exactly this: call `iter(thing)` to get an **iterator**, then call `next()` on it repeatedly until it raises `StopIteration`. Any object that implements those two methods works in a `for` loop, in `list()`, in `sum()`, in a comprehension, in `zip` — everywhere.

That single protocol is why a file, a database cursor, a network stream and an infinite mathematical sequence can all be used identically, and why you should write functions that accept "an iterable" rather than "a list."

protocol.py — the loop, unrolledthis is all it is

```python
items = [10, 20, 30]

it = iter(items)             # list -> list_iterator
while True:
    try:
        x = next(it)         # fetch one
    except StopIteration:    # the agreed "no more" signal
        break
    print(x)

# Your own class joins in by implementing the two methods:
class Countdown:
    def __init__(self, start): self.start = start
    def __iter__(self):       return self            # I am my own iterator
    def __next__(self):
        if self.start <= 0: raise StopIteration
        self.start -= 1
        return self.start + 1

list(Countdown(3))           # [3, 2, 1]
```

### 7.2 Generators: iterators without the boilerplate

Writing that class is tedious. `yield` does it for you: a function containing `yield` returns a generator, and **its execution pauses at each yield and resumes where it left off**.

**Figure 7.1 — a generator is a function with a pause button**The frame (its local variables and its position) persists between calls. That is why a generator can model an infinite sequence in 192 bytes: it stores *where it is*, not *what it produced*.

./gen.pyreal output

```
  created: <generator object countdown at 0x7fb7454d19c0>
  generator starts only when you ask for the first item
  next(g) -> 3
  next(g) -> 2
  rest    -> [1]
  next(g) after exhaustion -> StopIteration

  LAZINESS: find the first square over a million without building anything
  1002001 found in 37 us from an INFINITE sequence

  MEMORY:
    list      8,448,728 bytes
    generator       192 bytes

  ONE-SHOT: a generator is exhausted after one pass
    sum(g2) = 6   then sum(g2) again = 0  <- empty!
```

Read those four results again — each is a rule

1. **Nothing runs until you ask.** The `print` inside the function appeared *after* "created", not before. Generators are lazy by construction.
2. **Infinite is fine.** `itertools.count(1)` never ends, yet finding the first square over a million took 37 microseconds and no memory, because only the values actually needed were produced.
3. **8.4 MB versus 192 bytes** — a 44,000× memory difference for the same sequence. This is how you process files larger than RAM.
4. **They are one-shot.** `sum(g)` twice gives the answer and then zero. This is the one real trap: if you need the data twice, keep a list, or call the generator function again.

pipeline.py — the pattern that handles files bigger than memoryproduction shape

```python
def read_lines(path):
    with open(path, encoding="utf-8") as f:
        for line in f:                 # a file IS an iterator of lines
            yield line.rstrip("\n")    # one line in memory at a time

def parse(lines):
    for line in lines:
        if not line or line.startswith("#"):
            continue
        name, _, value = line.partition("=")
        yield name.strip(), value.strip()

def numeric(pairs):
    for name, value in pairs:
        try:
            yield name, float(value)
        except ValueError:
            continue                   # skip non-numeric rows

# Nothing has been read yet. The whole pipeline is assembled lazily:
settings = dict(numeric(parse(read_lines("huge.cfg"))))
#              ^ only HERE does any file I/O happen, one line at a time
```

Each stage is testable on its own, the memory used is one line regardless of file size, and you can insert, remove or reorder stages without touching the others. **This composability is why generators are considered Python's best design feature**, and the same shape underlies `itertools`, async iteration, and most data-processing libraries.

| From `itertools` | Does |
| --- | --- |
| `chain(a, b)` | Treat several iterables as one |
| `islice(it, 10)` | Take the first 10 — slicing for things you cannot index |
| `pairwise(xs)` | Sliding pairs: (x0,x1), (x1,x2), … |
| `batched(xs, 100)` (3.12+) | Fixed-size chunks — exactly what you want for bulk inserts and API calls |
| `groupby(xs, key)` | Group *consecutive* runs — sort first, or it will surprise you |
| `product`, `permutations`, `combinations` | Combinatorics without nested loops |
| `count`, `cycle`, `repeat` | Infinite sequences — always pair with `islice` or a condition |

Part 08

## Classes and the Data Model

Python's object system is unusual: rather than privileged syntax, it is a set of named hooks that *you* can implement. Learning the hook names is learning the language.

### 8.1 A class, and what it costs

classes.pyreference

```python
class Account:
    """A bank account. The docstring is the first thing in the class."""

    interest_rate = 0.02              # CLASS attribute: shared by all instances

    def __init__(self, owner: str, balance: float = 0.0) -> None:
        self.owner = owner            # INSTANCE attributes: one per object
        self._balance = balance       # leading _ means "internal, don't touch"

    def deposit(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("deposit must be positive")
        self._balance += amount

    @property                          # access it like an attribute...
    def balance(self) -> float:        # ...but it runs this code
        return round(self._balance, 2)

    @classmethod                       # an alternative constructor
    def from_string(cls, text: str) -> "Account":
        owner, amount = text.split(",")
        return cls(owner, float(amount))

    @staticmethod                      # related, but needs no self or cls
    def is_valid_owner(name: str) -> bool:
        return bool(name.strip())

    def __repr__(self) -> str:         # what you see in the REPL and in logs
        return f"Account(owner={self.owner!r}, balance={self.balance})"
```

Gotcha — class attributes are shared, and that bites exactly like the mutable default

```python
class Basket:
    items = []                    # ONE list, shared by every instance
    def add(self, x): self.items.append(x)

a, b = Basket(), Basket()
a.add("apple")
b.items                           # ['apple']  <- b sees it too!
```

Same root cause as Part 2.4: the list is created once, when the `class` body executes. Mutable state belongs in `__init__` (`self.items = []`), which runs per instance. Class attributes are for genuinely shared constants — and note that `self.interest_rate = 0.05` does *not* change the class attribute, it creates an instance attribute that shadows it.

### 8.2 The data model: making your objects behave like built-ins

| You write | Python calls | Implement it when |
| --- | --- | --- |
| `repr(x)`, the REPL | `__repr__` | **Always.** Unambiguous, ideally reconstructable. Your future debugging self will thank you |
| `str(x)`, `print(x)`, f-strings | `__str__` | The object has a friendly human form distinct from its repr |
| `x == y` | `__eq__` | Value equality makes sense. **Then you must define `__hash__` too** |
| `x < y`, `sorted()` | `__lt__` (+ `@total_ordering`) | There is a natural order |
| `len(x)`, `if x:` | `__len__`, `__bool__` | It is a container or has an "empty" state |
| `x[k]`, `x[k] = v` | `__getitem__`, `__setitem__` | Indexing or key lookup is natural |
| `for i in x` | `__iter__` | It is iterable (Part 7) |
| `k in x` | `__contains__` | Membership should be fast or meaningful |
| `x + y`, `x * n` | `__add__`, `__mul__` | Arithmetic is genuinely meaningful (vectors, money, durations) |
| `with x:` | `__enter__`, `__exit__` | It manages a resource (Part 9) |
| `x(…)` | `__call__` | The object behaves like a function |
| `x.missing` | `__getattr__` | Proxies and lazy loading — powerful, easily abused |

Why this design matters

In many languages, `len()`, `+` and `for` work on built-in types because the compiler says so. In Python they work on *anything that implements the hook*. That is why `numpy` arrays can support `a + b` elementwise, why `pathlib` can overload `/` to join paths (`Path("a") / "b"`), and why your own class can be a drop-in replacement for a list.

The discipline is restraint: implement the hooks that make your object *honest*, not clever. `__add__` on a Money class, yes. `__add__` meaning "send this email", no — surprising operator behaviour is one of the few ways to make Python genuinely unreadable.

### 8.3 Dataclasses: stop writing `__init__`

by hand30 lines

```python
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y
    def __repr__(self):
        return (f"Point(x={self.x!r}, "
                f"y={self.y!r})")
    def __eq__(self, other):
        if not isinstance(other, Point):
            return NotImplemented
        return (self.x, self.y) == \
               (other.x, other.y)
    def __hash__(self):
        return hash((self.x, self.y))
```

with dataclasses4 lines, identical

```python
from dataclasses import dataclass, field

@dataclass(frozen=True, slots=True)
class Point:
    x: float
    y: float

# frozen=True  -> immutable + hashable
# slots=True   -> less memory, faster
# order=True   -> adds < > <= >=

@dataclass
class Basket:
    items: list[str] = field(
        default_factory=list)   # the fix
```

`field(default_factory=list)` is how a dataclass avoids the mutable-default trap: the factory is called once *per instance*. A plain `items: list = []` in a dataclass is refused outright with a `ValueError` — the language learned from that mistake.

Which "record" type to use — the decision in one table

| Use | When |
| --- | --- |
| `dict` | Keys are data (dynamic, come from JSON, vary per record) |
| `@dataclass` | **Default choice** for a fixed set of named fields in your own code |
| `NamedTuple` | Immutable, must behave like a tuple (unpacking, indexing, legacy APIs) |
| `pydantic.BaseModel` | Data crosses a trust boundary and must be *validated and coerced* — API payloads, config files |
| Plain class | Behaviour dominates over data; the fields are an implementation detail |

### 8.4 Inheritance, composition and the MRO

inheritance.pyuse sparingly

```python
class Animal:
    def __init__(self, name): self.name = name
    def speak(self) -> str:   raise NotImplementedError

class Dog(Animal):
    def speak(self) -> str:   return "Woof"

class Puppy(Dog):
    def speak(self) -> str:
        return super().speak() + "!"      # call up the chain, never Dog.speak(self)

# The Method Resolution Order is computed once and is inspectable:
Puppy.__mro__   # (Puppy, Dog, Animal, object)
```

Prefer composition — and the one rule for when inheritance is right

Inheritance couples your class to its parent's *implementation*, not just its interface: a change to the base class can break every subclass, which is why deep hierarchies become unmaintainable. The test that actually works is the **Liskov substitution** one: *can any code that works with the parent be handed the child and still be correct?* If not, you want composition (hold an instance as an attribute) or a protocol.

Python gives you better tools than inheritance for most of what people use it for:

- **Duck typing** — if it has the methods, it works; no base class needed.
- **`typing.Protocol`** — a structural interface that is checked statically, with no runtime inheritance at all (Part 12).
- **`abc.ABC`** — when you genuinely want to *forbid* instantiating an incomplete subclass.

For multiple inheritance, Python uses **C3 linearisation** to produce a consistent MRO, and `super()` follows that order rather than jumping to a named parent. It works, it is well-defined, and in a diamond hierarchy it still requires every class to cooperate via `super()`. If you are reasoning hard about an MRO, that is usually a design smell rather than a puzzle to solve.

Part 09

## Errors, Exceptions and Context Managers

Python's philosophy is that errors should be loud, specific and handled where there is enough information to do something about them. Most bad Python I have read gets this exactly backwards.

### 9.1 EAFP: ask forgiveness, not permission

LBYL — "look before you leap"other languages

```python
import os
if os.path.exists(path):
    with open(path) as f:       # the file can be
        data = f.read()         # deleted in between!
else:
    data = ""

if "key" in d:
    v = d["key"]
else:
    v = default
```

EAFP — the Python waypreferred

```python
try:
    with open(path) as f:
        data = f.read()
except FileNotFoundError:       # no race: either it
    data = ""                   # opened or it didn't

v = d.get("key", default)
# or, when you want the error:
try:    v = d["key"]
except KeyError:
    raise ConfigError(...) from None
```

what exceptions actually costreal output

```
  LBYL hit          31 ns per call
  EAFP hit          22 ns per call
  LBYL miss         24 ns per call
  EAFP miss         88 ns per call
  -> exceptions are nearly free when they do NOT fire, expensive when they do
```

So the performance rule is precise rather than folkloric: **a `try` block that does not raise is *cheaper* than an explicit check** (22 ns vs 31 ns here, because the check itself costs work), while raising costs about 4× a check. EAFP is therefore the right default for the common case where failure is rare — and a bad choice inside a tight loop where failure is the norm.

The deeper reason EAFP wins: race conditions

`if os.path.exists(path): open(path)` contains a gap between the check and the use. Another process can delete the file in that gap, and your "safe" code raises anyway — this is a TOCTOU (time-of-check to time-of-use) bug, and the same shape causes real security vulnerabilities when the resource is a file being replaced by a symlink. `try: open(path)` has no gap: the operating system performs the check and the open as one atomic operation.

### 9.2 Handling exceptions properly

exceptions.py — the full shape, and the five rulesreference

```python
class ConfigError(Exception):
    """Raised when the configuration file cannot be used."""   # your own types

def load_config(path):
    try:
        with open(path, encoding="utf-8") as f:
            raw = f.read()
    except FileNotFoundError:
        raise ConfigError(f"no config at {path}") from None     # hide the cause
    except PermissionError as exc:
        raise ConfigError(f"cannot read {path}") from exc       # keep the chain
    else:
        print("read succeeded")      # runs only if NO exception was raised
    finally:
        print("always runs")         # cleanup, even on an exception or a return

    try:
        return json.loads(raw)
    except json.JSONDecodeError as exc:
        raise ConfigError(f"{path} line {exc.lineno}: {exc.msg}") from exc
```

Five rules that separate good error handling from bad

1. **Never write a bare `except:`.** It catches `KeyboardInterrupt` and `SystemExit` too, so your program cannot be stopped with Ctrl-C. If you truly need everything, write `except Exception:`.
2. **Catch the narrowest type you can handle.** `except Exception` around five lines hides typos (`NameError`) and logic bugs as if they were expected failures. This is the single most common cause of "it silently does nothing."
3. **Never swallow silently.** `except Exception: pass` is how a bug survives to production. At minimum `logging.exception("...")`, which records the traceback.
4. **Translate at boundaries, and use `raise … from exc`.** Callers of `load_config` should not have to catch `JSONDecodeError`; they should catch `ConfigError`. The `from` clause preserves the original traceback, which is what you need when debugging.
5. **Use `finally` (or a context manager) for cleanup**, never a line after the `try` block — that line does not run when an exception propagates.

### 9.3 Context managers: the `with` statement

context.py — guaranteed cleanup, two ways to write oneuse everywhere

```python
with open("data.txt") as f:        # closes the file even if the body raises
    process(f)

# Several at once (3.10+ allows parentheses for long lists):
with (open("in.txt") as src, open("out.txt", "w") as dst):
    dst.write(src.read())

# 1. Your own, as a class:
class Timer:
    def __enter__(self):
        self.start = time.perf_counter()
        return self                      # whatever 'as x' binds
    def __exit__(self, exc_type, exc, tb):
        self.elapsed = time.perf_counter() - self.start
        print(f"took {self.elapsed*1000:.1f} ms")
        return False                     # False = do not suppress the exception

# 2. Your own, as a generator (usually nicer):
from contextlib import contextmanager
@contextmanager
def temporary_setting(obj, name, value):
    old = getattr(obj, name)
    setattr(obj, name, value)
    try:
        yield obj                        # the body of the 'with' runs here
    finally:
        setattr(obj, name, old)          # restored even if the body raises
```

Useful ones already in the standard library: `contextlib.suppress(FileNotFoundError)` (a readable one-line try/except/pass where it *is* appropriate), `contextlib.closing`, `tempfile.TemporaryDirectory`, `decimal.localcontext`, and the lock objects in `threading`. If a resource must be released — a file, a socket, a lock, a database transaction — there should be a `with` around it.

Part 10

## Modules, Packages and Environments

This is where Python is weakest and where beginners lose the most time. Thirty minutes here saves a week of "it works on my machine."

### 10.1 Imports and how Python finds them

imports.pyreference

```python
import json                       # the whole module: json.loads(...)
import numpy as np                # with an alias
from pathlib import Path          # one name from it
from collections import Counter, defaultdict
from . import sibling             # relative import, INSIDE a package only

# Never: from module import *     — pollutes your namespace, hides origins,
#                                   and breaks every linter and reader

if __name__ == "__main__":        # runs only when executed directly,
    main()                        # not when imported. Every script wants this.
```

sys.path — the search order, in orderreal output

```
  (current dir)                              <- YOUR files win over everything
  /usr/local/lib/python313.zip
  /usr/local/lib/python3.13                  <- the standard library
  /usr/local/lib/python3.13/lib-dynload
  /root/.local/lib/python3.13/site-packages
  /usr/local/lib/python3.13/site-packages    <- installed packages
```

Gotcha — naming your file after a module you need

Because the current directory comes **first**, a file called `random.py`, `json.py`, `email.py` or `types.py` in your project shadows the standard library module of that name. The symptom is bewildering: `import random` succeeds, and then `random.randint` raises `AttributeError`. The same applies to a stray `__pycache__` of a file you deleted.

**Check with `print(module.__file__)`** whenever an import behaves impossibly — it tells you exactly which file was loaded.

### 10.2 Virtual environments — the non-negotiable habit

Why you must never `pip install` into the system Python

Project A needs `library==1.4`; project B needs `library==2.0`. Installed globally, one of them breaks — and on Linux, your operating system also depends on the system Python, so a global install can break *system tools*. Modern Python refuses system installs by default for exactly this reason (the "externally-managed-environment" error people hit and then override with `--break-system-packages`, which does what it says).

A **virtual environment** is a directory containing its own `python` and its own `site-packages`. Activating it puts that `python` first on your PATH. That is the entire mechanism — no magic, and you can delete it with `rm -rf .venv` and rebuild it in seconds.

creating and inspecting onereal output

```
$ python3 -m venv .venv
$ ls .venv
bin  include  lib
$ .venv/bin/python3 -c "import sys; print(sys.executable)"
/tmp/demoproj/.venv/bin/python3
$ .venv/bin/python3 -c "import sys; print([p for p in sys.path if 'site-packages' in p])"
['/tmp/demoproj/.venv/lib/python3.13/site-packages']
```

the workflow, every project, every timememorise

```bash
cd myproject
python3 -m venv .venv                 # create (once)
source .venv/bin/activate             # Windows: .venv\Scripts\activate
python -m pip install requests        # 'python -m pip', not bare 'pip'
python -m pip freeze > requirements.txt
deactivate

# Anyone else (or you, on another machine):
python3 -m venv .venv && source .venv/bin/activate
python -m pip install -r requirements.txt

# Add .venv/ to .gitignore. NEVER commit it.
```

| Tool | What it is | Use when |
| --- | --- | --- |
| `venv` + `pip` | Built in, no install needed | **Always correct.** Learn this first — everything else is a wrapper over the same idea |
| `uv` | A very fast Rust-based installer and resolver, drop-in for pip/venv | You want speed and a lockfile; increasingly the default choice in new projects |
| `poetry` / `pdm` / `hatch` | Project managers: dependencies, lockfile, build, publish | You are publishing a library or want reproducible locks with one tool |
| `conda` / `mamba` | Manages non-Python dependencies too (compilers, CUDA, BLAS) | Scientific stacks where binary compatibility is the hard part |
| `pipx` | Installs *applications* in their own isolated environments | Command-line tools (`black`, `ruff`) you want on your PATH but not in a project |

A project layout that will not fight you

```text
myproject/
├── pyproject.toml        # metadata, dependencies, tool config — the modern standard
├── README.md
├── .gitignore            # .venv/, __pycache__/, *.pyc, .env
├── src/
│   └── mypackage/        # 'src layout': forces you to test the INSTALLED package,
│       ├── __init__.py   #  so you catch packaging bugs before your users do
│       ├── core.py
│       └── cli.py
└── tests/
    └── test_core.py
```

Then `python -m pip install -e .` installs your package in editable mode, and imports work identically in tests, scripts and production. This layout eliminates the most common beginner packaging problem — code that imports fine from the project root and fails everywhere else.

Part 11

## Files, JSON and the Encoding Problem

### 11.1 Paths and files

files.py — pathlib, and always with an explicit encodingreference

```python
from pathlib import Path

p = Path("data") / "raw" / "input.csv"     # '/' joins, cross-platform
p.exists(), p.suffix, p.stem, p.parent      # True, '.csv', 'input', Path('data/raw')
p.parent.mkdir(parents=True, exist_ok=True)

text = p.read_text(encoding="utf-8")        # small files: one line
p.write_text(text, encoding="utf-8")

with open(p, encoding="utf-8") as f:        # big files: stream, never .read()
    for line in f:                          # one line in memory at a time
        process(line.rstrip("\n"))

for csv_file in Path("data").rglob("*.csv"):     # recursive glob
    print(csv_file)

# Writing safely: temp file + atomic rename, so a crash cannot corrupt the original
tmp = p.with_suffix(".tmp")
tmp.write_text(new_content, encoding="utf-8")
tmp.replace(p)                               # atomic on the same filesystem
```

Gotcha — always pass `encoding=`

Without it, Python uses a platform-dependent default: UTF-8 on modern Linux and macOS, but historically `cp1252` on Windows. The result is code that works for you and raises `UnicodeDecodeError` for a colleague, or silently mangles accented characters. **Write `encoding="utf-8"` on every text `open()`, every time.** (Python 3.15 is moving toward UTF-8 as the universal default, and you can opt in today with `PYTHONUTF8=1` — but explicit still beats implicit in code other people will run.)

And know the two-layer model: **`str` is text** (a sequence of Unicode code points); **`bytes` is data**. `"héllo".encode("utf-8")` gives 6 bytes for 5 characters. Files, sockets and subprocesses deal in bytes; your program should deal in `str` and convert at the boundary. Mixing them is the source of nearly every Unicode error.

### 11.2 JSON and CSV

formats.pyreference

```python
import json, csv
from pathlib import Path

# --- JSON ---
data = {"name": "Ada", "scores": [90, 85], "active": True, "note": None}
Path("out.json").write_text(json.dumps(data, indent=2), encoding="utf-8")
loaded = json.loads(Path("out.json").read_text(encoding="utf-8"))

# Python -> JSON: dict->object, list/tuple->array, str->string, True->true,
#                 None->null. Sets, dates and your own classes are NOT
#                 serialisable: convert them, or pass default=...
json.dumps({"when": datetime.now()}, default=str)

# --- CSV: use the module, never line.split(",") ---
with open("people.csv", newline="", encoding="utf-8") as f:
    for row in csv.DictReader(f):          # rows as dicts, header-driven
        print(row["name"], int(row["age"]))

with open("out.csv", "w", newline="", encoding="utf-8") as f:
    w = csv.DictWriter(f, fieldnames=["name", "age"])
    w.writeheader()
    w.writerows([{"name": "Ada", "age": 36}])
```

Gotcha — `line.split(",")` is not a CSV parser

Real CSV files contain quoted fields with commas inside them (`"Smith, Ada",36`), embedded newlines, doubled quotes as escapes, and a BOM at the start if they came from Excel. Splitting on commas silently corrupts all of these. The `csv` module handles every case, costs one extra import, and `newline=""` is required in the `open()` call so that the module can manage line endings itself.

For anything beyond a few thousand rows of numeric data, use `pandas.read_csv` (or `polars`) — it is implemented in C, handles types and missing values, and is typically 10–100× faster than a Python loop.

Part 12

## Type Hints: Catching Bugs Before You Run

Python is dynamically typed and always will be. Type hints are optional annotations that a separate tool checks — and in a codebase above a few thousand lines they stop being optional in practice.

typed.py — a program with two type bugsruns, then explodes

```python
def average(values: list[float]) -> float:
    return sum(values) / len(values)

def label(n: int) -> str:
    return "big" if n > 10 else "small"

scores = [90, 85, "77"]          # a string snuck in
print(average(scores))           # runs, then explodes at run time
print(label("12"))               # wrong type, silently "works"
```

mypy --strict, before runningreal output

```
typed.py:8: error: Argument 1 to "average"
  has incompatible type "list[object]";
  expected "list[float]"  [arg-type]
typed.py:9: error: Argument 1 to "label"
  has incompatible type "str";
  expected "int"  [arg-type]
Found 2 errors in 1 file
```

python3 typed.pyreal output

```
    return sum(values) / len(values)
           ~~~^^^^^^^^
TypeError: unsupported operand type(s)
  for +: 'int' and 'str'

(and the second bug produced NO error at
 all — label("12") returned "small",
 silently wrong)
```

The checker found **both** bugs, in milliseconds, without executing anything. The runtime found one of them, late, and let the other through — which is the case that matters, because a wrong answer is worse than a crash.

hints.py — the syntax you will actually usemodern style

```python
from collections.abc import Iterable, Callable, Sequence
from typing import Optional, Any, Protocol, TypeVar, Literal, TypedDict

def greet(name: str, times: int = 1) -> str: ...
def totals(xs: list[int]) -> dict[str, float]: ...     # 3.9+: builtin generics
def find(xs: list[int], t: int) -> int | None: ...     # 3.10+: '|' for unions
def apply(f: Callable[[int, int], int], a: int) -> int: ...

# Accept the widest type you can, return the most specific:
def summarise(values: Iterable[float]) -> list[float]: ...   # NOT list[float] in

T = TypeVar("T")
def first(xs: Sequence[T]) -> T | None:                 # generic, preserves type
    return xs[0] if xs else None

class Named(Protocol):             # STRUCTURAL typing: no inheritance needed
    name: str                      # anything with a .name str satisfies this
def show(x: Named) -> str: return x.name

Mode = Literal["r", "w", "a"]      # only these three strings are valid
class Row(TypedDict):              # a dict with known keys
    name: str
    age: int
```

Why bother, and what it costs

**What you get:** errors caught before running; editors that actually autocomplete and rename correctly; function signatures that document themselves and cannot drift from the code; and safe refactoring in a large codebase — change a return type and the checker lists every call site that now breaks. Large Python codebases at Dropbox, Instagram and elsewhere adopted this for exactly that reason.

**What it costs:** more typing; occasional fights with the checker over dynamic code that is genuinely correct; and a real risk of over-engineering signatures. **Hints are not enforced at run time** — `label("12")` still runs. If you need runtime validation of external data, use `pydantic`, which uses the same annotations to actually check and coerce.

**The pragmatic policy** most teams land on: annotate every public function signature; skip obvious local variables; start with plain `mypy` (not `--strict`) on new code; add `disallow_untyped_defs` per-module as you clean up; and never let the checker's complaints push you into writing `Any` everywhere, which gives you the costs without the benefits.

Part 13

## Testing, Debugging and Logging

The three habits that turn scripts into software. Each takes an hour to learn and repays it in the first week.

### 13.1 pytest

test_stats.py — the whole framework you need on day onerun with: pytest -q

```python
import pytest
from stats import mean, median

def test_mean_basic():                     # name it test_*, that is the whole rule
    assert mean([1, 2, 3]) == 2            # a plain assert — pytest rewrites it

def test_mean_empty_raises():
    with pytest.raises(ValueError, match="empty"):
        mean([])

@pytest.mark.parametrize("values,expected", [    # one test, many cases
    ([1], 1),
    ([1, 3], 2),
    ([3, 1, 2], 2),
    ([1, 2, 3, 4], 2.5),
])
def test_median(values, expected):
    assert median(values) == expected

@pytest.fixture                            # reusable setup, torn down after
def tmp_config(tmp_path):                  # tmp_path is built in
    p = tmp_path / "cfg.json"
    p.write_text('{"debug": true}')
    return p
```

pytest -q (with one deliberately wrong assertion)real output

```
......F                                                                  [100%]
=================================== FAILURES ===================================
___________________________ test_deliberate_failure ____________________________

    def test_deliberate_failure():
>       assert mean([1, 2, 3, 4]) == 3
        ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E       assert 2.5 == 3
E        +  where 2.5 = mean([1, 2, 3, 4])

test_stats.py:21: AssertionError
=========================== short test summary info ============================
FAILED test_stats.py::test_deliberate_failure - assert 2.5 == 3
1 failed, 6 passed in 0.01s
```

Note what pytest did with a plain `assert`: it **rewrote it to show both sides** — `assert 2.5 == 3`, *and* where the 2.5 came from. No special assertion methods to learn, and the four parametrised cases ran as four separate tests, so a failure names the exact input.

What to test, when you have limited time

1. **Every bug you fix.** Write the failing test first, then fix it. This is the highest-value testing rule in existence: it proves the diagnosis and stops the bug returning.
2. **Boundaries:** empty, one item, the maximum, zero, negative, `None`, duplicates. Most bugs live at edges, not in the middle.
3. **The error paths.** Everyone tests the happy path; almost nobody tests what happens when the file is missing or the API returns 500 — which is precisely where production fails.
4. **Anything with tricky logic**: date arithmetic, money, parsing, concurrency, anything with an `and`/`or` chain.

Useful extras once the basics are in place: `pytest-cov` for coverage (aim to *look at* what is uncovered, not to hit a number), `pytest -x --lf` to stop at the first failure and re-run just the last failures, `monkeypatch` and `unittest.mock` for isolating external services, and `hypothesis` for property-based testing — which generates thousands of inputs and shrinks any failure to a minimal example, and routinely finds edge cases humans never think of.

### 13.2 Debugging and logging

debug.pythree levels of tool

```python
# 1. print — fine for five minutes. Use f-string '=' so you see the name:
print(f"{user_id=} {len(items)=} {config.get('mode')=}")

# 2. breakpoint() — the real debugger, built in since 3.7:
def process(order):
    breakpoint()        # drops into pdb here
    ...
#   n next · s step into · c continue · l list · p expr print · pp pretty
#   w where (the stack) · u/d up and down frames · q quit

# 3. logging — what production code uses instead of print:
import logging
logger = logging.getLogger(__name__)      # one per module, by convention

def charge(order_id: str, amount: float) -> None:
    logger.info("charging order %s for %.2f", order_id, amount)   # lazy %s!
    try:
        ...
    except PaymentError:
        logger.exception("charge failed for %s", order_id)   # logs the traceback
        raise

# configure ONCE, in your entry point only:
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)-8s %(name)s: %(message)s",
)
```

| `print` | `logging` |
| --- | --- |
| Always on, or you delete the lines | Levels: silence DEBUG in production with one setting |
| Goes to stdout, mixing with real output | Routes to files, stderr, syslog, a log aggregator |
| No timestamp, no source | Timestamp, module, line, thread — automatically |
| Formats the string even if nobody reads it | `logger.info("x %s", y)` formats only if that level is enabled |

**The rule:** `print` is for a program's actual output. `logging` is for telling you what the program is doing. A library should *never* call `basicConfig` or print — it creates a logger and lets the application decide where output goes.

Part 14

## Performance: Why Python Is Slow, and the Seven Fixes

Python is roughly 10–100× slower than C for raw computation. That is a consequence of real design decisions, it is usually irrelevant, and when it *is* relevant the fixes are large and well understood.

### 14.1 Where the time goes

Why `a + b` costs so much more than in C

In C, adding two integers is one machine instruction. In CPython the same line means: fetch two *objects* (pointer indirection), look up the type of each, find the `__add__` implementation, check for overflow and allocate a **new object** for the result, adjust reference counts, and push it on the interpreter's value stack — all driven by a bytecode dispatch loop that must decode each instruction.

Roughly five virtual instructions, each a C function call with type checks, for one addition. The costs are therefore: **interpretation overhead** (dispatch), **dynamic typing** (every operation must discover its types at run time), **object boxing** (28 bytes and an allocation for an integer), and **pointer chasing** (a list of ints is a list of pointers to scattered objects, which defeats the CPU cache).

None of this is accidental. It is the price of a language where you can write `sorted(xs, key=len)` without declaring anything, swap an implementation at run time, and never think about memory. Python 3.11–3.13 have clawed back a significant fraction through a specialising adaptive interpreter, and the remaining gap is structural.

### 14.2 The seven fixes, in order of payoff

Measure first — Amdahl's law is not optional

What optimising one part actually buys you

$$ S\_{\\text{total}} = \\frac{1}{(1-p) + \\dfrac{p}{s}} $$

Make a function that is 5% of runtime *infinitely* fast and the program gets 5.3% faster. Make the function that is 80% of runtime twice as fast and it gets 67% faster. You cannot tell which is which by reading the code, which is why every optimisation starts with `cProfile`.

cProfile output: two functions doing the same jobreal output

```
   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
        2    0.000    0.000    0.119    0.060 {built-in method builtins.sum}
        1    0.000    0.000    0.119    0.119 prof.py:2(slow_lookup)
      989    0.119    0.000    0.119    0.000 prof.py:3(<genexpr>)
        1    0.001    0.001    0.002    0.002 prof.py:4(fast_lookup)
      989    0.000    0.000    0.000    0.000 prof.py:6(<genexpr>)
```

Read `tottime` (time in that function alone) to find the hot spot and `cumtime` (including everything it calls) to find the expensive *path*. Here the profiler says `slow_lookup` took 0.119 s and `fast_lookup` 0.002 s for identical results — a 60× difference, visible in one command.

#### 1Fix the data structure — up to 160,000×

Part 6's measurement. A `list` membership test inside a loop is the most common accidental O(n²) in Python. One line — `lookup = set(items)` — outside the loop.

#### 2Fix the algorithm — unbounded

@functools.cache on a naive recursive fibonaccireal output

```
  fib(25): plain      6.2 ms   lru_cache  0.007 ms       868x
  fib(30): plain     67.3 ms   lru_cache  0.008 ms      8313x
  fib(32): plain    174.5 ms   lru_cache  0.005 ms    33808x
```

Exponential became linear by adding one decorator line. Note how the speed-up *grows* with n — that is the signature of a complexity change rather than a constant-factor win, and it is why algorithmic fixes dominate everything else on this list.

#### 3Avoid accidental quadratic string building

building a string of n characters, three waysreal output

```
       n    += (refcount 1)     += (aliased)    list+join
   20000             0.5 ms           2.1 ms       0.4 ms
   40000             1.0 ms          13.4 ms       0.8 ms
   80000             2.6 ms          86.1 ms       3.1 ms
```

**Figure 14.2 — the same operation, linear or quadratic depending on something invisible**The only difference between the red and blue lines is whether a second name referred to the string inside the loop. Nothing at the call site tells you which case you are in, and the fast one depends on a CPython implementation detail absent from other Python implementations. The green line needs no such luck.

The subtlety almost every tutorial gets wrong

You will be told "`s += x` in a loop is O(n²) because strings are immutable." Look at the first column: it is **linear**. CPython has an optimisation that resizes a string in place when nothing else references it.

Now look at the middle column, where a second name holds a reference: 2.1 → 13.4 → 86.1 ms as n doubles — **roughly 4× per doubling, which is textbook O(n²)**. The optimisation silently stopped applying.

So the real lesson is sharper than the folklore: the fast case depends on a CPython implementation detail that you cannot see at the call site and that does not exist on PyPy or other implementations. **Use `"".join(parts)` and the question never arises.** This is also a good general warning: performance advice that is true "because of how it works internally" needs re-measuring on your actual version.

#### 4Move the loop into C — 7–13× here, often far more

element-wise c\[i\] = a\[i\]\*b\[i\] + 1 over 2,000,000 floatsreal output

```
  list comprehension      98.5 ms
  numpy vectorised         7.4 ms   -> 13x faster
  memory: list of floats 65 MB vs numpy 16 MB
```

Numpy stores raw machine doubles side by side and runs the loop in compiled code, so you pay the interpreter once instead of two million times — and use a quarter of the memory. The same principle covers `pandas`/`polars` for tables, and the general rule: **if you are looping in Python over more than \~100,000 numeric items, you are using the wrong tool.**

#### 5Use the built-ins and the standard library

`sum`, `min`, `max`, `sorted`, `any`, `all`, `str.join`, `collections.Counter`, `bisect`, `heapq` and the `itertools` functions are implemented in C. A hand-written loop that reimplements one of them is slower and longer. `Counter(words).most_common(10)` beats any loop you will write, and `heapq.nlargest(10, xs)` beats `sorted(xs)[:10]` when the list is large.

#### 6Reduce per-object overhead

\_\_slots\_\_ on a two-field classreal output

```
  normal instance  48 bytes + 296 for its __dict__ = 344
  __slots__ instance 48 bytes (no __dict__)
  100k normal objects: 12.8 MB     100k slotted: 8.8 MB  (1.5x)
```

`__slots__` (or `@dataclass(slots=True)`) removes the per-instance dictionary. Worth doing when you have millions of small objects; irrelevant otherwise, and it blocks adding attributes dynamically.

#### 7Only then: a faster runtime or compiled extension

| Option | Typical gain | Cost |
| --- | --- | --- |
| **PyPy** (a JIT-compiling Python) | 2–10× on pure-Python hot loops | Different runtime; some C extensions unsupported or slower |
| **Numba** (`@njit` on numeric functions) | 10–100× on array maths | A restricted subset of Python; compile time on first call |
| **Cython** / **mypyc** | 2–50× with type annotations | A build step; your code becomes partly not-Python |
| **Rust via PyO3** / C extension | Up to C speed | Another language, another toolchain, FFI bugs |
| **Just use a database** | Often the real answer | Think before reaching for exotic tools: an index may be the fix |

**Figure 14.1 — four ways to do the same arithmetic**The 7× gap between numpy and the loop is the interpreter overhead made visible. The 1.9× gap between the generator expression and the list comprehension is a reminder that an idiom's reputation is not a substitute for measuring: when you only need to *consume* values, materialising them into a list first costs both time and memory.

Part 15

## Concurrency, and the GIL

Python's concurrency story confuses more people than any other topic, because the answer genuinely depends on what your program is waiting for. One measurement settles it.

### 15.1 The Global Interpreter Lock

What the GIL is and why it exists

CPython protects its internal state — crucially every object's reference count — with a single lock. **Only one thread can execute Python bytecode at a time.** Threads still exist and still switch, but they take turns rather than running simultaneously.

It is not laziness. Reference counting on every object would otherwise need an atomic operation per increment, which is slow and would penalise the overwhelmingly common single-threaded case. The GIL made CPython simple, fast for one thread, and safe to extend with C libraries that are not themselves thread-safe. The cost is that a pure-Python CPU-bound program cannot use more than one core.

**The crucial exception:** the GIL is *released* during I/O (file reads, network calls, `time.sleep`) and inside many C extensions such as numpy. So threads help enormously for waiting and not at all for computing.

**Figure 15.1 — the whole GIL question in one picture**Threads are not useless and they are not parallel. They interleave. Whether that helps depends entirely on whether your threads are *computing* (they must take turns) or *waiting* (they can wait simultaneously).

### 15.2 The measurement that decides your choice

CPU-bound: 2 × 8M-iteration loopreal output

```
1 thread (sequential)      498 ms
2 threads (CPU-bound)      515 ms
2 processes (CPU-bound)    301 ms
```

I/O-bound: 8 × 250 ms waitreal output

```
8 sequential waits        2001 ms
8 threads                  252 ms
8 asyncio tasks            252 ms
```

Read those two boxes together — they are the entire decision

**CPU-bound:** threads made it *slower* (515 ms vs 498 ms) because the GIL handoffs cost something and buy nothing. Processes gave a real 1.65× on two cores. **I/O-bound:** eight waits that took two seconds in sequence took 252 ms either with threads or with asyncio — an 8× speed-up, i.e. the full overlap, because waiting does not hold the lock.

| Your work is… | Use | Why |
| --- | --- | --- |
| **Waiting** on network, disk, database, subprocess | `asyncio`, or `ThreadPoolExecutor` | The GIL is released while waiting; thousands of concurrent waits are cheap |
| **Computing** in pure Python | `ProcessPoolExecutor` / `multiprocessing` | Separate interpreters, separate GILs, real cores |
| **Computing** with numpy / pandas / scipy | Vectorise first; then threads can work | Those libraries release the GIL inside their C loops |
| Both, at scale | A task queue (Celery, RQ, Dask) or just more machines | Past one machine, concurrency becomes an architecture question |

### 15.3 The three APIs

concurrency.pythe modern forms

```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor
import asyncio

# 1. THREADS — for waiting. Same interface as processes, so switching is easy.
with ThreadPoolExecutor(max_workers=8) as pool:
    results = list(pool.map(fetch_url, urls))        # order preserved

# 2. PROCESSES — for computing. Arguments and results must be PICKLABLE,
#    and crossing the boundary copies them, so send little, compute a lot.
if __name__ == "__main__":                 # REQUIRED on Windows and macOS spawn
    with ProcessPoolExecutor() as pool:
        results = list(pool.map(heavy_computation, chunks))

# 3. ASYNCIO — for thousands of concurrent waits in ONE thread.
async def fetch(session, url):
    async with session.get(url) as r:      # 'await' = "I'm waiting; run others"
        return await r.text()

async def main(urls):
    async with aiohttp.ClientSession() as s:
        return await asyncio.gather(*(fetch(s, u) for u in urls))

asyncio.run(main(urls))
```

Gotcha — the three ways people break concurrent Python

- **Blocking inside async.** One `time.sleep(1)`, `requests.get()` or heavy computation in a coroutine freezes *every* task, because they share one thread. Use `await asyncio.sleep`, an async HTTP client, or hand the blocking work to `asyncio.to_thread(...)`.
- **Shared mutable state between threads.** `counter += 1` is read-modify-write and can lose updates even under the GIL, because a switch can happen between the bytecodes. Use `threading.Lock`, or better, `queue.Queue` to pass data instead of sharing it.
- **Expecting processes to share memory.** They do not. Each has its own copy; results come back by pickling. A process pool over a huge DataFrame can spend more time copying than computing, and a global that one process modifies is invisible to the others.

And the practical ceiling: `ProcessPoolExecutor()` defaults to one worker per core, each a full interpreter with its own memory. On a 4 GB container, eight workers each loading a 500 MB model will be killed by the OS, not sped up.

What is changing: free-threaded Python

PEP 703 added an officially supported **free-threaded build** of CPython (experimental in 3.13, maturing through 3.14+) that removes the GIL entirely, using biased reference counting and per-object locking instead. On that build, threads *do* run Python bytecode in parallel.

What to do about it today: nothing urgent. Single-threaded code on the free-threaded build is somewhat slower (the per-object synchronisation is not free), the C extension ecosystem is still being made compatible, and the standard build remains the default. But it does mean that "use processes for CPU work" is advice with an expiry date, and that **writing thread-safe code now — passing messages rather than sharing state — is an investment that will pay off.**

Part 16

## Four Real Programs

Complete, working, run. Each one forces several earlier parts to interact, which is the only way the knowledge consolidates.

### 16.1 A streaming log analyser (CLI, generators, regex, Counter)

logstats.py — handles a 50 GB file in constant memorycomplete

```python
#!/usr/bin/env python3
"""Summarise a web server access log. Streams, so file size does not matter."""
from __future__ import annotations
import argparse, re, sys
from collections import Counter
from dataclasses import dataclass
from pathlib import Path
from typing import Iterator

LINE_RE = re.compile(
    r'(?P<ip>\S+) \S+ \S+ \[(?P<ts>[^\]]+)\] '
    r'"(?P<method>[A-Z]+) (?P<path>\S+) [^"]*" (?P<status>\d{3}) (?P<bytes>\d+|-)'
)

@dataclass(frozen=True, slots=True)        # immutable, hashable, memory-lean
class Entry:
    ip: str; method: str; path: str; status: int; size: int

def read_lines(path: Path) -> Iterator[str]:
    with path.open(encoding="utf-8", errors="replace") as f:
        yield from f                        # one line at a time, never .read()

def parse(lines: Iterator[str]) -> Iterator[Entry]:
    for lineno, line in enumerate(lines, 1):
        m = LINE_RE.match(line)
        if not m:
            print(f"  warning: line {lineno} unparsed", file=sys.stderr)
            continue                        # one bad line must not kill the run
        g = m.groupdict()
        yield Entry(g["ip"], g["method"], g["path"], int(g["status"]),
                    0 if g["bytes"] == "-" else int(g["bytes"]))

def main(argv: list[str] | None = None) -> int:
    ap = argparse.ArgumentParser(description=__doc__)
    ap.add_argument("logfile", type=Path)
    ap.add_argument("-n", "--top", type=int, default=3)
    ap.add_argument("--errors-only", action="store_true")
    args = ap.parse_args(argv)
    if not args.logfile.exists():
        print(f"error: no such file: {args.logfile}", file=sys.stderr)
        return 2                            # exit codes: 0 ok, 1 no data, 2 usage

    entries = parse(read_lines(args.logfile))
    if args.errors_only:
        entries = (e for e in entries if e.status >= 400)   # still lazy

    paths, statuses, ips = Counter(), Counter(), Counter()
    total = bytes_sent = 0
    for e in entries:
        paths[e.path] += 1; statuses[e.status] += 1; ips[e.ip] += 1
        total += 1; bytes_sent += e.size
    if not total:
        print("no matching entries"); return 1

    print(f"{total} requests, {bytes_sent/1024:.1f} KB sent")
    print(f"error rate: {sum(c for s,c in statuses.items() if s>=400)/total:.1%}")
    for title, counter in (("paths", paths), ("statuses", statuses), ("clients", ips)):
        top = ", ".join(f"{k} ({v})" for k, v in counter.most_common(args.top))
        print(f"  top {title}: {top}")
    return 0

if __name__ == "__main__":
    raise SystemExit(main())                # the testable entry-point pattern
```

./logstats.py (one line of the input is deliberately corrupt)real output

```
$ python3 logstats.py access.log
  warning: line 5 unparsed
7 requests, 16.1 KB sent
error rate: 28.6%
  top paths: /index.html (3), /api/users (3), /missing (1)
  top statuses: 200 (4), 201 (1), 404 (1)
  top clients: 10.0.0.1 (4), 10.0.0.2 (2), 10.0.0.3 (1)

$ python3 logstats.py access.log --errors-only -n 2
  warning: line 5 unparsed
2 requests, 0.0 KB sent
error rate: 100.0%
  top paths: /missing (1), /api/users (1)

$ python3 logstats.py --help
usage: logstats.py [-h] [-n TOP] [--errors-only] logfile

Summarise a web server access log. Streams, so file size does not matter.
```

Six decisions in that program worth naming

1. **`main(argv)` returning an int, called via `SystemExit(main())`.** This makes the whole program testable: `assert main(["access.log"]) == 0` in a test, with no subprocess.
2. **Generators all the way down.** `read_lines → parse → filter → count` never holds more than one line, so the same script works on a log bigger than RAM.
3. **Bad input is reported and skipped**, to `stderr` so it does not pollute the piped output. A parser that dies on line 5 of 10 million is useless.
4. **Exit codes mean something** — 0 success, 1 no data, 2 usage error — so the script composes with shell scripts and CI.
5. **`argparse` gives `--help`, type conversion and error messages free.** Hand-rolling `sys.argv` parsing is never worth it.
6. **`frozen=True, slots=True`** on the record: immutable so it cannot be corrupted downstream, and slotted because there may be millions of them.

### 16.2 A data-cleaning pipeline (pandas)

pipeline.py — the method-chaining style that keeps pandas readablecomplete

```python
import pandas as pd

df = pd.read_csv("orders.csv")

df = (df
      .drop_duplicates(subset="order_id", keep="first")
      .assign(                                   # assign() keeps the chain going
          customer=lambda d: d["customer"].str.strip().str.title(),
          region=lambda d: d["region"].str.strip().str.upper(),
          order_date=lambda d: pd.to_datetime(d["order_date"], errors="coerce"),
      )                                          # errors="coerce" -> NaT, not a crash
      .dropna(subset=["amount"])
      .query("status == 'shipped'")
      .reset_index(drop=True))

by_region = (df.groupby("region")
               .agg(orders=("order_id", "count"),
                    revenue=("amount", "sum"),
                    avg=("amount", "mean"))      # named aggregation: clear columns
               .sort_values("revenue", ascending=False)
               .round(2))
```

./pipeline.py on a deliberately messy CSVreal output

```
loaded 8 rows, 1 missing amounts
after cleaning: 5 rows

by region:
        orders  revenue     avg
region
NORTH        2   3976.0  1988.0
EAST         2   1570.0   785.0
WEST         1    890.5   890.5

total revenue: 6,436.50
top customer:  Gamma Inc
```

The input had a duplicate row, a missing amount, an unparseable date, and regions written as `" EAST "`, `"east"` and `"East"`. Three rows were correctly dropped and the casing unified. **Method chaining matters here**: no intermediate `df2`, `df3` variables to mix up, each step is one readable line, and you can comment out any single step to see its effect. The alternative — reassigning `df` eight times — is where silent pandas bugs live.

### 16.3 A JSON-backed store (dunder methods, context manager, atomic writes)

store.py — an object that behaves like a dict and persists itselfcomplete

```python
class Store:
    def __init__(self, path: str | Path) -> None:
        self.path = Path(path); self._data: dict[str, Any] = {}; self._dirty = False

    def __enter__(self) -> "Store":
        if self.path.exists():
            self._data = json.loads(self.path.read_text(encoding="utf-8"))
        return self

    def __exit__(self, exc_type, exc, tb) -> bool:
        if self._dirty and exc_type is None:     # do NOT persist a failed run
            self._flush()
        return False                             # never swallow the exception

    def _flush(self) -> None:
        """Write atomically: a crash can never leave a half-written file."""
        fd, tmp = tempfile.mkstemp(dir=self.path.parent, suffix=".tmp")
        try:
            with os.fdopen(fd, "w", encoding="utf-8") as f:
                json.dump(self._data, f, indent=2, sort_keys=True)
                f.flush(); os.fsync(f.fileno())  # force it to the disk
            os.replace(tmp, self.path)           # atomic on the same filesystem
        except BaseException:
            Path(tmp).unlink(missing_ok=True); raise

    # The data model (Part 8.2) makes it feel like a built-in:
    def __getitem__(self, key): return self._data[key]
    def __setitem__(self, key, value): self._data[key] = value; self._dirty = True
    def __delitem__(self, key): del self._data[key]; self._dirty = True
    def __contains__(self, key): return key in self._data
    def __len__(self): return len(self._data)
    def __iter__(self): return iter(self._data)
    def __repr__(self): return f"Store({str(self.path)!r}, {len(self)} keys)"
```

./store.pyreal output

```
  Store('settings.json', 3 keys)  theme=dark  missing=-
  'retries' in s -> True;  len(s) -> 3;  keys ['theme', 'retries', 'tags']
  reopened: Store('settings.json', 3 keys) theme=dark
  after an exception (something failed mid-update):
    'broken' persisted? False   <- not saved, as intended
```

Two production techniques in that file

**Atomic writes.** Writing straight to `settings.json` means a crash or a full disk mid-write leaves a truncated, unparseable file — and you have lost the old one too. Writing to a temporary file in the *same directory*, `fsync`-ing it, and then `os.replace`-ing is atomic: a reader sees either the complete old file or the complete new one. Every database, editor and package manager does this, and it is six lines.

**Not persisting on failure.** `__exit__` receives the exception info, so it can decide. Here a failed block leaves the file untouched — the same reasoning as a database transaction rolling back. Returning `False` from `__exit__` lets the exception propagate; returning `True` would swallow it, which is almost always wrong.

### 16.4 Parallel work (and when it makes things worse)

parallel.py — counting primes in four chunks, three wayscomplete

```python
import math, time
from concurrent.futures import ProcessPoolExecutor, ThreadPoolExecutor

def count_primes(limit: int) -> int:
    sieve = bytearray([1]) * limit                 # bytearray: 1 byte per entry
    sieve[0:2] = b"\x00\x00"
    for n in range(2, int(math.isqrt(limit)) + 1):
        if sieve[n]:
            sieve[n*n::n] = bytearray(len(sieve[n*n::n]))   # slice assignment, in C
    return sum(sieve)

CHUNKS = [20_000_000] * 4

if __name__ == "__main__":                         # REQUIRED for process pools
    [count_primes(c) for c in CHUNKS]              # sequential
    with ThreadPoolExecutor(2) as p:  list(p.map(count_primes, CHUNKS))
    with ProcessPoolExecutor(2) as p: list(p.map(count_primes, CHUNKS))
```

20,000,000 per chunkreal output

```
  sequential      783 ms   1.00x
  2 threads       876 ms   0.89x
  2 processes     477 ms   1.64x
```

200,000 per chunk — same codereal output

```
  sequential        4 ms   1.00x
  2 threads         5 ms   0.79x
  2 processes       8 ms   0.48x
```

The lesson is in the second box

With substantial work per chunk, processes gave a genuine **1.64×** on two cores and threads made it *slower* — exactly as Part 15 predicts. With small chunks, **the process pool was twice as slow as doing nothing**, because starting interpreters and pickling arguments and results cost more than the work itself.

So "parallelise it" is not a strategy; it is a hypothesis to test. The rule of thumb: a process pool needs tens of milliseconds of work per task to pay for itself, so **chunk your work** — hand each worker a batch of a thousand items, not one item — and always measure the sequential version first. The same applies to `pool.map` over a list of tiny tasks, which is the most common way people make their code slower while believing they optimised it.

Part 17

## Twelve Lab Experiments

Each lab makes one invisible thing visible. All of them run in the standard library except where noted, and most take under fifteen minutes.

Setup

```bash
python3 -m venv .venv && source .venv/bin/activate
python -m pip install pytest mypy ruff numpy      # labs 7, 9, 10, 12

# Keep a REPL open in a second terminal, permanently. It is the point of Python.
python3 -q
```

##### Lab 1 — Prove that names are labels

**Do:** `a = [1,2,3]; b = a; print(id(a), id(b)); b.append(4); print(a)`. Then repeat with `b = a[:]` and with tuples and ints.\
**Observe:** same `id` means one object. Mutation through either name is visible through both.\
**Why:** Part 2 becomes your own evidence rather than a claim. Draw the boxes-and-arrows picture as you go.

##### Lab 2 — Meet the three traps deliberately

**Do:** write the mutable-default function, the lambda-in-a-loop, and `[[0]*3]*3`. Then inspect `f.__defaults__` and `g.__closure__[0].cell_contents`.\
**Observe:** the default list is an attribute *on the function object*, which is why it persists.\
**Why:** seeing where the shared state actually lives makes the fix obvious instead of magical.

##### Lab 3 — Measure the membership cliff yourself

**Do:** reproduce the Part 6 table with `timeit` for n = 10² to 10⁶, for `list`, `set` and `dict`. Plot it on log–log axes.\
**Observe:** a line of slope 1 against a flat line; your own machine's crossover point.\
**Why:** this is the single most valuable performance fact in Python, and measuring it once makes it permanent.

##### Lab 4 — Weigh your objects

**Do:** `sys.getsizeof` on ints, strings, lists, dicts, sets. Then compare a list of a million ints against `array.array` and `numpy`. Use `tracemalloc` to measure a whole data structure rather than one object.\
**Observe:** 36 bytes per integer in a list versus 4 in numpy; `getsizeof` is shallow and lies about containers.\
**Why:** you learn to estimate whether your data will fit *before* you load it.

##### Lab 5 — Read the bytecode

**Do:** `import dis`, then `dis.dis` on: `a + b`; a list comprehension versus the equivalent loop; `x in [1,2,3]` versus `x in {1,2,3}`; a function with a closure.\
**Observe:** the comprehension's dedicated instructions; the set literal is built once as a constant.\
**Why:** "Python is slow" stops being folklore and becomes a countable number of instructions.

##### Lab 6 — Generators and laziness

**Do:** write `countdown(n)` with prints before and after the `yield`. Call it, then call `next()` step by step. Compare `sys.getsizeof` of a list comprehension and a generator expression over a million items. Then find the first square above a million from `itertools.count()`.\
**Observe:** nothing executes until the first `next()`; 8.4 MB versus 192 bytes.\
**Why:** laziness is Python's best idea and it is invisible until you watch it happen.

##### Lab 7 — Break it, then catch it with mypy

**Do:** write a function with hints, pass it the wrong type, run it (watch it fail late or silently), then run `mypy`. Add a `Protocol` and check that an unrelated class satisfies it.\
**Observe:** two bugs found statically; one of them produced no runtime error at all.\
**Why:** the case for type hints is empirical, and this is the experiment that makes it.

##### Lab 8 — Deliberately fail a test

**Do:** write five pytest tests including one `parametrize` and one `pytest.raises`. Make one assertion wrong on purpose and read the output.\
**Observe:** pytest shows both sides of the comparison and where each value came from.\
**Why:** you learn to read a failure report on a trivial case instead of during an incident.

##### Lab 9 — Profile a slow program

**Do:** write something deliberately slow (a list membership test in a loop over 10,000 items). Run `python -m cProfile -s cumtime script.py`. Fix the data structure. Re-profile.\
**Observe:** the profiler naming the exact line; a 60× improvement from one change.\
**Why:** optimising without profiling is guessing, and this builds the reflex to measure first.

##### Lab 10 — Settle the GIL for yourself

**Do:** run a CPU-bound function sequentially, with `ThreadPoolExecutor`, and with `ProcessPoolExecutor`. Then do the same with `time.sleep` as the "work". Then shrink the task size until the process pool *loses*.\
**Observe:** threads never help CPU work; processes help only when the work exceeds the overhead.\
**Why:** this is the most misunderstood topic in Python and ten minutes of measurement ends the confusion permanently.

##### Lab 11 — Build a real package

**Do:** make the `src/` layout from Part 10.2 with a `pyproject.toml`, `pip install -e .`, tests that import the installed package, and a console entry point. Then deliberately break it: rename a module and watch the import fail.\
**Observe:** imports behave identically in tests, scripts and the REPL once it is installed properly.\
**Why:** packaging confusion costs beginners more hours than any language feature.

##### Lab 12 — Capstone, pick one

**(a) A CLI tool** you will actually use — a log summariser, a file deduplicator, a photo renamer. With argparse, tests and a `--help`.\
**(b) A data analysis** end to end: fetch a public dataset, clean it in pandas, answer three questions, chart the answers.\
**(c) A small web API** with FastAPI: three endpoints, pydantic models, tests with `TestClient`.\
**(d) A scraper/ETL**: fetch pages concurrently with asyncio, parse, store in SQLite, handle failures and retries.\
**Why:** this is the project you will be asked about. Put it on GitHub with a README, tests, type hints and a CI workflow that runs `ruff`, `mypy` and `pytest`.

Part 18

## Problem Sets, With Complete Solutions

Forty-five problems. Attempt before opening. The solutions explain the reasoning — and, where it matters, why the obvious answer is wrong.

### Set A — First steps first steps

Problem A1first stepspredict the output

What does each line print?

```python
print(7 / 2, 7 // 2, 7 % 2, -7 // 2, -7 % 2)
print("3" * 3, 3 * 3)
print([1,2] + [3], [1,2] * 2)
print(bool(""), bool("0"), bool([]), bool([0]))
```

Solution

`3.5 3 1 -4 1` — `/` always gives a float; `//` floors *toward minus infinity* (so −7//2 is −4, not −3); and `%` takes the sign of the **divisor**, so `-7 % 2` is 1, not −1. That last rule differs from C and Java and catches people writing hash functions or wrap-around indexes.

`333 9` — `*` on a string repeats it; on ints it multiplies. Python will not guess: `"3" + 3` is a `TypeError`, which is a feature.

`[1, 2, 3] [1, 2, 1, 2]` — `+` concatenates lists, `*` repeats. Remember Part 2.4: repetition copies *references*.

`True False True True` — this is the one that bites. **`bool("0")` is True**, because any non-empty string is truthy; only `""` is falsy. Likewise `[0]` is a non-empty list and therefore true, even though its only element is falsy. Parsing `"0"` from a config file and testing it with `if value:` is a real bug.

Problem A2first stepsstrings

Write a function that takes a sentence and returns the longest word, ignoring punctuation and case. What should it do for an empty string?

Solution

```python
import string

def longest_word(sentence: str) -> str | None:
    words = [w.strip(string.punctuation).lower() for w in sentence.split()]
    words = [w for w in words if w]            # drop anything that was only punctuation
    return max(words, key=len) if words else None

longest_word("The quick, brown fox!")          # 'quick'
longest_word("")                               # None
```

**Three decisions being tested:**

- **`max(words, key=len)` rather than a loop with a running best.** `key=` is the single most useful argument in Python; it appears on `max`, `min`, `sorted` and `heapq`.
- **`str.strip(string.punctuation)`** removes punctuation only from the *ends*, so "don't" survives intact — which is almost always what you want and what a naive `replace` loop gets wrong.
- **The empty case has no answer.** `max([])` raises `ValueError`. Returning `None` and typing it as `str | None` is honest; returning `""` silently pretends there was a word. If callers should never pass empty input, raising is also defensible — but choosing by accident is not.

**Note on ties:** `max` returns the *first* maximum. If that matters, say so in the docstring — undocumented tie-breaking is a classic source of "it works differently on the server" bug reports.

Problem A3first stepsfind the bugs

Four bugs. Find them all.

```python
def count_items(items = []):
    total = 0
    for i in range(len(items)):
        if items[i] != None:
            total =+ 1
    return total
```

Solution

1. **`items = []` is a mutable default** (Part 2.4). Harmless here because the function does not modify it — but it is a landmine for the next person who adds an `append`. Use `None`.
2. **`total =+ 1` is not `total += 1`**. It parses as `total = (+1)`, so the function returns 1 for any non-empty list. This typo is legal Python and produces no warning — one of the few places Python's syntax actively hides a bug.
3. **`range(len(items))`** works but is unidiomatic and breaks on any iterable without a length (Part 4.3).
4. **`!= None` should be `is not None`**. `==` calls `__eq__`, which a class can override to produce nonsense against `None`; identity cannot be faked and is faster.

```python
def count_items(items: list | None = None) -> int:
    if items is None:
        items = []
    return sum(1 for item in items if item is not None)
```

The rewrite also shows the idiom worth internalising: **`sum(1 for x in xs if condition)`** is how you count matches in Python, and it reads as what it is.

Problem A4first stepsdicts

Given a list of words, build a dict mapping each word to how many times it appears. Give three versions, and say which to ship.

Solution

```python
words = ["apple", "pear", "apple", "fig", "pear", "apple"]

# 1. The explicit loop — fine, and what everyone writes first
counts = {}
for w in words:
    if w in counts:   counts[w] += 1
    else:             counts[w] = 1

# 2. Better: .get with a default, or setdefault
counts = {}
for w in words:
    counts[w] = counts.get(w, 0) + 1

# 3. Ship this:
from collections import Counter
counts = Counter(words)                 # Counter({'apple': 3, 'pear': 2, 'fig': 1})
counts.most_common(2)                   # [('apple', 3), ('pear', 2)]
```

**Ship `Counter`.** It is in the standard library, implemented in C, handles the empty case, supports `most_common`, arithmetic between counters (`c1 - c2`), and reads as its own documentation. Version 2 is the right answer when you need the counting interleaved with other work; version 1 is the right answer only in an interview that has banned the others.

**The general principle:** before writing a loop that accumulates into a dict, check `collections` — `Counter`, `defaultdict` and `deque` between them remove an enormous amount of hand-written bookkeeping, and each one is faster than the loop it replaces.

Problem A5first stepsfiles

Write a function that counts the lines, words and characters in a text file. What must it handle?

Solution

```python
from pathlib import Path

def wc(path: Path) -> tuple[int, int, int]:
    lines = words = chars = 0
    with path.open(encoding="utf-8", errors="replace") as f:   # explicit encoding!
        for line in f:                                          # stream, never .read()
            lines += 1
            words += len(line.split())
            chars += len(line)
    return lines, words, chars
```

**What it must handle, and why each matters:**

- **Files bigger than memory.** Iterating the file object yields one line at a time; `f.read().split("\n")` loads the lot and dies on a 10 GB log.
- **Encoding.** Explicit `utf-8`, and `errors="replace"` so one corrupt byte does not abort a word count. For a tool that must be exact, `errors="strict"` and a clear error is better — *decide deliberately*.
- **The last line without a newline.** Iteration handles it; splitting on `"\n"` gives you a spurious empty final element.
- **The file not existing or not being readable.** Let `FileNotFoundError` and `PermissionError` propagate with their useful messages, or catch and translate at the CLI boundary (Part 9.2) — do not return `(0,0,0)`, which silently reports an empty file.

**Follow-up worth knowing:** "characters" is ambiguous. `len(line)` counts Unicode code points, not bytes and not what a user would call characters — `"é"` may be 1 or 2 code points and is 2 bytes in UTF-8. Real `wc` counts bytes by default. Saying this out loud is the difference between a correct answer and a complete one.

Problem A6first stepsfunctions

Why does this print `[1, 1]` and not `[1]` twice? Fix it two ways.

```python
def append_one(target=[]):
    target.append(1)
    return target

print(append_one())
print(append_one())
```

Solution

The default list is created **once**, when the `def` line executes — not on each call. Both calls therefore share one list. You can see it directly: `append_one.__defaults__` is `([1, 1],)` after the two calls.

```python
# Fix 1 — the universal idiom
def append_one(target=None):
    if target is None:
        target = []                # a fresh list per call
    target.append(1)
    return target

# Fix 2 — do not mutate the argument at all (often the better design)
def with_one(target=()):
    return [*target, 1]            # returns a NEW list, input untouched
```

**Fix 2 is worth dwelling on.** A function that mutates its argument *and* returns it is ambiguous at the call site: did `result = f(data)` change `data`? The standard library is deliberately consistent here — `list.sort()` mutates and returns `None`; `sorted()` returns a new list and leaves the input alone. **Pick one and signal it: either mutate and return `None`, or return a new object and never touch the input.** Doing both is how callers end up with aliasing bugs.

Problem A7first stepsslicing

Give the result of each, for `s = "abcdef"` and `xs = [0,1,2,3,4,5]`.

```python
s[1:4], s[:3], s[3:], s[-2:], s[::2], s[::-1], s[10:20]
xs[1:4] = [9]       # what is xs now?
ys = xs[:]          # what does this do?
```

Solution

`'bcd' 'abc' 'def' 'ef' 'ace' 'fedcba' ''`

- **`[start:stop]` includes start, excludes stop** — so `s[1:4]` is three characters and `len(s[a:b]) == b - a` when in range. That half-open convention is why `xs[:i] + xs[i:]` reconstructs the whole list with no overlap or gap.
- **Negative indices count from the end**, so `s[-2:]` is the last two.
- **The third value is a step**: `[::2]` every second item, `[::-1]` the famous reverse idiom.
- **Out-of-range slices do not raise** — `s[10:20]` is `''`, while `s[10]` would be an `IndexError`. This silent forgiveness is convenient and occasionally hides an off-by-one.

`xs[1:4] = [9]` gives **`[0, 9, 4, 5]`** — slice assignment on a list replaces that whole region and can change the list's length. It is the mechanism behind `xs[:] = something`, which replaces the contents *in place* so every other name pointing at that list sees the change — unlike `xs = something`, which just rebinds. That distinction is Part 2 again.

`ys = xs[:]` makes a **shallow copy**: a new list with the same element references. For a list of numbers it is a complete copy; for a list of lists, mutating `ys[0]` still changes `xs[0]`.

Problem A8first stepsimports

You wrote `random.py` to experiment with random numbers. Now `import random` in your other file fails with `AttributeError: module 'random' has no attribute 'randint'`. Explain exactly what happened.

Solution

Python searched `sys.path` in order, and **the current directory comes first**. It found *your* `random.py`, imported that, and never looked at the standard library. Your file has no `randint`, hence the error. If your own `random.py` itself does `import random`, it imports *itself*, which produces even stranger results.

**Diagnose it in one line:**

```python
import random
print(random.__file__)      # tells you exactly which file was loaded
```

**Fix:** rename your file (`random_experiments.py`), and delete the stale `__pycache__/random.cpython-313.pyc` — a leftover cache of a deleted file can keep shadowing the real module and produces a genuinely baffling symptom.

**Names to avoid for your own files:** `random`, `json`, `email`, `types`, `string`, `time`, `copy`, `select`, `socket`, `test`, `queue`, `logging`, `abc`, `io`, `code`, `operator`, `secrets`, `platform`, `signal`, `token`. The complete list is `sys.stdlib_module_names`. The `src/` layout from Part 10.2 also prevents this class of problem by keeping your package out of the working directory.

### Set B — Core skills core

Problem B1coreperformance

This function takes 40 seconds on a 50,000-item list. Make it fast and explain the complexity change.

```python
def find_duplicates(items):
    duplicates = []
    for i, item in enumerate(items):
        if item in items[i+1:] and item not in duplicates:
            duplicates.append(item)
    return duplicates
```

Solution

**Why it is slow:** three nested linear scans. `items[i+1:]` *copies* the rest of the list on every iteration (O(n) memory churn), `in` on that slice is O(n), and `item not in duplicates` is another O(n) list scan. Total: **O(n²)** with a large constant.

```python
def find_duplicates(items):
    seen, duplicates = set(), set()         # sets: O(1) membership
    for item in items:
        if item in seen:
            duplicates.add(item)
        else:
            seen.add(item)
    return list(duplicates)

# Or, if the items are hashable and you want counts anyway:
from collections import Counter
def find_duplicates(items):
    return [item for item, n in Counter(items).items() if n > 1]
```

**O(n) instead of O(n²).** At n = 50,000 that is roughly 50,000 operations instead of 1.25 billion — the 40 seconds becomes milliseconds. This is Part 6's measurement applied, and it is the most common real-world Python speed-up there is.

**Two caveats a strong answer mentions:** the set version requires *hashable* items (no lists or dicts as elements) — for unhashable items you need a different approach such as sorting with a key. And the set version loses the original order; if order matters, use `dict.fromkeys()` which preserves insertion order, or collect into a list while using a set for the membership test.

Problem B2coregenerators

Write a function that reads a huge CSV and yields only the rows where a numeric column exceeds a threshold — without loading the file into memory. Then explain why returning a list would be worse.

Solution

```python
import csv
from pathlib import Path
from typing import Iterator

def large_rows(path: Path, column: str, threshold: float) -> Iterator[dict[str, str]]:
    with path.open(newline="", encoding="utf-8") as f:
        for row in csv.DictReader(f):        # DictReader is itself lazy
            try:
                if float(row[column]) > threshold:
                    yield row
            except (KeyError, ValueError):
                continue                      # skip malformed rows, keep going

for row in large_rows(Path("sales.csv"), "amount", 1000):
    print(row["customer"])
```

**Why a list would be worse:**

- **Memory** is bounded by the *result* size, not the file size — and if 90% of a 10 GB file matches, you still die. The generator holds one row.
- **Latency.** The generator yields the first match immediately; the list version reads all 10 GB before the caller sees anything. For a UI or a pipeline, that is the difference between responsive and hung.
- **Composability.** You can wrap it: `islice(large_rows(...), 100)` stops after 100 matches and *never reads the rest of the file*. A list cannot do that.

**The one thing you give up** is that the result is single-use and has no `len()`. If callers need either, that is a signal to materialise deliberately at the call site — `rows = list(large_rows(...))` — rather than building the limitation into the function.

**The gotcha in the code above:** the `with` block stays open as long as the generator is alive. If a caller abandons it halfway, the file closes only when the generator is garbage collected. For long-lived code, `contextlib.closing` or consuming it inside a `with` at the call site is the careful version.

Problem B3coreclasses

Design a `Money` class. It must support addition, comparison, be usable as a dict key, print nicely, and refuse to mix currencies.

Solution

```python
from dataclasses import dataclass
from decimal import Decimal

@dataclass(frozen=True, slots=True, order=True)      # frozen -> hashable + immutable
class Money:
    amount: Decimal                 # NEVER float for money
    currency: str = "USD"

    def __post_init__(self):
        if not isinstance(self.amount, Decimal):
            object.__setattr__(self, "amount", Decimal(str(self.amount)))
        if len(self.currency) != 3:
            raise ValueError(f"bad currency code: {self.currency!r}")

    def _check(self, other: "Money") -> None:
        if self.currency != other.currency:
            raise ValueError(f"cannot mix {self.currency} and {other.currency}")

    def __add__(self, other):
        if not isinstance(other, Money): return NotImplemented
        self._check(other)
        return Money(self.amount + other.amount, self.currency)

    def __mul__(self, n: int | Decimal):             # Money * number, not Money * Money
        return Money(self.amount * Decimal(str(n)), self.currency)

    def __str__(self)  -> str: return f"{self.amount:.2f} {self.currency}"
    def __repr__(self) -> str: return f"Money({self.amount!r}, {self.currency!r})"
```

**The six decisions being tested:**

1. **`Decimal`, never `float`.** `0.1 + 0.2 != 0.3` in binary floating point; accumulating cents as floats produces discrepancies that auditors find. `Decimal(str(x))` rather than `Decimal(x)`, because `Decimal(0.1)` faithfully preserves the float's error.
2. **`frozen=True`** gives immutability *and* a free `__hash__`, so it works as a dict key. A mutable object used as a key is a bug waiting to happen (its hash changes and it vanishes from the dict).
3. **Return `NotImplemented`, not `False` or an exception, for an unknown type.** That is the protocol: Python then tries the *other* operand's reflected method, which is how interoperability between classes works.
4. **Refusing to mix currencies** is the whole point — the class exists to make `usd + eur` impossible rather than silently wrong.
5. **`__mul__` takes a number, not a `Money`**. Money times money is meaningless; money times a quantity is not. Type signatures that encode domain rules are the real value of a custom class here.
6. **`order=True`** generates the comparisons — but note it compares `(amount, currency)` tuple-wise, so comparing different currencies silently "works". A production version would override `__lt__` to call `_check` first.

Problem B4coreerror handling

Review this function. Find five problems.

```python
def load_user(user_id):
    try:
        f = open(f"/data/{user_id}.json")
        data = json.load(f)
        return data["profile"]["name"]
    except:
        return None
```

Solution

1. **The bare `except:`** catches `KeyboardInterrupt` and `SystemExit`, so Ctrl-C will not stop this function. Always at least `except Exception:`.
2. **The file is never closed.** If `json.load` raises, `f` leaks until garbage collection. Use `with`.
3. **Four different failures collapse into `None`:** file missing, permission denied, invalid JSON, and a missing `"profile"` key are completely different situations needing different responses — and the caller cannot tell them apart or even know something went wrong.
4. **A typo inside the `try` is silently swallowed.** If you misspell `json.laod`, you get `None` rather than an `AttributeError`. This is how bugs survive for months.
5. **No encoding, and a path built by string interpolation.** `user_id = "../../etc/passwd"` escapes the directory — a path traversal vulnerability if `user_id` comes from a request.

```python
class UserNotFound(Exception): pass
class UserDataInvalid(Exception): pass

def load_user(user_id: str) -> str:
    if not user_id.isalnum():                        # validate before building a path
        raise ValueError(f"invalid user id: {user_id!r}")
    path = Path("/data") / f"{user_id}.json"
    try:
        with path.open(encoding="utf-8") as f:
            data = json.load(f)
    except FileNotFoundError as exc:
        raise UserNotFound(user_id) from exc
    except json.JSONDecodeError as exc:
        raise UserDataInvalid(f"{path}: {exc}") from exc
    try:
        return data["profile"]["name"]
    except (KeyError, TypeError) as exc:
        raise UserDataInvalid(f"{path}: missing profile.name") from exc
```

Now every failure has a distinct, named type carrying the context needed to act on it — and an unexpected bug (the typo) propagates loudly instead of masquerading as "user not found."

Problem B5coresorting

Given a list of dicts with `name`, `department` and `salary`, sort by department ascending and salary descending. Then group by department.

Solution

```python
from itertools import groupby
from operator import itemgetter

people = [
    {"name": "Ada",  "department": "eng",   "salary": 120},
    {"name": "Bob",  "department": "sales", "salary": 90},
    {"name": "Cy",   "department": "eng",   "salary": 150},
]

# Two keys, opposite directions. Negating works for NUMBERS:
ordered = sorted(people, key=lambda p: (p["department"], -p["salary"]))

# For non-numeric descending, sort twice — Python's sort is STABLE, so the
# second sort preserves the first one's order within ties:
tmp     = sorted(people, key=itemgetter("name"), reverse=True)
ordered = sorted(tmp,    key=itemgetter("department"))

# Grouping: groupby needs the data SORTED by the same key first.
for dept, members in groupby(ordered, key=itemgetter("department")):
    print(dept, [m["name"] for m in members])
```

**Three things being tested:**

- **Tuple keys** sort lexicographically — first element, then second as a tie-break. This is the idiom for multi-key sorting.
- **Stability.** Python's Timsort guarantees that equal elements keep their relative order, which is what makes the sort-twice technique correct. It is a documented language guarantee, not an implementation accident.
- **`itertools.groupby` groups *consecutive* runs**, not all equal keys. Feeding it unsorted data yields the same key several times, and this is the single most common misuse of the function. (`defaultdict(list)` in a loop is often clearer and does not need the sort.)

**Also worth knowing:** `operator.itemgetter` / `attrgetter` are faster than the equivalent lambda because they are implemented in C, and `itemgetter("a", "b")` builds a tuple key directly.

Problem B6coredecorators

Write a `@retry` decorator: call the function again on failure, up to *n* times, with exponential backoff. What must it get right?

Solution

```python
import functools, logging, random, time
from typing import Callable, TypeVar

T = TypeVar("T")
log = logging.getLogger(__name__)

def retry(attempts: int = 3, delay: float = 0.5, backoff: float = 2.0,
          exceptions: tuple[type[BaseException], ...] = (Exception,)):
    """Retry on the GIVEN exceptions only, with exponential backoff and jitter."""
    def decorator(fn: Callable[..., T]) -> Callable[..., T]:
        @functools.wraps(fn)                      # keep name/doc/signature
        def wrapper(*args, **kwargs) -> T:
            wait = delay
            for attempt in range(1, attempts + 1):
                try:
                    return fn(*args, **kwargs)
                except exceptions as exc:
                    if attempt == attempts:
                        raise                     # last try: let it through
                    sleep = wait * (1 + random.random() * 0.1)   # JITTER
                    log.warning("%s failed (%s), retry %d/%d in %.1fs",
                                fn.__name__, exc, attempt, attempts, sleep)
                    time.sleep(sleep)
                    wait *= backoff
            raise AssertionError("unreachable")
        return wrapper
    return decorator

@retry(attempts=4, exceptions=(ConnectionError, TimeoutError))
def fetch(url: str) -> str: ...
```

**What it must get right:**

1. **`@functools.wraps`** — without it the decorated function loses its name and docstring, breaking logs, `help()` and most introspection.
2. **Catch specific exceptions.** Retrying a `ValueError` from bad input will fail identically four times and waste four times the latency. Default-catching everything is the most common flaw in home-made retry decorators.
3. **Re-raise on the final attempt** rather than returning `None`, so callers see the real error with its traceback.
4. **Exponential backoff with jitter.** Without backoff you hammer a struggling service; without jitter, a thousand clients retry in lockstep and produce a synchronised thundering herd — a real cause of cascading outages.
5. **Only retry idempotent operations.** Retrying a POST that already succeeded but timed out can charge a customer twice. The decorator cannot know this, so it belongs in the docstring — and in production, an idempotency key belongs in the request.

**And the senior answer:** for anything important, use `tenacity` rather than this. It handles retry budgets, circuit breaking, async, and the dozen edge cases above — and knowing when *not* to write the clever thing is part of the skill.

Problem B7corecomprehensions

Rewrite each loop as a comprehension — and say which one you should *not*.

```python
# (a)
out = []
for x in data:
    if x.active:
        out.append(x.name.upper())

# (b)
lookup = {}
for row in rows:
    lookup[row["id"]] = row

# (c)
flat = []
for group in groups:
    for item in group:
        if item is not None:
            flat.append(transform(item))

# (d)
total = 0
for x in numbers:
    if x > 0:
        total += x * 2
```

Solution

```python
(a)  out    = [x.name.upper() for x in data if x.active]
(b)  lookup = {row["id"]: row for row in rows}
(c)  flat   = [transform(i) for g in groups for i in g if i is not None]
(d)  total  = sum(x * 2 for x in numbers if x > 0)      # genexpr, not listcomp
```

**(c) is the one to reconsider.** It is correct, but it packs two loops, a filter and a call into one line, and the nested-loop order in a comprehension reads backwards from the nested-loop statement (outer first, left to right — which people routinely get wrong). If the body grows at all, the explicit loop is kinder. The test is not "can this be one line?" but "will the next reader parse it in one pass?"

**(d) deserves attention too:** note it uses a *generator expression* inside `sum`, with no brackets. Writing `sum([x * 2 for x in numbers if x > 0])` builds the whole list in memory first — and Part 14 measured that cost: **238 ms versus 151 ms** for five million items, plus the memory. When you are consuming values rather than keeping them, drop the brackets.

**The general rule:** a comprehension expresses "build a collection from another collection." If the loop body does something else — side effects, logging, early exit, exception handling, accumulating into several places — write the loop.

Problem B8corecontext managers

Write a context manager that times a block and records the result, usable both as `with` and as a decorator.

Solution

```python
import time
from contextlib import ContextDecorator

class timed(ContextDecorator):          # ContextDecorator gives BOTH for free
    def __init__(self, label: str = "block"):
        self.label = label
    def __enter__(self):
        self.start = time.perf_counter()
        return self
    def __exit__(self, exc_type, exc, tb):
        self.elapsed = time.perf_counter() - self.start
        status = "ok" if exc_type is None else f"failed ({exc_type.__name__})"
        print(f"{self.label}: {self.elapsed*1000:.1f} ms [{status}]")
        return False                    # never swallow the exception

with timed("loading"):                  # as a context manager
    data = load()

@timed("processing")                    # as a decorator — same class
def process(data): ...
```

**Four points:**

- **`ContextDecorator`** is the standard-library base class that makes any context manager usable as a decorator. Most people reimplement this by hand.
- **`time.perf_counter()`**, not `time.time()`: it is monotonic and high-resolution, so an NTP adjustment or daylight saving cannot produce a negative duration.
- **`__exit__` runs on the exception path too**, which is the whole point — and it receives the exception info, so it can report that the block failed rather than silently logging a misleading timing.
- **Returning `False`** (or `None`) lets the exception propagate. Returning a truthy value *suppresses* it, which is almost never what you want and is a subtle way to lose errors.

The `@contextlib.contextmanager` generator form is usually shorter, but it cannot be used as a decorator with per-use state as cleanly, and it cannot expose attributes like `.elapsed` afterwards — which is why the class form is right here.

Problem B9coretesting

You have `def days_between(a: date, b: date) -> int`. Write the test cases you would ship.

Solution

```python
import pytest
from datetime import date

@pytest.mark.parametrize("a,b,expected", [
    (date(2026,1,1),  date(2026,1,1),  0),      # same day
    (date(2026,1,1),  date(2026,1,2),  1),      # adjacent
    (date(2026,1,2),  date(2026,1,1), -1),      # reversed: signed? or abs?
    (date(2026,2,28), date(2026,3,1),  1),      # 2026 is NOT a leap year
    (date(2024,2,28), date(2024,3,1),  2),      # 2024 IS: Feb 29 exists
    (date(2000,2,28), date(2000,3,1),  2),      # 2000 is a leap year (÷400)
    (date(1900,2,28), date(1900,3,1),  1),      # 1900 is NOT (÷100, not ÷400)
    (date(2025,12,31),date(2026,1,1),  1),      # year boundary
    (date(1,1,1),     date(9999,12,31), 3652058),  # the extremes of `date`
])
def test_days_between(a, b, expected):
    assert days_between(a, b) == expected
```

**The case classes, and why each is here:**

- **Identity and adjacency** — the off-by-one lives here. Is the answer inclusive or exclusive? The test *documents* the decision.
- **Reversed arguments** — a signed result or an absolute one? Pick one and test it; leaving it undefined means callers will each assume differently.
- **Leap years, all four rules**: divisible by 4 is a leap year, except divisible by 100, except divisible by 400. 1900 and 2000 are the cases that catch hand-rolled date arithmetic — and the reason the answer is "use the `datetime` module, never compute it yourself."
- **Boundaries** — year ends, and the minimum and maximum a `date` can hold.

**What is deliberately absent:** time zones and DST. `date` has neither — but if the signature took `datetime`, the test list would need to double, because "days between" across a DST boundary is genuinely ambiguous. **Noticing that the type choice determines the test burden is the real answer here.**

Problem B10coreidioms

Rewrite each of these in idiomatic Python and name the feature used.

```python
# (a)
if len(items) > 0: ...
# (b)
value = d["k"] if "k" in d else "default"
# (c)
result = []
for x in a: result.append(x)
for x in b: result.append(x)
# (d)
f = open("x.txt"); data = f.read(); f.close()
# (e)
if x == 1 or x == 2 or x == 3: ...
# (f)
temp = a; a = b; b = temp
# (g)
squares = {}
for i in range(10): squares[i] = i*i
```

Solution

```python
(a)  if items:                      # truthiness (but see Part 4.2's caveat)
(b)  value = d.get("k", "default")  # dict.get
(c)  result = [*a, *b]              # unpacking  (or a + b for two lists)
(d)  data = Path("x.txt").read_text(encoding="utf-8")   # pathlib + guaranteed close
(e)  if x in (1, 2, 3):             # membership test
(f)  a, b = b, a                    # tuple packing/unpacking
(g)  squares = {i: i*i for i in range(10)}              # dict comprehension
```

**Two of these have real substance behind the style:**

**(d)** is not merely shorter. If `f.read()` raises, the original never calls `close()` and the file descriptor leaks — do that in a loop and you exhaust the process's descriptor limit. The `with` statement (or `read_text`, which uses one internally) closes on every path.

**(f)** works because the right-hand side is evaluated into a tuple *first*, then unpacked — so there is no temporary to get wrong, and it extends: `a, b, c = c, a, b`. The same mechanism gives you `first, *rest = items` and `for i, (k, v) in enumerate(d.items())`.

**And a caution on (a):** `if items:` is right when "empty" and "missing" should behave the same. If `items` might be `None` and that means something different from an empty list, write the explicit test. Idioms are defaults, not rules.

### Set C — Hard hard

Problem C1hardmemory

A script reads a 2 GB CSV of numbers into a list of lists and runs out of memory on a 16 GB machine. Explain where the memory went, and give three fixes with their trade-offs.

Solution

**Where it went.** Every number becomes a Python object. From the measurements in Part 3:

$$\\text{per int} \\approx \\underbrace{28\\ \\text{bytes}}\_{\\text{the object}} + \\underbrace{8\\ \\text{bytes}}\_{\\text{the list's pointer}} = 36\\ \\text{bytes}$$

plus a `list` header per row (56 bytes) and over-allocation slack. A 2 GB file of, say, 8-byte decimal numbers holds roughly 250 million values, which as Python objects is **250M × 36 ≈ 9 GB**, before counting row lists. Add the garbage collector's bookkeeping and peak usage during parsing and 16 GB is gone.

**Fix 1 — numpy or pandas.** `np.loadtxt` / `pd.read_csv` store raw machine doubles contiguously: 8 bytes each, so \~2 GB. A **4.5× reduction** and the arithmetic becomes 10× faster as well (Part 14). *Trade-off:* a dependency, a fixed dtype per column, and the whole thing must still fit.

**Fix 2 — stream it.** If the computation is a reduction (sum, mean, max, a running statistic, writing transformed rows out), never hold it at all:

```python
total = count = 0
with open(path, newline="") as f:
    for row in csv.reader(f):          # one row in memory
        total += float(row[2]); count += 1
mean = total / count
```

*Trade-off:* single pass only, no random access, and some algorithms genuinely need the whole dataset (sorting, medians — though both have streaming approximations).

**Fix 3 — chunk it.** `pd.read_csv(path, chunksize=100_000)` gives an iterator of DataFrames; aggregate per chunk and combine. *Trade-off:* you must express your computation as something combinable — fine for sums, counts and group-bys; awkward for anything needing global order.

**Fix 4, the one experienced people reach for** — put it in a database or use a columnar format. SQLite, DuckDB or Parquet handle larger-than-memory queries natively, and `duckdb.sql("SELECT ... FROM 'file.csv'")` will often beat all of the above in both time and memory without loading anything. **The meta-lesson: "my data does not fit" is usually a signal to change the storage format, not to optimise the Python.**

Problem C2hardmutability

Explain precisely why this cache is broken, and fix it two ways.

```python
cache = {}
def get_config(overrides: dict) -> dict:
    key = tuple(sorted(overrides.items()))
    if key not in cache:
        config = DEFAULTS.copy()
        config.update(overrides)
        cache[key] = config
    return cache[key]

a = get_config({"debug": True})
a["extra"] = 1                      # the caller mutates what it got back
b = get_config({"debug": True})     # b now contains "extra" too
```

Solution

**The bug:** the function returns the *cached object itself*, not a copy. Any caller that mutates the result corrupts the cache for every future caller — Part 2 aliasing, at a distance, across time. The second call returns a dict polluted by the first caller's edit, and the symptom appears somewhere else entirely.

There is a second, latent bug: `tuple(sorted(overrides.items()))` fails with `TypeError` if any value is unhashable (a list or dict), and silently treats `{"a": 1}` and `{"a": 1.0}` as the same key because `1 == 1.0` and they hash equally.

**Fix 1 — return a copy:**

```python
    return cache[key].copy()         # shallow: enough only if values are immutable
    # return copy.deepcopy(cache[key])   # if values are nested and mutable
```

**Fix 2 — make the cached value immutable**, which is better because it removes the possibility rather than paying to work around it:

```python
from types import MappingProxyType

def get_config(overrides: dict) -> Mapping[str, Any]:
    key = tuple(sorted(overrides.items()))
    if key not in cache:
        cache[key] = MappingProxyType({**DEFAULTS, **overrides})
    return cache[key]                # a read-only view: mutation raises TypeError
```

**The general principle, which is worth more than either fix:** *a function that returns a shared mutable object has made its caller part of its implementation.* Either return something immutable (tuple, frozenset, `MappingProxyType`, a frozen dataclass), or return a fresh copy, or document loudly that the result is shared and must not be modified — in that order of preference. The same reasoning applies to class attributes, module-level constants holding lists, and anything handed out by a cache or a registry.

Problem C3hardconcurrency

You must fetch 500 URLs. Write it three ways and say which you would ship and why. Then say what happens if one URL hangs forever.

Solution

```python
# 1. Sequential — 500 × latency. At 200 ms each: 100 seconds.
results = [requests.get(u, timeout=10).text for u in urls]

# 2. Threads — the pragmatic answer for I/O.
from concurrent.futures import ThreadPoolExecutor, as_completed
def fetch(url):
    return requests.get(url, timeout=10).text

results, errors = {}, {}
with ThreadPoolExecutor(max_workers=20) as pool:
    futures = {pool.submit(fetch, u): u for u in urls}
    for fut in as_completed(futures):           # handle them as they finish
        url = futures[fut]
        try:
            results[url] = fut.result()
        except Exception as exc:                # one failure must not kill the batch
            errors[url] = exc

# 3. asyncio — the scalable answer.
import asyncio, aiohttp
async def fetch(session, url, sem):
    async with sem:                             # bound the concurrency
        async with session.get(url, timeout=aiohttp.ClientTimeout(total=10)) as r:
            r.raise_for_status()
            return await r.text()

async def main(urls):
    sem = asyncio.Semaphore(20)
    async with aiohttp.ClientSession() as s:
        tasks = [fetch(s, u, sem) for u in urls]
        return await asyncio.gather(*tasks, return_exceptions=True)  # never raise out
```

**Which to ship:** for 500 URLs, **threads** — 20 workers turns 100 seconds into about 5, it works with the `requests` library everyone knows, and the code is ordinary synchronous Python that any colleague can debug. Choose **asyncio** when the count reaches thousands (threads cost \~8 MB of stack each and the OS scheduler starts to matter, while coroutines cost a few KB), or when you are already in an async framework. **Never sequential** for independent I/O.

**If one URL hangs forever:**

- **Without a timeout, you hang forever too.** `requests` has *no default timeout* — this is the single most important fact about that library, and it is how production services deadlock. Always pass `timeout=`.
- With threads, that worker is occupied; the pool keeps going with the other 19 until they are all stuck. `as_completed(futures, timeout=...)` bounds the whole batch.
- With asyncio, a hung task blocks nothing else, but `gather` waits for all of them — use `asyncio.wait_for` per task, or `asyncio.timeout()` around the group (3.11+).
- **And bound your concurrency.** 500 simultaneous requests may exhaust your file descriptors, trip the server's rate limit, or get you blocked. The semaphore and `max_workers` are not performance tuning; they are politeness and self-preservation.

Problem C4hardAPI design

Design the public API of a rate limiter: at most *n* operations per time window. Specify the interface, the concurrency story and the failure mode.

Solution

```python
from typing import Protocol

class RateLimiter(Protocol):
    """Token-bucket limiter: capacity tokens, refilled at `rate` per second.

    THREAD SAFETY: all methods are safe to call from multiple threads.
    FAIRNESS: not guaranteed — a waiting caller may be overtaken.
    CLOCK: uses time.monotonic(), so it is immune to system clock changes.
    """
    def try_acquire(self, tokens: int = 1) -> bool:
        """Take tokens if available. NEVER blocks. False if not available."""

    def acquire(self, tokens: int = 1, timeout: float | None = None) -> bool:
        """Block until tokens are available. False on timeout, True on success."""

    def __enter__(self) -> "RateLimiter": ...     # `with limiter:` acquires 1
    def __exit__(self, *exc) -> bool: ...

    @property
    def available(self) -> float:
        """Current tokens. ADVISORY ONLY — may be stale the instant you read it."""
```

**The design decisions, each of which a reviewer will probe:**

1. **Both a blocking and a non-blocking method.** A web handler wants `try_acquire` so it can return HTTP 429 immediately; a batch job wants `acquire` so it can wait. Offering only one forces callers to build the other badly.
2. **`timeout` on the blocking call**, returning a bool rather than raising. An unbounded wait inside a request handler is a hang; forcing an exception on every timeout makes the common "try the next thing" path awkward.
3. **Token bucket, not a fixed window.** A fixed window of 100/minute allows 200 requests in two seconds around the boundary — the classic bug. A token bucket smooths this and still permits a controlled burst up to `capacity`.
4. **`time.monotonic()`, documented.** With `time.time()`, an NTP step backwards gives you a negative elapsed time and either a stall or a flood.
5. **`available` is advisory.** Saying so in the docstring prevents the check-then-act race (`if limiter.available: limiter.acquire()`) that callers will otherwise write.
6. **Thread safety is part of the contract**, stated at the top. "Is this safe to share?" must never be something a caller has to guess or read the source for.

**What a strong answer adds unprompted:** this limits *one process*. Three replicas each allowing 100/minute allow 300/minute. Distributed limiting needs shared state (Redis with a Lua script for atomicity) and is a different, harder problem — and recognising that the single-process version does not solve the distributed one is the actual insight being tested.

Problem C5hardalgorithms

Find the *k* most frequent elements in a list of *n* items. Give the naive solution, the good one, and the complexity of each.

Solution

```python
from collections import Counter
import heapq

# Naive: count by scanning for each unique item — O(n·u), u = unique count
def top_k_naive(items, k):
    uniq = set(items)
    counts = [(items.count(x), x) for x in uniq]      # .count() is O(n) EACH
    return [x for _, x in sorted(counts, reverse=True)[:k]]

# Good: one pass to count, a heap to select — O(n + u log k)
def top_k(items, k):
    counts = Counter(items)                           # O(n), C implementation
    return [x for x, _ in heapq.nlargest(k, counts.items(), key=lambda kv: kv[1])]

# Simplest, and what you should actually write:
def top_k(items, k):
    return [x for x, _ in Counter(items).most_common(k)]
```

The complexities

$$ \\text{naive: } O(n \\cdot u) \\qquad \\text{sort-all: } O(n + u\\log u) \\qquad \\text{heap: } O(n + u\\log k) $$

With n items and u unique values. For n = 10⁶ with u = 10⁵ and k = 10: the naive version does 10¹¹ comparisons (hours); sorting does \~1.7 × 10⁶ (fast); the heap does \~3.3 × 10⁵. **The heap wins over sorting only when k ≪ u** — which is exactly the "top 10 of a million" case.

**What `most_common(k)` actually does** is worth knowing: it uses `heapq.nlargest` when `k` is given and a full sort when it is not. So the idiomatic one-liner *is* the optimal algorithm — which is the real lesson. Reading the standard library's source is frequently the fastest way to learn what the best-known approach is.

**The follow-up to be ready for:** "what if the data does not fit in memory?" Then you need a streaming approximation — Count-Min Sketch or the Misra–Gries / "Space-Saving" algorithm — which give approximate counts in bounded memory. Exact top-k over a stream provably requires space proportional to the number of distinct items, so approximation is not laziness, it is necessity.

Problem C6harddescriptors & magic

Implement a `@validated` attribute that checks its value on every assignment — e.g. an `Age` that must be an int between 0 and 150. Give two implementations.

Solution

```python
# 1. property — the right answer for ONE attribute on ONE class
class Person:
    def __init__(self, age: int):
        self.age = age                  # goes through the setter, so __init__ is checked too

    @property
    def age(self) -> int:
        return self._age

    @age.setter
    def age(self, value: int) -> None:
        if not isinstance(value, int) or isinstance(value, bool):
            raise TypeError(f"age must be an int, got {type(value).__name__}")
        if not 0 <= value <= 150:
            raise ValueError(f"age out of range: {value}")
        self._age = value

# 2. A DESCRIPTOR — the right answer when you need it on many attributes/classes
class BoundedInt:
    def __init__(self, lo: int, hi: int):
        self.lo, self.hi = lo, hi
    def __set_name__(self, owner, name):        # Python tells us our own name
        self.private = "_" + name
    def __get__(self, obj, objtype=None):
        if obj is None: return self             # accessed on the class, not an instance
        return getattr(obj, self.private)
    def __set__(self, obj, value):
        if not isinstance(value, int) or isinstance(value, bool):
            raise TypeError(f"{self.private[1:]} must be an int")
        if not self.lo <= value <= self.hi:
            raise ValueError(f"{self.private[1:]} must be {self.lo}..{self.hi}")
        setattr(obj, self.private, value)

class Person:
    age    = BoundedInt(0, 150)         # declarative, reusable
    weight = BoundedInt(1, 500)
```

**When to use which:** `property` for one or two attributes — it is obvious to every Python programmer. A **descriptor** when the same validation repeats across many attributes or classes, because otherwise you copy-paste the same setter ten times. Descriptors are the mechanism underneath `property`, `classmethod`, `staticmethod` and every ORM field, so understanding them demystifies a lot of "magic" libraries.

**Three details that catch people:**

- **`isinstance(value, bool)` must be excluded explicitly**, because `bool` is a subclass of `int` — `Person(age=True)` would otherwise pass.
- **`__set_name__`** (3.6+) is how the descriptor learns the attribute name it was assigned to. Before it existed, people passed the name twice and it drifted.
- **Assign through the property in `__init__`** (`self.age = age`, not `self._age = age`), or the constructor bypasses your validation — a very common oversight.

**And the pragmatic answer:** for validating data from outside your program, use `pydantic`. It does all of this declaratively from type hints, with good error messages and serialisation. Write descriptors when you need custom behaviour, not to reimplement a solved problem.

Problem C7hardfloating point

A financial report is off by a few cents. The code is `total = sum(prices)` where prices are floats. Explain, and give the two correct approaches.

Solution

**The cause:** `0.1`, `0.2` and most decimal fractions have no exact binary representation, exactly as in every IEEE 754 language. Each addition rounds, and the errors accumulate over thousands of rows.

```python
>>> 0.1 + 0.2
0.30000000000000004
>>> sum([0.1] * 10) == 1.0
False
>>> f"{sum([0.1] * 10):.20f}"
'0.99999999999999988898'
```

**Approach 1 — integer cents (or the smallest unit).** Store 1999 rather than 19.99; all arithmetic is exact integer arithmetic; divide only when displaying. This is what most payment systems do, it is the fastest option, and it has no dependencies. *Watch out for:* currencies with other exponents (JPY has none, KWD has three) and for division — splitting 100 cents three ways needs an explicit rule for the remaining cent.

**Approach 2 — `decimal.Decimal`.** Exact decimal arithmetic with configurable precision and explicit rounding modes:

```python
from decimal import Decimal, ROUND_HALF_UP, getcontext

getcontext().prec = 28
prices = [Decimal("19.99"), Decimal("5.01")]     # from STRINGS, never floats
total  = sum(prices)                              # Decimal('25.00') — exact
tax    = (total * Decimal("0.0825")).quantize(Decimal("0.01"), ROUND_HALF_UP)
```

**Three rules for `Decimal`:** construct from *strings* (`Decimal(0.1)` faithfully copies the float's error); use `.quantize()` with an explicit rounding mode when you need a fixed number of places; and know that the default rounding is `ROUND_HALF_EVEN` (banker's rounding) which is statistically unbiased but is *not* what most tax authorities specify — hence the explicit `ROUND_HALF_UP` above.

**If you must keep floats** (for a scientific workload where precision matters more than exactness), `math.fsum(values)` computes an exactly-rounded sum and is far more accurate than `sum`. It is the right tool for accumulating many floats — but it is still not the right tool for money.

Problem C8hardimports & structure

Your package has a circular import: `models.py` imports from `services.py` and vice versa. Give four ways to fix it, in order of preference.

Solution

**Why it fails:** importing `models` starts executing it; it hits `from services import X`, which starts executing `services`; that hits `from models import Y` — and `models` is in `sys.modules` but only *half-initialised*, so `Y` does not exist yet. You get `ImportError: cannot import name 'Y' from partially initialized module`.

**Fix 1 — restructure (the real fix).** A cycle means the two modules are really one concept, or there is a third concept hiding inside them. Extract the shared piece into `core.py` that both import, and the cycle disappears. *This is almost always the right answer*, and the import error is doing you a favour by exposing a design problem.

**Fix 2 — depend on an abstraction, not a module.** If `models` needs behaviour from `services`, pass it in (dependency injection) or define a `Protocol` in a third module. The dependency becomes one-directional.

**Fix 3 — import inside the function.** Legitimate, and used in the standard library:

```python
def save(self):
    from services import persist     # resolved at CALL time, not import time
    persist(self)
```

*Trade-off:* a small per-call cost (a dict lookup after the first time), and it hides the dependency from readers and tooling. Acceptable as a localised fix; a smell if it is everywhere.

**Fix 4 — `TYPE_CHECKING`, when the import is only for type hints:**

```python
from __future__ import annotations      # hints become strings, not evaluated
from typing import TYPE_CHECKING
if TYPE_CHECKING:                        # False at run time; mypy still sees it
    from services import Persister

def save(self, p: "Persister") -> None: ...
```

This resolves a very common cause of cycles — importing a module purely to name a type — at zero runtime cost. **Diagnostic tip:** run `python -X importtime -c "import yourpackage"` to see the import tree and timings, which usually makes the cycle and its cost obvious.

### Set D — Debugging real failures hard

Problem D1harddiagnose

Your script works on your machine and fails on a colleague's with `ModuleNotFoundError: No module named 'requests'` — but they insist they installed it. List the likely causes in diagnostic order.

Solution

1. **Installed into a different interpreter.** They ran `pip install requests` where `pip` points at a different Python than the `python` running the script. *Diagnose:* `python -c "import sys; print(sys.executable)"` and `pip -V` (which prints the Python it belongs to) — compare. *Fix:* always use `python -m pip install`, which installs into *that* interpreter by construction.
2. **Virtual environment not activated**, or activated in a different terminal tab, or the IDE is configured to use the system Python while the terminal uses the venv. *Diagnose:* the same `sys.executable` check — if it does not contain `.venv`, that is the answer.
3. **Several Pythons installed.** `python` vs `python3` vs the Microsoft Store shim vs Homebrew vs pyenv. *Diagnose:* `which -a python python3` (or `where` on Windows).
4. **Installed with `sudo` into the system Python** while running as a user, or vice versa.
5. **The package name differs from the import name.** `pip install beautifulsoup4` → `import bs4`; `pip install pillow` → `import PIL`; `pip install python-dateutil` → `import dateutil`. Not the cause here, but it is the cause often enough to check.
6. **A shadowing file** — they have a `requests.py` in the working directory (Problem A8). *Diagnose:* `python -c "import requests; print(requests.__file__)"`.

**The one command that answers almost all of these:**

```bash
python -c "import sys; print(sys.executable); print(sys.path)"
```

**And the permanent fix** is process, not diagnosis: commit a `requirements.txt` or `pyproject.toml`, document `python -m venv .venv && python -m pip install -r requirements.txt` in the README, and have CI run exactly those commands on a clean machine. "Works on my machine" is a reproducibility failure, and the fix is to make the environment part of the repository.

Problem D2hardfind the bug

This function sometimes returns the wrong total. Why?

```python
def process_batches(records, batch_size=100, results=[]):
    for i in range(0, len(records), batch_size):
        batch = records[i:i+batch_size]
        results.append(sum(r["amount"] for r in batch))
    return sum(results)
```

Solution

**The mutable default argument.** `results=[]` is created once, when the function is defined, and *persists between calls*. The first call returns the right answer; the second returns its own total plus the first call's; the third adds all three. The function appears correct in a unit test that calls it once and is wrong in production, which is the worst possible failure mode.

Worse, it is an unbounded memory leak: a long-running service calling this a million times accumulates a million floats that are never released.

```python
def process_batches(records, batch_size=100):
    totals = []                                   # fresh every call
    for i in range(0, len(records), batch_size):
        batch = records[i:i+batch_size]
        totals.append(sum(r["amount"] for r in batch))
    return sum(totals)

# Or, since the intermediate list was never needed:
def process_batches(records, batch_size=100):
    return sum(r["amount"] for r in records)      # batching changed nothing!
```

**The second rewrite is the deeper point.** Once the default-argument bug is removed, the batching does not affect the result at all — it was pure ceremony. Batching matters when each batch does I/O (a database insert, an API call) or when you need bounded memory; it is meaningless for an in-memory sum. **A surprising number of bugs are found by noticing that the buggy code was not needed in the first place.**

**How to catch this class automatically:** `ruff` and most linters flag mutable default arguments (rule `B006`). Running a linter in CI eliminates this bug permanently, which is better than remembering.

Problem D3hardfind the bug

This loop is supposed to remove all inactive users. It misses some. Why, and what are the three correct fixes?

```python
for user in users:
    if not user.active:
        users.remove(user)
```

Solution

**You are mutating a list while iterating over it.** The iterator holds an index; removing an item shifts everything after it down by one, and the iterator's next step skips the element that moved into the vacated position.

With `[A(inactive), B(inactive), C(active)]`: index 0 is A, inactive, removed → the list is `[B, C]`; the iterator moves to index 1, which is now **C** — B was never examined and survives.

**Fix 1 — build a new list (preferred):**

```python
users = [u for u in users if u.active]
```

**Fix 2 — replace the contents in place**, when other names refer to the same list and must see the change:

```python
users[:] = [u for u in users if u.active]      # note the [:] — Part 2 again
```

**Fix 3 — iterate over a copy**, if you must remove during the loop for another reason:

```python
for user in users[:]:          # or list(users)
    if not user.active:
        users.remove(user)
```

**Three further notes:** fix 3 is also **O(n²)**, because `list.remove` scans for the item and then shifts the tail — for large lists prefer fix 1. The same bug exists for dictionaries and sets, where Python is kinder and raises `RuntimeError: dictionary changed size during iteration` instead of silently skipping — iterate over `list(d.keys())` if you must delete while looping. And this is a language-independent trap: Java throws `ConcurrentModificationException` for the same reason.

Problem D4hardfind the bug

A test passes alone and fails when the whole suite runs. List the likely causes.

Solution

This is **test pollution**: some shared state survives between tests. In order of likelihood:

1. **Module-level mutable state.** A global list, dict, cache or counter that one test modifies and another reads. Includes `@functools.cache` on a function whose result depends on configuration — the first test populates it, the second gets a stale answer. *Fix:* a fixture that resets it, `cache_clear()`, or do not use module-level state.
2. **A mutable default argument** accumulating across tests (Problem D2).
3. **Files or directories** left behind by an earlier test, or two tests using the same hard-coded filename. *Fix:* the `tmp_path` fixture, which gives each test its own directory.
4. **Environment variables or `sys.path`** modified and not restored. *Fix:* `monkeypatch.setenv`, which undoes itself automatically.
5. **Patches not undone** — `mock.patch` used without a context manager or decorator.
6. **Test ordering assumptions.** Test B quietly depends on data that test A created. *Diagnose:* `pytest -p no:randomly` versus `pytest-randomly`, which shuffles the order deliberately to expose exactly this.
7. **A database or cache shared between tests** without a transaction rollback or truncation between them.

**The diagnostic procedure:**

```bash
pytest path/to/test_file.py::test_name     # confirm it passes alone
pytest -x --lf                             # stop at the first failure, rerun last-failed
pytest -p no:cacheprovider --tb=short      # full suite, short tracebacks
pip install pytest-randomly && pytest      # random order exposes hidden coupling
```

Then **bisect**: run the failing test together with half the suite, then a quarter, until you identify the specific test that poisons it. The culprit is almost always a line that mutates something defined outside a function.

**The structural fix:** tests must be independent and order-free. If that is hard, the production code probably has too much global state — and the test suite is telling you something true about the design.

Problem D5hardfind the bug

A long-running service grows from 200 MB to 4 GB over a week and is killed. The code has no obvious leak. Where do you look?

Solution

Python has a garbage collector, so "memory leak" here means **something is still referenced that should not be**. The usual suspects:

1. **An unbounded cache.** `@lru_cache(maxsize=None)` or a hand-rolled `cache = {}` keyed by something with unlimited variety (user IDs, URLs, timestamps). The classic. *Fix:* a bounded `maxsize`, a TTL cache, or `weakref.WeakValueDictionary`.
2. **A growing module-level list** — appending results, metrics or log records to a global and never trimming it.
3. **Accumulating handlers or callbacks:** registering a logging handler, signal handler or event listener per request rather than once at startup.
4. **Reference cycles containing `__del__`**, which historically were uncollectable and can still delay collection — or objects kept alive by a traceback stored in a variable (`except Exception as e:` binding a traceback that references the whole frame).
5. **C extensions.** numpy/pandas objects, database cursors or a native library leaking outside Python's heap — in which case Python-level tools show nothing and the process RSS still grows.
6. **Not a leak at all:** fragmentation, or an allocator that does not return freed memory to the OS. A plateau is fine; monotonic growth is not.

**The tools, in order:**

```python
import tracemalloc
tracemalloc.start(25)                     # keep 25 frames of traceback
# ... let it run ...
snap1 = tracemalloc.take_snapshot()
# ... more work ...
snap2 = tracemalloc.take_snapshot()
for stat in snap2.compare_to(snap1, "lineno")[:10]:
    print(stat)                           # the ten lines that allocated most since snap1
```

`tracemalloc` is in the standard library and needs no dependency. Then `gc.get_objects()` with a `Counter` of `type(o).__name__` shows which class is multiplying; `objgraph.show_backrefs` shows *what is holding them*, which is the question that actually matters. For C-level leaks, compare `tracemalloc`'s total against the process RSS — if RSS grows and tracemalloc does not, the leak is outside Python.

**And the preventive habit:** expose a metric for the size of every cache and queue in the service. A leak you can see on a dashboard is a ticket; a leak you discover from an OOM kill at 3 a.m. is an incident.

Problem D6hardperformance bug

A report that took 2 seconds last year now takes 40 minutes. The data grew 10×. What does that tell you, and how do you find it?

Solution

**The arithmetic is the diagnosis.** Data grew 10×; runtime grew 1200×.

$$\\frac{40 \\times 60}{2} = 1200 \\quad\\text{vs}\\quad 10^1 = 10 \\;(\\text{linear}), \\quad 10^2 = 100 \\;(\\text{quadratic}), \\quad 10^3 = 1000 \\;(\\text{cubic})$$

A 1200× growth for 10× data is roughly **O(n³)**, or O(n²) with an extra linear factor inside — such as a nested loop that also does a database query or a list scan. It is emphatically *not* a constant-factor problem, so no amount of micro-optimisation, caching or faster hardware will fix it. **You are looking for a nested loop.**

**How to find it:**

1. **Confirm the shape empirically.** Run on 1%, 2%, 5% and 10% of the data and plot time against n. The curve tells you the exponent, and it takes minutes rather than 40.
2. **Profile on a small sample:** `python -m cProfile -s tottime report.py`. A quadratic hot spot shows up as one function with an enormous `ncalls`.
3. **Look for the usual shapes:** `x in some_list` inside a loop (Part 6); `list.remove` or `del list[0]` in a loop; string `+=` accumulation; a database query inside a loop (the N+1 query problem, which is the most common cause in reporting code); `pd.concat` inside a loop; or `df.iterrows()` over a large DataFrame.
4. **Count the I/O.** If it is 40 minutes of database round-trips, the profiler will show the time in the driver and the fix is one query with a join, not faster Python.

**The general principle worth internalising:** *measure how runtime scales, not just how long it takes.* A program that is 20% slow has a constant-factor problem you can tune; a program whose runtime grows faster than its input has a structural problem that will recur at the next data increase no matter how much you tune it. The ratio above diagnoses which, before you open the profiler.

Problem D7hardreading a traceback

You are handed this traceback from production. What do you conclude and what do you do next?

```text
Traceback (most recent call last):
  File "/app/worker.py", line 88, in handle_message
    record = parse_payload(msg.body)
  File "/app/parsing.py", line 41, in parse_payload
    return {k: TRANSFORMS[k](v) for k, v in data.items()}
  File "/app/parsing.py", line 41, in <dictcomp>
    return {k: TRANSFORMS[k](v) for k, v in data.items()}
KeyError: 'customer_tier'
```

Solution

**What it says:** an incoming message contained a field called `customer_tier` for which `TRANSFORMS` has no entry. Note carefully *which* dict raised: the comprehension indexes `TRANSFORMS[k]`, so the missing key is in your lookup table, **not** in the incoming data. Getting that backwards sends you debugging the wrong system — and the repeated line 41 (once for the function, once for `<dictcomp>`) is the clue that the failure is inside the comprehension.

**What it means in context:** an upstream producer started sending a new field. Your parser assumed the set of fields was closed. This is a *contract* failure between services, not a logic error.

**What to do, in order:**

1. **Decide the policy, explicitly:** should an unknown field be ignored, passed through untransformed, or rejected? All three are defensible; silently crashing the worker is not. For a message consumer, "ignore unknown fields and log once" is usually right — it keeps you running when the producer adds a field.
2. **Make the failure survivable:** wrap the per-message handler so one bad message goes to a dead-letter queue instead of killing the worker, and log the message ID and the offending field.
3. ```python
   def parse_payload(data: dict) -> dict:
       out, unknown = {}, []
       for k, v in data.items():
           fn = TRANSFORMS.get(k)
           if fn is None:
               unknown.append(k); continue      # policy: ignore, but RECORD it
           try:
               out[k] = fn(v)
           except (ValueError, TypeError) as exc:
               raise PayloadError(f"field {k!r}: {exc}") from exc
       if unknown:
           log.warning("unknown fields ignored: %s", sorted(unknown))
       return out
   ```
4. **Add the test** — a payload with an unexpected field, and one with a field of the wrong type — before deploying the fix.
5. **Then fix the process:** a schema shared with the producer (JSON Schema, protobuf, pydantic model) turns "a new field crashes the consumer at 3 a.m." into a compile-time or contract-test failure. The traceback is a symptom; the absence of a schema is the cause.

### Set E — Production and interview level interview / production

Problem E1interviewdesign

Design a function that processes a 100 GB log file and returns the top 20 IP addresses by request count. The machine has 8 GB of RAM. Walk through your reasoning.

Solution

**Step 1 — establish what must fit.** The file does not fit, but the *answer* might. The memory requirement is the number of *distinct* IPs, not the number of lines. IPv4 has 4 billion possibilities, but a real log typically has 10⁵–10⁷ distinct clients. At roughly 60 bytes per dict entry plus the string, 10 million distinct IPs is around 1–2 GB — tight but feasible; 100 million is not.

```python
from collections import Counter

def top_ips(path, n=20):
    counts = Counter()
    with open(path, encoding="utf-8", errors="replace") as f:
        for line in f:                       # streams: constant memory for the FILE
            ip, _, rest = line.partition(" ")
            counts[ip] += 1                  # memory grows with DISTINCT ips only
    return counts.most_common(n)
```

**Step 2 — state the assumption out loud**: this works if distinct IPs fit in memory. That is the whole design question, and an interviewer is listening for whether you noticed.

**Step 3 — if they do not fit, three options:**

- **Shard by hash.** Make one pass writing each line to one of 256 files chosen by `hash(ip) % 256`. All occurrences of an IP land in the same shard, so you can count each shard independently in memory and merge the per-shard top-20s. This is MapReduce, by hand, and it is exact.
- **Approximate.** A Count-Min Sketch or the Space-Saving algorithm gives the heavy hitters in *bounded* memory with a provable error bound. Exact top-k over a stream requires space proportional to the distinct count, so approximation is a mathematical necessity rather than laziness.
- **Use the right tool.** `sort | uniq -c | sort -rn | head -20` does this with external merge sort and will beat most hand-written Python; DuckDB will query the file directly. Knowing when not to write Python is part of the answer.

**Step 4 — the practical details that separate a good answer:** speed will be dominated by I/O and by per-line parsing, so avoid a regex if `partition` suffices; `errors="replace"` so one corrupt byte does not abort a six-hour job; process the file in parallel by byte ranges aligned to newlines if CPU-bound; and report progress, because a job with no output for six hours is indistinguishable from a hung one.

Problem E2productionAPI client

Write a client for a REST API that must be reliable in production. What does "reliable" require?

Solution

```python
import httpx, logging, time
from dataclasses import dataclass

log = logging.getLogger(__name__)

class APIError(Exception): ...
class RateLimited(APIError): ...
class ServerError(APIError): ...        # retryable
class ClientError(APIError): ...        # NOT retryable — fix the request

@dataclass
class Client:
    base_url: str
    token: str
    timeout: float = 10.0               # 1. ALWAYS a timeout
    max_retries: int = 3

    def __post_init__(self):
        self._client = httpx.Client(    # 2. reuse the connection pool
            base_url=self.base_url, timeout=self.timeout,
            headers={"Authorization": f"Bearer {self.token}",
                     "User-Agent": "myapp/1.0"},     # 3. identify yourself
        )

    def get(self, path: str, **params):
        last = None
        for attempt in range(1, self.max_retries + 1):
            try:
                r = self._client.get(path, params=params)
                if r.status_code == 429:                     # 4. honour Retry-After
                    wait = float(r.headers.get("Retry-After", 2 ** attempt))
                    log.warning("rate limited, sleeping %.1fs", wait)
                    time.sleep(wait); last = RateLimited(path); continue
                if 500 <= r.status_code < 600:                # 5. retry server errors
                    last = ServerError(f"{r.status_code} for {path}")
                    time.sleep(2 ** attempt); continue
                if 400 <= r.status_code < 500:                # 6. do NOT retry these
                    raise ClientError(f"{r.status_code}: {r.text[:200]}")
                return r.json()
            except (httpx.TimeoutException, httpx.ConnectError) as exc:
                last = exc
                if attempt < self.max_retries:
                    time.sleep(2 ** attempt)
        raise APIError(f"failed after {self.max_retries} attempts") from last

    def close(self): self._client.close()
    def __enter__(self): return self
    def __exit__(self, *exc): self.close(); return False
```

**What "reliable" requires, as a checklist:**

1. **A timeout on every request.** Neither `requests` nor a raw socket has one by default; without it a single unresponsive server hangs your worker indefinitely. This is the most common production failure in Python HTTP code.
2. **Connection reuse.** A `Session`/`Client` keeps the TCP and TLS connection open; creating one per request costs a handshake each time and exhausts ephemeral ports under load.
3. **Retry only what is retryable.** 5xx and network errors, yes; 4xx, no — retrying a 400 four times just makes the same mistake four times. And only retry *idempotent* operations, or use an idempotency key.
4. **Exponential backoff, and honour `Retry-After`.** Hammering a degraded service is how you turn a blip into an outage.
5. **Distinct exception types** so callers can act differently on "my request was wrong" versus "the server is sick".
6. **Structured logging** of status, attempt and latency — you cannot debug an integration you cannot see.
7. **A context manager** so connections are released.

**What to add for real scale:** a circuit breaker (stop calling a service that is failing), a per-host concurrency limit, metrics for latency percentiles, and `tenacity` instead of the hand-rolled retry loop.

Problem E3productioncode review

Review this as if it were a pull request. Find everything.

```python
import os, json

CACHE = {}

def get_user_orders(user_id, status = 'all', limit = 100):
    key = str(user_id) + status
    if key in CACHE: return CACHE[key]
    conn = get_db()
    q = "SELECT * FROM orders WHERE user_id = " + str(user_id)
    if status != 'all': q += " AND status = '" + status + "'"
    rows = conn.execute(q).fetchall()
    result = []
    for r in rows:
        result.append({'id': r[0], 'total': float(r[3]), 'status': r[5]})
    CACHE[key] = result
    return result[:limit]
```

Solution

**Security (blocks the merge):**

1. **SQL injection.** The query is built by string concatenation. A `status` of `' OR '1'='1` dumps every order; worse payloads drop tables. **Use parameters:** `conn.execute("SELECT ... WHERE user_id = ? AND status = ?", (user_id, status))`. There is no acceptable reason to concatenate user input into SQL.
2. **No authorisation check.** Nothing verifies the caller may read *this* user's orders — a classic broken-access-control bug (IDOR).

**Correctness:**

3. **The cache key is ambiguous.** `str(user_id) + status` means user 1 with status "23all" collides with user 12 with status "3all". Use a tuple: `(user_id, status)`.
4. **`limit` is applied after caching**, so the cache stores the full result and the first caller's limit is irrelevant — but worse, the limit is applied in *Python* after fetching every row from the database. Put it in the query.
5. **The cache returns the shared mutable list** (Problem C2) — any caller mutating it corrupts the cache.
6. **Unbounded cache** with no eviction or TTL: a memory leak, and it will serve stale data forever after an order changes.
7. **`SELECT *` with positional indexing** (`r[0]`, `r[3]`, `r[5]`). Add a column to the table and every index silently shifts — this is a bug that appears at the next migration. Name the columns.
8. **The connection is never closed** and there is no transaction handling.

**Style and typing:** mutable-looking defaults with spaces around `=` in the signature (PEP 8 says no spaces for defaults without annotations), no type hints, no docstring, \`os\`/\`json\` imported and unused.

```python
from functools import lru_cache

def get_user_orders(conn, user_id: int, status: str | None = None,
                    limit: int = 100) -> list[Order]:
    """Return this user's orders, newest first. Caller must authorise access."""
    sql = ("SELECT id, total, status FROM orders WHERE user_id = ?"
           + (" AND status = ?" if status else "")
           + " ORDER BY created_at DESC LIMIT ?")
    args = (user_id, status, limit) if status else (user_id, limit)
    return [Order(id=r["id"], total=Decimal(str(r["total"])), status=r["status"])
            for r in conn.execute(sql, args)]
```

Note what the rewrite also fixes: the connection is *injected* rather than fetched from a global, which makes the function testable; the limit is in the query; the columns are named; and the cache is gone — because caching is a separate concern that belongs in a decorated wrapper with a bounded size and a TTL, not interleaved with data access.

Problem E4interviewjudgement

A colleague proposes rewriting your team's data pipeline from pandas to pure Python "to remove the dependency and speed it up." Give a technical opinion.

Solution

The proposal has two claims; one is likely false and the other needs evidence.

**"Speed it up" is almost certainly backwards.** pandas delegates to numpy, which runs loops in compiled C over contiguous typed memory. This guide measured a 13× gap on a trivial element-wise operation and a 7× gap on a simple sum — and the gap *widens* for group-bys, joins and string operations, which pandas implements with hash tables in C. Pure Python would need to re-implement all of that, worse. Unless the pipeline is dominated by per-row Python callbacks (where pandas is genuinely poor, because `df.apply` runs interpreted code per row), the rewrite will be slower.

**"Remove the dependency" is a real concern deserving a real answer.** pandas is a large dependency: slow to import (hundreds of milliseconds), big in a container image, with its own release cadence and occasional breaking changes. Those costs are concrete for a Lambda function or a CLI tool with a 200 ms budget; they are irrelevant for a nightly batch job.

**What I would say:**

1. **Ask what problem we are solving.** Is the pipeline too slow? Is the image too big? Is a pandas upgrade breaking us? Each has a different fix, and only one of them is "rewrite".
2. **Profile first.** If it is slow, where? A single `df.apply` or `iterrows` is a frequent culprit, and vectorising that one line is an afternoon rather than a quarter.
3. **Consider the alternatives between the extremes:** `polars` (faster, lower memory, better API, still a dependency), `duckdb` (SQL over files, excellent for aggregation pipelines), or pure Python with `csv` + generators *if* the operations really are simple row-wise transformations and streaming.
4. **Price the rewrite honestly:** re-implementing joins, group-bys, null handling, type coercion and time zones is months of work and will reintroduce bugs pandas fixed years ago.

**The meta-point an interviewer is listening for:** you treat "rewrite it" as a hypothesis with a cost, you ask for the underlying problem, and you know roughly *why* pandas is fast — because the alternative is an opinion contest, and those are won by whoever is most confident rather than most correct.

Problem E5productionpackaging

Your library works for you and fails for users with `ModuleNotFoundError` after they install it. Diagnose, then describe a packaging setup that cannot have this problem.

Solution

**The diagnosis, almost always:** your package works for you because you run it from the project root, where the current directory is on `sys.path` and your source happens to be importable. When installed, only what the build *declared* ships — and a missing `packages` declaration, a sub-package without an `__init__.py`, or a data file not listed is simply absent.

```toml
# pyproject.toml — the modern standard (PEP 517/518/621)
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "mypackage"
version = "0.1.0"
description = "..."
requires-python = ">=3.10"
dependencies = ["httpx>=0.27", "pydantic>=2"]      # LOWER bounds, not pins

[project.optional-dependencies]
dev = ["pytest", "mypy", "ruff"]

[project.scripts]
mytool = "mypackage.cli:main"                       # creates the `mytool` command

[tool.hatch.build.targets.wheel]
packages = ["src/mypackage"]                        # the src layout
```

**Why the `src/` layout structurally prevents this bug:** with your code under `src/mypackage/`, it is *not* importable from the project root. So your tests can only pass if the package is genuinely installed — which means you are testing what your users get, every time. With a flat layout, local imports silently succeed from the source tree and you never exercise the installed artifact until a user does.

**The verification that closes the loop:**

```bash
python -m build                      # produces dist/*.whl and *.tar.gz
python -m venv /tmp/fresh && /tmp/fresh/bin/python -m pip install dist/*.whl
cd /tmp && /tmp/fresh/bin/python -c "import mypackage; print(mypackage.__file__)"
/tmp/fresh/bin/mytool --help         # does the entry point work?
unzip -l dist/*.whl                  # is every module and data file actually in there?
```

That last command is the one people skip: **look inside the wheel.** It is a zip file, and listing it answers "did my data files/templates/type stubs ship?" definitively.

**Three more rules:** include a `py.typed` marker file if your package has type hints, or consumers get none of the benefit; use *lower* bounds for library dependencies and exact pins only in applications (a library that pins `httpx==0.27.1` makes itself uninstallable alongside anything else); and publish to TestPyPI first, then install from there into a clean container. CI that builds the wheel and installs it in a fresh environment catches essentially this entire bug class.

Problem E6productionconcurrency design

A service must process incoming jobs: each downloads a file (I/O), resizes an image (CPU), and writes to a database (I/O). Design the concurrency.

Solution

**The key observation: the stages have different bottlenecks**, so one concurrency model for the whole pipeline is wrong. Download and database writes are I/O-bound and should overlap heavily; resizing is CPU-bound and is limited by cores.

```python
import asyncio
from concurrent.futures import ProcessPoolExecutor

CPU_POOL = ProcessPoolExecutor(max_workers=os.cpu_count())

async def handle(job, session, db, sem):
    async with sem:                                   # bound download concurrency
        data = await download(session, job.url)       # I/O: overlaps freely

    loop = asyncio.get_running_loop()
    resized = await loop.run_in_executor(             # CPU: real parallelism,
        CPU_POOL, resize_image, data, job.size)       # and does NOT block the loop

    await db.insert(job.id, resized)                  # I/O again

async def main(jobs):
    sem = asyncio.Semaphore(50)                       # at most 50 downloads at once
    async with httpx.AsyncClient() as session, Database() as db:
        await asyncio.gather(*(handle(j, session, db, sem) for j in jobs),
                             return_exceptions=True)  # one failure ≠ total failure
```

**The reasoning, stage by stage:**

- **Downloads: asyncio with a semaphore.** Thousands of concurrent waits cost kilobytes each; the semaphore protects the remote server and your file-descriptor limit. Threads would also work and cost \~8 MB of stack each.
- **Resize: a process pool, via `run_in_executor`.** This is the crucial detail — calling `resize_image` directly inside the coroutine would block the entire event loop and serialise every other job. Handing it to a process pool keeps the loop responsive *and* escapes the GIL. (If the resize library releases the GIL, as Pillow-SIMD and many C libraries do, a thread pool is cheaper because it avoids pickling the image.)
- **Database: async driver, with a connection pool** sized to what the database can take — typically far fewer than 50. Each stage gets its own limit.
- **`return_exceptions=True`** so one bad job does not cancel the batch; log the failures and continue.

**What a strong answer adds:** backpressure. If jobs arrive faster than you process them, `gather` over an unbounded list builds the whole queue in memory. In production this wants a bounded `asyncio.Queue` with a fixed number of worker tasks — then the queue's size *is* the backpressure signal, and the system degrades gracefully instead of running out of memory. And measure before building any of it: if jobs arrive once a minute, a simple sequential loop is the correct engineering answer.

Problem E7productioncapstone

Specify a production-quality Python library — a retry-and-cache HTTP fetcher. Do not write the implementation; write the API, the error model, the test plan and the release setup.

Solution

```python
"""fetchkit — HTTP fetching with retries, caching and rate limiting.

THREAD SAFETY: a Fetcher is safe to share between threads; it is NOT safe to
  share between processes (each needs its own).
CACHING:       responses are cached by (method, url, sorted params) only when
  the server allows it and the status is 2xx. The cache is bounded and TTL'd.
RETRIES:       idempotent methods only (GET/HEAD/PUT/DELETE) unless you pass
  an idempotency key. POST is NEVER retried by default.
"""
from typing import Protocol, Mapping, Any

class FetchError(Exception):
    """Base. Every error below carries .url, .attempts and .elapsed."""
class Timeout(FetchError): ...
class RateLimited(FetchError):
    retry_after: float | None
class ServerError(FetchError):      # 5xx — retried
    status: int
class ClientError(FetchError):      # 4xx — not retried
    status: int

class Cache(Protocol):              # pluggable: memory, disk, Redis
    def get(self, key: str) -> bytes | None: ...
    def set(self, key: str, value: bytes, ttl: float) -> None: ...

class Fetcher:
    def __init__(self, *, timeout: float = 10.0, max_retries: int = 3,
                 backoff: float = 2.0, cache: Cache | None = None,
                 cache_ttl: float = 300.0, rate_limit: float | None = None,
                 user_agent: str = "fetchkit/1.0") -> None: ...

    def get(self, url: str, *, params: Mapping[str, Any] | None = None,
            headers: Mapping[str, str] | None = None,
            force_refresh: bool = False) -> "Response": ...

    def close(self) -> None: ...
    def __enter__(self) -> "Fetcher": ...
    def __exit__(self, *exc) -> bool: ...

    @property
    def stats(self) -> "Stats":
        """Counters: requests, cache hits/misses, retries, failures. Advisory."""
```

**The error model** is the part most candidates skip and the part that determines whether the library is usable. Decisions made explicit above: one base class so callers can catch everything; *separate* types for retryable and non-retryable failures so callers can distinguish "my request is wrong" from "the server is sick"; context (`url`, `attempts`, `elapsed`) on every exception because a log line without the URL is useless; and `retry_after` surfaced as data rather than buried in headers.

**Keyword-only arguments throughout** (the `*`), so every option is named at the call site and the signature can be extended without breaking anyone.

**The test plan:**

- **Unit, with a mock transport** — never the real network. Cover: 200; 404; 500 then 200 (retry succeeds); 500 ×4 (gives up, raises `ServerError` with `attempts=4`); 429 with and without `Retry-After`; connection error; timeout; redirect; empty body; huge body.
- **Cache behaviour:** hit, miss, expiry, `force_refresh`, and that a 500 is *not* cached.
- **Retry behaviour:** assert the *number* of attempts and the sleep durations — inject a fake clock rather than actually sleeping, or the suite takes minutes.
- **Property-based** (hypothesis): for any sequence of status codes, the number of requests never exceeds `max_retries`, and a non-retryable status is attempted exactly once.
- **Concurrency:** 50 threads sharing one `Fetcher`; assert no corrupted cache entries and that the rate limiter's bound holds.
- **Integration,** marked `@pytest.mark.network` and excluded by default, against `httpbin` — so CI is deterministic but the real path is exercised on demand.

**Release setup:** `pyproject.toml` with lower-bound dependencies; `src/` layout; `py.typed`; `ruff` + `mypy --strict` + `pytest --cov` in CI on Python 3.10–3.14 and on Linux/macOS/Windows; semantic versioning with a CHANGELOG; build the wheel in CI and install it into a clean venv before publishing; and a documented support policy for Python versions. **What this problem assesses is whether you understand that a library is its contract** — the error model, thread-safety statement, retry policy and version support are the deliverable, and the implementation is the easy part.

### Set F — Rapid fire core

Problems F1–F5coreconcept check

1. What is the difference between `is` and `==`, and when may you use `is`?
2. Why does `def f(x=[])` surprise people, and what is the fix?
3. When do threads help in Python and when do they not? Why?
4. What is the difference between a list comprehension and a generator expression, and when does it matter?
5. Name three things that make a Python program use far more memory than you expect.

Answers

1. **`==` compares value** (it calls `__eq__`, which classes can define); **`is` compares identity** (are these the same object?). Use `is` only with `None`, `True`, `False` and your own sentinel objects. `x is 257` may be True or False depending on caching and constant folding — an implementation detail, never a contract.
2. The default is evaluated **once, when the `def` executes**, and stored on the function object (`f.__defaults__`), so a mutable default is shared across all calls. Fix: `def f(x=None): if x is None: x = []`. In a dataclass, `field(default_factory=list)`.
3. **Threads help when you are waiting** (network, disk, subprocess, `sleep`) because the GIL is released during I/O — measured here as 2001 ms → 252 ms for eight waits. **They do not help when you are computing** in pure Python, because only one thread may execute bytecode at a time — measured as 498 ms → 515 ms, slightly *worse*. For CPU work use processes (301 ms), or numpy, which releases the GIL inside its C loops.
4. A list comprehension **builds the whole list in memory immediately**; a generator expression produces items **one at a time, on demand**. It matters whenever the sequence is large or infinite, whenever you only consume it once, and whenever you might stop early — measured here as 8.4 MB versus 192 bytes for a million items, and 238 ms versus 151 ms for `sum()` over five million. Use a list when you need to index it, measure it or iterate it twice.
5. **(a)** Object overhead — every int is \~28 bytes plus an 8-byte pointer, so a list of a million ints is \~36 MB against numpy's 4 MB. **(b)** Loading a whole file or query result into a list instead of streaming it. **(c)** Unbounded caches and module-level collections that only ever grow. Honourable mentions: per-instance `__dict__` on millions of small objects (fix with `__slots__`), and holding a reference to one small slice of a huge structure that keeps the whole thing alive.

Part 19

## Python vs The World: An Honest Assessment

Python is the most widely used programming language in the world and it is slow, loosely typed and hard to package. Both halves are true, and an expert can say precisely when each matters.

### 19.1 What Python is genuinely best at

##### Time to working code

The distance between an idea and a running program is shorter than in anything else mainstream. For research, analysis, automation and prototyping — where the expensive resource is your time, not the CPU's — that dominates every other consideration.

##### The libraries

numpy, pandas, scipy, scikit-learn, PyTorch, Django, FastAPI, Jupyter. For data work and machine learning the ecosystem is not merely good, it is where the field happens. Choosing another language there means reimplementing or wrapping.

##### Readability as a design goal

Enforced indentation, few special characters, and a culture of explicitness mean Python written by a stranger is usually legible. That matters more than elegance in code that outlives its author.

##### It glues things together

Python is the best available interface to C, C++, Rust and Fortran. The pattern — a fast compiled core with a Python surface — is why the slow language runs the fastest numerical software in existence.

### 19.2 What Python is genuinely bad at

| Weakness | Consequence | What you do about it |
| --- | --- | --- |
| **Speed.** 10–100× slower than C for interpreted loops | CPU-bound work is painful; tight latency budgets are hard | Vectorise (numpy), move hot paths to a compiled extension, or use another language for that component |
| **The GIL.** No parallel pure-Python threads | Multi-core CPU work needs processes, which cost memory and copying | Processes; release the GIL in C code; and watch free-threaded builds (Part 15.3) |
| **Memory.** Every value is a boxed object | \~36 bytes per integer in a list; large datasets do not fit | numpy/arrow for bulk data; `__slots__`; stream instead of loading |
| **Dynamic typing** catches type errors at run time, if ever | Refactoring a large codebase is risky; some bugs reach production | Type hints + mypy/pyright in CI (Part 12); tests |
| **Packaging and environments** | The most common source of lost days for beginners and of CI breakage for teams | `venv` discipline, lockfiles, `src/` layout, CI that installs from a clean state |
| **Deployment size.** The interpreter plus dependencies | Container images of hundreds of MB; cold starts of hundreds of ms | Slim base images, `--no-deps` audits, or a compiled language at the edge |
| **No real privacy or immutability** by default | Any caller can reach into any object; defensive design is manual | Convention (`_private`), frozen dataclasses, `MappingProxyType` |
| **Mobile and browser** are second-class | Not a realistic choice for an iOS app or a front end | Swift/Kotlin/JS; Pyodide and PyScript exist but are niche |

### 19.3 The alternatives, compared fairly

| Language | Genuine advantage over Python | Why Python still wins often |
| --- | --- | --- |
| **Go** | Compiled, fast, true parallelism, one static binary, excellent for network services and CLI tools. Trivial deployment. | Far fewer libraries for data and ML; more verbose; the type system is deliberately simple, which can mean repetition |
| **Rust** | C-level speed with memory safety and fearless concurrency; superb tooling (cargo). Increasingly how Python's own fast parts are written (`ruff`, `uv`, `polars`, `pydantic-core`) | Steep learning curve; much slower to write; overkill for a script or an analysis |
| **JavaScript / TypeScript** | Runs in every browser; one language across front and back end; TypeScript's type system is more expressive than Python's | Weaker numeric and scientific ecosystem; the runtime semantics have sharper edges |
| **Julia** | Designed for exactly Python's weak spot: fast numerical code *without* dropping to C. Genuinely elegant multiple dispatch | Much smaller ecosystem and community; slow first-call compilation; Python's libraries are already good enough for most |
| **R** | Statistics and visualisation depth; the tidyverse is a better data-manipulation design than pandas in several respects | Weaker as a general-purpose language; harder to put into production |
| **C / C++** | Maximum control and speed; what the operating system and Python itself are written in | Manual memory management, long development time — and you will probably end up calling it *from* Python anyway |

The honest recommendation, by job

- **Data analysis, ML, scientific computing:** Python, without serious competition, because the ecosystem is the field.
- **Automation, scripting, glue, internal tools:** Python. Fast to write, easy for colleagues to modify.
- **Web backends:** Python (Django/FastAPI) is an excellent choice; Go or TypeScript are equally defensible, and the deciding factor is usually your team's existing skills, not the language.
- **High-throughput, low-latency infrastructure:** Go or Rust. Python's per-request overhead and GIL become real constraints.
- **Embedded, kernels, drivers, real-time:** C or Rust. Python is not in the conversation (MicroPython notwithstanding).
- **A CPU-bound component in a Python system:** do not rewrite the system. Profile, vectorise, and if that is not enough write *that component* in Rust or C and keep the Python interface. This hybrid is the dominant architecture in modern data infrastructure for good reason.

Part 20

## Research Gaps, Open Problems and Project Ideas

Eighteen places where Python's world is genuinely unsolved — each with why it is open and something you could build. Python is thirty-five years old and the research and engineering around it is more active now than at any point in its history.

### 20.1 Runtime and performance

Gap 01activethe JIT question

**The gap.** CPython has gained a specialising adaptive interpreter and, from 3.13, an experimental copy-and-patch JIT. The gains so far are real but modest compared with PyPy or JavaScript's JITs, which achieve far larger speed-ups on similar dynamic languages.

**Why it is still open.** Python's semantics are extraordinarily dynamic — any attribute, any class, any module-level name can change at any moment, and C extensions can reach into object internals. A JIT must therefore guard every assumption and be able to deoptimise, and the enormous installed base of C extensions constrains what the object layout can become. PyPy demonstrated the speed is achievable and paid for it in C-extension compatibility, which is precisely why adoption stalled.

**Build this.** (a) A **public, reproducible benchmark suite of *real* workloads** — not microbenchmarks — tracked across CPython versions, PyPy and the free-threaded build, with the code and data published. The community's performance discussions are badly served by the absence of this. (b) A study of *which* dynamic features real code actually uses: if 99% of classes are never monkey-patched after definition, that is a quantified argument for more aggressive specialisation, and nobody has published the measurement at scale.

Gap 02frontierfree-threading

**The gap.** PEP 703 removes the GIL in an official build, which is the largest change to CPython's execution model ever attempted. The open question is whether the ecosystem follows: thousands of C extensions assume the GIL protects their state, and single-threaded performance on the free-threaded build is measurably worse.

**Why it is still open.** Thread safety cannot be verified mechanically for existing C code — maintainers must audit by hand. And the trade-off is genuinely contested: most Python programs are single-threaded, so a few percent of universal slowdown to benefit parallel workloads is a real cost to almost everyone.

**Build this.** (a) A **compatibility scanner** for C extensions: static analysis that flags global mutable state, non-atomic refcount manipulation and unguarded statics, producing a per-package migration report. The ecosystem needs this and it does not exist in a usable form. (b) Measure *real* applications on both builds and publish where the crossover lies — the honest answer to "should I switch?" currently rests on very little public data.

Gap 03tractablestartup and import cost

**The gap.** Importing pandas takes hundreds of milliseconds. For a CLI tool, a serverless function or a git hook, interpreter startup plus imports can exceed the actual work by an order of magnitude — and it is the reason many teams rewrite small Python tools in Go.

**Why it is still open.** Imports execute arbitrary module-level code, so they cannot simply be cached or deferred in general. Lazy importing (PEP 690 was withdrawn) breaks code that relies on import side effects. Every proposed fix trades compatibility for speed.

**Build this.** An **import-cost analyser and advisor**: run `-X importtime`, attribute the cost to packages, and then statically determine which imports in a given program could be made lazy without changing behaviour (no side effects, used only inside functions) — and auto-generate the `if TYPE_CHECKING` / function-local rewrite. A measurable, publishable win on a problem thousands of projects have.

Gap 04high impactmemory per object

**The gap.** 28 bytes for a small integer, \~36 bytes per element in a list of them. For large-scale data this forces every serious workload out of native Python containers and into numpy, arrow or a database — and that boundary is a constant source of friction and copying.

**Why it is still open.** The object header carries a refcount and a type pointer, both load-bearing. Tagged pointers (encoding small integers in the pointer itself, as many Lisp and JS runtimes do) would help but break the C API that every extension depends on. This is the same compatibility wall as Gap 01.

**Build this.** A **memory-layout advisor**: profile a running program's heap composition by type (`tracemalloc` plus `gc.get_objects`), then suggest concrete transformations — "these 4 million dicts have identical keys: use a dataclass with slots, saving an estimated 1.2 GB"; "this list of floats could be an array, saving 85%". The analysis is tractable and the advice is actionable, and no such tool is in common use.

### 20.2 Types and correctness

Gap 05activeno formal type-system spec

**The gap.** Python's type system is defined by PEPs, a conformance effort and the behaviour of several independently implemented checkers — mypy, pyright, pyre, pytype — which *disagree* on real code. The same file can be clean in one and erroneous in another.

**Why it is still open.** The system grew feature by feature over a decade without a unifying formal semantics. Gradual typing's interaction with `Any`, variance, overloads, descriptors and metaclasses produces genuinely hard corners, and no checker implements the whole thing identically. A formal specification effort is under way and is a large undertaking.

**Build this.** A **differential testing corpus**: run several checkers over a large body of real typed Python, catalogue every disagreement, and classify each as a bug in one checker, an ambiguity in the specification, or an intentional difference. That catalogue is exactly what the specification effort needs, it is mechanical to produce, and it would be immediately cited.

Gap 06high impactruntime/static gap

**The gap.** Type hints are *not* enforced at run time. A function annotated `-> int` can return a string and nothing complains. So a program can pass a strict type check and still fail on real data, because the data crossed a boundary the checker could not see — JSON from an API, a database row, a deserialised message.

**Why it is still open.** Full runtime checking is expensive (every call, every container element) and the semantics are unclear for generics — checking `list[int]` properly means inspecting every element on every call. Pydantic solves the boundary case well; the general case remains a performance-versus-safety trade with no satisfying answer.

**Build this.** **Measure the gap empirically:** instrument a large typed codebase to record actual runtime types at function boundaries, compare against the declarations, and report how often and where they diverge. Everyone assumes annotations drift from reality; nobody has published how much, where, or which kinds of annotation are least reliable. That data would shape both tooling and practice.

Gap 07tractabletyping dynamic patterns

**The gap.** Decorators that change a signature, `**kwargs` forwarding, metaclass-generated attributes, and plugin registries are all idiomatic Python and all are hard or impossible to type precisely. `ParamSpec` and `Concatenate` helped; large areas remain where the honest annotation is `Any`.

**Why it is still open.** These patterns are dynamic by nature — the type genuinely depends on runtime values. Typing them fully would require dependent types, which is a research frontier in its own right and a hard sell for a language valued for approachability.

**Build this.** A survey and taxonomy: harvest the most common dynamic patterns from the top few hundred PyPI packages, classify which are expressible in today's type system, and publish both the patterns and the best-known annotations for each. This would double as the missing cookbook — "how do I type a decorator that adds an argument?" currently has no canonical answer.

### 20.3 Packaging, security and reproducibility

Gap 08high impactpackaging fragmentation

**The gap.** pip, poetry, pdm, hatch, conda, uv. Each solves overlapping problems differently; none is universally correct; the recommended answer has changed several times in a decade. This is reliably the biggest obstacle for newcomers and a recurring tax on teams.

**Why it is still open.** The requirements genuinely conflict: a scientist needs non-Python binaries (CUDA, BLAS); a library author needs to build wheels for many platforms; an application author needs a lockfile; a beginner needs one obvious command. Standardising on PEP-defined interfaces (pyproject.toml, build backends) has helped enormously — but the *workflow* layer above remains plural by design.

**Build this.** (a) An **empirical study of failure modes**: scrape packaging questions from the last five years, classify the root causes, and quantify which are fixed by current tooling and which are not. The community argues about this with anecdotes. (b) A **migration and diagnostic tool** that inspects a broken environment and explains, in plain language, exactly which of the six causes from Problem D1 applies.

Gap 09unsolvedsupply-chain security

**The gap.** `pip install` runs arbitrary code from a package you may have typo'd. PyPI has added trusted publishing and attestations, and typosquatting, dependency confusion and compromised maintainer accounts remain live attack routes affecting many packages a year.

**Why it is still open.** Open publication is the ecosystem's strength and its attack surface. Mandatory signing or review would exclude most contributors; sandboxing installs breaks packages that legitimately compile C at install time. And transitive dependencies mean a single project may trust hundreds of maintainers it has never heard of.

**Build this.** (a) A **pre-install risk report**: before installing, summarise each new transitive dependency — age, maintainer count, recent ownership changes, whether it executes code at install time, similarity to a more popular name. Nothing like this is in the default workflow. (b) Quantify how many top packages would break under install-time sandboxing; that number is the actual obstacle and nobody has measured it.

Gap 10tractablereproducible environments

**The gap.** "It worked last month" fails because a transitive dependency published a new version. Lockfiles exist but are tool-specific and not interoperable; `pip freeze` captures versions but not hashes, platform markers or the resolution that produced them. PEP 751 proposes a standard lockfile, which is recent.

**Why it is still open.** A true lock must pin the full transitive graph *per platform and per Python version*, including binary wheels, and remain resolvable when a version is yanked. Doing that portably across the ecosystem's build backends is harder than it sounds.

**Build this.** A **lockfile interoperability converter and verifier**: translate between the major formats, and independently verify that a lock actually reproduces — install it in clean containers on several platforms and diff the resulting site-packages. The verification half is the valuable part, because "we have a lockfile" and "our builds are reproducible" are different claims and the gap between them is unmeasured.

Gap 11industrialnative extension distribution

**The gap.** A package with C or Rust code must ship wheels for every combination of OS, architecture and Python version, now multiplied by free-threaded builds. The matrix is large, the build infrastructure is complex, and small maintainers simply cannot sustain it.

**Why it is still open.** Binary compatibility is inherently platform-specific. The stable ABI (`abi3`) helps and restricts which APIs you may use; manylinux policies must track glibc; and Apple Silicon, musl and WebAssembly all added dimensions.

**Build this.** Measure the burden: for the top native packages, how many wheels are published, how long does the matrix take to build, how often does a platform get dropped, and **how many downloads fall back to a source build** (which is where users' install failures come from)? A clear picture of where the matrix actually fails would direct effort far better than the current anecdote-driven discussion.

### 20.4 Practice, tooling and people

Gap 12activeLLM-generated Python

**The gap.** Language models write plausible Python, and benchmarks largely measure whether a function passes unit tests. That is a weak proxy: it does not measure security (SQL injection, unvalidated input, secrets in code), resource handling (unclosed files, unbounded caches), concurrency correctness, or the accidental O(n²) patterns this guide spends Part 14 on.

**Why it is still open.** Richer evaluation requires running static analysis, sanitizer-equivalents, and performance measurement over generated code — and agreeing what "good Python" means beyond correctness. Training data is also skewed toward tutorial-quality code, which is exactly where `except: pass` and string-concatenated SQL live.

**Build this.** A **quality-aware benchmark**: take an existing functional benchmark and additionally run `ruff`, `bandit`, `mypy --strict`, a complexity-scaling check and a resource-leak check on every generated solution, reporting a composite score. This is a weekend of scripting with existing tools and the result would be immediately useful — the gap between "passes tests" and "is safe to merge" is where the interesting findings are.

Gap 13tractableasync observability

**The gap.** Debugging asyncio is markedly harder than debugging synchronous code. Tracebacks are truncated at `await` boundaries, a task that never completes leaves no obvious trace, and a single blocking call silently degrades the entire event loop. Python 3.12+ added task-name support and better tooling, and the experience still lags.

**Why it is still open.** The call stack is no longer the causal history — the logical "who is waiting for what" graph lives in the event loop's data structures rather than on any stack. Reconstructing it requires runtime instrumentation that nothing does by default.

**Build this.** (a) A **blocking-call detector**: monitor the loop's iteration time and, when a single iteration exceeds a threshold, capture the stack and name the offending call. Several partial implementations exist; a robust, low-overhead, production-ready one would be widely adopted. (b) A task-dependency visualiser that answers "what is this program waiting for right now?" from a running process.

Gap 14high impactnotebook reproducibility

**The gap.** Jupyter notebooks are how an enormous amount of scientific and analytical Python is written, and they have hidden mutable state, out-of-order execution and no dependency record. A notebook that runs top to bottom on your machine frequently does not run at all on anyone else's — a measurable contributor to the reproducibility problem in computational science.

**Why it is still open.** The interactive, out-of-order model is precisely what makes notebooks valuable for exploration. Enforcing reproducibility means giving up the thing people use them for. Reactive notebooks (marimo, Observable's model) solve it by changing the execution model, at the cost of compatibility with the enormous existing corpus.

**Build this.** A **notebook reproducibility auditor**: given a `.ipynb`, statically detect out-of-order execution counts, cells that read names defined later, hidden state dependencies, and missing imports or data files; then attempt a clean top-to-bottom re-execution in a fresh kernel and container and diff the outputs. Run it across a large public corpus (there are millions on GitHub) and publish the failure rate by cause. That number is important and the methodology is straightforward.

Gap 15frontierenergy as a metric

**The gap.** Python's interpretation overhead has an energy cost, and at datacentre scale that is money and carbon. We optimise for wall-clock time and essentially never for joules, partly because almost no Python programmer can measure them.

**Why it is still open.** Energy is not proportional to time — a slower implementation that keeps the CPU in a lower power state can win, and the dominant consumers (memory traffic, network, idle time) are not where the code appears to spend its time. Hardware counters (RAPL and equivalents) vary by vendor and are often unavailable in containers, which is where most Python runs.

**Build this.** An **energy profiler for Python** at function granularity, combining available counters with sampled stacks, validated against an external meter — and then the empirical study nobody has done: does vectorising with numpy reduce *energy* proportionally to the time saved, or does the higher instantaneous power eat the gain? Several widely repeated assumptions here have never been carefully tested.

Gap 16tractabledependency health

**The gap.** A typical application depends on hundreds of packages transitively, many maintained by one unpaid person. There is no standard way to see which of your dependencies are abandoned, single-maintainer, or about to break — until one of them does.

**Why it is still open.** "Health" is multi-dimensional and partly social: commit recency, maintainer count, issue response time, test coverage, release cadence, funding. Scoring it risks unfairly penalising small, finished, perfectly good packages that need no changes.

**Build this.** A **dependency health report** that deliberately avoids a single score: for each transitive dependency, show the signals and let the team judge, flagging only the clear cases — no release in five years with open security issues, a sole maintainer with a recent ownership transfer, or a package whose name is one edit away from a far more popular one. Validate it retrospectively against packages that *did* cause incidents, which is the honest way to show it works.

Gap 17metaevidence about practice

**The gap.** Nearly all of this guide's "best practice" rests on expert consensus rather than measurement. Do type hints reduce defect rates, and by how much? Does a linter in CI measurably reduce bugs, or only style churn? Does 80% test coverage predict fewer production incidents than 50%? The published evidence is thin and often contradictory.

**Why it is still open.** It needs large labelled corpora and controls that are hard to obtain; industrial data exists and is confidential; and nobody is funded to test advice everyone already agrees with.

**Build this.** **Mine the open-source record.** Bug-fixing commits are labelled data: the fix identifies the bug, and `git` history tells you what practices were in place when it was introduced. Build a dataset across a few hundred large Python projects and correlate defect-introduction rates with type-hint coverage, linting, test coverage and review practice *over time within the same project* — which controls for the obvious confounder that careful teams adopt all the good practices at once.

Gap 18metahow people actually learn this

**The gap.** Python is the world's most-taught first language, and the places learners reliably stall are well known anecdotally — mutable aliasing, scope, the import system, environments, and concurrency — but poorly characterised empirically. Curricula are built on instinct.

**Why it is still open.** Computing-education research is a real field, and it is small relative to the number of learners, and much of it studies introductory programming in general rather than the specific conceptual traps of one language's semantics.

**Build this.** Instrument a learning environment to record *where* learners get stuck: the error messages they hit repeatedly, the time between first error and resolution, which misconceptions recur. Publish the taxonomy. A ranked, evidence-based list of Python's actual conceptual obstacles would improve every tutorial, every error message and every curriculum — including this one — and the data does not currently exist in public.

If you want to start this week

Ranked by (impact ÷ effort) for one person with a laptop: **1.** Quality-aware benchmark for generated Python (Gap 12) — days, immediately citable. **2.** Notebook reproducibility auditor over a public corpus (Gap 14) — weeks, and the headline number would be widely quoted. **3.** Import-cost analyser and lazy-import advisor (Gap 03) — weeks, and thousands of projects would use it. **4.** Mining bug-fix history for practice evidence (Gap 17) — months, entirely public data, and it would change what gets taught. Every one of these uses only free tools and public data.

Part 21

## Checklists, Anti-Patterns and a Roadmap

### 21.1 The code review checklist

Correctness

- No mutable default arguments
- No mutation of a collection while iterating it
- `is` used only for `None`, `True`, `False`, sentinels
- Functions do not return shared mutable state (or document it)
- `if x is None` where 0 / "" / \[\] are valid values
- Floats not used for money; no `==` between floats
- Every `except` names its exception types; nothing swallowed silently
- Resources opened with `with`

Design

- Public functions have type hints and a docstring
- Options are keyword-only; the subject is positional
- Dependencies injected, not fetched from globals
- No module-level mutable state
- Errors translated at boundaries into the module's own exception types
- Functions do one thing; side effects are obvious from the name
- `__repr__` on every class you will debug

Performance

- Membership tests use a set or dict, built once outside the loop
- Strings built with `join`, not `+=` in a loop
- Large data streamed or vectorised, not loaded into lists
- No query, file open or network call inside a loop that could be batched
- Caches are bounded (`maxsize`, TTL)
- Any claimed optimisation has a measurement attached

Hygiene

- `ruff` and `mypy` clean in CI
- Tests exist for every bug ever fixed
- No secrets, tokens or absolute paths in code
- SQL parameterised; user input validated before use in paths or queries
- Requests have timeouts
- `logging`, not `print`, in library code
- Dependencies pinned in applications, lower-bounded in libraries

### 21.2 The anti-pattern catalogue

| Anti-pattern | What actually happens | Do instead |
| --- | --- | --- |
| `def f(x=[])` | State shared across calls; unbounded growth | `x=None` and create inside |
| `except:` or `except Exception: pass` | Hides typos and real bugs; blocks Ctrl-C | Name the exception; log or re-raise |
| `x in big_list` inside a loop | Accidental O(n²) — the #1 Python slowdown | `lookup = set(big_list)` once, outside |
| Mutating a list while iterating | Silently skips elements | Comprehension, or iterate over a copy |
| `from module import *` | Unknown names, shadowed builtins, unreadable | Import what you need |
| Returning a cached mutable object | Callers corrupt your cache | Return a copy or an immutable view |
| `requests.get(url)` with no timeout | Hangs forever; takes the service with it | Always pass `timeout=` |
| Building SQL with f-strings | SQL injection | Parameterised queries, always |
| `print` for diagnostics in a library | Unfilterable, untimestamped, pollutes stdout | `logging.getLogger(__name__)` |
| Global mutable state | Untestable, order-dependent, not thread-safe | Pass a context object or use a fixture |
| `pip install` without a venv | Version conflicts; broken system tools | `python -m venv .venv`, every project |
| `df.iterrows()` / `df.apply` on big frames | Interpreted loop defeats pandas entirely | Vectorised operations |
| Optimising without profiling | Effort spent on 3% of the runtime | `cProfile` first, every time |
| Deep inheritance hierarchies | Coupled to implementation; brittle | Composition, protocols, plain functions |

### 21.3 Debugging playbook

In this order, every time

1. **Read the last line of the traceback, then the bottom frame.** The exception type and value usually name the problem outright.
2. **Reproduce it reliably and minimally.** Find the smallest input that fails. "Sometimes" is a measurement problem, not a property of the bug.
3. **Check what the caller passed.** When the failing line looks obviously correct, the mistake is upstream — print or breakpoint at the function's entry.
4. **Use `breakpoint()`, not more prints,** once you are on the second round of prints. Inspect the actual objects: `type(x)`, `vars(x)`, `x.__dict__`.
5. **Suspect aliasing** if a value changed without an assignment you can see: who else holds a reference to that object?
6. **Suspect environment** if it works for you and not for them: `sys.executable`, `sys.path`, `module.__file__`, the installed version.
7. **Suspect order or shared state** if a test passes alone and fails in the suite.
8. **If it is slow, profile before changing anything**, and check how runtime scales with input size — that distinguishes a constant-factor problem from a structural one.
9. **Write the failing test, then fix it.** This proves the diagnosis and prevents the regression.

### 21.4 A twelve-week path from zero to employable

| Weeks | Study | Build (the proof you learned it) |
| --- | --- | --- |
| 1–2 | Parts 1–4: running code, objects and names, types, control flow. Labs 1–2. | Small scripts: a unit converter, a password generator, a text-adventure loop, a file renamer |
| 3–4 | Parts 5–6: functions, scope, closures, the data structures. Lab 3. | A word-frequency counter; a contacts manager with dicts; reimplement `Counter` and `defaultdict` |
| 5–6 | Parts 7–9: iterators and generators, classes and the data model, exceptions. Labs 5–6. | A generator pipeline over a large CSV; a class with `__repr__`, `__eq__`, `__iter__` and a context manager |
| 7–8 | Parts 10–11: modules, venvs, packaging, files and JSON. Lab 11. | A real CLI tool with `argparse`, installed via `pyproject.toml`, with an entry point |
| 9–10 | Parts 12–13: type hints, pytest, logging, debugging. Labs 7–8. | Add hints and a full test suite to everything above; get `mypy` and `ruff` clean; set up GitHub Actions |
| 11–12 | Parts 14–16: performance, concurrency, real programs. Labs 9–10. | **The capstone** from Lab 12 — on GitHub, with a README, tests, type hints and CI |
| Ongoing | Parts 19–20. Read other people's Python. | Read the source of `dataclasses`, `pathlib` and `Counter` in the standard library. Fix a real bug in an open-source project. Pick a research gap. |

What actually distinguishes an expert — the honest answer

Not knowing more syntax, and not knowing more libraries. Three things:

**1. They know what the objects are doing.** Asked why something changed, they immediately think about which names point at which objects and whether anything mutable is shared. That single mental model prevents most Python bugs before they are typed.

**2. They know the cost of what they write.** They notice a membership test in a loop, a `+=` building a string, a query inside an iteration, a list where a generator belongs — not because they memorised rules but because they have measured these things once and the shapes are now recognisable.

**3. They design for the next person.** Type hints, a `__repr__`, named exceptions, bounded caches, a test for every bug. Because the cost of Python is not writing it — it is that it is so easy to write that codebases grow faster than anyone's ability to understand them.

### 21.5 Where to go deeper

##### Books worth owning

*Fluent Python* (Ramalho) — the best intermediate-to-advanced book, organised around the data model; this guide's Part 8 is a summary of its central insight. *Python Crash Course* (Matthes) or *Automate the Boring Stuff* (Sweigart) for absolute beginners. *High Performance Python* (Gorelick & Ozsvald) for Part 14 in depth. *Architecture Patterns with Python* (Percival & Gregory) for structuring real applications.

##### Primary sources

The official tutorial and library reference are unusually good and free — most questions are answered there faster than by searching. The PEPs explain *why* features exist: PEP 8 (style), PEP 20 (the Zen), PEP 484 (typing), PEP 703 (free-threading). And `help()` and `dir()` in the REPL answer more than you expect.

##### Code worth reading

The standard library itself: `dataclasses.py`, `pathlib.py`, `collections/__init__.py` and `contextlib.py` are readable and show idiomatic design. Then: `requests` and `httpx` for API design, `attrs` for metaprogramming done well, `flask` for a small readable framework.

##### Practice

Exercism's Python track (with mentoring) and Advent of Code for drills. Real Python and the official docs for reference. Then contribute to an open-source project — reading and modifying code you did not write is the fastest remaining way to improve once the basics are solid.

The last thing worth saying

Python's great virtue is that it gets out of your way, and that is also its one danger: it will let you write a program you do not fully understand, and it will run. The gap between "it works" and "I know why it works" is where every difficult bug in this guide lives.

Closing that gap does not require memorising more. It requires a small number of models — names point at objects; some objects can change; iteration is a protocol; a set is a hash table; one thread runs bytecode at a time — and the habit of asking which of them applies. Everything else in this guide is those five ideas applied to a different situation.

Open a REPL, type the thing you are unsure about, and look at what comes back. That is the whole method.

**Python From Absolute Zero to Expert.** 21 parts · 45 problems with solutions · 12 labs · 18 research gaps. Every terminal output in this guide was produced by running the code with CPython 3.13 on x86-64 Linux while the guide was being written.

Equations typeset with MathJax (SVG output); syntax highlighting by highlight.js. Diagrams are hand-authored SVG — hover the chart marks for values the axes cannot show. Written to be worked through, not skimmed.