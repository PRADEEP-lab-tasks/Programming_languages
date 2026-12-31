Field Manual

Verilog: First Gate to Expert

[00How to use this](#start) [01The Mental Model](#p1) [Why an HDL exists](#p1-abstraction) [RTL → silicon pipeline](#p1-flow) [Your first module, dissected](#p1-first) [02Language Core](#p2) [Nets vs variables](#p2-nets) [4-state logic & X](#p2-4state) [Vectors, literals, signedness](#p2-vectors) [Operators that surprise people](#p2-ops) [Parameters & generate](#p2-param) [03Combinational Logic](#p3) [assign and always @\*](#p3-assign) [Accidental latches](#p3-latch) [case, casez, casex](#p3-case) [04Sequential Logic](#p4) [Inferring a flip-flop](#p4-ff) [Reset strategy](#p4-reset) [05The Scheduler](#p5) [Stratified event queue](#p5-queue) [The shift-register proof](#p5-shift) [06State Machines](#p6) [Moore vs Mealy](#p6-moore) [Encoding & cost](#p6-enc) [07Timing & Physics](#p7) [Setup, hold, slack](#p7-setup) [Metastability & MTBF](#p7-meta) [Power equations](#p7-power) [08Arithmetic & Pipelines](#p8) [Adder families](#p8-adders) [Pipelining & retiming](#p8-pipe) [09Memory & CDC](#p9) [RAM inference](#p9-ram) [Async FIFO, end to end](#p9-fifo) [10Verification](#p10) [Testbench architecture](#p10-tb) [Assertions & coverage](#p10-assert) [Formal proof](#p10-formal) [11Synthesis Reality](#p11) [12Real-World Blocks](#p12) [UART](#p12-uart) [SPI master](#p12-spi) [VGA & PWM](#p12-vga) [Systolic MAC array](#p12-mac) [13Lab Experiments](#p13) [14Problem Sets](#p14) [15Verilog vs The World](#p15) [16Research Gaps & Ideas](#p16) [17Expert Checklists](#p17)

# Verilog: from first gate to expert

Most courses teach you Verilog *syntax* and leave you writing software that happens to compile. This manual teaches you to see the **circuit behind every line** — the flip-flops, the wires, the picoseconds — because that is the only skill that separates an expert from someone who can spell `always`.

**17** parts **45** problems with full solutions **12** hands-on labs (free tools) **20+** diagrams & waveforms **14** research gaps

The one idea that makes everything else click

Verilog is not executed. It is **elaborated into a graph of physical objects**, and that graph then runs forever, all of it, simultaneously, at the speed of electrons. When you write a line of C, you are giving an order: *do this now*. When you write a line of Verilog, you are making a claim about structure: *a thing exists, and it is wired like this*.

Every Verilog bug that feels mysterious — the latch you didn't ask for, the shift register that collapsed into one flop, the signal that is `X` in simulation and 0 in hardware — comes from forgetting that sentence. Read it again before each part.

### How to use this guide

Read it in order the first time. The parts are built so that each one pays a debt incurred by the previous one: Part 3 creates a problem that only Part 5 can explain, Part 8 creates a timing problem that only Part 7's equations can bound.

1. **Read the "Why this exists" box first** in each section. If you understand the pressure that created a language feature, you will never misuse it.
2. **Type every code block.** Not copy — type. Hardware description is muscle memory for a very specific kind of carefulness.
3. **Do the problems before opening the solutions.** They are graded warm-up core hard interview / tapeout. Honest failure on an L3 teaches more than reading ten L1 solutions.
4. **Run the labs.** Everything in Part 13 works on a free, open-source toolchain — Icarus Verilog, Verilator, GTKWave, Yosys, nextpnr. No licence, no vendor account, no board required for the first eight.

Conventions used throughout

WHY the pressure that created the rule GOTCHA the thing that will bite you in review SILICON what this becomes physically EQ a formula you should be able to re-derive. Code is Verilog-2001 unless marked SystemVerilog; SystemVerilog constructs are flagged because most silicon teams now write *SystemVerilog for design, Verilog habits for safety*.

Part 01

## The Mental Model: What You Are Actually Doing

Before syntax: a precise account of why hardware description languages exist, what a synthesiser really does with your text, and how to read any Verilog line as a picture.

### 1.1 Why an HDL exists at all

Why this exists

In 1975, a chip with 20,000 transistors was drawn by hand — coloured rectangles on mylar, one polygon per transistor. By 1985 you needed a million transistors and the hand-drawing approach had hit a wall that was not technological but *human*: nobody can hold a million polygons in their head, and nobody can verify them.

So the industry did what software had done a generation earlier: it raised the abstraction level and built a compiler. Verilog was created at Gateway Design Automation (Phil Moorby, 1983–84) initially as a **simulation** language — a way to describe and *test* a design faster than building it. Logic synthesis, the ability to turn that description into gates automatically, arrived afterwards and changed everything: suddenly the description *was* the design.

That history explains Verilog's single most confusing property: **the language is much larger than the synthesisable subset.** Roughly 40% of Verilog exists to describe test environments and timing behaviour that no tool will ever build. `#10`, `initial`, `$display`, `force`, `real`, `fork/join` — these are simulation instructions. Mixing them into design code is the beginner's defining mistake.

**Figure 1.1 — the abstraction stack**RTL (Register Transfer Level) is the layer where you fix *when* things happen (clock edges) but leave *how* to the tool. That split is the entire value proposition of Verilog: you own the architecture, the synthesiser owns the gate-level drudgery.

#### The three ways to read any Verilog file

Experts read the same text three times, in three different modes, almost unconsciously. Train this explicitly:

##### 1. As structure

What objects exist? How many flip-flops? What combinational cloud sits between them? Sketch it. If you cannot sketch it, you do not understand it.

##### 2. As a simulation

What does the event-driven scheduler do with this at each edge? Which assignments race? This mode finds sim/synth mismatch.

##### 3. As a timing graph

What is the longest path between two registers? Where will the critical path land after synthesis? This mode predicts the frequency you'll actually hit.

### 1.2 What really happens to your file: the RTL-to-silicon pipeline

You cannot write good RTL without knowing what each downstream tool is allowed to do to it. The two paths — FPGA and ASIC — share the front end and diverge at implementation.

**Figure 1.2 — the flow, and why verification dominates it**Note the asymmetry at the bottom. The entire discipline of RTL design is organised around pushing bug discovery as far left as possible. This is why professional teams spend 60–70% of engineering effort on verification, and why Part 10 of this guide is not optional.

What synthesis is allowed to do to your code

Synthesis preserves **behaviour at clock boundaries** and nothing else. It will happily: delete logic whose output you never read, merge identical expressions, retime arithmetic across your carefully placed registers (if retiming is on), turn your binary state encoding into one-hot, replicate a register into eight copies to fix fanout, and convert your `if` chain into a balanced mux tree. It will *not* change the number of clock cycles a value takes to travel from input to output. That cycle count is your contract; everything else is negotiable.

### 1.3 Your first module, dissected to the gate

We will take the smallest useful circuit and extract every lesson it contains. Not "hello world" — a real block: a 2-input multiplexer, plus the same function three ways.

mux2.v — one function, three descriptionssynthesisable

```verilog
// ---------- 1. Structural: you place the gates yourself ----------
module mux2_struct (input wire a, input wire b, input wire sel, output wire y);
    wire nsel, and_a, and_b;
    not  u0 (nsel, sel);          // primitive: not (out, in)
    and  u1 (and_a, a, nsel);     // and (out, in1, in2)
    and  u2 (and_b, b, sel);
    or   u3 (y, and_a, and_b);
endmodule

// ---------- 2. Dataflow: you write the Boolean function ----------
module mux2_flow (input wire a, b, sel, output wire y);
    assign y = (a & ~sel) | (b & sel);   // continuous assignment
endmodule

// ---------- 3. Behavioural: you state the intent ----------
module mux2_behav (input wire a, b, sel, output reg y);
    always @(*) begin               // re-evaluate whenever any input changes
        if (sel) y = b;
        else     y = a;             // the 'else' is not optional. See 3.2.
    end
endmodule
```

All three synthesise to *the same thing* — on a modern FPGA, one fragment of one 6-input lookup table; on an ASIC, one `MUX2_X1` standard cell. The synthesiser does not care which style you used. **You should care, for exactly one reason: how well the next engineer can read it.** Industry practice is overwhelmingly style 3 for control logic and style 2 for small Boolean/arithmetic expressions. Style 1 survives only for connecting modules together (that is, hierarchy) and for instantiating vendor primitives.

Gotcha — the word `reg` lies to you

`output reg y` in `mux2_behav` creates **zero registers**. `reg` is a 1990s naming accident: it means "a variable that holds its value between assignments in the simulator," not "a hardware register." Whether you get a flip-flop depends *entirely* on whether the assignment is inside an edge-triggered block (`@(posedge clk)`) or a level-sensitive one (`@(*)`). SystemVerilog fixed this with `logic`, `always_comb` and `always_ff` — use them when you can.

#### The anatomy that matters

| Construct | What it is | Hardware meaning |
| --- | --- | --- |
| `module … endmodule` | A design unit with a port interface | A box with pins. Hierarchy is free — it disappears at synthesis unless you tell the tool to keep it. |
| `input / output / inout` | Port direction | Pin direction. `inout` is a real tri-state pad; on FPGA internals it is almost always a mistake. |
| `wire` | A net, continuously driven | Literally a piece of metal. Holds no state; its value is a function of whatever drives it *right now*. |
| `assign` | Continuous assignment to a net | A permanent soldered connection through some combinational logic. |
| `always @(*)` | Process re-run on any input change | Combinational cloud (or an unwanted latch — Part 3). |
| `always @(posedge clk)` | Process run on clock edge | Flip-flops, one per bit assigned. |
| Instantiation `and u1(...)` | A copy of a module/primitive | A physical copy of that hardware. Ten instances = ten times the area. |

Why ports are declared with directions at all

Because a wire that is driven from two sides is a short circuit, and a wire driven from no side is an antenna. Direction declarations let the tool catch both at compile time instead of at the lab bench. Verilog-2001's ANSI port style (`module m (input wire [7:0] a, output reg b);`) exists because the older Verilog-95 style — declaring the port list, then redeclaring every direction and type below it — made the same information appear three times, and the three copies drifted apart in real projects.

Part 02

## Language Core, With the Hardware Attached

Every data type, operator and parameter in Verilog exists because of a physical constraint. Learn the constraint and you will never need to memorise the rule.

### 2.1 Nets versus variables: the division that explains half of Verilog

Verilog has two families of objects, and conflating them is the root of most compile errors beginners cannot parse.

|  | Nets (`wire`, `tri`, `wand`, `supply0/1`) | Variables (`reg`, `integer`, `real`, `time`, SV `logic`) |
| --- | --- | --- |
| Physical analogue | A conductor between drivers | A storage location in the simulator |
| Can have multiple drivers? | Yes — resolved by a strength/conflict function | No — two procedural drivers is a design error |
| Assigned by | `assign`, module output, primitive output | Procedural code inside `always`/`initial` |
| Default value | `z` (floating) | `x` (unknown) |
| Value when undriven | Floats to `z` — an electrically real state | Keeps the last value written — that is why it can become a latch |

Why the distinction is not pedantry

A net's "undriven = z" semantics models a real tri-state bus, where several devices take turns driving one set of wires and the rest release it. A variable's "undriven = holds value" semantics models *memory*. Verilog needs both because real systems contain both, and it cannot guess which you meant. The reason `reg` can silently become a latch (Part 3) is precisely this hold-last-value rule: if the simulator holds a value, the synthesiser must build something physical that also holds it.

nets_vars.v — the four combinationsread the comments

```verilog
module nets_vars (input wire clk, input wire a, input wire b, output wire y1,
                  output wire y2, output reg y3, output reg y4);

    assign y1 = a & b;                 // net, continuously driven: AND gate

    wire tmp;
    assign tmp = a ^ b;                // net feeding another net
    assign y2  = tmp | a;

    always @(*)      y3 = a | b;       // variable, level-sensitive: OR gate (no storage)

    always @(posedge clk) y4 <= a & b; // variable, edge-sensitive: AND gate + 1 flip-flop

    // ILLEGAL: assign y3 = a;         // cannot 'assign' to a reg
    // ILLEGAL: always @(*) y1 = a;    // cannot proceduralsly drive a wire
endmodule
```

### 2.2 Four-state logic: why `x` and `z` are the most useful features you will ever misread

Every bit in Verilog carries one of four values. Hardware has only two. The extra two are **modelling tools for your ignorance**, and understanding them is the difference between debugging in minutes and debugging for a week.

##### `0` and `1`

Real voltages. Below VIL and above VIH respectively.

##### `z` — high impedance

Physically real: no driver is connected. A floating input will drift and oscillate; it is a hardware state you can measure.

##### `x` — unknown

**Not** a hardware state. It means "the simulator cannot tell you what this is." In silicon that same node is definitely 0 or 1 — you just don't know which, and may not know consistently across chips or power-ups.

##### Why this matters

An `x` appearing in a waveform is a *message*: uninitialised register, bus contention, out-of-range index, or a timing violation model. Never "fix" an `x` by masking it. Find its source.

| AND | 0 | 1 | x | z |  | OR | 0 | 1 | x | z |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 0 | 0 | 0 | 0 |  | 0 | 0 | 1 | x | x |
| 1 | 0 | 1 | x | x |  | 1 | 1 | 1 | 1 | 1 |
| x | 0 | x | x | x |  | x | x | 1 | x | x |
| z | 0 | x | x | x |  | z | x | 1 | x | x |

Read the useful entries: `0 & x = 0` because a zero input forces the output regardless of the unknown — this is **X-masking**, and it is why some bugs hide. Conversely `1 | x = 1`. The `z` rows behave like `x` at a gate input because a floating gate input is genuinely unpredictable.

Gotcha — X-optimism and X-pessimism, the two ways X lies

**X-pessimism:** gate-level simulation propagates `x` through a mux even when both data inputs are 1 and only the select is unknown (real hardware would output 1). Your sim shows a sea of red that silicon would not have.

**X-optimism (far more dangerous):** RTL `if (sel) y = b; else y = a;` with `sel = x` takes the `else` branch in simulation, producing a *definite* value of `a`. Real hardware, with a genuinely metastable or unreset select, may give you either, or something in between. Your simulation passes; your chip fails intermittently. This is the single most expensive class of bug in the industry, and it is why reset coverage and X-propagation checks exist as separate verification tasks.

### 2.3 Vectors, literals, signedness, and the resize rules that silently corrupt arithmetic

sizing.v — literal and width semanticsthree bugs hidden here

```verilog
reg [7:0]  byte_a;        // 8 bits, bit 7 is MSB  — little-endian declaration, use this
reg [0:7]  byte_b;        // legal but inverted; mixing both styles in one project is chaos
reg [31:0] word;

// Literal syntax:  <size>'<base><value>
8'b1010_1100   // underscores are free; use them every 4 bits
8'hAC          // same value
8'd172         // same value
8'o254         // same value
'1             // SystemVerilog: fill all bits with 1 — width-agnostic, very useful
8'bx           // all 8 bits unknown
4'b1           // ZERO-EXTENDED to 4'b0001
-8'd3          // 8'b1111_1101 (two's complement)

// Part selects
word[15:8]              // fixed slice
word[i*8 +: 8]          // INDEXED part-select: 8 bits starting at i*8, ascending
word[i*8 -: 8]          // 8 bits ending at i*8, descending
// word[i+7:i]          // ILLEGAL — slice bounds must be constants. Use +: instead.
```

#### The width rules, stated precisely

Verilog resizes operands to the **maximum width in the expression context, including the left-hand side**, before evaluating. This is called a *self-determined* vs *context-determined* operand distinction, and it causes real silicon bugs.

Expression width rule

$$ W\_{\\text{expr}} = \\max\\big(W\_{\\mathrm{LHS}},\\; W\_{op_1},\\; W\_{op_2},\\; \\dots\\big) $$

for arithmetic, bitwise and conditional operators. **Exceptions (self-determined, LHS ignored):** shift amounts, the condition of `?:`, operands of comparison and logical operators, and the contents of a concatenation or replication.

the classic overflow bugwrong

```verilog
reg [7:0] a, b;
reg [8:0] sum;

// You expect 9-bit result with carry:
assign sum = a + b;      // CORRECT: LHS is 9 bits,
                         // so a,b are extended to 9 first

reg [7:0] sum8;
assign sum8 = a + b;     // carry LOST silently

wire carry = (a + b) > 8'hFF;
// ALWAYS FALSE: comparison operands are
// self-determined → a+b computed in 8 bits
```

the fixright

```verilog
// Force the width you want explicitly:
wire [8:0] sum_ext = {1'b0, a} + {1'b0, b};
wire carry = sum_ext[8];

// Or use a wider intermediate:
wire [8:0] sum_ext2 = a + b;   // ok: 9-bit LHS

// Signed arithmetic needs the type, not
// just the width:
wire signed [7:0] sa = a, sb = b;
wire signed [8:0] sdiff = sa - sb;

// Mixed signed/unsigned → WHOLE expression
// becomes unsigned. Never mix.
```

Gotcha — the `-1` comparison trap

`if (8'd1 - 8'd2 < 0)` is **false**. Unsigned 8-bit arithmetic gives `8'd255`, which is not less than zero. Worse: an `integer` (signed, 32-bit) compared against a `reg [31:0]` makes the whole comparison unsigned, so a negative loop counter silently becomes four billion. Rule for life: **declare arithmetic signals `signed` if they can be negative, and never mix signed and unsigned in one expression.**

### 2.4 Operators, and the four that people get wrong

| Class | Operators | Hardware cost | Notes |
| --- | --- | --- | --- |
| Bitwise | `~ & \| ^ ~^` | 1 gate per bit | Operate bit-by-bit, return a vector |
| Logical | `! && \|\| ` | Reduction + 1 gate | Return a single bit. `a && b` means "a nonzero AND b nonzero" |
| Reduction | `&a \|a ^a ~&a ~\|a` | Tree of depth ⌈log₂n⌉ | Unary: collapse a vector to one bit. `^a` = parity. Hugely useful. |
| Arithmetic | `+ - * / % **` | Adder / multiplier / danger | `/` and `%` by a non-power-of-2 constant are usually not synthesisable or enormous |
| Shift | `<< >> <<< >>>` | Free if constant; barrel shifter if variable | `>>>` is arithmetic (sign-extending) *only if the operand is declared signed* |
| Relational | `< <= > >=` | Subtractor | Self-determined width — see the trap above |
| Equality | `== !=` / `=== !==` | XOR tree | `===` compares `x` and `z` literally; **not synthesisable**, testbench-only |
| Concatenation | `{a,b}` and `{N{a}}` | Free — it is just wiring | The most under-used powerful feature in the language |

operator_idioms.v — expert shorthand worth memorisingidioms

```verilog
wire parity      = ^data;                  // XOR-reduce: 1 if odd number of ones
wire any_set     = |data;                  // OR-reduce:  data != 0, in one gate tree
wire all_set     = &data;                  // AND-reduce: data == all ones
wire [7:0] sext  = {{4{nib[3]}}, nib};     // sign-extend a 4-bit nibble to 8
wire [7:0] rev   = {data[0],data[1],data[2],data[3],data[4],data[5],data[6],data[7]};
wire [7:0] rot   = {data[2:0], data[7:3]}; // rotate left by 3 — zero gates, pure wiring
wire onehot_ok   = (data & (data - 1)) == 0;   // power-of-two / at-most-one-hot test
wire [7:0] lowest_set = data & (~data + 1);    // isolate lowest set bit
wire [3:0] masked = cond ? value : 4'b0;   // conditional = mux

// Priority encoder in one line of intent (synthesises to a mux chain):
always @(*) begin
    casez (req)                            // casez: 'z'/'?' in the pattern = don't care
        4'b???1: grant = 4'b0001;
        4'b??10: grant = 4'b0010;
        4'b?100: grant = 4'b0100;
        4'b1000: grant = 4'b1000;
        default: grant = 4'b0000;
    endcase
end
```

Silicon — what an operator actually costs

On a 7-series/Artix FPGA, a 6-input LUT implements *any* Boolean function of ≤6 inputs in one delay unit (\~0.1 ns). So an 8-bit AND is 8 LUTs but the same depth as a 1-bit AND; an 8-input OR-reduce is **two** LUT levels, not eight. Depth, not gate count, sets your clock frequency. An `N`-bit ripple adder has depth O(N) but uses dedicated carry-chain hardware so it is far faster than the LUT count suggests; an `N×N` multiplier maps to DSP48 blocks and is nearly free up to 18×25 bits, then explodes. **Know your target's primitives — they change what "cheap" means.**

### 2.5 Parameters, `localparam`, `generate`: how to write hardware once

Why parameterisation is a professional requirement, not a nicety

A real design instantiates the same FIFO at four different widths and three depths. If you copy-paste it, you have created four places for the same bug to live, and a 100% chance that a fix lands in only three of them. Parameterised modules are how a 10-person team ships a million-gate chip without drowning.

param_shifter.v — parameters, localparams and a generate loopsynthesisable

```verilog
module shift_reg #(
    parameter integer WIDTH = 8,            // overridable by the instantiator
    parameter integer DEPTH = 4
)(
    input  wire                  clk,
    input  wire                  rst_n,
    input  wire [WIDTH-1:0]      din,
    output wire [WIDTH-1:0]      dout
);
    localparam integer LAST = DEPTH - 1;    // derived; NOT overridable — that's the point

    reg [WIDTH-1:0] stage [0:LAST];         // unpacked array of DEPTH registers

    integer i;
    always @(posedge clk) begin
        if (!rst_n) begin
            for (i = 0; i <= LAST; i = i + 1)
                stage[i] <= {WIDTH{1'b0}};  // for-loop = UNROLLED hardware, not a loop in time
        end else begin
            stage[0] <= din;
            for (i = 1; i <= LAST; i = i + 1)
                stage[i] <= stage[i-1];
        end
    end
    assign dout = stage[LAST];
endmodule

// ---- generate: structural replication with per-instance differences ----
module ripple_adder #(parameter N = 8)
                     (input [N-1:0] a, b, input cin, output [N-1:0] sum, output cout);
    wire [N:0] c;
    assign c[0] = cin;
    genvar k;                                // genvar lives only at elaboration time
    generate
        for (k = 0; k < N; k = k + 1) begin : bit_slice   // NAME your generate blocks
            full_adder fa (.a(a[k]), .b(b[k]), .cin(c[k]),
                           .sum(sum[k]), .cout(c[k+1]));
        end
    endgenerate
    assign cout = c[N];
endmodule
```

Insight — a `for` loop in Verilog is a *spatial* loop

In C, `for (i=0;i<4;i++) x[i]=y[i];` takes four time steps. In synthesisable Verilog it takes **zero** time steps and four times the hardware. The loop is unrolled at elaboration; the bounds must therefore be constant. If you want something to happen over four clock cycles, you need a counter and a state machine — time in hardware is spent explicitly, never implicitly.

Corollary: `while (x) ...` with a non-constant condition is not synthesisable, and a loop whose bound is a signal is a design error, not a tool limitation.

Gotcha — `` `define `` vs `parameter`

`` `define WIDTH 8 `` is a global, project-wide text substitution with no scope and no type. It will collide with another file's `` `define WIDTH `` and the winner depends on compile order. `parameter` is scoped to the module and overridable per instance. **Use `parameter`/`localparam` for values and `` `define `` only for conditional compilation (`` `ifdef SIMULATION ``) and include guards.**

Part 03

## Combinational Logic: Describing Pure Functions

Combinational logic has no memory: outputs are a function of present inputs alone. That sounds easy. It is where the majority of accidental-hardware bugs are created.

### 3.1 `assign` and `always @(*)`: choosing between them

Both build combinational clouds. The difference is expressive power.

|  | `assign` | `always @(*)` |
| --- | --- | --- |
| Target | `wire` | `reg` / `logic` |
| Good for | One-line functions, arithmetic, muxes, wiring | Multi-branch decisions, case statements, shared intermediate values |
| Can contain | One expression | `if`, `case`, loops, multiple statements, temporaries |
| Risk | Low. Cannot infer a latch. | Can infer a latch if a path leaves an output unassigned |

alu.v — a realistic combinational block done wellreference style

```verilog
module alu #(parameter W = 32) (
    input  wire [W-1:0] a, b,
    input  wire [3:0]   op,
    output reg  [W-1:0] result,
    output wire         zero,
    output reg          overflow
);
    // Sign-extended operands for signed ops
    wire signed [W-1:0] sa = a, sb = b;
    wire        [W:0]   add_ext = {1'b0,a} + {1'b0,b};   // extra bit = unsigned carry
    wire        [W:0]   sub_ext = {1'b0,a} - {1'b0,b};

    localparam [3:0] OP_ADD=4'h0, OP_SUB=4'h1, OP_AND=4'h2, OP_OR =4'h3,
                     OP_XOR=4'h4, OP_SLL=4'h5, OP_SRL=4'h6, OP_SRA=4'h7,
                     OP_SLT=4'h8, OP_SLTU=4'h9;

    always @(*) begin
        result   = {W{1'b0}};        // DEFAULT FIRST: kills all latch inference
        overflow = 1'b0;             // every output assigned on every path
        case (op)
            OP_ADD : begin result = add_ext[W-1:0];
                           overflow = (a[W-1] == b[W-1]) && (result[W-1] != a[W-1]); end
            OP_SUB : begin result = sub_ext[W-1:0];
                           overflow = (a[W-1] != b[W-1]) && (result[W-1] != a[W-1]); end
            OP_AND : result = a & b;
            OP_OR  : result = a | b;
            OP_XOR : result = a ^ b;
            OP_SLL : result = a <<  b[$clog2(W)-1:0];   // only log2(W) bits can matter
            OP_SRL : result = a >>  b[$clog2(W)-1:0];
            OP_SRA : result = sa >>> b[$clog2(W)-1:0];  // arithmetic: operand is signed
            OP_SLT : result = {{(W-1){1'b0}}, (sa < sb)};
            OP_SLTU: result = {{(W-1){1'b0}}, (a  < b )};
            default: result = {W{1'b0}};
        endcase
    end
    assign zero = ~|result;          // OR-reduce + invert: one gate tree
endmodule
```

Three expert habits are visible in that block, and you should copy all three: **(1)** assign defaults to every output as the first statement, **(2)** use `localparam` opcodes instead of magic numbers, **(3)** truncate variable shift amounts to `$clog2(W)` bits so the synthesiser builds a log₂W-stage barrel shifter instead of a monstrous comparator chain for impossible shift values.

### 3.2 The accidental latch: anatomy of the most common RTL bug

Why a latch appears

Remember the variable rule: a `reg` holds its value when nothing assigns it. If there is a path through your `always @(*)` block on which output `y` is never assigned, then the *required behaviour* is "y keeps its old value." The only hardware that keeps a value without a clock edge is a **level-sensitive latch**. The synthesiser is not malfunctioning — it is faithfully building what you described.

infers a latchbug

```verilog
always @(*) begin
    if (enable)
        y = a;          // no else!
end
// "when enable=0, hold y"
// → D-latch with gate=enable

always @(*) begin
    case (sel)
        2'b00: y = a;
        2'b01: y = b;
        2'b10: y = c;
        // 2'b11 missing, no default
    endcase
end
// → latch, enabled when sel != 3
```

pure combinationalfix

```verilog
always @(*) begin
    y = a;              // default
    if (enable) y = a;
    else        y = 1'b0;
end

always @(*) begin
    y = 1'b0;           // default first
    case (sel)
        2'b00: y = a;
        2'b01: y = b;
        2'b10: y = c;
        default: y = 1'b0;
    endcase
end
// SystemVerilog: always_comb makes
// the tool ERROR instead of inferring
```

**Figure 3.1 — why an accidental latch is a real problem, not a style complaint**A latch is transparent for half the cycle, so any glitch on D during that window propagates to Q and onward. Static timing analysis of latch-based designs requires time borrowing analysis, most FPGA toolchains handle latches poorly, and scan-based manufacturing test often cannot control them. An unintended latch in a synthesis report is treated as a build failure by every serious team.

Insight — the complete latch-prevention checklist

- Assign a default to every output at the top of every `always @(*)` block.
- Every `case` has a `default`. Every `if` has a final `else`.
- Use `always_comb` (SystemVerilog) so the tool *errors* on incomplete assignment rather than silently inferring.
- Read the synthesis log for "inferred latch" every single build. Treat it as an error, not a warning.
- Never use `always @(a or b)` with a hand-written sensitivity list in combinational code — forgetting a signal creates a block that doesn't re-evaluate in simulation but *is* combinational in synthesis: a textbook sim/synth mismatch. `@(*)` exists precisely to end that bug class.

### 3.3 `case`, `casez`, `casex` — and why one of them is banned in most style guides

| Form | Treats `x` in the *expression* | Treats `?`/`z`/`x` in the *pattern* | Verdict |
| --- | --- | --- | --- |
| `case` | Must match exactly; `x` matches nothing → falls to default | Literal | Default choice |
| `casez` | Exact | `?` and `z` are wildcards | Fine for priority encoders / address decoding |
| `casex` | `x` in the expression matches *anything* | `x`, `z`, `?` all wildcards | Avoid. An `x` from an uninitialised register can match the first branch and hide a real bug — a known source of X-optimism disasters |

Gotcha — `full_case` and `parallel_case` pragmas

These synthesis comments (`// synopsys full_case parallel_case`) tell the tool "trust me, all cases are covered / no two patterns overlap." They remove logic, so they look like free optimisation. They are also a classic cause of **silicon that behaves differently from simulation**, because the simulator still uses the real priority semantics while the synthesised hardware does not. If your case statement really is full and parallel, write it so the tool can prove it (use a `default`, use one-hot-decoded indexes). Reserve the pragmas for code you have formally verified — or better, never.

decoder_vs_priority.v — the structural difference your case style createsread the gate count

```verilog
// PRIORITY: if/else-if chain → chain of muxes, depth = number of branches
always @(*) begin
    if      (irq[0]) vector = 8'h10;   // irq[0] wins over everything
    else if (irq[1]) vector = 8'h14;
    else if (irq[2]) vector = 8'h18;
    else             vector = 8'h00;
end
// Delay ~ 3 mux levels. Correct when priority IS the requirement (interrupts).

// PARALLEL: full case on a decoded value → single balanced mux tree
always @(*) begin
    case (sel)                         // sel is a plain binary index: no priority needed
        2'd0: vector = 8'h10;
        2'd1: vector = 8'h14;
        2'd2: vector = 8'h18;
        2'd3: vector = 8'h1C;
    endcase
end
// Delay ~ 1 mux level (log2 depth). Faster AND smaller. Use when inputs are mutually exclusive.
```

**The lesson generalises:** an `if/else-if` chain encodes priority and costs linear depth; a `case` on a binary selector encodes parallel selection and costs logarithmic depth. When you find a critical path through a long `else if` ladder, converting it to a `case` on a pre-decoded index is often a free 2× frequency improvement.

Part 04

## Sequential Logic: Buying Memory With Clock Edges

A flip-flop is the only reason digital systems can compute anything interesting. It is also the only object in your design whose timing you must personally guarantee.

### 4.1 Inferring a flip-flop, exactly

There is one template. Memorise it as a unit, the way a pianist memorises a scale.

the canonical flip-flop templatesmemorise these

```verilog
// 1. Plain register
always @(posedge clk)
    q <= d;

// 2. With synchronous reset  (reset is sampled by the clock)
always @(posedge clk) begin
    if (rst) q <= 1'b0;
    else     q <= d;
end

// 3. With asynchronous reset  (reset acts immediately, independent of clock)
always @(posedge clk or negedge rst_n) begin
    if (!rst_n) q <= 1'b0;      // the async branch MUST be first and MUST test
    else        q <= d;         // only the reset signal — no other condition
end

// 4. With clock enable  (the workhorse of low-power design)
always @(posedge clk) begin
    if (!rst_n)     q <= 1'b0;
    else if (en)    q <= d;     // when en=0, q holds — this is CORRECT here:
end                             // a flip-flop holding its value is just a flop with
                                // an enable, not a latch. Holding is a flop's job.

// 5. A counter — note: one adder, N flops, and a comparator
always @(posedge clk) begin
    if (!rst_n)            cnt <= 8'd0;
    else if (cnt == LIMIT) cnt <= 8'd0;      // wrap
    else                   cnt <= cnt + 8'd1;
end
```

Insight — why holding is fine in a clocked block but fatal in a combinational one

In template 4, "when `en` is low, keep the old value" describes a flip-flop with an enable input — a standard cell that exists in every library, costs almost nothing, and is still edge-triggered. In an `always @(*)` block the same sentence describes a latch, because there is no edge to sample on. **Same English sentence, two completely different pieces of silicon, selected purely by the sensitivity list.** That is the deepest single idea in Parts 3 and 4.

#### How many flip-flops did I just create?

Count the bits assigned inside edge-triggered blocks. That is the answer, and it is exact.

Register count

$$ N\_{\\text{FF}} \\;=\\; \\sum\_{s \\,\\in\\, \\text{signals assigned in}\\, @(\\text{posedge}\\,\\cdot)} \\text{width}(s) $$

A 32-bit accumulator plus an 8-bit counter plus a 4-state FSM in binary encoding = 32 + 8 + 2 = 42 flip-flops, regardless of how much combinational logic surrounds them. Area and power estimates start here.

### 4.2 Reset strategy: a decision with silicon-level consequences

Why reset is harder than it looks

Reset must put the machine into a known state. The problem is that reset *release* is itself a timing event. If reset de-asserts near a clock edge, some flip-flops see "still reset" and others see "running" — the machine starts in a state that is not in your state diagram. In an FSM with one-hot encoding this can mean zero or two states active at once, which some designs never recover from. Chips have been scrapped for this.

|  | Synchronous reset | Asynchronous reset | Async assert / sync de-assert (recommended) |
| --- | --- | --- | --- |
| Behaviour | Sampled on clock edge | Acts immediately | Asserts immediately, releases synchronously |
| Needs a running clock? | Yes — useless before the PLL locks | No | No for assert, yes for release |
| Glitch sensitivity | Low — a glitch narrower than a cycle is filtered | High — a glitch resets the chip | Low (synchroniser filters the release) |
| Timing analysis | Ordinary data path | Needs recovery/removal checks | Clean, one localised check |
| Area | Extra logic in the data path mux | Free — uses the cell's reset pin | Free + 2 flops per domain |

reset_sync.v — the standard reset synchroniser, one per clock domainindustry standard

```verilog
module reset_sync (
    input  wire clk,
    input  wire async_rst_n,     // from a pin, a PLL lock, or a power supervisor
    output wire sync_rst_n       // use THIS everywhere in the clk domain
);
    reg r0, r1;
    always @(posedge clk or negedge async_rst_n) begin
        if (!async_rst_n) begin
            r0 <= 1'b0;          // ASSERT: immediate, no clock needed
            r1 <= 1'b0;
        end else begin
            r0 <= 1'b1;          // RELEASE: ripples through two flops,
            r1 <= r0;            // so de-assertion is aligned to clk
        end
    end
    assign sync_rst_n = r1;
endmodule
```

Two flops, not one, because the first one may go metastable if the asynchronous release happens inside its setup/hold window; the second gives it a full clock period to settle. Part 7 quantifies exactly how much that buys you.

Gotcha — things that look like reset but are not

- **Not every flop needs a reset.** Datapath pipeline registers often don't: they fill with valid data within a few cycles anyway, and resetting them costs a global reset net that is one of the hardest things to route on a large chip. Reset *control* logic always; reset *datapath* only where needed. (Exception: FPGA designs where you want deterministic power-up and simulation cleanliness, and radiation-hard designs.)
- **`initial` blocks are not reset.** On most FPGAs an `initial reg x = 0;` actually works — it is baked into the bitstream — which trains bad habits. In ASIC it synthesises to nothing at all. Never rely on it for functionality you intend to tape out.
- **Mixing reset polarities** across modules guarantees that someone will forget an inverter. Pick `rst_n` (active-low, async-assert) project-wide and never deviate.

Part 05

## The Scheduler: Blocking vs Non-Blocking, Proven

This is the part that separates people who "know Verilog" from people who can be trusted with a tapeout. Every style rule here is a consequence of one algorithm — the stratified event queue — so we will derive the rules rather than assert them.

### 5.1 The stratified event queue

Why a queue is needed at all

Hardware is parallel; a simulator is a program running on one core at a time. To fake parallelism, the simulator maintains a notion of *simulation time* and, within each time step, a set of ordered *regions*. Everything in a region happens "at the same time" as far as the design can tell, but the simulator processes them in a defined order so that results are reproducible across vendors. IEEE 1364 defines these regions; your style rules exist to keep your design independent of the *undefined* parts of that ordering.

**Figure 5.1 — the stratified event queue (IEEE 1364)**Two facts carry all the weight. First, non-blocking assignments split into a read phase (Active region) and a write phase (NBA region). Second, the simulator may execute concurrent `always` blocks within a region *in any order it likes*. Correct RTL is code whose behaviour does not depend on that order — and non-blocking assignment is the mechanism that guarantees it.

### 5.2 The shift-register proof

Here is the experiment that settles the matter. Same intent, two assignment operators.

non-blocking3 flip-flops

```verilog
always @(posedge clk) begin
    q1 <= d;
    q2 <= q1;
    q3 <= q2;
end
// Active region: RHS of all three
//   sampled = {d, q1_old, q2_old}
// NBA region: writes happen
// → q3 gets the OLD q2. Shift register.
// Statement ORDER IS IRRELEVANT.
```

blocking1 flip-flop

```verilog
always @(posedge clk) begin
    q1 = d;
    q2 = q1;   // sees the NEW q1
    q3 = q2;   // sees the NEW q2
end
// All three collapse: q1=q2=q3=d
// → ONE flip-flop, output fanned out.
// Reverse the statement order and you
// get the shift register back. Fragile.
```

**Figure 5.2 — the waveform you should be able to predict without a simulator**The blue pulse on `d` is sampled at T1. With non-blocking assignment the pulse appears on q1 at T1, q2 at T2, q3 at T3 — three distinct flip-flops. With blocking assignment all three signals change at T1: the synthesiser builds a single flip-flop and ties q1, q2 and q3 together.

The complete, sufficient rule set

1. **Sequential logic → non-blocking (`<=`) only.** Always. No exceptions in design code.
2. **Combinational logic → blocking (`=`) only.** Blocking in a combinational block lets you build up intermediate results in a readable sequence, which is exactly what you want when modelling a cloud of gates.
3. **Never assign the same variable in two different `always` blocks.** It is a multiple-driver error for synthesis and a race for simulation.
4. **Never mix `=` and `<=` in the same block.** Legal, unreadable, and a reliable source of mismatch.
5. **Don't put combinational and sequential logic in the same `always` block** unless the combinational part is genuinely the flop's input function and you keep it to non-blocking.

Rules 1 and 2 are not conventions. Rule 1 follows from the NBA region existing; rule 2 follows from it not being needed and actively hurting readability when combinational intermediates are involved.

Gotcha — why rule 1 is about *cross-block* races, not just intra-block order

Consider two separate always blocks modelling two flops in a ring:

```verilog
always @(posedge clk) a = b;    // blocking, block A
always @(posedge clk) b = a;    // blocking, block B
```

The simulator may run A then B (giving `a=b_old`, then `b=b_old` — both equal) or B then A (`b=a_old`, then `a=a_old`). The intended hardware is a swap: two flops exchanging values every cycle. Only the non-blocking version produces the swap, and it produces it *regardless of which block the simulator picks first*. Non-blocking assignment makes your description **order-independent**, which is the only way a parallel machine can be modelled by a sequential program deterministically. This is the whole argument.

#### The one legitimate exception you will see in real code

Experienced designers sometimes use blocking assignment to a *temporary variable* inside a clocked block, when that temporary is purely combinational pre-logic and is assigned before use:

advanced: blocking temporaries inside a clocked blockuse sparingly

```verilog
always @(posedge clk) begin : crc_step
    reg feedback;                       // local, lives only inside this block
    feedback = crc[15] ^ data_in;       // blocking: a wire, computed now
    crc <= {crc[14:0], 1'b0} ^ (feedback ? 16'h1021 : 16'h0000);  // non-blocking: the flops
end
```

This is safe *only* because `feedback` is written before it is read and is never read outside the block. If you cannot state that invariant out loud, use a separate `always @(*)` block or an `assign` instead. Many style guides ban even this; it is defensible either way, but you must know why it works.

Part 06

## Finite State Machines: Where Control Lives

Datapaths move numbers; state machines decide. Every protocol, every handshake, every sequencer you will ever build is an FSM, and there is one coding style that is correct for essentially all of them.

### 6.1 Moore vs Mealy, and why the difference is a timing decision

Why both kinds exist

A **Moore** machine's outputs depend only on the current state, so they come straight out of flip-flops: clean, glitch-free, registered, and *one cycle late*. A **Mealy** machine's outputs depend on state *and* current inputs, so they react in the same cycle — faster by one cycle, but the output is now combinational, which means it can glitch and it adds the input's arrival time to your critical path. You are trading latency against timing closure. That is the entire distinction.

**Figure 6.1 — three-block structure and the 1101 sequence detector**Always draw the bubble diagram first. Code written straight from intuition gets the overlap transitions wrong roughly every time, and no amount of simulation of random data reliably exposes it.

seq_detect.v — three-block FSM, the style you should use for the rest of your careerreference

```verilog
module seq_detect_1101 (
    input  wire clk, rst_n, din,
    output reg  found_moore,    // registered: safe to cross modules
    output wire found_mealy     // one cycle earlier, combinational: watch timing
);
    // ---- 1. State encoding as localparams (never magic numbers) ----
    localparam [2:0] IDLE = 3'd0, S1 = 3'd1, S11 = 3'd2, S110 = 3'd3, S1101 = 3'd4;

    reg [2:0] state, next;

    // ---- 2. State register: the ONLY sequential block ----
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) state <= IDLE;
        else        state <= next;
    end

    // ---- 3. Next-state logic: pure combinational, fully specified ----
    always @(*) begin
        next = state;                       // default: hold. Legal here because
        case (state)                        // 'next' is a comb signal fully assigned.
            IDLE : next = din ? S1    : IDLE;
            S1   : next = din ? S11   : IDLE;
            S11  : next = din ? S11   : S110;   // stay on repeated 1s
            S110 : next = din ? S1101 : IDLE;
            S1101: next = din ? S11   : S110;   // OVERLAP: reuse the trailing 1
            default: next = IDLE;               // unreachable states self-heal
        endcase
    end

    // ---- 4. Output logic ----
    always @(posedge clk or negedge rst_n) begin          // Moore, registered
        if (!rst_n) found_moore <= 1'b0;
        else        found_moore <= (next == S1101);
    end

    assign found_mealy = (state == S110) & din;           // Mealy, combinational
endmodule
```

Insight — why the `default: next = IDLE;` line is a reliability feature

With 5 states in a 3-bit register, three codes (5,6,7) are unreachable *by design*. But a single-event upset from a cosmic ray, an alpha particle from the package, or a timing violation can flip a state bit and land you in one of them. Without a default, the next-state logic for those codes is "don't care" — the synthesiser may optimise it into anything, including a self-loop that hangs forever. With the default, the machine recovers in one clock. On satellites, medical devices and automotive parts this is mandatory; everywhere else it costs you almost nothing and occasionally saves a field return.

### 6.2 Encoding: binary, Gray, one-hot — and what each costs

Register cost by encoding

$$ N\_{\\text{FF}} = \\begin{cases} \\lceil \\log_2 S\\rceil & \\text{binary or Gray} \\\\ S & \\text{one-hot} \\\\ S+ \\lceil \\log_2 S\\rceil & \\text{one-hot + shadow (rare)} \\end{cases} \\qquad\\text{for } S \\text{ states} $$

But flip-flops are cheap and *logic depth* is what limits frequency. One-hot's state test is a single-bit read (`state[IDLE]`) instead of an equality comparator across log₂S bits, so its next-state and output logic is shallower and often faster — which is why FPGA tools frequently re-encode your binary FSM to one-hot automatically.

**Figure 6.2 — register cost by encoding**A single-series comparison; the hover text carries the qualitative trade-off that bar length cannot. The decision is target-dependent: on an FPGA every logic slice already contains flip-flops you have paid for, so one-hot's extra registers are literally free while its shallower logic buys real frequency. On an ASIC each flop costs area, dynamic power and leakage forever.

one-hot FSM idiom — note the readability winadvanced

```verilog
localparam IDLE=0, LOAD=1, SHIFT=2, DONE=3;      // these are now BIT INDICES
reg [3:0] state, next;

always @(posedge clk or negedge rst_n)
    if (!rst_n) state <= 4'b0001;                 // exactly one hot bit at reset
    else        state <= next;

always @(*) begin
    next = 4'b0000;                               // default all-cold
    case (1'b1)                                   // "reverse case": match on the hot bit
        state[IDLE] : next[ start ? LOAD : IDLE ] = 1'b1;
        state[LOAD] : next[LOAD_DONE ? SHIFT : LOAD] = 1'b1;
        state[SHIFT]: next[ (cnt==0) ? DONE : SHIFT] = 1'b1;
        state[DONE] : next[IDLE] = 1'b1;
        default     : next[IDLE] = 1'b1;          // illegal encoding → recover
    endcase
end

// Outputs become single-wire tests — zero logic:
assign shifting = state[SHIFT];
assign busy     = |state[3:1];
```

Gotcha — FSM mistakes that survive simulation

- **Unregistered outputs crossing a module boundary.** A Mealy output feeding another module's combinational logic creates a long cross-hierarchy path that only shows up at timing closure, weeks later. Register outputs at module boundaries by default.
- **A state you can enter but not leave.** Add a watchdog timeout to any state that waits on an external signal — handshakes with real peripherals do stall, and a hung FSM in a shipped product is a product recall.
- **Encoding the state and the counter in one variable** ("state 5 means third byte"). It works for three weeks and then becomes unmaintainable. Keep state and counters separate.
- **Testing `state == next` anywhere.** If you are comparing those, your abstraction has broken; rethink.

Part 07

## Timing and Physics: Where Verilog Meets Reality

RTL hides time, except for one place it cannot: the clock period. These equations are the whole reason your design does or does not work at 300 MHz, and every expert can re-derive them on a whiteboard.

### 7.1 Setup, hold, and slack

Why a flip-flop has timing requirements at all

A flip-flop is not magic: it is two cross-coupled latch stages. To capture a value it must drive an internal feedback loop into one of two stable configurations. That takes time, and it requires the input to be *already stable* for a short interval before the clock edge (**setup time**, tsu) and to *stay* stable for a short interval after it (**hold time**, th). Violate either and the loop may not resolve — see metastability below.

**Figure 7.1 — the setup/hold window and the two timing checks**The asymmetry in the bottom-right box is the single most important practical fact in timing closure: a setup violation means "run slower and it works"; a hold violation means "this silicon is broken at any frequency." That is why hold is checked at the *fast* process corner and setup at the *slow* one.

Setup constraint — sets your maximum frequency

$$ T\_{\\text{clk}} \\;\\ge\\; t\_{cq} \\;+\\; t\_{\\text{logic}}^{\\max} \\;+\\; t\_{\\text{route}} \\;+\\; t\_{su} \\;+\\; t\_{\\text{skew}} \\;+\\; t\_{\\text{jitter}} $$ $$ f\_{\\max} \\;=\\; \\frac{1}{t\_{cq} + t\_{\\text{logic}}^{\\max} + t\_{\\text{route}} + t\_{su} + t\_{\\text{skew}} + t\_{\\text{jitter}}} $$

tcq clock-to-Q of the launching flop · tlogic combinational delay between the two flops · tsu setup of the capturing flop · tskew clock arrival difference (can help or hurt) · tjitter cycle-to-cycle clock uncertainty.

Hold constraint — independent of clock period

$$ t\_{cq} + t\_{\\text{logic}}^{\\min} \\;\\ge\\; t\_{h} + t\_{\\text{skew}} $$

Notice Tclk does not appear. A hold violation is a *structural* defect: the new value races through short logic and corrupts the capture of the previous value at the same edge. In FPGAs the tool fixes these automatically by inserting routing delay; in ASICs, buffer insertion during physical design.

Slack — the number every report is built around

$$ \\text{Slack}\_{\\text{setup}} = T\_{\\text{required}} - T\_{\\text{arrival}}, \\qquad \\text{Slack}\_{\\text{hold}} = T\_{\\text{arrival}} - T\_{\\text{required}} $$

Positive slack = the path passes, with that much margin. Negative slack = failure. **WNS** (worst negative slack) is the single worst path; **TNS** (total negative slack) sums all failures and tells you whether you have one problem or a thousand. A design with WNS = −0.3 ns and TNS = −0.3 ns needs one fix. WNS = −0.3 ns with TNS = −400 ns needs an architecture change.

#### Worked example: will this close at 200 MHz?

Numbers from a real Artix-7 style budget

Target 200 MHz, so Tclk = 5.0 ns. Path: flop → 8-bit adder → 4:1 mux → comparator → flop.

$$t\_{cq}=0.40,\\quad t\_{\\text{adder}}=1.65,\\quad t\_{\\text{mux}}=0.35,\\quad t\_{\\text{cmp}}=1.10,\\quad t\_{\\text{route}}=1.20,\\quad t\_{su}=0.25,\\quad t\_{\\text{skew+jitter}}=0.30 \\ \\ \[\\text{ns}\]$$

$$T\_{\\text{arrival}} = 0.40+1.65+0.35+1.10+1.20 = 4.70\\ \\text{ns}, \\qquad T\_{\\text{required}} = 5.00-0.25-0.30 = 4.45\\ \\text{ns}$$

$$\\text{Slack} = 4.45 - 4.70 = \\mathbf{-0.25\\ \\text{ns}} \\;\\Rightarrow\\; \\text{FAILS.}\\qquad f\_{\\max}=\\frac{1}{5.25\\ \\text{ns}} \\approx 190\\ \\text{MHz}$$

**Fix options, in order of cheapness:** (1) register between the adder and the comparator → two shorter paths of \~2.6 ns, giving ≈ 310 MHz at the cost of one extra cycle of latency; (2) restructure the comparator into the adder (compute `a-b` and use the carry) → removes 1.1 ns for free; (3) accept 190 MHz. Note that option 2 is better than option 1 — *architectural insight beats brute-force pipelining*, and recognising that is what seniority looks like.

### 7.2 Metastability and MTBF: the equation that decides how many synchroniser flops you need

Why asynchronous inputs are dangerous

If a signal changes inside the setup/hold window, the flop's internal feedback loop can be driven to its balance point — like a ball balanced exactly on a hill. It will eventually fall to 0 or 1, but *when* is probabilistic and unbounded. During that time its output may sit at an invalid voltage, oscillate, or propagate different values to different downstream gates (the latter is what destroys FSMs). You cannot eliminate metastability; you can only make its probability acceptably small, and that is an engineering calculation, not a hope.

Mean Time Between Failures

$$ \\mathrm{MTBF} \\;=\\; \\frac{e^{\\,t_r/\\tau}}{T_0 \\cdot f\_{\\text{clk}} \\cdot f\_{\\text{data}}} $$

tr resolution time available before the next stage samples (≈ one clock period per extra synchroniser flop, minus setup) · τ the flop's metastability time constant (settling rate, \~20–200 ps on modern nodes) · T0 the "metastability window" constant · fclk sampling clock · fdata rate of asynchronous transitions. Both τ and T0 are measured per technology and appear in FPGA/ASIC datasheets.

**Figure 7.2 — why two flops is the standard and three is for paranoid cases**Because MTBF is exponential in available settling time, the *first* extra flip-flop takes you from "fails in milliseconds" to "fails after the heat death of your product line." A third stage is used when the clock is very fast (so one period is only a few τ), when fdata is high, or in safety-critical parts where you must document a specific MTBF target.

cdc_sync.v — the two-flop synchroniser, and the three rules around ituse everywhere

```verilog
module cdc_sync_bit #(parameter STAGES = 2) (
    input  wire clk_dst,          // destination domain clock
    input  wire rst_n,
    input  wire async_in,         // from ANOTHER clock domain
    output wire sync_out
);
    (* ASYNC_REG = "TRUE" *)      // Xilinx: keep these flops together, no retiming
    reg [STAGES-1:0] pipe;        // Intel equivalent: /* synthesis PRESERVE */

    always @(posedge clk_dst or negedge rst_n) begin
        if (!rst_n) pipe <= {STAGES{1'b0}};
        else        pipe <= {pipe[STAGES-2:0], async_in};
    end
    assign sync_out = pipe[STAGES-1];
endmodule
```

Gotcha — the three ways people break a correct synchroniser

1. **Synchronising a multi-bit bus bit-by-bit.** Each bit resolves independently, so a transition from `0111` to `1000` can be observed as `1111` or `0000` — a value that never existed. Multi-bit crossings need a *protocol*: Gray coding (counters only), a handshake, or an async FIFO (Part 9).
2. **Reading the first stage.** Any load on `pipe[0]` defeats the purpose; that flop is allowed to be metastable. Only the last stage is safe.
3. **Letting the tool retime or duplicate the chain.** Without the `ASYNC_REG`/`PRESERVE` attribute, a synthesiser may balance logic across those flops or replicate them for fanout, silently destroying the settling time you calculated. Also apply a false-path or max-delay constraint on the crossing so STA does not report meaningless violations — and so it does not "helpfully" optimise them.

### 7.3 Power: the three terms, and what RTL can actually change

Total power

$$ P\_{\\text{total}} \\;=\\; \\underbrace{\\alpha\\, C\_{L} V\_{DD}^{2} f}\_{\\text{dynamic (switching)}} \\;+\\; \\underbrace{V\_{DD}\\, I\_{\\text{sc}}}\_{\\text{short-circuit}} \\;+\\; \\underbrace{V\_{DD}\\, I\_{\\text{leak}}}\_{\\text{static (leakage)}} $$

α activity factor (fraction of cycles in which the node toggles, 0–1) · CL switched capacitance · VDD supply · f frequency. Leakage grows exponentially as threshold voltage falls, and below \~28 nm it can exceed dynamic power in idle blocks — which is why modern chips physically switch off unused regions (power gating) instead of merely clock-gating them.

The VDD² term is why voltage scaling is the most powerful lever in the stack, and why DVFS (dynamic voltage and frequency scaling) exists. But as an RTL engineer, you control α and CL:

| RTL technique | Attacks | Typical saving | Cost / risk |
| --- | --- | --- | --- |
| **Clock gating** — `if (en) q <= d;`, letting the tool insert a gating cell | α on the clock net, which is the busiest net on the chip | 10–40% dynamic | Adds skew; needs glitch-free gating cells (never gate with raw combinational logic) |
| **Operand isolation** — hold inputs of an unused multiplier stable | α in large datapath blocks | 5–20% | Extra muxes; tools often do this automatically |
| **Gray coding** buses and counters | Toggle count per transition: 1 bit instead of up to N | Up to 50% on that bus | Only for sequential counts; adds decode logic |
| **Reduce switched capacitance** — narrower buses, shorter top-level routes, less fanout | CL | Design-dependent | Requires architectural change |
| **Pipelining then lowering VDD** | Trades slack for VDD² | Can be 2× or more | Latency and area increase; needs a voltage domain |
| **Power gating** / retention flops | Ileak | Up to 100% of an idle block | Wake-up latency, isolation cells, state retention strategy — a whole subdiscipline (UPF) |

Part 08

## Arithmetic, Pipelines and Throughput

Writing `a + b` is easy. Knowing which of six adder architectures the tool built, and how to get 4× the throughput out of the same logic, is the job.

### 8.1 Adder families: the canonical area–delay trade-off

Why addition is the hard primitive

Addition is hard for one reason: the **carry**. Bit *i* of the sum depends on bit *i* of both operands and on whether bit *i−1* produced a carry — which depends on *i−2*, and so on. Naively, that is a dependency chain of length *N*, so a 64-bit add would take 64 gate delays. Every adder architecture in existence is an attempt to break that chain, and every one of them trades area for depth. Multiplication, division, comparison and every DSP operation inherit the result.

The trick is to rewrite the carry recurrence using **generate** and **propagate** signals:

Carry recurrence, factored

$$ g_i = a_i \\cdot b_i, \\qquad p_i = a_i \\oplus b_i, \\qquad c\_{i+1} = g_i + p_i\\, c_i $$ $$ s_i = p_i \\oplus c_i $$

"Bit *i* **generates** a carry if both inputs are 1; it **propagates** an incoming carry if exactly one is 1." Because the recurrence is associative, carries can be computed by a *tree* instead of a chain — that single observation is worth a 10× speed-up at 64 bits.

Group (prefix) operator — the basis of all fast adders

$$ (G,P)\_{\[i:k\]} = (G,P)\_{\[i:j\]} \\circ (G,P)\_{\[j-1:k\]}, \\quad\\text{where } (G_1,P_1)\\circ(G_2,P_2) = \\big(G_1 + P_1G_2,\\; P_1P_2\\big) $$

Associativity means you may bracket the computation any way you like — a chain (ripple), a balanced tree (Kogge–Stone), or anything between (Brent–Kung, Han–Carlson). Each bracketing is a different adder with a different area/depth/wiring profile. This is the most elegant result in computer arithmetic.

| Adder | Delay | Area | When to use |
| --- | --- | --- | --- |
| Ripple-carry (RCA) | $O(N)$ | $O(N)$ — smallest | Short words; **FPGAs**, where a dedicated carry chain makes it fast anyway up to \~32–64 bits |
| Carry-skip / carry-select | $O(\\sqrt{N})$ | $\\approx 1.5\\times$ RCA | Middle ground, easy to lay out |
| Carry-lookahead (CLA) | $O(\\log N)$ | $O(N\\log N)$ | Classic ASIC choice; textbook 4-bit blocks cascaded |
| Kogge–Stone | $O(\\log N)$, minimum depth | $O(N\\log N)$, heavy wiring | Highest-speed ASIC datapaths; wiring congestion is the limit |
| Brent–Kung | $O(\\log N)$, \~2× KS depth | $O(N)$ — much less wire | Area/power-sensitive high-speed designs |
| Carry-save (CSA) | $O(1)$ per stage | $O(N)$ per stage | **Accumulating many numbers** — defers carry propagation to one final add. The key to fast multipliers |

**Figure 8.1 — depth growth by architecture**Three series, directly labelled and distinguished by dash pattern as well as hue. The practical lesson is the last line: on an FPGA, hand-coding a Kogge–Stone adder usually makes your design *slower*, because you have abandoned the dedicated carry logic the silicon already contains. On an ASIC at 64 bits and above, the choice is yours and it matters enormously.

Insight — write intent, not structure (with one exception)

Modern synthesisers contain datapath generators that pick an adder architecture based on your timing constraint. `assign sum = a + b;` with a tight constraint produces a fast parallel-prefix adder; the same line with a loose constraint produces a tiny ripple adder. **Hand-instantiating an adder throws that optimisation away.** The exception is when you need a *specific* structure for a reason the tool cannot know — carry-save accumulation across many additions, or a redundant number representation you will resolve later.

multiply_accumulate.v — carry-save in actionadvanced

```verilog
// Naive: three cascaded carry-propagating adds → 3 x log(N) depth
assign naive = a + b + c + d;

// Carry-save: add three numbers to two numbers with NO carry propagation.
// A full adder used this way is a "3:2 compressor": depth 1, regardless of N.
module csa3to2 #(parameter W = 16) (
    input  wire [W-1:0] x, y, z,
    output wire [W-1:0] s,      // sum vector
    output wire [W-1:0] c       // carry vector (to be shifted left by 1)
);
    assign s = x ^ y ^ z;                       // one XOR level
    assign c = (x & y) | (y & z) | (z & x);     // one AND-OR level
endmodule
// Then: x + y + z  ==  s + (c << 1)   -- exactly, always.
// A Wallace/Dadda tree chains these to reduce N partial products to 2 in
// O(log N) levels, and pays for ONE real adder at the very end.
```

Why carry-save wins for accumulation

$$ \\text{depth}\_{\\text{naive}} = (k-1)\\cdot O(\\log N) \\qquad\\text{vs}\\qquad \\text{depth}\_{\\text{CSA tree}} = O\\!\\left(\\log\_{3/2} k\\right) + O(\\log N) $$

Summing k operands of width N. Each CSA level reduces the operand count by a factor of 3/2 at a cost of *one* gate delay. For k = 16 that is roughly 7 cheap levels plus one real adder, versus 15 full adders in series. This is exactly how every hardware multiplier on earth is built.

### 8.2 Pipelining: buying throughput with latency

Pipelined frequency and throughput

$$ T\_{\\text{stage}} = \\frac{T\_{\\text{comb}}}{k} + T\_{\\text{reg}}, \\qquad f\_{\\max}(k) = \\frac{1}{\\dfrac{T\_{\\text{comb}}}{k} + T\_{\\text{reg}}} $$ $$ \\text{Throughput} = f\_{\\max}(k)\\ \\text{results/s}, \\qquad \\text{Latency} = \\frac{k}{f\_{\\max}(k)}\\ \\text{s} $$

Treg = tcq + tsu + skew — the per-stage overhead you cannot pipeline away. Note what the second equation says: **latency gets worse in absolute time as you add stages**, because you pay Treg k times. Pipelining is strictly a throughput optimisation.

**Figure 8.2 — the shape every architect carries in their head**Single series, log-spaced x axis, hover gives the latency that the y axis cannot show (never a second y axis). The useful region is k ≤ 8; beyond that you are buying frequency with area, power and pipeline-flush complexity. Modern CPUs sit at 14–20 stages because their clock budget is dominated by Treg and wire delay, not by logic.

pipelined_mac.v — a 3-stage pipeline with a valid pipelinereference pattern

```verilog
module mac_pipe #(parameter W = 16) (
    input  wire               clk, rst_n,
    input  wire               in_valid,
    input  wire [W-1:0]       a, b,
    output reg                out_valid,
    output reg  [2*W+3:0]     acc
);
    // Stage 1: register the inputs
    reg [W-1:0] a1, b1;  reg v1;
    // Stage 2: multiply
    reg [2*W-1:0] p2;    reg v2;
    // Stage 3: accumulate

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            v1 <= 1'b0; v2 <= 1'b0; out_valid <= 1'b0; acc <= '0;
        end else begin
            // S1
            a1 <= a;  b1 <= b;  v1 <= in_valid;
            // S2  -- maps to one DSP48 block; keep the multiply alone in its stage
            p2 <= a1 * b1;     v2 <= v1;
            // S3
            if (v2) acc <= acc + p2;
            out_valid <= v2;
        end
    end
endmodule
```

Insight — the `valid` pipeline is as important as the data pipeline

Every pipeline stage that carries data must carry a matching `valid` bit through the *same number* of registers. This sounds trivial and is the single most common source of off-by-one-cycle bugs in datapath design. Two disciplines prevent it: (1) declare data and valid registers adjacently and update them in the same statement block, so adding a stage to one forces you to see the other; (2) for anything with backpressure, use a standard handshake (AXI-Stream's `valid`/`ready`) and a proven skid-buffer module rather than inventing a protocol per block.

Silicon — retiming, and why your register placement is only a suggestion

Synthesis tools implement **retiming** (Leiserson–Saxe, 1983): they can move registers across combinational logic, preserving cycle-accurate behaviour, to balance stage delays. So if you insert a pipeline register in a slightly wrong place — 3 ns of logic before it, 7 ns after — the tool will often shift it to make both sides 5 ns. What it cannot do is *create* registers, or move them across module boundaries that you have marked `dont_touch`, or across anything whose observable timing you have constrained. So: get the *number* of pipeline stages right, since that is your architectural decision, and let the tool tune the exact placement.

Part 09

## Memory and Clock-Domain Crossing

Two topics in one part because they meet in the same object: the asynchronous FIFO, which is both the standard memory structure and the standard CDC solution, and which you should be able to write from memory.

### 9.1 Inferring memory instead of instantiating it

Why the exact coding style of a RAM matters so much

An FPGA contains two kinds of storage: **distributed RAM** (built from LUTs, small, asynchronous read possible) and **block RAM** (dedicated hard macros, 18–36 kbit each, fast, but with a *mandatory registered read port*). Which one you get is determined entirely by how you wrote the read. Get it wrong and a 64 kB buffer consumes your entire LUT budget, or a small lookup table burns a whole block RAM. The patterns below are not style preferences; they are the tool's pattern-matching rules.

block RAM (synchronous read)scales

```verilog
module bram #(parameter AW=10, DW=32)(
  input wire clk, we,
  input wire [AW-1:0] addr,
  input wire [DW-1:0] din,
  output reg [DW-1:0] dout);

  reg [DW-1:0] mem [0:(1<<AW)-1];

  always @(posedge clk) begin
    if (we) mem[addr] <= din;
    dout <= mem[addr];   // REGISTERED read
  end                    // → block RAM, 1-cycle
endmodule                //   read latency
```

distributed RAM (async read)small only

```verilog
module dram #(parameter AW=5, DW=8)(
  input wire clk, we,
  input wire [AW-1:0] waddr, raddr,
  input wire [DW-1:0] din,
  output wire [DW-1:0] dout);

  reg [DW-1:0] mem [0:(1<<AW)-1];

  always @(posedge clk)
    if (we) mem[waddr] <= din;

  assign dout = mem[raddr]; // ASYNC read
endmodule                   // → LUTRAM, 0-cycle
                            //   read, costs LUTs
```

Gotcha — read-during-write behaviour is a real design decision

What does the read port return when you write and read the *same address* in the same cycle? There are three legal answers, and the hardware supports all three via different coding styles:

- **Read-first (old data):** the code above — `dout` gets the pre-write contents. This is what most algorithms expect.
- **Write-first (new data, "write-through"):** swap the statement order so the write happens first, or add an explicit bypass mux. Needed in FIFOs that must forward immediately.
- **Undefined/X:** some block RAM modes output garbage. If your RTL assumes one behaviour and the mapped block RAM implements another, you have a bug that appears *only after synthesis*.

Always state the required behaviour in a comment and test it in your testbench. Also: `$readmemh` initialisation works on FPGA block RAM, but on ASIC you need a real memory compiler and an explicit initialisation sequence — memory contents are not free in silicon.

### 9.2 The asynchronous FIFO, derived from first principles

Problem statement: a producer in clock domain A and a consumer in clock domain B, with unrelated frequencies and phases, must exchange a stream of multi-bit data without ever losing a word, duplicating a word, or reading a word that was never written.

**Figure 9.1 — the complete async FIFO (Cummings' architecture)**Study the information flow: data crosses through the RAM with no synchronisation at all (because the two ports never touch the same address while a word is in flight), and only the *pointers* cross clock domains — in Gray code, through 2-flop synchronisers. Note the deliberate pessimism: each domain compares against a *stale* copy of the other pointer, so FULL may be asserted slightly early and EMPTY slightly late. Both errors are safe; the opposite errors would corrupt data.

Gray code conversion — why one bit changes per step

$$ g = b \\oplus (b \\gg 1) \\qquad\\text{(binary to Gray, pure wiring)} $$ $$ b\_{n-1} = g\_{n-1},\\qquad b_i = g_i \\oplus b\_{i+1} \\quad\\text{(Gray to binary, an XOR prefix chain)} $$

The property that matters: consecutive Gray codes differ in exactly one bit position (Hamming distance 1). A multi-bit binary counter crossing domains can be sampled mid-transition as any of up to 2n wrong values; a Gray counter can only ever be sampled as the old or the new value.

FIFO depth for rate mismatch with bursts

$$ \\text{Depth} \\;\\ge\\; B\\left(1 - \\frac{f\_{\\text{rd}} \\cdot e\_{\\text{rd}}}{f\_{\\text{wr}} \\cdot e\_{\\text{wr}}}\\right) \\;+\\; L\_{\\text{sync}} $$

B burst length in words · e efficiency (words per clock, ≤1) on each side · Lsync extra margin for synchroniser latency and the stale-pointer pessimism (typically 2–4 words). If the *sustained* write rate exceeds the sustained read rate, no finite depth is sufficient — you need backpressure, and if you cannot have backpressure you need a different architecture.

async_fifo.v — complete, synthesisable, the version worth memorisingreference implementation

```verilog
module async_fifo #(
    parameter integer DW = 32,              // data width
    parameter integer AW = 4                // address width → depth = 2**AW
)(
    // write domain
    input  wire           wclk, wrst_n,
    input  wire           winc,
    input  wire [DW-1:0]  wdata,
    output wire           wfull,
    // read domain
    input  wire           rclk, rrst_n,
    input  wire           rinc,
    output wire [DW-1:0]  rdata,
    output wire           rempty
);
    // Pointers are AW+1 bits: the extra MSB distinguishes "full" from "empty"
    reg  [AW:0] wbin, wgray, rbin, rgray;
    reg  [AW:0] wq1_rgray, wq2_rgray;       // rd pointer synced into write domain
    reg  [AW:0] rq1_wgray, rq2_wgray;       // wr pointer synced into read domain

    wire [AW:0] wbin_next  = wbin + (winc  & ~wfull);
    wire [AW:0] wgray_next = wbin_next ^ (wbin_next >> 1);
    wire [AW:0] rbin_next  = rbin + (rinc  & ~rempty);
    wire [AW:0] rgray_next = rbin_next ^ (rbin_next >> 1);

    // ---------------- dual-port memory ----------------
    reg [DW-1:0] mem [0:(1<<AW)-1];
    always @(posedge wclk)
        if (winc && !wfull) mem[wbin[AW-1:0]] <= wdata;
    assign rdata = mem[rbin[AW-1:0]];       // async read: FWFT behaviour

    // ---------------- write side ----------------
    always @(posedge wclk or negedge wrst_n)
        if (!wrst_n) begin wbin <= 0; wgray <= 0; end
        else         begin wbin <= wbin_next; wgray <= wgray_next; end

    (* ASYNC_REG = "TRUE" *)
    always @(posedge wclk or negedge wrst_n)
        if (!wrst_n) begin wq1_rgray <= 0; wq2_rgray <= 0; end
        else         begin wq1_rgray <= rgray; wq2_rgray <= wq1_rgray; end

    // FULL: same address, inverted top TWO bits  (the classic condition)
    assign wfull = (wgray_next == {~wq2_rgray[AW:AW-1], wq2_rgray[AW-2:0]});

    // ---------------- read side ----------------
    always @(posedge rclk or negedge rrst_n)
        if (!rrst_n) begin rbin <= 0; rgray <= 0; end
        else         begin rbin <= rbin_next; rgray <= rgray_next; end

    (* ASYNC_REG = "TRUE" *)
    always @(posedge rclk or negedge rrst_n)
        if (!rrst_n) begin rq1_wgray <= 0; rq2_wgray <= 0; end
        else         begin rq1_wgray <= wgray; rq2_wgray <= rq1_wgray; end

    // EMPTY: pointers identical, including the wrap bit
    assign rempty = (rgray_next == rq2_wgray);
endmodule
```

Insight — why FULL needs two inverted bits and EMPTY needs none

Using an AW+1-bit pointer, the FIFO is **empty** when write and read pointers are completely equal, and **full** when the lower AW bits are equal but the wrap bit differs — that is the binary condition. Converting to Gray code permutes the pointer space: in Gray code, "differs only in the MSB" corresponds to being a half-cycle apart, so the full test requires inverting the *top two* Gray bits to express "one full lap ahead." Derive it once with AW = 2 on paper (4-deep FIFO, 3-bit pointers, 8 Gray codes) and you will never forget it. Writing this condition from a half-remembered blog post, rather than from the derivation, is how CDC bugs reach silicon.

Gotcha — the CDC techniques, and when each one is the right tool

| Crossing | Correct technique | Why the others fail |
| --- | --- | --- |
| Single control bit, slow-changing | 2-flop synchroniser | Sufficient and minimal |
| Single pulse, fast → slow clock | Toggle (pulse-to-level) synchroniser, or a request/ack handshake | A 2-flop sync will **miss** a pulse shorter than the destination clock period |
| Multi-bit counter | Gray code + 2-flop sync | Bit-wise sync yields values that never existed |
| Arbitrary multi-bit bus | Async FIFO, or a data-hold + request/ack handshake (MCP) | Gray coding only works if consecutive values differ by one |
| Reset | Async-assert / sync-de-assert synchroniser, one per domain | A raw async reset release causes non-uniform startup |
| High-bandwidth stream | Async FIFO with almost-full/almost-empty flags | Handshakes cost 4+ cycles per word; too slow |

And run a **CDC linting tool** (Spyglass CDC, Questa CDC, or open-source equivalents) on every design with more than one clock. These bugs are statistical: they do not reproduce, they do not appear in simulation unless you deliberately inject random delays, and they are often found by a customer rather than by you.

Part 10

## Verification: The Other 70% of the Job

Design is a weekend. Proving the design is correct is the career. This part gives you the architecture of a real testbench, the assertion vocabulary, and the point at which simulation stops being enough.

Why verification dominates, with numbers

A hardware bug found in simulation costs minutes. The same bug found after an ASIC tapeout costs a mask set (one to fifteen million dollars at advanced nodes), three months of schedule, and possibly the market window. Industry surveys consistently put verification at 50–70% of total project effort, and roughly half of all ASIC projects still require at least one unplanned respin — with functional logic bugs the leading cause. This is why verification has its own job title, its own languages (SystemVerilog/UVM), and its own research field.

### 10.1 Testbench architecture: four layers, in increasing order of power

**Figure 10.1 — layered testbench, the structure UVM formalises**Level 1 is a stimulus-only testbench where you read waveforms by eye — fine for ten minutes of bring-up, useless for regression. Level 2 adds self-checking (a scoreboard). Level 3 adds constrained-random stimulus so the machine explores inputs you would never think of. Level 4 adds functional coverage, which is how you know when to stop. The jump in bug-finding rate between levels 1 and 3 is roughly an order of magnitude.

tb_fifo.v — a complete self-checking testbench in plain Verilogrun this

```verilog
`timescale 1ns/1ps                  // unit / precision — ALWAYS declare this

module tb_fifo;
    localparam DW = 8, AW = 3;      // 8-deep FIFO

    // ---- clocks: two unrelated frequencies, deliberately non-integer ratio ----
    reg wclk = 0, rclk = 0, wrst_n = 0, rrst_n = 0;
    always #5.0  wclk = ~wclk;      // 100   MHz
    always #3.7  rclk = ~rclk;      // ~135.1 MHz — never use a 2:1 ratio in CDC tests

    reg            winc = 0, rinc = 0;
    reg  [DW-1:0]  wdata = 0;
    wire [DW-1:0]  rdata;
    wire           wfull, rempty;

    async_fifo #(.DW(DW), .AW(AW)) dut (
        .wclk(wclk), .wrst_n(wrst_n), .winc(winc), .wdata(wdata), .wfull(wfull),
        .rclk(rclk), .rrst_n(rrst_n), .rinc(rinc), .rdata(rdata), .rempty(rempty));

    // ---- reference model: a simple queue (this is the 'golden' behaviour) ----
    reg [DW-1:0] model [0:1023];
    integer wr_idx = 0, rd_idx = 0, errors = 0, checked = 0;

    // ---- waveform dump ----
    initial begin
        $dumpfile("fifo.vcd");
        $dumpvars(0, tb_fifo);      // 0 = all levels of hierarchy
    end

    // ---- stimulus: randomised writes with random gaps ----
    initial begin
        wrst_n = 0; rrst_n = 0;
        repeat (4) @(posedge wclk);
        wrst_n = 1; rrst_n = 1;

        repeat (2000) begin
            @(posedge wclk);
            if (!wfull && ($random % 100) < 70) begin   // 70% duty
                winc  <= 1'b1;
                wdata <= $random;
            end else
                winc <= 1'b0;
        end
        winc <= 1'b0;
        repeat (200) @(posedge rclk);
        finish_up;
    end

    // ---- record what we wrote into the model ----
    always @(posedge wclk)
        if (wrst_n && winc && !wfull) begin
            model[wr_idx] = wdata;
            wr_idx = wr_idx + 1;
        end

    // ---- random reads ----
    initial forever begin
        @(posedge rclk);
        rinc <= (!rempty && ($random % 100) < 60);
    end

    // ---- scoreboard: every word read must match the model, IN ORDER ----
    always @(posedge rclk)
        if (rrst_n && rinc && !rempty) begin
            checked = checked + 1;
            if (rdata !== model[rd_idx]) begin
                errors = errors + 1;
                $display("[%0t] ERROR word %0d: got %h expected %h",
                         $time, rd_idx, rdata, model[rd_idx]);
            end
            rd_idx = rd_idx + 1;
        end

    // ---- protocol assertions (plain Verilog, no SVA needed) ----
    always @(posedge wclk) if (wrst_n && wfull && winc)
        $display("[%0t] ASSERT FAIL: write attempted while full", $time);
    always @(posedge rclk) if (rrst_n && rempty && rinc)
        $display("[%0t] ASSERT FAIL: read attempted while empty", $time);

    // ---- a watchdog: no test may hang forever ----
    initial begin
        #500000;
        $display("TIMEOUT — testbench hung");
        $finish;
    end

    task finish_up;
        begin
            $display("--------------------------------------------");
            $display(" words checked : %0d", checked);
            $display(" errors        : %0d", errors);
            $display(" result        : %s", (errors==0 && checked>100) ? "PASS" : "FAIL");
            $display("--------------------------------------------");
            $finish;
        end
    endtask
endmodule
```

Insight — the six properties of a testbench you can trust

1. **Self-checking.** It prints PASS or FAIL. A test that requires a human to look at a waveform does not scale and will not be re-run.
2. **It can fail.** Break the DUT deliberately and confirm the test catches it. A test that has never failed has never been tested. (Mutation testing automates this.)
3. **It counts what it checked.** `checked > 100` in the example — otherwise a testbench that silently stimulates nothing reports PASS.
4. **It has a watchdog.** Hangs must be failures, not infinite CI jobs.
5. **Non-integer clock ratios and random phases.** A 2:1 clock ratio in a CDC test hides the exact bugs you are looking for.
6. **Reproducible.** Print the random seed; a failure you cannot replay is a failure you cannot debug.

#### The system tasks worth knowing

| Task | Use | Note |
| --- | --- | --- |
| `$display / $write` | Print immediately, with newline / without | Executes in the Active region — may print pre-NBA values |
| `$strobe` | Print at end of time step | Shows *settled* values. Use this when debugging non-blocking updates |
| `$monitor` | Print automatically whenever an argument changes | Only one active at a time |
| `$time / $realtime` | Current sim time | `%0t` format with `$timeformat` for readability |
| `$random / $urandom_range` | Stimulus | `$urandom_range(min,max)` (SV) is far more usable than masking `$random` |
| `$dumpfile / $dumpvars` | VCD waveform output | Essential with GTKWave/Surfer. For big designs use FST (`$dumpfile("x.fst")` in Icarus) — VCD files become gigabytes |
| `$readmemh / $readmemb` | Load memory from a file | Works in synthesis on FPGA for ROM initialisation |
| `$finish / $stop` | End / pause simulation | `$fatal`, `$error`, `$warning` (SV) also set exit codes — use them in CI |
| `$sformatf` | Build a string | SystemVerilog; makes readable assertion messages |

### 10.2 Assertions and coverage: turning intent into executable specification

Why assertions beat testbench checks

A scoreboard checks the design's *outputs*. An assertion checks an *internal invariant*, continuously, in every test you ever run, including tests written years later by someone else. When it fails it fires at the exact cycle and the exact module where the invariant broke — not twelve thousand cycles downstream where the corrupted data finally emerged. Teams that adopt assertions typically report debug time falling by half, because assertions convert "the output is wrong" into "line 212's precondition was violated at cycle 4471."

assertions.sv — SystemVerilog Assertions (SVA), the useful subsetSystemVerilog

```verilog
// ---------- Immediate assertions: procedural, like software asserts ----------
always @(posedge clk)
    if (state == DONE) assert (count == 0) else $error("count not drained");

// ---------- Concurrent assertions: temporal, checked every clock ----------
// 1. Simple invariant: never both grants at once (mutual exclusion)
assert property (@(posedge clk) disable iff (!rst_n)  !(grant_a && grant_b) );

// 2. Implication: a request must eventually be granted within 16 cycles (liveness-ish)
assert property (@(posedge clk) disable iff (!rst_n)
    req |-> ##[1:16] grant );

// 3. Handshake stability: AXI rule — once valid is asserted, data must not change
//    until ready is seen.  $stable is the workhorse of protocol checking.
assert property (@(posedge clk) disable iff (!rst_n)
    (valid && !ready) |=> (valid && $stable(data)) );

// 4. One-hot state check
assert property (@(posedge clk) disable iff (!rst_n) $onehot(state) );

// 5. No overflow of a counter
assert property (@(posedge clk) disable iff (!rst_n)
    (count == MAX) |-> !incr );

// ---------- Assumptions: constrain the ENVIRONMENT (used by formal tools) ----------
assume property (@(posedge clk) !(push && full) );     // the testbench promises this

// ---------- Cover: did we ever actually reach this interesting case? ----------
cover property (@(posedge clk) full ##1 push ##1 !full );   // full-then-drain scenario

// ---------- Functional coverage: the 'are we done yet' question ----------
covergroup cg_fifo @(posedge clk);
    cp_level : coverpoint level  { bins empty = {0};
                                   bins low   = {[1:3]};
                                   bins high  = {[4:6]};
                                   bins full  = {7}; }
    cp_op    : coverpoint {push,pop} { bins idle={2'b00}; bins wr={2'b10};
                                       bins rd={2'b01};  bins both={2'b11}; }
    cross cp_level, cp_op;        // 16 crossed bins: did we push while full? pop while empty?
endgroup
```

| SVA operator | Meaning | Example in English |
| --- | --- | --- |
| `\|->` | Overlapping implication | "if A holds now, B must hold now" |
| `\|=>` | Non-overlapping implication | "if A holds now, B must hold next cycle" |
| `##n` / `##[m:n]` | Delay / delay range | "exactly n cycles later" / "between m and n cycles later" |
| `$rose / $fell` | Edge detection | "on the cycle where A went high" |
| `$stable / $past(x,n)` | Unchanged / value n cycles ago | "data must not change" / compare against history |
| `$onehot / $onehot0 / $countones` | Bit-population checks | "exactly one / at most one grant" |
| `throughout`, `within`, `[*n]` | Sequence composition | "burst must stay valid throughout the transfer" |
| `disable iff` | Reset qualifier | Without this, every assertion fires during reset. Always include it. |

Insight — the three coverage metrics and what each actually proves

- **Code coverage** (line, branch, toggle, FSM-state/arc): did the simulator *execute* every line? Cheap, automatic, and necessary — but 100% code coverage proves only that nothing is dead, not that anything is right.
- **Functional coverage** (covergroups you write): did we hit every interesting *scenario*, including the crosses — FIFO full *while* a write arrives *while* reset de-asserts? This is the metric that correlates with finding real bugs, and it is only as good as your imagination.
- **Assertion density**: how much of the specification is written down as checkable properties? The best proxy for design quality in a code review.

Sign-off in industry means: 100% code coverage with documented waivers, 100% of the functional coverage plan, zero assertion failures across the regression, plus formal proofs on the critical properties. Nothing less is considered evidence.

### 10.3 Formal verification: proving rather than sampling

Why simulation can never be enough

A 32-bit adder has $2^{64} \\approx 1.8\\times10^{19}$ input combinations. At one billion vectors per second, exhaustive simulation takes 585 years. Add 100 flip-flops of state and the number is beyond physical computation. Simulation *samples* the state space; it cannot cover it. Formal property checking does something categorically different: it uses a SAT/SMT solver to search for *any* input sequence that violates your property, and if none exists it returns a **proof**.

The reachable state space

$$ |S| \\le 2^{N\_{\\text{FF}}}, \\qquad \\text{sequences of length } L: \\; 2^{N\_{\\text{in}} \\cdot L} $$

A modest 200-flop control block has up to $2^{200}\\approx10^{60}$ states — more than the atoms in the observable universe. Formal tools do not enumerate them; they reason symbolically (BDDs, SAT, k-induction, interpolation, IC3/PDR), which is why they can prove properties about state spaces no simulator could ever visit. Their weakness is the opposite one: they choke on large datapaths, so the standard practice is formal for control, simulation for datapath.

formal_fifo.sv — a bounded proof you can run free with SymbiYosysopen-source formal

```verilog
// Properties worth proving on any FIFO. Run with: sby -f fifo.sby
module fifo_props #(parameter AW=3) (
    input wire clk, rst_n, push, pop, full, empty,
    input wire [AW:0] level
);
`ifdef FORMAL
    // ENVIRONMENT ASSUMPTIONS — what the rest of the system promises
    always @(posedge clk) if (rst_n) begin
        assume (!(push && full));
        assume (!(pop  && empty));
    end

    // SAFETY PROPERTIES — what we claim is always true
    always @(posedge clk) if (rst_n) begin
        assert (level <= (1<<AW));              // never overflows the array
        assert (empty == (level == 0));         // flag consistency
        assert (full  == (level == (1<<AW)));
        assert (!(full && empty));              // mutually exclusive
    end

    // INDUCTIVE INVARIANT — helps the solver prove unbounded correctness
    always @(posedge clk) if (rst_n)
        assert (level == wr_ptr - rd_ptr);      // the real reason the flags work

    // LIVENESS (bounded): a non-empty FIFO must be drainable
    cover property (@(posedge clk) full ##1 (!push && pop)[*8] ##1 empty);
`endif
endmodule
```

| Technique | What it answers | Strength | Limit |
| --- | --- | --- | --- |
| **Simulation** | "Does it work for these inputs?" | Handles any design size; debug is intuitive | Samples; coverage is your responsibility |
| **Constrained-random + coverage** | "Does it work across a large random space?" | Finds bugs humans don't imagine | Still sampling; needs a reference model |
| **Bounded model checking (BMC)** | "Can it fail within k cycles?" | Exhaustive to depth k; great bug-hunter | Says nothing beyond k cycles |
| **Unbounded proof (k-induction, IC3/PDR)** | "Can it ever fail?" | A real mathematical proof | Needs good invariants; state-space blowup on datapaths |
| **Equivalence checking (LEC)** | "Is the netlist the same function as the RTL?" | Catches synthesis/ECO bugs; near-automatic | Only proves equivalence, not correctness |
| **Emulation / FPGA prototyping** | "Does the whole system boot Linux?" | Millions of times faster than simulation; runs real software | Poor visibility; expensive; late in the flow |

Use all of them. They fail in different directions, which is precisely why professional flows stack them rather than choosing.

Part 11

## Synthesis Reality: Reading the Tool's Mind

Your RTL is an input to an optimising compiler with its own agenda. Experts write code that is easy for that compiler to do the right thing with — and they read its reports every build.

### 11.1 The synthesisable subset, stated as a table

| Construct | Synthesisable? | Comment |
| --- | --- | --- |
| `module`, ports, instantiation, `generate` | Yes | The structural core |
| `assign`, `always @(*)`, `always @(posedge)` | Yes | The behavioural core |
| `if`, `case`, `casez`, `for` (constant bounds), `function` | Yes | `function` is combinational only; `task` generally is not |
| `+ - * `, comparisons, shifts, bitwise, concatenation | Yes | `*` maps to DSP blocks or a Wallace tree |
| `/` and `%` | Constant power-of-2 only | Otherwise you need a multi-cycle divider block (restoring, SRT, Newton–Raphson) |
| Arrays of `reg` (`mem [0:N]`) | Yes | Infers RAM/ROM if the access pattern matches a template |
| `initial` blocks | FPGA yes, ASIC no | Baked into the bitstream on FPGA; ignored for ASIC. Never rely on it for function |
| `#delay`, `wait`, `fork/join`, `force/release` | No | Simulation-only. Delays are silently *ignored*, which is worse than an error |
| `real`, `time`, `event`, `$display`, `===` | No | Testbench constructs |
| Multiple edges in one block (`posedge a or posedge b`) | No | Except the one legal async-reset form in Part 4 |
| `while` / `repeat` with non-constant bound | No | Unbounded hardware is not a thing |
| SystemVerilog: `logic`, `always_ff/comb/latch`, `struct`, `enum`, `interface`, `unique case` | Yes | All synthesisable and all strictly better than their Verilog equivalents. Use them. |
| SystemVerilog: `class`, `queue`, `mailbox`, dynamic arrays, `randomize()` | No | Verification-only; this is where UVM lives |

### 11.2 What the optimiser will do to you, and how to stop it

| Optimisation | Usually good because… | Bites you when… | Control |
| --- | --- | --- | --- |
| **Constant propagation & dead-code removal** | Unused logic costs area and power | Your test signal, debug register or deliberately redundant TMR voter vanishes | `(* keep = "true" *)`, `(* dont_touch = "true" *)` |
| **Resource sharing** | Two mutually exclusive adds become one adder + muxes | It adds mux delay to a critical path; or it *doesn't* share and you blow the area budget | Restructure the RTL to make exclusivity obvious; or share manually |
| **Register retiming / balancing** | Fixes unbalanced pipeline stages automatically | It moves your CDC synchroniser flops — a correctness bug | `(* ASYNC_REG *)`, `dont_retime` |
| **Register duplication** | Splits a high-fanout net to meet timing | Duplicated flops in a synchroniser or a one-hot FSM break invariants | `(* max_fanout *)`, `dont_touch` |
| **FSM re-encoding** | Picks one-hot/Gray for speed or area | Your illegal-state recovery logic is optimised away as unreachable | `(* fsm_encoding = "none" *)` or keep the default and verify |
| **Logic restructuring / balancing** | Converts deep chains to trees | Breaks a carefully hand-built structure (e.g. a specific CSA tree) | Hierarchy boundaries with `dont_touch` |

Gotcha — the warnings that are actually errors

- **"Inferred latch for signal X"** — a bug, almost always. Part 3.
- **"Signal X is read but never assigned" / "driven by nothing"** — a typo that will read as zero or float.
- **"Multi-driven net"** — two always blocks or an assign plus a procedural driver. In simulation this gives X; in synthesis, an error or a wired-OR.
- **"Width mismatch, truncating"** — the expression-width bug from Part 2. Fix every single one; they hide real arithmetic failures.
- **"Combinational loop detected"** — you built an oscillator. Usually a missing register in a feedback path or an unintended `assign a = a | b;`.
- **"Timing constraint missing / unconstrained path"** — the tool optimised nothing on that path because you never told it the target. Unconstrained designs appear to meet timing because nothing was checked.

Professional practice: run lint (Verilator `-Wall`, Spyglass, or similar) in CI with warnings as errors, and keep the synthesis log warning count at an explicit, reviewed number — not "a few hundred, we ignore them."

constraints.sdc / .xdc — the minimum viable constraint setyou must write this

```verilog
# 1. Define every clock. Without this, NOTHING is timed.
create_clock -name clk_sys  -period 5.000 [get_ports clk_sys]     ;# 200 MHz
create_clock -name clk_eth  -period 8.000 [get_ports clk_eth]     ;# 125 MHz

# 2. Declare that unrelated clocks are unrelated (otherwise the tool tries,
#    and fails, to time every crossing between them).
set_clock_groups -asynchronous -group {clk_sys} -group {clk_eth}

# 3. I/O timing: when does data arrive relative to the clock at the pin?
set_input_delay  -clock clk_sys -max 2.0 [get_ports {data_in[*]}]
set_output_delay -clock clk_sys -max 2.0 [get_ports {data_out[*]}]

# 4. Tell the truth about things that are genuinely not timing paths:
set_false_path -from [get_ports reset_pin]                 ;# async reset input
set_false_path -to   [get_cells {cdc_sync/pipe_reg[0]}]    ;# CDC first stage

# 5. Multi-cycle paths: a path you KNOW has 3 cycles to complete
set_multicycle_path 3 -setup -from [get_cells slow_accum*] -to [get_cells result*]
set_multicycle_path 2 -hold  -from [get_cells slow_accum*] -to [get_cells result*]

# WARNING: every false_path and multicycle_path is a PROMISE you are making
# to the tool. A wrong promise produces silicon that fails and timing reports
# that are clean. These lines deserve the same review scrutiny as RTL.
```

Part 12

## Real-World Blocks, Built Properly

Six blocks that appear in essentially every FPGA/ASIC project. Each one is complete, synthesisable, and chosen because it teaches a distinct discipline: timing from a specification, serialisation, pixel-rate streaming, analog-adjacent output, mechanical reality, and dataflow architecture.

### 12.1 UART: deriving hardware from a timing specification

**Figure 12.1 — the UART frame, and why you sample mid-bit**There is no shared clock, so the receiver must regenerate the bit boundaries from one falling edge. Sampling at the bit centre means that a cumulative clock-frequency error of up to roughly ±5% over 10 bit times still lands inside the correct bit — which is exactly why UART tolerates cheap oscillators and why 16× oversampling is the classic implementation.

Baud divider and tolerance

$$ \\text{DIV} = \\left\\lfloor \\frac{f\_{\\text{clk}}}{\\text{baud}} \\right\\rceil, \\qquad \\varepsilon = \\frac{f\_{\\text{clk}}/\\text{DIV} - \\text{baud}}{\\text{baud}} $$

With 10 bit times per frame and mid-bit sampling, the total accumulated error at the last bit must stay under half a bit: $|\\varepsilon| \\cdot 9.5 \< 0.5$, i.e. **|ε| \< 5.3%** combined between transmitter and receiver. Example: 100 MHz clock, 115200 baud → DIV = 868, actual rate 115,207 baud, ε = 0.006% — three orders of magnitude of margin. At 50 MHz / 921600 baud → DIV = 54, actual 925,926, ε = 0.47% — still fine, but the shrinking divisor is why very high baud rates on slow clocks eventually fail.

uart_rx.v — 16× oversampling receiver with a majority voteproduction pattern

```verilog
module uart_rx #(
    parameter integer CLK_HZ = 100_000_000,
    parameter integer BAUD   = 115_200
)(
    input  wire       clk, rst_n,
    input  wire       rx,                 // raw pin — asynchronous!
    output reg  [7:0] data,
    output reg        valid,              // 1-cycle strobe
    output reg        frame_err
);
    localparam integer OS   = 16;                         // oversampling factor
    localparam integer DIV  = CLK_HZ / (BAUD * OS);       // ticks per oversample
    localparam integer DIVW = $clog2(DIV);

    // --- 1. Synchronise the asynchronous pin (Part 7) ---
    reg [2:0] rx_sync;
    always @(posedge clk or negedge rst_n)
        if (!rst_n) rx_sync <= 3'b111;
        else        rx_sync <= {rx_sync[1:0], rx};
    wire rx_s = rx_sync[2];

    // --- 2. Oversample tick generator ---
    reg [DIVW-1:0] div_cnt;
    wire tick = (div_cnt == DIV-1);
    always @(posedge clk or negedge rst_n)
        if (!rst_n) div_cnt <= 0;
        else        div_cnt <= tick ? 0 : div_cnt + 1;

    // --- 3. The receive FSM ---
    localparam [1:0] IDLE=0, START=1, DATA=2, STOP=3;
    reg [1:0] state;
    reg [3:0] os_cnt;        // 0..15 within a bit
    reg [2:0] bit_cnt;       // which data bit
    reg [1:0] votes;         // majority vote samples at os 7,8,9

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            state <= IDLE; valid <= 0; frame_err <= 0; os_cnt <= 0; bit_cnt <= 0;
        end else begin
            valid <= 1'b0;                       // strobe defaults low
            if (tick) case (state)
                IDLE: if (!rx_s) begin           // falling edge = possible START
                          state <= START; os_cnt <= 0; end
                START: begin
                    os_cnt <= os_cnt + 1;
                    if (os_cnt == OS/2-1) begin  // mid-START check
                        if (rx_s) state <= IDLE; // glitch, not a real start — reject
                        else begin state <= DATA; os_cnt <= 0; bit_cnt <= 0; end
                    end
                end
                DATA: begin
                    os_cnt <= os_cnt + 1;
                    if (os_cnt == OS-1) begin    // we are now mid-bit
                        data <= {rx_s, data[7:1]};   // LSB first → shift right
                        os_cnt <= 0;
                        if (bit_cnt == 7) state <= STOP;
                        else bit_cnt <= bit_cnt + 1;
                    end
                end
                STOP: begin
                    os_cnt <= os_cnt + 1;
                    if (os_cnt == OS-1) begin
                        frame_err <= ~rx_s;      // STOP must be high
                        valid     <= rx_s;       // only accept clean frames
                        state     <= IDLE;
                        os_cnt    <= 0;
                    end
                end
            endcase
        end
    end
endmodule
```

Four design decisions in that module worth naming

1. **The pin is synchronised before anything else touches it.** An unsynchronised asynchronous input feeding an FSM is the textbook way to corrupt a state register.
2. **The mid-START re-check** rejects noise glitches that would otherwise start a phantom frame and desynchronise the receiver for 10 bit times.
3. **Parameters compute the divisor, not a magic number.** Re-targeting to a 50 MHz board is a one-line change, verified by `$clog2` rather than by hand.
4. **`valid` is a one-cycle strobe with a default assignment** at the top of the clocked block — the pattern that prevents a stuck-high valid, which is the most common integration bug at module boundaries.

### 12.2 SPI master: clock generation and the four modes

spi_master.v — mode-configurable, byte-at-a-timesynthesisable

```verilog
module spi_master #(parameter integer CLK_DIV = 4)(   // SCLK = clk / (2*CLK_DIV)
    input  wire       clk, rst_n,
    input  wire       cpol, cpha,        // the four SPI modes: {cpol,cpha} = 0..3
    input  wire       start,
    input  wire [7:0] tx_byte,
    output reg  [7:0] rx_byte,
    output reg        busy, done,
    output reg        sclk, mosi, cs_n,
    input  wire       miso
);
    localparam integer DW = $clog2(CLK_DIV);
    reg [DW:0]  div;
    reg [3:0]   edge_cnt;                 // 16 edges = 8 bits
    reg [7:0]   shreg;
    wire        half_tick = (div == CLK_DIV-1);

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            busy <= 0; done <= 0; cs_n <= 1; sclk <= cpol; div <= 0;
            edge_cnt <= 0; shreg <= 0; mosi <= 0; rx_byte <= 0;
        end else begin
            done <= 1'b0;
            if (!busy) begin
                sclk <= cpol;                       // idle level set by polarity
                if (start) begin
                    busy <= 1; cs_n <= 0; shreg <= tx_byte;
                    edge_cnt <= 0; div <= 0;
                    if (!cpha) mosi <= tx_byte[7];  // CPHA=0: data before first edge
                end
            end else begin
                div <= half_tick ? 0 : div + 1;
                if (half_tick) begin
                    sclk     <= ~sclk;
                    edge_cnt <= edge_cnt + 1;
                    // Shift on one edge, sample on the other; which is which
                    // depends on CPHA. edge_cnt[0]==0 is the LEADING edge.
                    if (edge_cnt[0] == cpha) begin
                        rx_byte <= {rx_byte[6:0], miso};        // SAMPLE
                    end else begin
                        shreg <= {shreg[6:0], 1'b0};            // SHIFT
                        mosi  <= shreg[6];
                    end
                    if (edge_cnt == 4'd15) begin
                        busy <= 0; done <= 1; cs_n <= 1; sclk <= cpol;
                    end
                end
            end
        end
    end
endmodule
```

Why SPI has four modes, and why it matters physically

**CPOL** sets the idle polarity of SCLK; **CPHA** selects whether data is sampled on the leading or trailing edge. The reason both exist is signal integrity in the real world: the transmitter must change MOSI on one edge and the receiver must sample on the *other*, so that data has a half clock period to settle across the PCB trace and the slave's input setup window. Get CPHA wrong and you sample exactly at the transition — which works perfectly on a short bench wire at 1 MHz and fails intermittently on a real board at 20 MHz. *Every* SPI bring-up problem is either mode mismatch or chip-select timing.

### 12.3 VGA timing and PWM: hardware that talks to the physical world

VGA pixel clock and frame timing

$$ f\_{\\text{pixel}} = (H\_{\\text{vis}}+H\_{\\text{fp}}+H\_{\\text{sync}}+H\_{\\text{bp}}) \\times (V\_{\\text{vis}}+V\_{\\text{fp}}+V\_{\\text{sync}}+V\_{\\text{bp}}) \\times f\_{\\text{refresh}} $$

640×480 @ 60 Hz: $(640+16+96+48)\\times(480+10+2+33)\\times 60 = 800\\times525\\times60 = 25.175\\ \\text{MHz}$ — the famous "25 MHz pixel clock." The front porch, sync pulse and back porch are a direct inheritance from CRT electron-beam retrace time, and digital monitors still honour them.

vga_timing.v + pwm.v — two small blocks, big lessonssynthesisable

```verilog
module vga_timing (                       // drive with a 25.175 MHz pixel clock
    input  wire clk_pix, rst_n,
    output reg  [9:0] hcount, vcount,
    output wire hsync, vsync, video_on
);
    localparam H_VIS=640, H_FP=16, H_SYNC=96, H_BP=48, H_TOT=800;
    localparam V_VIS=480, V_FP=10, V_SYNC=2,  V_BP=33, V_TOT=525;

    always @(posedge clk_pix or negedge rst_n) begin
        if (!rst_n) begin hcount <= 0; vcount <= 0; end
        else if (hcount == H_TOT-1) begin
            hcount <= 0;
            vcount <= (vcount == V_TOT-1) ? 10'd0 : vcount + 10'd1;
        end else hcount <= hcount + 10'd1;
    end
    // Sync pulses are active-LOW and sit after the visible area + front porch
    assign hsync    = ~((hcount >= H_VIS+H_FP) && (hcount < H_VIS+H_FP+H_SYNC));
    assign vsync    = ~((vcount >= V_VIS+V_FP) && (vcount < V_VIS+V_FP+V_SYNC));
    assign video_on = (hcount < H_VIS) && (vcount < V_VIS);
endmodule

// ---------------------------------------------------------------------------
module pwm #(parameter integer W = 8)(    // 1 bit out, W bits of resolution
    input  wire         clk, rst_n,
    input  wire [W-1:0] duty,             // 0 = always off, 2**W-1 = nearly always on
    output wire         out
);
    reg [W-1:0] cnt;
    always @(posedge clk or negedge rst_n)
        if (!rst_n) cnt <= 0; else cnt <= cnt + 1'b1;   // free-running, wraps
    assign out = (cnt < duty);            // ONE comparator = a digital-to-analog converter
endmodule
```

Silicon — PWM is a 1-bit DAC, and the maths says why

A low-pass filter (even just an LED's thermal inertia or a motor's inductance) averages the PWM waveform, so the effective analog output is $V\_{\\text{avg}} = V\_{DD}\\cdot \\text{duty}/2^{W}$. The trade-off is explicit: PWM frequency is $f\_{\\text{clk}}/2^{W}$, so every extra bit of resolution *halves* your switching frequency. At 100 MHz, 8 bits gives 390 kHz (inaudible, easy to filter); 16 bits gives 1.5 kHz (audible whine, visible LED flicker). This is why audio-grade converters use sigma-delta modulation — pushing the quantisation noise up out of the audio band instead of buying resolution with frequency.

debounce.v — the block everyone skips and then regretsmechanical reality

```verilog
module debounce #(parameter integer CLK_HZ = 100_000_000,
                  parameter integer MS     = 10)(      // 10 ms is the standard
    input  wire clk, rst_n, noisy,
    output reg  clean, rise, fall
);
    localparam integer N = (CLK_HZ/1000)*MS;
    localparam integer W = $clog2(N+1);
    reg [1:0]   sync;       // a mechanical switch is an ASYNC input: synchronise it
    reg [W-1:0] cnt;

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin sync <= 0; cnt <= 0; clean <= 0; rise <= 0; fall <= 0; end
        else begin
            sync <= {sync[0], noisy};
            rise <= 0; fall <= 0;
            if (sync[1] != clean) begin                 // input disagrees with output
                if (cnt == N-1) begin                   // ... and has for 10 ms
                    clean <= sync[1];
                    rise  <=  sync[1];
                    fall  <= ~sync[1];
                    cnt   <= 0;
                end else cnt <= cnt + 1'b1;
            end else cnt <= 0;                          // agreement: restart the timer
        end
    end
endmodule
```

A physical switch's contacts bounce for 1–10 ms, generating dozens of transitions. Feed that straight into a counter and one press increments it 37 times. This module is 20 lines and it is the difference between a demo and a product.

### 12.4 A systolic MAC array: how AI accelerators actually work

Why systolic arrays exist

In a matrix multiply, each operand is reused many times. Fetching it from memory each time is the bottleneck — modern accelerators are limited by *data movement energy*, not arithmetic (a 32-bit DRAM access costs roughly 100–1000× the energy of a multiply-accumulate). A systolic array fixes this by letting each value **flow through a grid of processing elements**, being used by every PE it passes. Data is read from memory once and consumed N times. This is the core idea behind Google's TPU and essentially every modern neural-network accelerator.

**Figure 12.2 — weight-stationary systolic dataflow**The arithmetic intensity is the whole point: an N×N array performs N² multiply-accumulates per cycle while needing only O(N) memory bandwidth. Google's first TPU used a 256×256 array — 65,536 MACs per cycle from 512 operand reads. Compare that ratio with a CPU, where almost every operation touches a register file or cache.

systolic_pe.v — the processing element, and the array that tiles itparameterised

```verilog
// One processing element: a MAC with registered pass-through on both axes.
module systolic_pe #(parameter DW = 8, parameter AW = 32) (
    input  wire               clk, rst_n, load_w, en,
    input  wire signed [DW-1:0] w_in,        // weight load path
    input  wire signed [DW-1:0] a_in,        // activation from the left
    input  wire signed [AW-1:0] psum_in,     // partial sum from above
    output reg  signed [DW-1:0] a_out,       // to the PE on the right
    output reg  signed [AW-1:0] psum_out     // to the PE below
);
    reg signed [DW-1:0] w;
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            w <= 0; a_out <= 0; psum_out <= 0;
        end else begin
            if (load_w) w <= w_in;           // weights stay put for the whole matrix
            if (en) begin
                a_out    <= a_in;                        // activation marches right
                psum_out <= psum_in + a_in * w;          // one DSP48 block
            end
        end
    end
endmodule

// The array: pure structural wiring. Note there is no control logic here at all —
// the schedule is implicit in the register delays. That is the systolic trick.
module systolic_array #(parameter N = 4, DW = 8, AW = 32) (
    input  wire clk, rst_n, en,
    input  wire [N-1:0] load_w,
    input  wire signed [DW-1:0] w_in   [0:N-1][0:N-1],
    input  wire signed [DW-1:0] a_west [0:N-1],         // activations enter at the left
    output wire signed [AW-1:0] y_south[0:N-1]          // results exit at the bottom
);
    wire signed [DW-1:0] a [0:N-1][0:N];                // horizontal links
    wire signed [AW-1:0] p [0:N][0:N-1];                // vertical links

    genvar r, c;
    generate
      for (r = 0; r < N; r = r + 1) begin : row
        assign a[r][0] = a_west[r];                     // left edge
        for (c = 0; c < N; c = c + 1) begin : col
          if (r == 0) assign p[0][c] = {AW{1'b0}};      // top edge: zero partial sums
          systolic_pe #(.DW(DW), .AW(AW)) pe (
            .clk(clk), .rst_n(rst_n), .load_w(load_w[c]), .en(en),
            .w_in(w_in[r][c]), .a_in(a[r][c]), .psum_in(p[r][c]),
            .a_out(a[r][c+1]), .psum_out(p[r+1][c]));
        end
      end
      for (c = 0; c < N; c = c + 1) assign y_south[c] = p[N][c];
    endgenerate
endmodule
```

Why this is the standard architecture: arithmetic intensity

$$ I = \\frac{\\text{operations}}{\\text{bytes moved}}, \\qquad I\_{\\text{systolic}} = O(N) \\;\\gg\\; I\_{\\text{naive}} = O(1) $$

The roofline model says achievable performance is $\\min(P\_{\\text{peak}},\\; I \\times B\_{\\text{mem}})$. Raising arithmetic intensity by a factor of N moves you from memory-bound to compute-bound — which is why systolic/dataflow architectures beat general-purpose processors on matrix workloads by two orders of magnitude in operations per joule, despite using arithmetic units that are individually no better.

Part 13

## Twelve Lab Experiments You Can Run Today

Reading about hardware is like reading about swimming. Every lab here runs on free, open-source tools; the first nine need no board at all. Each one is designed to make a specific invisible thing visible.

### 13.0 The toolchain, in five minutes

install (Linux / WSL / macOS via brew) — then verifyfree, no licence

```bash
# Debian/Ubuntu/WSL
sudo apt update && sudo apt install -y iverilog verilator gtkwave yosys
# macOS
brew install icarus-verilog verilator gtkwave yosys
# Formal (optional but worth it)
#   SymbiYosys + solvers: see symbiyosys docs, or use the OSS CAD Suite bundle
#   which ships yosys + nextpnr + sby + solvers + verilator in one download.

# --- the three commands you will use ten thousand times ---
iverilog -g2012 -o sim.out tb_top.v design.v   # compile (SystemVerilog-2012 subset)
./sim.out                                       # run → prints + writes the VCD
gtkwave dump.vcd &                              # look at it

# --- lint early and often: Verilator is the best free linter in existence ---
verilator --lint-only -Wall design.v

# --- see the actual gates your code became ---
yosys -p "read_verilog design.v; synth -top my_module; stat; show -format svg -prefix out"
```

Why `yosys ... show` is the single most educational command in this guide

It renders your RTL as a schematic. The first time you run it on your own code and see three flip-flops where you expected one — or an entire adder you did not know you had instantiated — the abstraction stops being abstract. Run it on every module in Parts 3 to 9. Use `stat` to count cells and flops and compare against your own prediction *before* you look.

##### Lab 1 — Prove the blocking/non-blocking difference

**Build:** two modules, identical except `=` vs `<=`, three stages (Part 5.2). Drive a single-cycle pulse.\
**Observe:** in GTKWave, the pulse walking across q1/q2/q3 vs all three moving together. Then run `yosys -p "synth; stat"` on each: 3 flops vs 1.\
**Why:** you now have personal evidence for the rule, not an authority's assertion. Then reorder the blocking statements and watch the shift register reappear — that fragility is the actual argument.

##### Lab 2 — Create and then kill an accidental latch

**Build:** an `always @(*)` with an `if` and no `else`. Synthesise with Yosys and read the log and `stat` output for `$dlatch`.\
**Observe:** the latch in the cell count; the schematic from `show`; then add the default assignment and watch it become pure logic.\
**Why:** this is the most common RTL review failure in the industry. Seeing the `$dlatch` cell name once makes it permanently recognisable in a 2000-line synthesis log.

##### Lab 3 — Width truncation hunt

**Build:** the three overflow bugs from Part 2.3. Add `wire carry = (a+b) > 8'hFF;`.\
**Observe:** run `verilator --lint-only -Wall` — it reports WIDTH warnings with exact bit counts. Then simulate with a=200, b=100 and print both the truncated and extended results.\
**Why:** you will meet this bug in real code, usually in an address calculation, and the lint message is how you will find it.

##### Lab 4 — Build the 1101 detector and break it

**Build:** the FSM from Part 6, plus a testbench that feeds `1101101101`.\
**Observe:** count the detections. The overlapping-sequence answer for that input is 3. Now remove the overlap transition (`S1101 → S11` becomes `S1101 → IDLE`) and watch it drop to 2.\
**Why:** a bug that random stimulus is unlikely to flag but a 10-bit directed vector exposes immediately — the clearest demonstration of why directed tests and random tests are both required.

##### Lab 5 — Measure your own Fmax

**Build:** an 8-bit, then 16, 32, 64-bit ripple adder followed by a comparator, registered on both ends. Synthesise with Yosys to a real cell library, or run Vivado/Quartus in free mode and read the timing report.\
**Observe:** plot Fmax vs width. Then insert one pipeline register in the middle and re-measure.\
**Why:** Part 7's equations become your own measured numbers, and you learn to read a timing report — a skill no lecture can transfer.

##### Lab 6 — Watch metastability (in simulation)

**Build:** a counter in domain A, sampled bit-by-bit into domain B with no synchroniser, clocks at 100 MHz and 73.3 MHz. Add a second version using Gray code + 2-flop sync.\
**Observe:** log every sampled value in domain B and assert it differs from the previous by at most 1. The naive version fails within a few thousand cycles with impossible jumps; the Gray version never does.\
**Why:** CDC bugs are statistical. This lab makes a probabilistic failure deterministic enough to see — the only way to build intuition for it before a customer finds it.

##### Lab 7 — Full async FIFO under stress

**Build:** the Part 9 FIFO + the Part 10 testbench. Sweep the read/write clock ratio from 0.5× to 4× and the duty cycles from 10% to 100%.\
**Observe:** zero data errors in every case; log the maximum occupancy reached and compare it against the depth equation. Deliberately shrink AW by one and watch where it breaks.\
**Why:** this is the single most reused block in digital design, and the one most often copied without understanding. After this lab you own it.

##### Lab 8 — Formally prove the FIFO

**Build:** add the Part 10.3 properties; write a `.sby` file with `mode prove` and `depth 20`.\
**Observe:** a PASS. Then introduce an off-by-one in the full condition and watch the solver produce a *counterexample trace* — a VCD showing the exact shortest input sequence that breaks it.\
**Why:** seeing a tool hand you the minimal failing trace, rather than you hunting for it, changes your relationship with verification permanently.

##### Lab 9 — Verilator + C++ co-simulation

**Build:** wrap your ALU in a Verilator C++ harness; in the C++ testbench compute the expected result with native integer arithmetic as the reference model.\
**Observe:** ten million random vectors in a few seconds — 100× faster than an event-driven simulator. Compare runtime against the same test in Icarus.\
**Why:** this is how real teams run overnight regressions, and how reference models are written in practice (in C, against the spec, by a different person).

##### Lab 10 — Blink, debounce, count (first board lab)

**Build:** on any cheap FPGA board (iCEBreaker/iCE40, Tang Nano, Arty, Basys3): clock divider → debounce → counter → seven-segment or LED display.\
**Observe:** remove the debouncer and press the button 10 times; read the counter. It will not say 10.\
**Why:** the physical world is noisy, and no amount of simulation tells you that. Also your first complete bitstream, which is a genuinely satisfying milestone.

##### Lab 11 — UART loopback to a real PC

**Build:** Part 12's receiver plus a transmitter; echo every received byte back, incremented by one. Connect with a USB-serial adapter and a terminal.\
**Observe:** type 'A', receive 'B'. Then set the PC to the wrong baud rate and watch the framing errors; compute the ε from Part 12.1 and check whether your observed failure threshold matches the 5.3% prediction.\
**Why:** your hardware now talks to the outside world, and you have validated an equation against reality.

##### Lab 12 — A small RISC-V core, or an accelerator

**Build:** choose one: (a) an RV32I subset core — fetch, decode, 32×32 register file, ALU, branch, load/store — running a hand-assembled program; or (b) the Part 12 systolic array with a small matrix multiply.\
**Observe:** for (a), use the official riscv-tests or a compliance subset as your testbench. For (b), compare against a NumPy reference and count cycles per MAC.\
**Why:** this is the portfolio project. It forces every skill in this guide to interact at once — FSMs, memory inference, pipelining, hazards, verification — and it is what a hiring manager will actually ask you about.

Hardware worth buying, if you want a board

**Fully open toolchain (yosys + nextpnr, no vendor software at all):** iCEBreaker or Icestick (Lattice iCE40), ULX3S or ColorLight boards (ECP5 — bigger, enough for a RISC-V SoC), Tang Nano series (Gowin, very cheap). **Vendor toolchain, more resources and documentation:** Arty A7 or Basys 3 (Xilinx Artix-7, free Vivado webpack), Terasic DE10-Lite (Intel MAX10). **Free silicon:** TinyTapeout lets you submit a small design on a shared open-source 130 nm shuttle for a few hundred dollars — real fabricated silicon of your own RTL, which is an extraordinary thing to be able to say in an interview.

Part 14

## Problem Sets, With Complete Solutions

Forty-five problems, graded. Attempt before opening. The solutions explain the reasoning, not just the answer — including, where it matters, why the obvious approach is wrong.

### Set A — Reading hardware out of code warm-up

Problem A1warm-upflip-flop counting

How many flip-flops does this infer, and what does it do?

```verilog
reg [7:0] a; reg [3:0] b; reg c;
always @(posedge clk) begin
    a <= a + 1'b1;
    b <= a[3:0];
end
always @(*) c = ^a;
```

Solution

**12 flip-flops.** 8 for `a` + 4 for `b`. `c` is assigned in a level-sensitive block and is fully assigned on all paths, so it is pure combinational logic — an XOR-reduction tree computing the parity of `a`, zero flops.

Also present: one 8-bit incrementer (not a general adder — the tool specialises `+1`), and a 7-gate XOR tree of depth 3.

**The trap:** people count `c` as a flop because it is declared `reg`. The declaration is irrelevant; the sensitivity list decides.

Problem A2warm-uplatch detection

Which of these four blocks infers a latch? For each one, say why or why not.

```verilog
// (a)
always @(*) begin if (s) y = a; end
// (b)
always @(posedge clk) begin if (s) y = a; end
// (c)
always @(*) begin y = 1'b0; if (s) y = a; end
// (d)
always @(*) begin
    case (s)
      2'b00: y = a;  2'b01: y = b;
      2'b10: y = c;  2'b11: y = d;
    endcase
end
```

Solution

**(a) Latch.** Level-sensitive, and `y` is unassigned when `s=0` → must hold → D-latch gated by `s`.

**(b) Flip-flop, not a latch.** Edge-sensitive, so "hold when s=0" is a flop with a clock enable. Correct and intentional hardware. (The blocking assignment is poor style but does not change the inferred cell here.)

**(c) Pure combinational.** The default assignment covers the `s=0` path. This is a 2:1 mux with one input tied to 0 — i.e. an AND gate.

**(d) Pure combinational.** All four values of a 2-bit selector are enumerated, so the case is genuinely full and the tool can prove it. A 4:1 mux. *But*: add a fifth state to `s` by widening it and this silently becomes a latch — which is why a `default` is still best practice even in a provably full case.

Problem A3warm-upexpression width

Give the exact value of `y` in each case.

```verilog
reg [3:0] a = 4'd12, b = 4'd7;
reg [7:0] y;
// (a) y = a + b;
// (b) y = {a} + {b};
// (c) y = (a + b) >> 1;
// (d) y = {1'b0, a} + {1'b0, b};
// (e) y = a * b;
// (f) if (a - 4'd13 < 0) y = 8'hFF; else y = 8'h00;
```

Solution

**(a) y = 19** (`8'd19`). The LHS is 8 bits, so both operands are extended to 8 bits before the add; no truncation. 12+7 = 19.

**(b) y = 19.** A concatenation's operands are self-determined, but `{a}` is still a 4-bit value and the *addition's* context is the 8-bit LHS. Same result. (If the concatenation itself contained the add — `y = {a+b}` — it would be computed in 4 bits and give 3.)

**(c) y = 9.** The add is in the 8-bit context of the LHS → 19, then shifted right by 1 → 9. Had the sum been computed in 4 bits it would be 3 >> 1 = 1. This difference is a real bug generator in fixed-point DSP code.

**(d) y = 19.** Explicit extension; always the clearest way to write it.

**(e) y = 84.** 12×7 = 84, which fits in 8 bits. Note that a 4×4 multiply needs 8 bits in general: `width(a*b) = width(a) + width(b)`.

**(f) y = 8'h00.** The subtraction is unsigned 4-bit: 12 − 13 = −1 → wraps to `4'd15`. And 15 \< 0 is false. The condition can *never* be true, because an unsigned quantity is never negative — a synthesiser will optimise the whole comparison to constant 0 and the `8'hFF` branch is dead code.

Problem A4warm-upidiom reading

Describe in one sentence each what these compute, and the gate cost.

```verilog
wire w = ~|x;
wire v = (x & (x-1)) == 0;
wire [7:0] u = x ^ (x >> 1);
wire [7:0] t = x & (~x + 1);
wire s = ^(x ^ y);
```

Solution

- `w`: **NOR-reduce** — true iff `x` is zero. One gate tree of depth ⌈log28⌉ = 3.
- `v`: true iff `x` has **at most one bit set** (zero or a power of two). One decrementer + AND + zero-compare; useful as a one-hot validity check.
- `u`: **binary-to-Gray conversion**. Pure wiring plus 7 XOR gates, depth 1. (Part 9.)
- `t`: **isolates the lowest set bit**. `~x+1` is two's-complement negation; ANDing with the original leaves exactly one bit. The basis of a cheap priority encoder.
- `s`: true iff `x` and `y` differ in an **odd number** of bit positions — i.e. the parity of their Hamming distance. One XOR layer plus an XOR tree.

Problem A5warm-upsim semantics

What does this print, and why is that surprising?

```verilog
reg a = 0, b = 0;
initial begin
    #10;
    a <= 1;
    b = 1;
    $display("A: a=%b b=%b", a, b);
    #0 $display("B: a=%b b=%b", a, b);
end
```

Solution

`A: a=0 b=1` then `B: a=1 b=1`.

At t=10: `b = 1` is a blocking assignment, so it takes effect immediately in the Active region. `a <= 1` schedules an NBA-region update. The first `$display` also executes in the Active region, *before* the NBA region runs — so it sees the old `a`. After `#0` the scheduler has drained the NBA region, so the second display sees the new value.

**Practical consequence:** use `$strobe` instead of `$display` when printing values updated by non-blocking assignment; `$strobe` executes in the Monitor region after all updates have settled. More than one engineer has "debugged" a non-existent bug for a day because `$display` showed them pre-update values.

### Set B — Writing correct RTL core

Problem B1coreedge detection

Design a module that outputs a single-cycle pulse on the rising edge of an input that is already synchronous to `clk`. Then extend it to detect both edges. State the latency.

Solution

```verilog
module edge_detect (input wire clk, rst_n, sig,
                    output wire rise, fall, both);
    reg sig_d;
    always @(posedge clk or negedge rst_n)
        if (!rst_n) sig_d <= 1'b0;
        else        sig_d <= sig;

    assign rise = sig & ~sig_d;      // high now, low last cycle
    assign fall = ~sig & sig_d;
    assign both = sig ^ sig_d;
endmodule
```

**Latency: zero extra cycles** — the pulse is asserted in the same cycle the edge is visible, because the comparison is combinational against the delayed copy. Cost: one flip-flop and two gates.

**If the output must be registered** (safer at module boundaries), add one more flop and accept one cycle of latency. **If the input is asynchronous**, you must put a 2-flop synchroniser in front — and note that this detector will then miss pulses shorter than one clock period. For that case you need a toggle-synchroniser or a capture latch in the source domain.

Problem B2coreclock division

Produce a 50% duty-cycle clock-enable at exactly 1/3 of the input clock rate. Then explain why you should *not* generate an actual divided clock signal in RTL.

Solution

```verilog
// A divide-by-3 ENABLE (correct approach)
module div3_en (input wire clk, rst_n, output reg en);
    reg [1:0] cnt;
    always @(posedge clk or negedge rst_n)
        if (!rst_n) begin cnt <= 2'd0; en <= 1'b0; end
        else begin
            cnt <= (cnt == 2'd2) ? 2'd0 : cnt + 2'd1;
            en  <= (cnt == 2'd1);          // one cycle in every three
        end
endmodule
```

**A true 50% duty divide-by-3 clock** requires both edges: run one counter on `posedge` and one on `negedge` and OR the results, which gives a waveform with transitions at half-cycle boundaries. It works, and you should still not do it.

**Why generating clocks in RTL is wrong:**

- The divided clock comes out of a flip-flop's Q pin and then travels through general-purpose routing, not the dedicated low-skew clock network — so it arrives at different flops at wildly different times. Skew eats your timing budget.
- It creates a new clock domain that the timing tool must either analyse (needing `create_generated_clock` constraints you probably won't write) or ignore (silent failure).
- Any glitch on the enable logic becomes a *clock pulse*, which can corrupt state unrecoverably.

**Correct alternatives:** (1) a clock enable, as above — the whole design stays in one clock domain, which is the best answer 90% of the time; (2) a PLL/MMCM primitive for a genuinely different frequency; (3) a vendor clock-gating cell (`BUFGCE`, or an ICG cell in ASIC) if you must actually stop the clock for power.

Problem B3corepriority encoder

Write a parameterised priority encoder: given an `N`-bit request vector, output the index of the lowest set bit and a valid flag. Give two implementations and compare their logic depth.

Solution

```verilog
// Implementation 1: linear scan — simple, O(N) depth
module prio_enc_lin #(parameter N = 8) (
    input  wire [N-1:0]          req,
    output reg  [$clog2(N)-1:0]  idx,
    output wire                  valid);
    integer i;
    always @(*) begin
        idx = {$clog2(N){1'b0}};
        for (i = N-1; i >= 0; i = i - 1)      // descending: lowest index wins
            if (req[i]) idx = i[$clog2(N)-1:0];
    end
    assign valid = |req;
endmodule

// Implementation 2: isolate-lowest-bit + one-hot to binary — O(log N) depth
module prio_enc_fast #(parameter N = 8) (
    input  wire [N-1:0]          req,
    output wire [$clog2(N)-1:0]  idx,
    output wire                  valid);
    wire [N-1:0] lowest = req & (~req + 1'b1);   // one-hot: only the lowest set bit
    genvar b, k;
    wire [$clog2(N)-1:0] enc [0:N-1];
    generate for (b = 0; b < N; b = b + 1)
        assign enc[b] = lowest[b] ? b[$clog2(N)-1:0] : {$clog2(N){1'b0}};
    endgenerate
    // OR-reduce across all slices: since 'lowest' is one-hot, exactly one is nonzero
    integer j; reg [$clog2(N)-1:0] acc;
    always @(*) begin acc = 0; for (j=0;j<N;j=j+1) acc = acc | enc[j]; end
    assign idx = acc;
    assign valid = |req;
endmodule
```

**Depth comparison.** Implementation 1 unrolls into a chain of N muxes: depth O(N). Implementation 2 costs one decrementer (which is itself a carry chain, O(N) in the worst case but mapped to dedicated carry logic on FPGA, so very fast) plus an OR-reduce tree of depth O(log N).

**For large N** the genuinely logarithmic answer is a **tree of 2-input priority encoders**: each node takes two child results and selects the left one if its valid is set. That gives O(log N) depth with O(N) area and no carry chain at all — the standard structure in cache and arbiter design.

Problem B4corearbitration

Design a 4-requester **round-robin** arbiter: exactly one grant per cycle when any request is active, and no requester may be starved. Explain the rotation trick.

Solution

```verilog
module rr_arbiter (
    input  wire       clk, rst_n,
    input  wire [3:0] req,
    output reg  [3:0] grant);

    reg [1:0] last;                   // who was served most recently

    // Rotate requests so that the one AFTER 'last' sits in bit 0, apply a
    // simple fixed-priority encoder, then rotate the grant back. This is the
    // standard trick: fairness becomes a barrel rotation plus fixed priority.
    wire [3:0] rot_req  = (req >> (last + 1'b1)) | (req << (4 - (last + 1'b1)));
    wire [3:0] rot_gnt  = rot_req & (~rot_req + 4'b1);         // lowest set bit
    wire [3:0] next_gnt = (rot_gnt << (last + 1'b1)) | (rot_gnt >> (4 - (last + 1'b1)));

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin grant <= 4'b0; last <= 2'd3; end
        else begin
            grant <= next_gnt;
            if (|next_gnt) begin                  // remember who we served
                case (next_gnt)
                    4'b0001: last <= 2'd0;
                    4'b0010: last <= 2'd1;
                    4'b0100: last <= 2'd2;
                    4'b1000: last <= 2'd3;
                    default: last <= last;
                endcase
            end
        end
    end
endmodule
```

**Why it is starvation-free:** after requester *k* is granted, the rotation makes *k* the *lowest*-priority requester. So any other active requester is served before *k* is served again, bounding the worst-case wait at N−1 grants.

**Properties worth asserting** (and these are exactly what a formal tool can prove in seconds):

```verilog
assert property (@(posedge clk) $onehot0(grant));              // never two grants
assert property (@(posedge clk) (grant & ~$past(req)) == 0);   // never grant a non-requester
assert property (@(posedge clk) |req |=> |grant);              // no idle cycles wasted
assert property (@(posedge clk) req[0] |-> ##[1:4] grant[0]);  // bounded wait: no starvation
```

That last property is the one that distinguishes round-robin from fixed priority, and it is essentially impossible to verify convincingly by simulation alone — a perfect example of where formal earns its keep.

Problem B5coresynchronous FIFO

Write a synchronous (single-clock) FIFO with `full`/`empty` flags and a `count` output. Explain the three standard ways to distinguish full from empty and which you chose.

Solution

```verilog
module sync_fifo #(parameter DW = 8, AW = 4) (
    input  wire          clk, rst_n,
    input  wire          push, pop,
    input  wire [DW-1:0] din,
    output wire [DW-1:0] dout,
    output wire          full, empty,
    output reg  [AW:0]   count);                 // AW+1 bits: 0 .. 2**AW inclusive

    reg [DW-1:0] mem [0:(1<<AW)-1];
    reg [AW-1:0] wptr, rptr;

    assign full  = (count == (1<<AW));
    assign empty = (count == 0);
    assign dout  = mem[rptr];                    // async read → FWFT, LUTRAM

    wire do_push = push && !full;
    wire do_pop  = pop  && !empty;

    always @(posedge clk) if (do_push) mem[wptr] <= din;

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin wptr <= 0; rptr <= 0; count <= 0; end
        else begin
            if (do_push) wptr <= wptr + 1'b1;
            if (do_pop)  rptr <= rptr + 1'b1;
            // One adder, three cases — simultaneous push and pop leaves count alone
            case ({do_push, do_pop})
                2'b10: count <= count + 1'b1;
                2'b01: count <= count - 1'b1;
                default: count <= count;
            endcase
        end
    end
endmodule
```

**The three ways to distinguish full from empty** (both conditions give `wptr == rptr`, so you need extra information):

1. **A separate count register** — used above. Costs an extra AW+1-bit counter and adder, but gives you the occupancy for free, which you almost always want (almost-full/almost-empty thresholds for flow control).
2. **An extra MSB on each pointer** (AW+1-bit pointers): empty when pointers are fully equal, full when the lower bits match and the MSBs differ. No extra adder; this is what the async FIFO must use, because you cannot share a count register across clock domains.
3. **Waste one entry** — define full as `wptr+1 == rptr`. Cheapest logic, but you lose 1/2AW of your memory and the usable depth is no longer a power of two, which confuses everyone downstream.

**Note the `do_push`/`do_pop` qualification.** Never let a push happen when full: it would overwrite unread data. Making that guard part of the signal, rather than scattering `if (!full)` through the code, means the invariant holds everywhere by construction.

Problem B6coreserialiser FSM

Build a module that accepts a byte with a `valid` strobe and shifts it out LSB-first over `N` cycles, asserting `busy` and refusing new input while busy. Then add a `ready` output so it forms a proper valid/ready handshake.

Solution

```verilog
module serialiser #(parameter W = 8) (
    input  wire         clk, rst_n,
    input  wire         in_valid,
    output wire         in_ready,       // handshake: accept only when ready
    input  wire [W-1:0] in_data,
    output reg          sout,
    output reg          busy);

    reg [W-1:0]            sh;
    reg [$clog2(W)-1:0]    cnt;

    assign in_ready = ~busy;            // combinational ready is fine for a sink

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            busy <= 1'b0; sout <= 1'b0; cnt <= 0; sh <= 0;
        end else if (!busy) begin
            if (in_valid && in_ready) begin        // the handshake fires
                sh   <= in_data >> 1;              // bit 0 goes out immediately
                sout <= in_data[0];
                cnt  <= W-1;
                busy <= 1'b1;
            end
        end else begin
            sout <= sh[0];
            sh   <= sh >> 1;
            cnt  <= cnt - 1'b1;
            if (cnt == 1) busy <= 1'b0;            // last bit is going out now
        end
    end
endmodule
```

**The handshake rule that makes this composable:** a transfer happens on any cycle where `valid && ready` are both high. The two critical protocol obligations are (1) once `valid` is asserted it must stay asserted, with stable data, until `ready` is seen — the producer may not withdraw an offer; and (2) `ready` must not depend combinationally on `valid` in a way that creates a loop between two modules. This is AXI-Stream, and following it means your block connects to anyone else's without a glue FSM.

**The classic bug here:** getting `cnt == 1` versus `cnt == 0` wrong, which either drops the last bit or inserts an extra one. Write the testbench that counts output bits per input byte before you trust it; an off-by-one in a serialiser is invisible on a waveform until you count manually.

### Set C — Architecture and timing hard

Problem C1hardtiming budget

A path runs flop → 16-bit multiplier (3.8 ns) → 16-bit adder (1.4 ns) → mux (0.3 ns) → flop. Routing adds 1.1 ns total. The flops have tcq = 0.35 ns, tsu = 0.22 ns, th = 0.15 ns; clock uncertainty is 0.25 ns. (a) What is Fmax? (b) The target is 250 MHz — how many pipeline stages do you need and where do you put them? (c) After pipelining, is there any hold risk?

Solution

**(a)** Arrival delay from launch to capture:

$$t\_{\\text{path}} = 0.35 + 3.8 + 1.4 + 0.3 + 1.1 = 6.95\\ \\text{ns}$$

$$T\_{\\min} = t\_{\\text{path}} + t\_{su} + t\_{\\text{unc}} = 6.95 + 0.22 + 0.25 = 7.42\\ \\text{ns} \\;\\Rightarrow\\; f\_{\\max} = \\frac{1}{7.42\\,\\text{ns}} \\approx 134.8\\ \\text{MHz}$$

**(b)** 250 MHz means T = 4.0 ns, so the logic budget per stage is

$$t\_{\\text{logic}}^{\\text{budget}} = 4.0 - 0.35 - 0.22 - 0.25 = 3.18\\ \\text{ns}$$

Total logic + routing to distribute is 3.8 + 1.4 + 0.3 + 1.1 = 6.6 ns, so you need at least ⌈6.6/3.18⌉ = **3 stages** — i.e. two new register layers. But you cannot cut *inside* the 3.8 ns multiplier unless you use a pipelined multiplier, and 3.8 ns alone already exceeds 3.18 ns. So the real answer is:

- Use a **2-stage pipelined multiplier** (on FPGA, enable the DSP48's internal pipeline registers — this is a tool option, not RTL work; it typically gives \~1.9 ns per half).
- Register between multiplier and adder.
- Keep adder + mux + routing together: 1.4 + 0.3 + \~0.6 = 2.3 ns \< 3.18 ns. ✓

Result: 4 stages total, worst stage ≈ 1.9 + 0.35 + 0.22 + 0.25 = 2.72 ns → 367 MHz, comfortably past target with margin for routing degradation after place-and-route. **Latency cost: 3 extra cycles.**

**(c) Hold check** on the shortest new path — register directly to register with no logic:

$$t\_{cq} + t\_{\\text{logic}}^{\\min} = 0.35 + 0 = 0.35\\ \\text{ns} \\;\\ge\\; t_h + t\_{\\text{skew}} = 0.15 + 0.25 = 0.40\\ \\text{ns}\\;?$$

**No — this fails by 0.05 ns.** A back-to-back register pair with pessimistic skew can violate hold. In practice the tool fixes it by inserting a buffer or taking a longer route; the point of doing the arithmetic is to know that hold is a real constraint that *gets worse* as you pipeline more aggressively, and that clock skew hurts you on both checks. On an FPGA, flops in the same slice share a clock net with near-zero skew, so this is usually a non-issue; in ASIC, this is exactly what CTS and hold-fixing buffer insertion exist for.

Problem C2hardMTBF sizing

An FPGA flop has τ = 150 ps and T0 = 0.8 ns. You sample a 20 MHz asynchronous signal with a 250 MHz clock. (a) With a 2-flop synchroniser, what is the MTBF? (b) Your reliability target is 1000 years. Is 2 flops enough? (c) What if the clock were 50 MHz?

Solution

**(a)** With a 2-flop synchroniser at 250 MHz (T = 4 ns), the first flop has one full clock period minus the second flop's setup time to resolve. Take tr ≈ 4.0 − 0.2 = 3.8 ns.

$$\\mathrm{MTBF} = \\frac{e^{t_r/\\tau}}{T_0 f\_{\\text{clk}} f\_{\\text{data}}} = \\frac{e^{3.8/0.15}}{0.8\\times10^{-9} \\cdot 250\\times10^{6} \\cdot 20\\times10^{6}}$$

$$e^{25.33} = 1.0\\times10^{11}, \\qquad \\text{denominator} = 0.8\\times10^{-9}\\cdot 5\\times10^{15} = 4.0\\times10^{6}$$

$$\\mathrm{MTBF} = \\frac{1.0\\times10^{11}}{4.0\\times10^{6}} = 2.5\\times10^{4}\\ \\text{s} \\approx \\mathbf{7\\ hours}$$

**(b) No — nowhere near.** 7 hours is catastrophic for a shipping product. Add a third flop, which gives tr ≈ 7.8 ns:

$$\\mathrm{MTBF} = \\frac{e^{52}}{4.0\\times10^{6}} = \\frac{3.8\\times10^{22}}{4.0\\times10^{6}} = 9.6\\times10^{15}\\ \\text{s} \\approx \\mathbf{3\\times10^{8}\\ years}$$

Comfortably past target. Note the brutality of the exponential: *one extra flip-flop* bought a factor of 4×1011.

**(c) At 50 MHz** (T = 20 ns), tr ≈ 19.8 ns with two flops:

$$\\mathrm{MTBF} = \\frac{e^{132}}{0.8\\times10^{-9}\\cdot 5\\times10^{7}\\cdot 2\\times10^{7}} = \\frac{2.1\\times10^{57}}{8\\times10^{5}} \\approx 2.6\\times10^{51}\\ \\text{s}$$

Which is absurd — far beyond the age of the universe. **This is why "two flops is enough" is folklore that happens to be true at moderate clock speeds and dangerously false at high ones.** The rule is not "two flops"; the rule is "compute the MTBF with your actual τ, clock rate and data rate, and document it." At multi-GHz clocks, three or four stages are standard, and the synchroniser becomes a block you request from the library team rather than write yourself.

Problem C3hardFIFO depth

A sensor writes 64-word bursts at 200 MHz, one word per clock. The consumer reads at 150 MHz but can only accept a word every third clock. Bursts arrive every 2 µs. (a) Is the system stable? (b) What FIFO depth is required? (c) What changes if bursts arrive every 1 µs?

Solution

**(a) Stability — compare average rates.**

$$R\_{\\text{write,avg}} = \\frac{64\\ \\text{words}}{2\\ \\mu s} = 32\\ \\text{Mword/s}, \\qquad R\_{\\text{read}} = \\frac{150\\ \\text{MHz}}{3} = 50\\ \\text{Mword/s}$$

50 > 32, so the system is **stable**: the reader drains faster than the long-run write average. A finite FIFO suffices.

**(b) Depth for the burst.** During a burst, writes arrive at 200 Mword/s while reads remove at 50 Mword/s. Burst duration is 64/200 MHz = 320 ns, during which the reader removes 320 ns × 50 Mword/s = 16 words.

$$\\text{Depth} \\ge 64\\left(1 - \\frac{50}{200}\\right) = 64 \\times 0.75 = 48\\ \\text{words}$$

Add margin for CDC synchroniser latency and the deliberately pessimistic full flag (≈ 2–4 words) and round up to a power of two: **64 words (AW = 6)**. Also confirm the drain completes before the next burst: 48 words at 50 Mword/s = 960 ns \< 2 µs. ✓

**(c) Bursts every 1 µs:** average write rate becomes 64 Mword/s, still under 50 Mword/s? **No — 64 > 50.** The system is now *unstable*: the FIFO grows without bound and **no depth is sufficient**. The fixes are architectural, not parametric: apply backpressure to the sensor, widen the read port so one transfer moves two words, raise the read clock, or accept lossy behaviour with an explicit overflow counter so the software knows data was dropped. Recognising "this is a rate problem, not a depth problem" is the whole point of the exercise — and it is a conversation that has saved many projects from shipping a 4096-deep FIFO that still overflows.

Problem C4hardCDC design

A 32-bit status register is updated in a 400 MHz domain and must be readable from a 50 MHz processor domain. The value changes arbitrarily (it is not a counter). Design the crossing. Then design the reverse: a 32-bit configuration register written by the slow domain and used by the fast one.

Solution

**Fast → slow (status): data-hold with a toggle handshake.** Gray coding is unavailable because the value is arbitrary, and a full FIFO is overkill for a status snapshot.

```verilog
module cdc_data_fast2slow (
    input  wire        fclk, frst_n, fvalid,   // 400 MHz
    input  wire [31:0] fdata,
    input  wire        sclk, srst_n,           // 50 MHz
    output reg  [31:0] sdata,
    output reg         supdate);

    // 1. Capture and HOLD the data in the source domain
    reg [31:0] hold;
    reg        tog;
    always @(posedge fclk or negedge frst_n)
        if (!frst_n) begin hold <= 0; tog <= 0; end
        else if (fvalid) begin
            hold <= fdata;
            tog  <= ~tog;          // ONE bit crosses, and it toggles per update
        end

    // 2. Synchronise only the toggle bit
    reg [2:0] tsync;
    always @(posedge sclk or negedge srst_n)
        if (!srst_n) tsync <= 0;
        else         tsync <= {tsync[1:0], tog};
    wire changed = tsync[2] ^ tsync[1];        // edge on the synchronised toggle

    // 3. When the toggle has changed, 'hold' has been stable for >= 2 slow
    //    cycles, so sampling the 32 bits directly is safe.
    always @(posedge sclk or negedge srst_n)
        if (!srst_n) begin sdata <= 0; supdate <= 0; end
        else begin
            supdate <= changed;
            if (changed) sdata <= hold;        // set_false_path on this bus
        end
endmodule
```

**Why this is safe:** the data bus itself is never synchronised — it is *guaranteed stable* by the protocol at the moment it is sampled, which is the general principle behind all multi-cycle-path (MCP) CDC schemes. Only one bit experiences metastability. You must add `set_false_path` (or better, `set_max_delay -datapath_only`) on the `hold → sdata` bus so STA does not try to time it, and you must apply `ASYNC_REG` to `tsync`.

**Important limitation:** if `fvalid` fires faster than the slow domain can consume (which at an 8:1 ratio it certainly can), intermediate values are *lost*. For a status register that is correct behaviour — you want the latest value. For a data stream it is data loss, and you need an async FIFO instead. **Say which one you are building, out loud, before writing code.**

**Slow → fast (configuration): much easier.** Any value written by the slow domain is stable for at least 8 fast clocks, so a 2-flop synchroniser per bit is actually safe here *provided* you accept that bits may update on different fast cycles — a 1–2 cycle skew within the bus. If the configuration must change atomically (e.g. a base address where a mixed old/new value would point somewhere invalid), add a `cfg_valid` toggle and load all 32 bits on the synchronised edge, exactly as above. **Atomicity, not metastability, is the real question for configuration registers** — and it is the one most often missed.

Problem C5hardretiming / critical path

This accumulator fails timing at 300 MHz. The comparison against `LIMIT` is on the critical path. Rewrite it to run faster *without* adding a pipeline stage or changing its cycle-accurate behaviour.

```verilog
always @(posedge clk)
    if (acc + din > LIMIT) begin acc <= LIMIT; sat <= 1'b1; end
    else                   begin acc <= acc + din; sat <= 1'b0; end
```

Solution

**Diagnosis.** The critical path is: adder (full carry propagation) → comparator (another full carry propagation, since `>` is a subtract) → mux → flop. Two serial carry chains. That is roughly twice the delay it needs to be.

**Fix 1 — reuse the adder's own carry-out instead of comparing.** If `LIMIT` is the maximum representable value (saturating arithmetic, the common case), the overflow information is already free:

```verilog
wire [W:0] sum = {1'b0, acc} + {1'b0, din};   // one extra bit
always @(posedge clk) begin
    acc <= sum[W] ? {W{1'b1}} : sum[W-1:0];   // carry-out IS the overflow flag
    sat <= sum[W];
end
```

One carry chain, one 1-bit-controlled mux. The comparator is gone entirely — delay roughly halves, and the logic gets *smaller*.

**Fix 2 — for an arbitrary LIMIT, compute the comparison from the subtraction's carry:**

```verilog
// acc + din > LIMIT  ⟺  (acc + din) - LIMIT - 1 does not borrow
wire [W:0] diff = {1'b0, acc} + {1'b0, din} - {1'b0, LIMIT};
wire over = ~diff[W];   // interpret the borrow bit
```

This still has one carry chain, because the synthesiser merges `a + b - c` into a 3-input carry-save reduction followed by a single carry-propagate add. Writing it as one expression lets the tool do that; writing it as two separate operations with an intermediate variable often prevents the merge.

**Fix 3 — speculate.** Compute both candidate results in parallel, and select with the comparison result one cycle later. This converts a serial dependency into parallel work plus a late mux select, and it is the standard trick in high-speed arithmetic (carry-select adders are exactly this idea applied recursively).

**The general lesson:** when two carry-propagating operations are in series, look for a way to extract the information you need from *one* of them. Comparison, overflow detection, saturation, zero-detect and sign-test are all nearly free by-products of an addition if you keep the extra bit. Reaching for a pipeline register first is the brute-force answer; restructuring the arithmetic is the expert answer, and it costs no latency.

Problem C6hardmemory architecture

You need a 4-port register file: 2 reads and 2 writes per cycle, 32 entries × 32 bits. The FPGA's block RAM has only 2 ports. Give three implementations and their costs.

Solution

**Option 1 — LUT-based registers (flip-flop array).** Declare `reg [31:0] rf [0:31];` and read it with async indexing. The synthesiser builds 1024 flip-flops plus four 32:1 multiplexers. Cost: \~1024 FF + \~2000 LUTs. Unlimited ports, zero read latency, large area. **Correct for small files**, and what most soft RISC-V cores do for 32×32.

**Option 2 — replication for reads, duplication of writes.** Keep *two* copies of the memory in block RAM. Each copy serves one read port; both copies receive both writes. Reads scale by replication; writes do not, because every copy must see every write and a 2-port BRAM has only one write port. So this handles **2 reads + 1 write**, not 2 writes. Cost: 2 BRAMs.

**Option 3 — multi-pumping (time-division multiplexing).** Run the memory at 2× the system clock. Each system cycle gives two memory cycles, so a 2-port BRAM delivers 4 accesses. Cost: 1 BRAM, a 2× PLL output, and a small scheduling FSM — plus the requirement that the memory close timing at double frequency, which is often the real constraint. This is the standard trick in DSP and video designs and it is remarkably underused.

**Option 4 — banking by address.** Split into 2 banks by address LSB; each bank is a 2-port BRAM. Two writes to *different* banks proceed in parallel; two writes to the *same* bank conflict and one must stall. Cost: 2 BRAMs + arbitration + a stall path. Works brilliantly when access patterns are known to be distributed (as in a vector processor with interleaved addressing), badly when they are adversarial.

**Option 5 — the XOR trick (true multi-write).** There is a known construction using a "live-value table" plus XOR-coded banks that provides genuine multi-write ports from single-write memories: store `data ^ (other banks)` so any port can reconstruct the current value. It costs roughly Pw×(Pw+Pr) memory blocks plus an LVT built from registers. Documented in the FPGA literature (Laforest & Steffan); worth knowing exists, rarely worth building.

**What to actually do:** for 32×32, Option 1. For 1024×32 with 2R2W, Option 3 if you can get the clock, else Option 4 with a stall. The engineering content of this question is recognising that "4-port memory" is not something you request — it is something you architect, and the right answer depends on the depth and the access pattern.

### Set D — Debugging real failures hard

Problem D1hardsim passes, hardware fails

Your design simulates perfectly and fails on the board. List the eight most likely causes, in the order you would check them.

Solution

1. **Timing not met, and you did not read the report.** Check WNS/TNS first, every time. A design with −2 ns slack can appear to work at room temperature and fail when the board warms up. Check that every clock is actually constrained — an unconstrained clock reports no violations because nothing was analysed.
2. **Missing reset, or reset released asynchronously.** Simulation starts registers at `x` and your testbench asserts reset cleanly; real hardware powers up in an arbitrary state and the reset release races the clock. Part 4.2.
3. **CDC without synchronisers.** Simulation has zero-delay, perfectly aligned clocks and no metastability model, so it *cannot* show you this class of bug. Lint for it.
4. **X-optimism.** An uninitialised register read as a definite 0 in simulation becomes a real 0 or 1 in silicon. Run simulation with randomised initial values (`+random_init` or equivalent), and run gate-level simulation where X propagates pessimistically.
5. **I/O constraints: wrong pin, wrong voltage standard, missing pull-up, wrong drive strength.** Simulation knows nothing about the pinout file.
6. **External device behaves differently from your model.** Your SPI slave model samples on the edge you assumed; the real chip samples on the other one. Scope the real pins.
7. **Clock or power integrity.** No PLL lock, wrong input frequency, insufficient decoupling, a brownout on configuration. Check the lock signal — expose it to an LED.
8. **Synthesis pragma or attribute changed behaviour.** `full_case`, `parallel_case`, an aggressive `dont_touch` removal, or a `&&`/`&` typo that the simulator tolerated. Run logic equivalence checking or at minimum gate-level simulation.

**The method, not the list:** make the failure observable before theorising. Bring out an internal signal to a pin or an LED, instantiate an on-chip logic analyser (Xilinx ILA, Intel Signal Tap, or an open-source equivalent), and *look*. Debugging hardware by reasoning alone is how a day becomes a fortnight.

Problem D2hardfind the bug

This counter is supposed to count 0→9 and wrap, with a `tick` output on each wrap. It occasionally outputs 10. Find all bugs.

```verilog
module bcd_counter (input clk, rst, en, output reg [3:0] cnt, output tick);
    always @(posedge clk) begin
        if (rst) cnt = 0;
        else if (en) begin
            cnt = cnt + 1;
            if (cnt == 10) cnt = 0;
        end
    end
    assign tick = (cnt == 9) & en;
endmodule
```

Solution

**Bug 1 — blocking assignment in a clocked block.** It happens to work here because the statements read and write in a deliberate sequence, but it makes the block order-dependent and prevents any other block from safely reading `cnt` in the same cycle. Use `<=`.

**Bug 2 — the wrap comparison reads the post-increment value.** With blocking assignment, `cnt == 10` tests the already-incremented value, which *is* what you want — but the moment someone converts to non-blocking (as they should), the comparison silently reads the *old* value and the counter goes to 10 and stays one count late forever. This is a latent bug waiting for a maintainer. Write the comparison against the pre-increment value explicitly.

**Bug 3 — `tick` is combinational and depends on `en`,** so it glitches whenever `en` glitches, and it is asserted during the *whole* cycle in which `cnt == 9` rather than at the wrap instant. If anything downstream uses it as a clock enable this is survivable; if anything uses it as a count, it may double-count.

**Bug 4 — no reset on a signal, missing `rst` in the sensitivity list for async use, and `rst` polarity is undeclared.** Minor but: `input clk` with no `wire` and no width is legacy style; be explicit.

**Bug 5 — illegal states are unreachable but unhandled.** If `cnt` is ever perturbed to 11–15, it counts up to 15 and wraps to 0 through 15 → 0, taking five extra cycles, instead of recovering immediately.

**Corrected version:**

```verilog
module bcd_counter (
    input  wire       clk, rst_n, en,
    output reg  [3:0] cnt,
    output reg        tick);              // registered output
    wire wrap = (cnt == 4'd9);            // test the CURRENT value
    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            cnt <= 4'd0; tick <= 1'b0;
        end else begin
            tick <= 1'b0;
            if (en) begin
                if (wrap || cnt > 4'd9) begin   // also self-heals illegal states
                    cnt  <= 4'd0;
                    tick <= 1'b1;               // one-cycle strobe at the wrap
                end else
                    cnt <= cnt + 4'd1;
            end
        end
    end
endmodule
```

Problem D3hardfind the bug

This handshake receiver drops roughly one transaction in a thousand. Why?

```verilog
// Producer domain: 100 MHz        Consumer domain: 25 MHz
// producer:
always @(posedge clk_fast) if (have_data) req <= 1'b1;
// consumer:
reg [1:0] rs;
always @(posedge clk_slow) rs <= {rs[0], req};
always @(posedge clk_slow) if (rs[1]) take_data <= 1'b1;
```

Solution

**The bug: there is no acknowledge, so `req` is never cleared, and no flow control exists at all.** But the specific "one in a thousand" symptom points at the classic failure: **a pulse shorter than the destination clock period is invisible to a 2-flop synchroniser.**

If `req` is asserted for only one 100 MHz cycle (10 ns) and the consumer samples every 40 ns, the pulse falls between consumer clock edges roughly 75% of the time — it is simply never seen. Even when `req` is held for several fast cycles, any pulse narrower than one slow period plus setup can be missed. A synchroniser does not *detect* events; it only makes a *level* safe to sample.

**Fix A — four-phase handshake** (robust, costs 4+ slow cycles per transfer):

```verilog
// Producer: assert req, hold it until ack is seen (synchronised back), then drop it.
// Consumer: on seeing req, take the data, assert ack, hold until req drops.
// Both req and ack cross through their own 2-flop synchronisers.
// Guarantee: req is held until acknowledged, so it CANNOT be missed.
```

**Fix B — toggle (pulse-to-level) synchroniser** when you need one transfer per event with no backpressure: the producer *toggles* a level on each event; the consumer detects an edge on the synchronised version. Every event becomes a permanent level change, so nothing is lost — *provided* events are spaced at least 2–3 destination clocks apart. Part C4 uses exactly this.

**Fix C — async FIFO.** If events can arrive back-to-back, you need storage, and this is the only correct answer.

**The general principle worth carrying away:** crossing clock domains, you may safely transfer a *level* (with a 2-flop synchroniser), a *monotonic counter* (with Gray code), or a *stream* (with a FIFO). You may never safely transfer a *pulse*. Convert the pulse to a level first.

Problem D4hardfind the bug

This block reads a RAM and adds 1. It works in simulation and returns stale data on the FPGA. Why?

```verilog
reg [7:0] mem [0:255];
always @(posedge clk) if (we) mem[addr] <= din;
assign dout = mem[addr] + 8'd1;        // combinational read
```

Solution

**The read is asynchronous, so this must map to distributed (LUT) RAM.** For a 256×8 memory that is 2048 bits of LUTRAM — expensive but legal. Two things then go wrong on real hardware:

**(1) If the tool maps it to block RAM anyway** (some tools will, inserting an output register to make the timing work), the read becomes *synchronous* and `dout` is one cycle late — exactly the "stale data" symptom. Your RTL simulation shows the asynchronous behaviour; the implemented hardware shows the registered behaviour. This is a **sim/synth mismatch created by memory inference**, and it is why you must check the synthesis report's RAM inference table (it says "Distributed RAM" or "Block RAM" and gives the latency).

**(2) Read-during-write.** When `we` and the same `addr` coincide, LUTRAM returns the old value, while block RAM in write-first mode returns the new one, and in some modes returns X. Your RTL's non-blocking write means simulation shows the *old* value. Whichever behaviour your algorithm needs must be stated and tested.

**The fix:** decide what you want and write the template that guarantees it.

```verilog
// Synchronous read, read-first, explicitly 1-cycle latency → block RAM
reg [7:0] rdata;
always @(posedge clk) begin
    if (we) mem[addr] <= din;
    rdata <= mem[addr];
end
assign dout = rdata + 8'd1;        // the +1 is now outside the memory path

// If you need the new value in the same cycle, add an explicit bypass:
wire same = we && (addr == addr_q);
assign dout = (same ? din_q : rdata) + 8'd1;
```

Note the second benefit: moving the `+1` outside the memory read means the adder is no longer in series with the RAM access, which usually buys you significant timing margin as well.

### Set E — Design from a specification interview / tapeout

Problem E1interviewsequential divider

Implement an unsigned 16-bit ÷ 8-bit divider producing a quotient and remainder. You may not use the `/` operator. State the cycle count and prove the invariant.

Solution

**Restoring (shift-subtract) division** — the hardware form of long division. The invariant is the key to getting it right:

Loop invariant

$$ N = Q\_{\\text{partial}} \\cdot D \\cdot 2^{k} + R\_{\\text{partial}} \\cdot 2^{k} + (\\text{remaining low bits of } N) $$

after processing the top W−k bits. At termination (k = 0) this reduces to $N = Q\\cdot D + R$ with $0 \\le R \< D$, which is the definition of integer division.

```verilog
module divider #(parameter NW = 16, DW = 8) (
    input  wire          clk, rst_n, start,
    input  wire [NW-1:0] num,
    input  wire [DW-1:0] den,
    output reg  [NW-1:0] quot,
    output reg  [DW-1:0] rem,
    output reg           done, div0);

    reg [NW-1:0]  n;            // numerator, shifted left each cycle
    reg [DW:0]    r;            // remainder accumulator, one extra bit
    reg [$clog2(NW+1)-1:0] cnt;
    reg busy;

    wire [DW:0] r_shift = {r[DW-1:0], n[NW-1]};      // bring down the next bit
    wire [DW:0] r_sub   = r_shift - {1'b0, den};
    wire        fits    = ~r_sub[DW];                // no borrow → den fits

    always @(posedge clk or negedge rst_n) begin
        if (!rst_n) begin
            busy <= 0; done <= 0; div0 <= 0; quot <= 0; rem <= 0; cnt <= 0;
        end else begin
            done <= 1'b0;
            if (!busy) begin
                if (start) begin
                    if (den == 0) begin
                        div0 <= 1'b1; done <= 1'b1;        // flag, don't hang
                        quot <= {NW{1'b1}}; rem <= 0;
                    end else begin
                        n <= num; r <= 0; quot <= 0;
                        cnt <= NW; busy <= 1'b1; div0 <= 1'b0;
                    end
                end
            end else begin
                r    <= fits ? r_sub : r_shift;           // restore if it didn't fit
                quot <= {quot[NW-2:0], fits};             // quotient bit = fits
                n    <= {n[NW-2:0], 1'b0};
                cnt  <= cnt - 1'b1;
                if (cnt == 1) begin
                    busy <= 1'b0; done <= 1'b1;
                    rem  <= fits ? r_sub[DW-1:0] : r_shift[DW-1:0];
                end
            end
        end
    end
endmodule
```

**Cycle count: NW + 1** (one per quotient bit, plus setup). Area: one DW+1-bit subtractor, \~NW + 2·DW flops. Critical path: one subtractor — short, so this closes timing easily at high frequency.

**What the interviewer is checking:** (1) did you handle divide-by-zero without hanging or producing X; (2) did you get the extra bit on the remainder register (without it, the subtraction's borrow is lost); (3) can you state the throughput/latency trade-off — a radix-4 SRT divider produces 2 bits per cycle at roughly double the area, and Newton–Raphson converges quadratically using multipliers, which is how floating-point dividers work. Mentioning that hierarchy unprompted is the difference between a pass and a strong pass.

Problem E2interviewCRC

Implement CRC-16-CCITT (polynomial 0x1021) in two forms: serial (1 bit/cycle) and parallel (8 bits/cycle). Explain how the parallel version is derived.

Solution

**Serial form** — a linear feedback shift register. The polynomial bits say where to XOR the feedback in:

```verilog
module crc16_serial (input wire clk, rst_n, en, din, output reg [15:0] crc);
    wire fb = crc[15] ^ din;                 // feedback bit
    always @(posedge clk or negedge rst_n)
        if (!rst_n) crc <= 16'hFFFF;         // CCITT init value
        else if (en) crc <= {crc[14:0], 1'b0} ^ (fb ? 16'h1021 : 16'h0000);
endmodule
```

**Parallel form.** The derivation is the interesting part, and it generalises to any width. A CRC is a *linear* function over GF(2): every output bit is an XOR of some subset of the input bits and the previous state bits. So:

1. Treat the serial step as a matrix multiply over GF(2): $s\_{k+1} = A s_k + B d_k$.
2. Eight serial steps compose to $s\_{k+8} = A^8 s_k + \[A^7B \\;|\\; A^6B \\;|\\; \\dots \\;|\\; B\]\\, d\_{k..k+7}$.
3. Compute $A^8$ once, offline. Each row of the resulting matrix is one output bit's XOR list.

You do not do this by hand — you write a 20-line script that simulates 8 serial steps symbolically and prints the Verilog. That script is a better interview answer than any hand-expanded equation:

```python
# generate_crc.py — emits the parallel CRC equations
W, POLY, STEP = 16, 0x1021, 8
# Each state bit is a set of symbols: 's0'..'s15' for state, 'd0'..'d7' for data
state = [{f"s{i}"} for i in range(W)]
for k in range(STEP):
    fb = state[W-1] ^ {f"d{k}"}                     # XOR in GF(2) = symmetric diff
    new = [set()] + state[0:W-1]                    # shift left
    state = [ (new[i] ^ fb) if (POLY >> i) & 1 else new[i] for i in range(W) ]
for i in range(W):
    print(f"assign nxt[{i}] = " + " ^ ".join(sorted(state[i])) + ";")
```

```verilog
// The emitted result is a single layer of XOR trees — ONE cycle for 8 bits:
module crc16_par8 (input wire clk, rst_n, en, input wire [7:0] d,
                   output reg [15:0] crc);
    wire [15:0] nxt;
    // ... generated assigns here (each ~6-10 term XOR, depth 3-4) ...
    always @(posedge clk or negedge rst_n)
        if (!rst_n) crc <= 16'hFFFF; else if (en) crc <= nxt;
endmodule
```

**Why this matters in practice:** at 10 Gb/s Ethernet you need 64 bits of CRC-32 per cycle. The serial form would need a 10 GHz clock; the parallel form is one XOR tree of depth \~6 running at 156 MHz on a 64-bit bus. Every high-speed interface in existence uses generated parallel CRC/scrambler logic, and the generator script is a standard piece of a digital designer's toolkit. **The meta-lesson — generate repetitive structural RTL with a script rather than typing it — applies far beyond CRC.**

Problem E3interviewbarrel shifter

Design a 32-bit barrel shifter supporting left/right, logical/arithmetic, and rotate, with a 5-bit shift amount. Minimise logic depth and justify the structure.

Solution

**Structure: a 5-stage logarithmic network.** Stage *i* shifts by $2^i$ or not, controlled by bit *i* of the shift amount. Total depth is 5 muxes, versus 32 for a naive linear shifter — and the mux count is 32×5 = 160 rather than 32×32 = 1024.

```verilog
module barrel32 (
    input  wire [31:0] din,
    input  wire [4:0]  amt,
    input  wire        left,       // 1 = left, 0 = right
    input  wire        arith,      // 1 = sign-extend on right shift
    input  wire        rot,        // 1 = rotate (overrides arith)
    output wire [31:0] dout);

    // Trick 1: handle left shifts by REVERSING in, shifting right, reversing out.
    // One shifter instead of two — halves the area.
    function [31:0] rev (input [31:0] x);
        integer i; begin for (i=0;i<32;i=i+1) rev[i] = x[31-i]; end
    endfunction

    wire [31:0] pre  = left ? rev(din) : din;
    wire        sign = arith & ~rot & din[31];

    // Trick 2: the fill bits are selected per stage, so rotate and shift share
    // the same datapath; only the source of the incoming bits differs.
    wire [31:0] s0 = amt[0] ? {rot ? pre[0]    : sign,        pre[31:1]}  : pre;
    wire [31:0] s1 = amt[1] ? {rot ? s0[1:0]   : {2{sign}},   s0[31:2]}   : s0;
    wire [31:0] s2 = amt[2] ? {rot ? s1[3:0]   : {4{sign}},   s1[31:4]}   : s1;
    wire [31:0] s3 = amt[3] ? {rot ? s2[7:0]   : {8{sign}},   s2[31:8]}   : s2;
    wire [31:0] s4 = amt[4] ? {rot ? s3[15:0]  : {16{sign}},  s3[31:16]}  : s3;

    assign dout = left ? rev(s4) : s4;
endmodule
```

Cost comparison

$$ \\text{linear:}\\quad D = O(N),\\; A = O(N^2) \\qquad\\text{vs}\\qquad \\text{logarithmic:}\\quad D = O(\\log N),\\; A = O(N\\log N) $$

For N = 32: depth 5 vs 32, area 160 vs 1024 mux bits. For N = 64 the gap widens to 6 vs 64 and 384 vs 4096. There is no trade-off here — the log structure wins on both axes, which is why it is universal.

**The two tricks are what distinguish a strong answer:** reversing the input to reuse one shift network for both directions, and unifying rotate with shift by changing only the fill source. Both reduce area by roughly half, and both are standard in real ALU design. Bonus credit for noting that `rev()` is pure wiring and costs nothing at all.

Problem E4interviewAXI4-Lite slave

Write a minimal AXI4-Lite slave exposing four 32-bit registers. Name the protocol rules you must not violate.

Solution

```verilog
module axil_regs (
    input  wire        aclk, aresetn,
    // write address / data / response
    input  wire [3:0]  awaddr,  input wire awvalid, output reg awready,
    input  wire [31:0] wdata,   input wire [3:0] wstrb,
    input  wire        wvalid,  output reg wready,
    output reg [1:0]   bresp,   output reg bvalid, input wire bready,
    // read address / data
    input  wire [3:0]  araddr,  input wire arvalid, output reg arready,
    output reg [31:0]  rdata,   output reg [1:0] rresp,
    output reg         rvalid,  input wire rready,
    // the actual registers
    output reg [31:0]  reg0, reg1, reg2, reg3);

    localparam OKAY = 2'b00, SLVERR = 2'b10;
    reg [3:0] awaddr_q;

    // ---------------- WRITE channel ----------------
    always @(posedge aclk) begin
        if (!aresetn) begin
            awready <= 0; wready <= 0; bvalid <= 0; bresp <= OKAY;
            reg0 <= 0; reg1 <= 0; reg2 <= 0; reg3 <= 0;
        end else begin
            // accept an address
            if (awvalid && !awready && !bvalid) begin
                awready <= 1'b1; awaddr_q <= awaddr;
            end else awready <= 1'b0;

            // accept data (AXI-Lite allows AW and W in any order)
            if (wvalid && !wready && !bvalid) wready <= 1'b1;
            else                               wready <= 1'b0;

            // commit when both have been accepted
            if (wready && wvalid) begin
                case (awaddr_q[3:2])
                    2'd0: reg0 <= apply(reg0, wdata, wstrb);
                    2'd1: reg1 <= apply(reg1, wdata, wstrb);
                    2'd2: reg2 <= apply(reg2, wdata, wstrb);
                    2'd3: reg3 <= apply(reg3, wdata, wstrb);
                endcase
                bvalid <= 1'b1; bresp <= OKAY;
            end
            if (bvalid && bready) bvalid <= 1'b0;      // response consumed
        end
    end

    function [31:0] apply (input [31:0] old, input [31:0] nw, input [3:0] st);
        integer b; begin
            apply = old;
            for (b = 0; b < 4; b = b + 1)
                if (st[b]) apply[b*8 +: 8] = nw[b*8 +: 8];   // byte strobes matter
        end
    endfunction

    // ---------------- READ channel ----------------
    always @(posedge aclk) begin
        if (!aresetn) begin arready <= 0; rvalid <= 0; rdata <= 0; rresp <= OKAY; end
        else begin
            if (arvalid && !arready && !rvalid) begin
                arready <= 1'b1;
                case (araddr[3:2])
                    2'd0: rdata <= reg0;  2'd1: rdata <= reg1;
                    2'd2: rdata <= reg2;  2'd3: rdata <= reg3;
                endcase
                rresp  <= OKAY;
                rvalid <= 1'b1;
            end else arready <= 1'b0;
            if (rvalid && rready) rvalid <= 1'b0;
        end
    end
endmodule
```

**The protocol rules you must not violate** (each one has caused a real bus hang):

1. **Never wait for `ready` before asserting `valid`.** A master that waits for the slave and a slave that waits for the master deadlock. `valid` must not depend on `ready`.
2. **Once `valid` is high it must stay high with stable payload until `ready` is seen.** No withdrawing an offer.
3. **Every write must produce exactly one `bvalid` response**, and every read exactly one `rvalid`. A missing response hangs the master forever; a duplicate corrupts the next transaction.
4. **Honour `wstrb`.** A 1-byte write to a 32-bit register must not clobber the other three bytes. Software *will* do byte writes.
5. **Respond with `SLVERR` for unmapped addresses** rather than silently aliasing — otherwise a driver bug becomes an unexplained data corruption.
6. **Reset: all `valid`/`ready` signals must be low while `aresetn` is asserted**, and no transaction may be in flight across a reset.

And then: do not trust your own implementation. Use a **verification IP / protocol checker** (ARM supplies assertions; open-source AXI checkers exist) rather than a hand-written testbench. Bus protocol bugs are the archetypal case where someone else has already written better checks than you will.

Problem E5tapeoutpipeline hazards

A classic 5-stage pipeline (IF, ID, EX, MEM, WB) executes `ADD x1,x2,x3` then immediately `SUB x4,x1,x5`. Identify the hazard, give three solutions with their costs, and write the forwarding logic.

Solution

**The hazard: RAW (read-after-write) data hazard.** `SUB` reads `x1` in its ID stage during cycle 3, but `ADD` does not write `x1` until its WB stage in cycle 5. Without intervention, `SUB` reads a stale value.

| Solution | Cost | Performance |
| --- | --- | --- |
| **Software (compiler NOPs)** | Zero hardware | 2 wasted slots per dependency — unacceptable in modern code density |
| **Stall (interlock)** | Hazard detection + pipeline freeze logic | 2 bubbles per dependency; simple and always correct |
| **Forwarding (bypass)** | Muxes at the EX inputs + comparators | **Zero bubbles** for ALU→ALU. One unavoidable bubble for load→use |

```verilog
// Forwarding unit: choose each ALU operand's source by checking later stages.
// Priority matters: the MOST RECENT writer must win.
localparam [1:0] FWD_REG = 2'b00,   // normal: from the register file
                 FWD_MEM = 2'b01,   // from the EX/MEM pipeline register
                 FWD_WB  = 2'b10;   // from the MEM/WB pipeline register

always @(*) begin
    // operand A
    if (exmem_regwrite && (exmem_rd != 0) && (exmem_rd == idex_rs1))
        fwd_a = FWD_MEM;                         // newest result wins
    else if (memwb_regwrite && (memwb_rd != 0) && (memwb_rd == idex_rs1))
        fwd_a = FWD_WB;
    else
        fwd_a = FWD_REG;

    // operand B — identical structure on rs2
    if (exmem_regwrite && (exmem_rd != 0) && (exmem_rd == idex_rs2))
        fwd_b = FWD_MEM;
    else if (memwb_regwrite && (memwb_rd != 0) && (memwb_rd == idex_rs2))
        fwd_b = FWD_WB;
    else
        fwd_b = FWD_REG;
end

// Load-use hazard CANNOT be forwarded away: the data does not exist until
// the end of MEM. Detect it and stall exactly one cycle.
wire load_use_stall = idex_memread &&
                      ((idex_rd == ifid_rs1) || (idex_rd == ifid_rs2)) &&
                      (idex_rd != 5'd0);
```

**The three details that separate a correct implementation from a nearly-correct one:**

1. **Priority order.** If both EX/MEM and MEM/WB write the same register, the EX/MEM value is newer and must win. Reversing the `if` order gives you a bug that appears only on back-to-back dependent triples.
2. **The `rd != 0` check.** Register x0 is hardwired to zero in RISC-V; forwarding a write to x0 would break that invariant.
3. **Load-use is structurally unforwardable.** One bubble is mandatory (unless you add a load-to-EX bypass at a half-cycle, which real high-performance cores do with time-borrowing). Claiming forwarding eliminates all hazards is the standard wrong answer.

Also mention **control hazards** (branches) unprompted: resolved by flushing 1–3 stages, predicting, or delay slots — and that branch misprediction cost is what drives pipeline depth decisions, tying straight back to Part 8's diminishing-returns curve.

Problem E6interviewLFSR

Design a maximal-length 8-bit LFSR. Why can it never reach one particular state, how long is its period, and give three real uses.

Solution

```verilog
module lfsr8 (input wire clk, rst_n, en, output reg [7:0] q);
    // x^8 + x^6 + x^5 + x^4 + 1  → taps at bits 7,5,4,3 (0-indexed)
    wire fb = q[7] ^ q[5] ^ q[4] ^ q[3];
    always @(posedge clk or negedge rst_n)
        if (!rst_n)  q <= 8'hFF;              // any NON-ZERO seed
        else if (en) q <= {q[6:0], fb};
endmodule
```

**Why all-zeros is unreachable, and why it is fatal:** the feedback is a pure XOR of state bits. XOR of all zeros is zero, so the all-zero state maps to itself — it is an absorbing state. A maximal-length LFSR therefore cycles through all $2^n - 1$ non-zero states and never visits zero. **Period = 255** for n = 8, given a primitive polynomial. (If you need all $2^n$ states, add a "de Bruijn" correction: force the feedback high when the low n−1 bits are all zero.)

**Three real uses:**

1. **Pseudo-random test stimulus (BIST).** Built-in self-test uses an LFSR as the pattern generator and another as the signature compressor (MISR), so a chip can test itself at speed with almost no area cost. This is in essentially every manufactured ASIC.
2. **Scrambling on serial links.** PCIe, Ethernet (64b/66b), USB 3.0 and SATA XOR the data with an LFSR sequence to guarantee transition density (so the receiver's CDR can recover a clock) and to spread the spectrum (so EMI does not spike at the data rate).
3. **Cheap counters and CRC.** An LFSR is a *free-running counter with no carry chain* — depth 1 regardless of width — so it is far faster than a binary counter when you only need "255 distinct cycles," not an ordered count. And a CRC is literally an LFSR with the data XORed into the feedback (Problem E2).

**Interview follow-up to be ready for:** "is an LFSR cryptographically secure?" **No.** It is linear, so observing 2n output bits lets you solve for the entire state and all future output by Gaussian elimination (Berlekamp–Massey). LFSRs are for *test and signalling*, never for security. Candidates who conflate "pseudo-random" with "secure" are revealing something important.

Problem E7tapeoutlow power

A 32-tap FIR filter runs at 500 MHz and consumes too much power. The input is often idle. Give five RTL-level changes, ordered by expected saving, and quantify where you can.

Solution

Start from $P\_{\\text{dyn}} = \\alpha C V^2 f$. You control α and C.

1. **Clock gate the whole filter when input is invalid.** If the duty cycle is 20%, α falls by 5× on the clock net *and* on all the flops it feeds. Expected saving: **up to 70–80% of dynamic power** in an idle-heavy workload. Implement as `if (valid) begin ... end` inside the clocked block and let the tool insert integrated clock-gating cells; verify with a power report that it actually did.
2. **Operand isolation on the multipliers.** Hold the coefficient and data inputs stable when not computing, so the multiplier's internal nodes do not toggle. A 16×16 multiplier is one of the highest-capacitance blocks you own. Expected saving: **10–25%**.
3. **Exploit coefficient symmetry.** A linear-phase FIR has symmetric coefficients ($h_k = h\_{N-1-k}$), so you can pre-add the symmetric input pairs and halve the number of multipliers: **32 taps → 16 multipliers**. That is a direct \~50% cut in both area and the dominant switching capacitance, for exactly zero loss in function. Always check for this first — it is free.
4. **Reduce bit width to what the signal-to-noise budget actually requires.** Power scales roughly with width (and multiplier power with width²). Dropping from 24-bit to 16-bit coefficients where the SNR allows can save **40%+** on the multiply-accumulate datapath. Quantify with a fixed-point simulation against the floating-point reference, do not guess.
5. **Pipeline more, then reduce VDD (or F).** If you can create enough timing slack, a voltage drop from 0.9 V to 0.75 V cuts dynamic power by $(0.75/0.9)^2 = 0.69$ — a **31% saving** at constant frequency. This requires a separate voltage domain and level shifters, so it is a chip-level decision, but it is the biggest single lever available and the reason DVFS exists.

**Also worth raising:** if the input is sparse rather than merely idle, skip multiplications by zero entirely (a `zero-skip` datapath); this is the central idea behind sparse neural-network accelerators. And measure before and after with a real power analysis tool using actual switching activity (a SAIF/VCD from a representative workload) — power estimates from vector-less analysis are routinely off by 2×, and "I optimised it" without a measurement is a claim, not a result.

Problem E8tapeoutDFT

Why can an unintended latch, a gated clock, or an internally generated clock make a chip untestable? What does scan insertion require from your RTL?

Solution

**The context.** After manufacturing, each die must be tested for physical defects (shorts, opens, stuck-at faults) in minutes, on a tester costing thousands of dollars an hour. The dominant technique is **scan**: every flip-flop is replaced by a scan flop with a mux on its D input, and all flops are chained into long shift registers. The tester shifts in an arbitrary state, applies one functional clock pulse, shifts the result out, and compares. This converts an unobservable sequential circuit into a combinational one you can test exhaustively enough to reach 99%+ fault coverage.

**What breaks it:**

- **Latches** are not in the scan chain. Their state cannot be controlled or observed, so the logic behind them is untestable — a hole in fault coverage that appears as escaped defects in the field. (Latch-based designs can be tested, but require extra transparency modes and considerable effort.)
- **Gated clocks** mean some flops do not receive the test clock pulse. Scan requires every flop to be clocked during shift, so clock-gating cells must have a test-enable override — which the standard library cells provide *if* your RTL lets the tool infer them properly rather than you ANDing the clock by hand.
- **Internally generated clocks** (divided in RTL, as in Problem B2) cannot be controlled from a tester pin. The test flow must be able to drive every clock directly, so generated clocks need bypass multiplexers in test mode.
- **Asynchronous reset driven by internal logic** can fire during scan shift and wipe the pattern. All resets must be controllable and held inactive during shift.
- **Combinational feedback loops** are untestable and usually also a functional bug.

**What good RTL does for testability:** no inferred latches, no RTL-generated clocks, no hand-built clock gating, every reset traceable to a pin, no combinational loops, and black boxes (memories, analog) wrapped with their own test collar (memory BIST). None of this costs you anything functionally — it is simply the set of habits that keeps the back end from sending your design back.

**Why this question is asked:** it distinguishes someone who has shipped silicon from someone who has only simulated it. Every item on this list is a style rule stated earlier in this guide for *functional* reasons, and here is the second, independent reason all of them matter.

Problem E9interviewGray counter proof

Prove that the Gray-coded pointer crossing in the async FIFO (Part 9) cannot produce a false `empty` that loses data, nor a false `full` that overwrites data. Where exactly does the safety come from?

Solution

**Setup.** Each domain compares its own pointer against a *synchronised, and therefore possibly stale* copy of the other pointer. The synchroniser introduces 2 destination-clock cycles of latency, and during a transition the sampled value is guaranteed (by the Hamming-distance-1 property of Gray code) to be either the true old value or the true new value — never a third value.

**Claim 1 — `empty` is never falsely de-asserted.** `rempty` is computed as `rgray_next == rq2_wgray`. The write pointer only ever *advances*. So a stale copy of it is always *behind or equal to* the true value. Therefore:

$$\\text{observed writes} \\le \\text{actual writes}$$

which means the read side may believe the FIFO is emptier than it really is, never fuller. A pessimistic `empty` causes a reader to wait an extra cycle or two — a performance effect. The dangerous error would be reading when truly empty, and that requires observing *more* writes than occurred, which monotonicity forbids. **Safe.**

**Claim 2 — `full` is never falsely de-asserted.** Symmetrically, `wfull` compares against a stale read pointer, which is behind or equal to the true one. So:

$$\\text{observed reads} \\le \\text{actual reads} \\;\\Rightarrow\\; \\text{observed occupancy} \\ge \\text{actual occupancy}$$

The write side may believe the FIFO is fuller than it is — so it may assert `full` early and stall a write unnecessarily. Again a performance effect. The dangerous error — writing when truly full and overwriting an unread word — requires believing occupancy is *lower* than reality, which monotonicity forbids. **Safe.**

**Where the safety actually comes from — three independent properties, all required:**

1. **Monotonicity.** Both pointers only increase (modulo wrap). This makes staleness strictly conservative in the safe direction. If you ever added a "flush" that decremented a pointer, the proof collapses and the FIFO becomes unsafe — this is a real and recurring bug when someone adds a reset-on-the-fly feature.
2. **Hamming distance 1.** Gray coding guarantees a sampled pointer is a genuine old-or-new value. Without it, a mid-transition sample could be an arbitrary value, and no monotonicity argument applies.
3. **Data path independence.** The RAM is written and read at different addresses whenever the flags are respected, so the data itself never needs synchronisation — only the control.

**What this proof does not cover,** and you should say so: the *first* synchroniser flop can be metastable, so the design relies on the MTBF calculation of Part 7 being acceptable; and a reset applied to one domain and not the other leaves the pointers inconsistent, which is why both resets must be asserted together even though each is de-asserted in its own domain. Formal tools can prove claims 1 and 2 mechanically in seconds with the right invariant — and that is exactly how you should verify a FIFO you intend to tape out.

Problem E10tapeoutarchitecture judgement

You must compute a 1024-point FFT on streaming data at 100 MSPS. Compare three architectures and choose one. Justify with numbers.

Solution

**The workload.** A radix-2 1024-point FFT needs $\\tfrac{N}{2}\\log_2 N = 512 \\times 10 = 5120$ butterflies per transform. At 100 MSPS and 1024 points per frame, frames arrive every 10.24 µs, so you need one transform per 10.24 µs — i.e. 500 million butterflies per second.

| Architecture | Resources | Throughput at 200 MHz | Verdict |
| --- | --- | --- | --- |
| **Single butterfly, iterative** one complex multiplier, RAM-based, 5120 cycles/frame | 1 complex mult (3–4 real mults), 2 RAM banks, address generator FSM | 200 MHz / 5120 = 39 kframe/s = **40 MSPS** | Too slow by 2.5× |
| **Pipelined streaming (R2SDF / R22SDF)** one butterfly stage per FFT stage, 10 stages, delay-feedback buffers | 10 butterflies, \~log2N complex mults (several are trivial ±j), N−1 words of buffer | One sample per cycle = **200 MSPS** | Correct choice — 2× margin |
| **Fully parallel** all 5120 butterflies instantiated | \~5120 complex multipliers; thousands of DSP blocks | One frame per cycle — astronomically more than needed | Absurd over-design; will not fit any mid-range FPGA |

**Choice: radix-22 single-path delay-feedback (R22SDF).** Reasoning:

- Throughput matches the requirement exactly — one sample in, one sample out, per cycle. Streaming data wants a streaming architecture; buffering a whole frame to feed an iterative engine adds 10.24 µs of latency for no benefit.
- Radix-22 has the same simple butterfly structure as radix-2 but the multiplier count of radix-4, because every other twiddle factor degenerates to a trivial multiplication by ±j (a swap and a negate — pure wiring). That typically cuts complex multipliers from 10 to about 5.
- Memory is $N-1 = 1023$ complex words total across the delay-feedback buffers — a handful of block RAMs, far less than the 2N words a ping-pong iterative design needs.
- 2× timing margin leaves room for post-layout degradation and for a later requirement increase to 200 MSPS without a redesign.

**What else to state unprompted** (this is what the question is really testing): the *fixed-point word-growth plan*. Each FFT stage can grow the magnitude by up to 2, so across 10 stages you need either 10 extra bits of headroom or a scaling strategy — block floating point, or convergent scaling by 1/2 per stage with the SNR loss quantified against a floating-point reference. An FFT that is architecturally perfect and numerically wrong is still a failed block, and the numerical plan is where most real FFT bring-ups go wrong.

### Set F — Rapid fire core

Short answers. If any of these takes you more than thirty seconds, revisit the part in brackets.

Problems F1–F14coreconcept check

1. Why is `always @(a or b)` dangerous in combinational code? \[Part 3\]
2. What is the difference between `==` and `===`, and which is synthesisable? \[Part 2\]
3. `reg [7:0] a; a <= -1;` — what is `a`? \[Part 2\]
4. Can you write to the same `reg` from two `always` blocks? \[Part 5\]
5. Why does a hold violation not get fixed by lowering the clock frequency? \[Part 7\]
6. What is the minimum number of flip-flops to safely cross one bit between clock domains, and what sets that number? \[Part 7\]
7. Your `case` statement has 5 of 8 possible values and no `default`, inside `always @(*)`. What did you build? \[Part 3\]
8. Give the one-line Verilog for binary→Gray. \[Part 9\]
9. Why is `$display` sometimes "wrong" and `$strobe` right? \[Part 10\]
10. What does `(* ASYNC_REG = "TRUE" *)` prevent? \[Part 7\]
11. How many flops in `reg [15:0] x; always @(*) x = y << 2;`? \[Part 4\]
12. Why is `parallel_case` dangerous? \[Part 3\]
13. What is the latency and throughput of a k-stage pipeline? \[Part 8\]
14. Why is an LFSR faster than a binary counter at the same width? \[Part E6\]

Answers

1. A hand-written sensitivity list that omits a signal makes the block not re-evaluate in simulation, while synthesis builds fully combinational logic — a sim/synth mismatch. `@(*)` (or `always_comb`) eliminates the whole bug class.
2. `==` returns `x` if either operand has an `x`/`z` bit; `===` compares `x` and `z` literally and returns a definite 0/1. Only `==` is synthesisable; `===` is testbench-only.
3. `8'b1111_1111` = 255 unsigned. `-1` is sign-extended as a 32-bit signed value then truncated to 8 bits of all ones.
4. No. Simulation gives a race (order-dependent result); synthesis gives a multiple-driver error. One signal, one driving block — always.
5. Because the hold equation $t\_{cq}+t\_{\\text{logic}}^{\\min} \\ge t_h + t\_{\\text{skew}}$ contains no clock period. It is a race between two paths at the *same* edge, so it must be fixed by adding delay to the data path.
6. Two, in the destination domain — and the real answer is "whatever makes the MTBF equation meet your reliability target," which at high clock rates can be three or four. Never quote "two" without the caveat.
7. A latch, enabled whenever the selector is one of the three unlisted values. An inferred-latch warning in the synthesis log.
8. `assign gray = bin ^ (bin >> 1);`
9. `$display` executes in the Active region, before non-blocking assignments have been committed in the NBA region, so it prints pre-update values. `$strobe` runs in the Monitor region after everything has settled.
10. It stops the synthesiser from retiming, merging or replicating the synchroniser flip-flops, and marks them for the tool's CDC-aware timing treatment. Without it, your carefully computed settling time can be optimised away.
11. Zero. It is a level-sensitive block with full assignment, so `x` is combinational — a hard-wired left shift by a constant, which costs no gates at all, only renamed wires.
12. It tells the tool that no two case patterns can overlap, removing priority logic. The simulator still models priority, so if the promise is false you get silicon that behaves differently from simulation — with clean timing reports and a passing regression.
13. Throughput ≈ one result per cycle at $f\_{\\max}(k)=1/(T\_{\\text{comb}}/k + T\_{\\text{reg}})$; latency = k cycles, which in *absolute time* is worse than the unpipelined version because you pay $T\_{\\text{reg}}$ k times.
14. Its next-state function is a single XOR of a few bits — logic depth 1, independent of width. A binary counter needs a carry chain, so its depth grows with width.

Part 15

## Verilog vs The World: An Honest Assessment

Verilog is the dominant hardware description language on earth and it is also, in several specific ways, a bad language. Knowing exactly which ways makes you a better engineer and a better judge of when to reach for something else.

### 15.1 Verilog's real advantages

##### Universality

Every synthesiser, simulator, formal tool, linter and IP vendor on the planet accepts it. There is no second place. A design in Verilog can be built by any flow, anywhere, for the next thirty years. This single fact outweighs most technical arguments.

##### Compactness

It is terse in the ways that matter: concatenation, replication, part-selects, reduction operators and implicit widths let you express a datapath in a fraction of the text VHDL needs. Less text means fewer places for a bug.

##### Proximity to hardware

There is almost no gap between what you write and what you get. An expert can predict the gate-level result of a Verilog file. That predictability is why high-performance and high-volume designs are still written at RTL rather than generated.

##### A clean upgrade path

SystemVerilog is a strict superset. You can adopt `logic`, `always_ff`, `enum`, `struct`, `interface` and assertions file by file, in an existing codebase, with no rewrite. Few languages offer migration this cheap.

### 15.2 Verilog's real disadvantages

| Weakness | Consequence | Mitigation |
| --- | --- | --- |
| **Weak typing.** Everything is a bit vector. A 3-bit opcode, a 3-bit address and a 3-bit counter are the same type and freely interchangeable. | Whole classes of error — swapped arguments, wrong field, mixed signedness, wrong clock domain — compile cleanly and fail in silicon. | SystemVerilog `enum`, `typedef`, `struct`; strict lint rules; clock-domain naming conventions enforced by script |
| **Silent width coercion.** Part 2.3. | Truncated carries and corrupted arithmetic with no error, sometimes not even a warning. | Treat every lint WIDTH warning as an error. No exceptions. |
| **Latch inference by omission.** | Forgetting an `else` changes the hardware type. | `always_comb`, which makes it an error instead |
| **The synthesisable-subset cliff.** The language is far larger than what tools build, and the boundary is defined by convention and vendor support rather than by the standard. | Code that simulates and does not synthesise; code that synthesises differently in two tools. | Lint, and gate-level simulation or logic equivalence checking as a mandatory step |
| **No generics over structure.** `generate` is clumsy and cannot express "a tree of N nodes" naturally. | Repetitive structural RTL is generated by external scripts, which become unversioned, untested build dependencies. | Keep generators in the repo, test their output, or use a generator HDL (below) |
| **Nothing to prevent clock-domain mixing.** The language does not know what a clock domain is. | The most dangerous bug class in digital design is invisible to the compiler. | Dedicated CDC tools; naming conventions; research-grade type systems (see Part 16) |
| **Verification features bolted on.** Classes, constraints and coverage arrived in 2005 and feel it. | UVM is enormous (thousands of lines of boilerplate for a simple testbench) and has a notoriously steep learning curve. | Use cocotb (Python) or Verilator + C++ for small-to-medium projects; UVM where the team already has it |

### 15.3 The alternatives, honestly compared

| Language | Core idea | Genuine strength | Why it hasn't replaced Verilog |
| --- | --- | --- | --- |
| **VHDL** IEEE 1076 | Strongly typed, Ada-derived, explicit about everything | The type system catches at compile time much of what Verilog finds in silicon. Strong in aerospace, defence, rail, European industry. | Verbose (2–3× the text), and the industry's centre of gravity — IP, tools, training, verification methodology — moved to SystemVerilog. Both are first-class in every tool; mixed-language projects are routine. |
| **SystemVerilog** IEEE 1800 | Verilog + types + OOP + assertions + coverage | The actual industry standard today. Design features (`logic`, `always_ff`, `enum`, `interface`) are free wins; SVA and constrained-random are transformative. | It *has* replaced Verilog — this is the answer. The language is also now huge and unevenly supported, so teams use a dialect. |
| **Chisel** Scala-embedded | An RTL *generator*: you write a program that constructs hardware | Real parameterisation and type safety. Used for SiFive cores, Rocket/BOOM, and much of academic RISC-V. Hardware as a library, with inheritance and higher-order functions. | Scala is a prerequisite; generated Verilog is hard to read and review; debugging happens at two levels; limited commercial verification tooling. Excellent for reusable generators, awkward for a 200-line peripheral. |
| **SpinalHDL** Scala-embedded | Chisel's idea, more pragmatic; readable output | Cleaner abstractions for clock domains and buses; output Verilog a human can review. | Small community; same Scala barrier. |
| **Amaranth** (ex-nMigen) Python-embedded | Hardware generation in Python | Lowest barrier of any generator HDL; superb for FPGA/open-source work and for people who already know Python. | Limited commercial support; ecosystem centred on open FPGA flows rather than ASIC. |
| **Bluespec** BSV / rules | Guarded atomic actions — hardware as a set of rules with automatic scheduling | Composition and concurrency become provably correct by construction. Complex control logic is dramatically easier and safer. | A genuinely different mental model; small talent pool; the scheduler's output can be hard to predict for timing. |
| **Clash** Haskell | Pure functional descriptions compiled to RTL | Beautiful for streaming/DSP pipelines; strong equational reasoning about correctness. | Haskell; tiny industrial footprint. |
| **HLS** (C/C++/SYCL → RTL) Vitis, Catapult, Intel oneAPI | Compile an algorithm; the tool invents the microarchitecture | 10× productivity for *dataflow-dominated* kernels (video, DSP, some ML). Design space exploration via pragmas is genuinely fast. | Quality of results varies wildly and unpredictably; control-dominated logic and tight protocol timing are poorly served; the pragma set effectively becomes a new language you must master; debugging crosses the C/RTL boundary. Best used for compute kernels *inside* an RTL shell. |
| **cocotb** Python verification | Drive any simulator's DUT from Python coroutines | Testbenches in a tenth of the code, with Python's entire ecosystem (NumPy, scapy, PIL) as your reference model. Works on existing Verilog with no changes. | Slower than compiled SystemVerilog for huge random regressions; not the UVM that large teams have standardised on. **For individuals and small teams this is often the single highest-leverage tool change available.** |

The judgement, stated plainly

**Learn SystemVerilog-flavoured Verilog first and deeply.** It is the lingua franca; every other option compiles down to it, and reading generated or vendor Verilog is an unavoidable daily task. Then add, in this order: **cocotb or Verilator+C++** for verification leverage, **formal (SymbiYosys/SVA)** for control logic, and **a generator HDL** only when you are building a family of parameterised blocks rather than one block. Reach for **HLS** when the problem is a compute kernel with regular dataflow and your schedule is tighter than your area budget. Do not choose a language because it is elegant; choose it because of what the next engineer will have to do with the result.

Part 16

## Research Gaps, Open Problems and Project Ideas

Fourteen places where the field is genuinely unsolved, each with why it is open and what you could actually build. These are drawn from where industrial practice visibly strains — the problems that cost real money and have no clean answer yet.

How to read this part

Each gap has three fields: **The gap** (what does not work today), **Why it is still open** (the reason the obvious fix fails — this is the valuable part), and **Build this** (a tractable project, scoped for one person or a small team, from a weekend to a PhD). Nothing here requires a fab. Several require nothing but a laptop and the open-source toolchain from Part 13.

### 16.1 Verification and correctness

Gap 01high impactformal scalability

**The gap.** Formal property checking works beautifully on control logic with a few hundred state bits and collapses on datapaths. Nobody can formally verify a 64-bit floating-point unit, a cache hierarchy or a full CPU pipeline without months of expert effort and heavy manual abstraction.

**Why it is still open.** The underlying problem is PSPACE-hard, and the practical barrier is *invariant discovery*: proving an unbounded property usually requires a human to guess the right inductive invariant. IC3/PDR and interpolation made enormous progress, but on wide arithmetic the state space defeats bit-level reasoning entirely. Word-level SMT solvers help; integrating them with real RTL semantics (X values, four-state logic, multi-clock behaviour) is unsolved.

**Build this.** (a) An automated invariant generator for FIFO/arbiter/handshake patterns — detect the structural pattern, emit the invariant that makes the proof converge, measure the solve-time improvement on open-source cores. (b) An empirical study: take 20 open-source RTL blocks, record proof time versus state-bit count and versus datapath width, and publish the scaling curve. That data barely exists in public and would be cited immediately.

Gap 02unsolvedCDC soundness

**The gap.** There is no *sound and complete* methodology for verifying clock-domain crossings. Commercial CDC tools are structural pattern matchers: they find missing synchronisers reliably, and they cannot tell you whether a *protocol* across domains is correct. Reset-domain crossing (RDC) analysis is even less mature. CDC bugs remain a leading cause of silicon respins.

**Why it is still open.** Correctness here is a statement about *timing-independent behaviour under arbitrary relative clock phase and metastable resolution* — a hyperproperty over an infinite family of timing scenarios. Standard simulation picks one scenario; standard formal assumes synchronous semantics. Modelling metastability faithfully in a formal framework (non-deterministic resolution, possible different values seen by different readers) blows up the state space and is usually abandoned.

**Build this.** (a) A metastability-injecting simulation harness: wrap every synchroniser's first stage with a model that non-deterministically delays or splits the value, and run existing regressions to see how many designs break. Open-source cores would be a rich hunting ground. (b) A formal CDC framework that models the crossing as a non-deterministic 1–2 cycle delay plus value choice, and prove or disprove the protocol of a real async FIFO under it. (c) A public benchmark suite of *known-buggy* CDC designs — the field has no agreed benchmark, which is precisely why tool comparisons are unfalsifiable.

Gap 03active areaLLM-generated RTL

**The gap.** Language models can produce plausible Verilog, and benchmarks (VerilogEval, RTLLM and successors) show functional-correctness rates that are useful but far from trustworthy — and crucially, the errors are not random: they cluster on exactly the things this guide spends its time on (latch inference, width coercion, blocking/non-blocking, CDC, reset discipline). Meanwhile "it simulates" is a much weaker claim than "it is synthesisable, timing-closable, testable and power-sane."

**Why it is still open.** Three compounding reasons. (1) *Specification ambiguity*: natural-language hardware specs omit timing, reset, protocol and width decisions that determine correctness, so the model must guess, and there is no ground truth to grade against. (2) *Evaluation is shallow*: most benchmarks check functional simulation only — not area, frequency, latch inference, CDC safety or testability. (3) *Training data is scarce and skewed*: public Verilog is a tiny corpus compared with public Python, and much of it is low quality or auto-generated.

**Build this.** (a) A **QoR-aware benchmark**: extend a functional benchmark with automatic synthesis (Yosys), checks for inferred latches, width warnings, achieved Fmax and cell count, and report a composite score. This is a weekend of scripting and would be genuinely useful to the field. (b) A **repair loop**: feed lint/synthesis/formal failures back to the generator and measure how many iterations convergence takes per bug class — the result tells you which bug classes are fundamentally hard versus merely unprompted. (c) A taxonomy of generated-RTL failure modes, with frequency data. Nobody has published a good one.

Gap 04tractablecoverage semantics

**The gap.** Coverage closure is the industry's stopping criterion, and it has no theoretical grounding. 100% functional coverage of a plan written by the same person who wrote the design proves very little, and nobody can quantify how much. The relationship between coverage metrics and escaped-bug probability is essentially unmeasured in public.

**Why it is still open.** It would require a large corpus of designs with *known* bug sets and recorded coverage at the moment of escape — data that companies have and will not publish, for obvious reasons.

**Build this.** **Mutation testing for RTL at scale.** Automatically inject a catalogue of realistic mutations into open-source designs (flip a comparison operator, drop an `else`, change `<=` to `=`, off-by-one a counter bound, remove a synchroniser stage), then measure what fraction each verification approach kills: directed tests, constrained-random, assertions, formal. The output is a defensible, quantitative ranking of verification techniques per bug class — and an *empirical* coverage metric ("mutation score") that means something. Tools exist for software; RTL mutation testing is comparatively underdeveloped and the experiment is very achievable with Yosys + Verilator.

### 16.2 Tools, synthesis and physical design

Gap 05high impactopen-source QoR

**The gap.** The open-source flow (Yosys + nextpnr + OpenROAD) is a genuine achievement and is now used for real tapeouts, but it still trails commercial tools on quality of results — area, achieved frequency, power — and the gap is largest exactly where it hurts: timing-driven optimisation, datapath synthesis, and physical-aware restructuring.

**Why it is still open.** Commercial tools encode thirty years of accumulated heuristics, and the hard parts (timing-driven incremental optimisation, buffering, retiming with physical awareness) are engineering-intensive rather than conceptually mysterious. There is also a data problem: the best heuristics were tuned on proprietary industrial designs that the open-source community cannot see.

**Build this.** (a) A **public QoR benchmark harness**: a fixed set of open designs, scripted through both an open flow and a vendor free-tier flow, reporting area/frequency/runtime deltas over time. The field needs a scoreboard. (b) Pick one narrow gap — datapath-aware adder/multiplier selection driven by the timing constraint — and implement it as a Yosys pass. Narrow, measurable, publishable. (c) Contribute a technology-mapping improvement and measure it on the SkyWater 130 nm open PDK, where everything is reproducible.

Gap 06active areaML for EDA

**The gap.** Machine learning has made real inroads into placement, routing and parameter tuning, but results are hard to reproduce, generalisation across designs and nodes is weak, and the training data problem is severe. Meanwhile the most valuable prediction — "will this RTL close timing after physical design?" — is still answered by running the whole flow for eight hours.

**Why it is still open.** Each design is effectively a new distribution; labels require full flow runs costing hours of compute each; and the published comparisons often lack strong classical baselines, which makes the real size of the improvement contested. Reproducibility in this subfield is a live controversy, not a settled matter.

**Build this.** **An RTL-level timing/congestion predictor.** Extract graph features from RTL (logic depth, fanout distribution, net count per module, memory-port pressure), run a few hundred open designs through a complete open flow to get labels, and train a model to predict post-route Fmax and congestion hotspots. Even a mediocre predictor that runs in one second instead of eight hours changes how a designer iterates. Publish the dataset — that is the more valuable half of the contribution.

Gap 07tractableRTL power estimation

**The gap.** Power decisions are made at RTL, where estimates are routinely 2× off; accurate numbers arrive only after place-and-route, when the architecture is frozen. So the single most consequential power choices are made with the worst data.

**Why it is still open.** Dynamic power depends on switching activity (workload-dependent), physical capacitance (post-layout), glitch propagation (gate-level), and clock-tree structure (post-CTS) — none of which exist at RTL. Activity can be simulated, but glitch power and real capacitance cannot be inferred from RTL structure alone.

**Build this.** A calibrated RTL power model: instrument simulations of open designs to extract per-signal toggle counts, fit a regression against post-layout power reports from an open flow, and publish both the model and its error bars per design class. Then make it a live tool: a Verilator-based harness that reports estimated power per module as a regression runs, so a designer sees the cost of an architectural choice the same day they make it.

### 16.3 Architecture and new computing models

Gap 08unsolvedapproximate computing

**The gap.** Many workloads (neural inference, image processing, sensing, search) tolerate numerical error, and approximate arithmetic can buy large energy savings. But there is **no language support and no verification theory** for "approximately correct hardware." You cannot write a specification that says "this adder may be wrong by at most 2 LSBs with probability 10−4" and have any tool check it.

**Why it is still open.** Every verification tool in existence is built on exact equivalence. Approximate correctness is a *quantitative*, often probabilistic, property that composes badly: two blocks each within 1% can combine into something arbitrarily wrong depending on correlation. Nobody has a compositional error-propagation calculus that is both sound and tight enough to be useful.

**Build this.** (a) A Verilog annotation scheme plus a checker: mark a module `approx(max_err, metric)` and verify the bound by exhaustive or statistical comparison against an exact reference. Start with adders and multipliers where exhaustive checking is feasible at 8–12 bits. (b) An empirical study of error *composition* through a real pipeline (an FIR, then a small CNN layer) — how do per-block bounds compose in practice versus in the worst case? Clean experiment, genuinely open question.

Gap 09neglectedasynchronous design

**The gap.** Clockless (asynchronous) circuits promise lower power, no clock distribution, no clock skew, natural average-case performance and excellent EMI behaviour. They are used in niches (some low-power sensing, NoC links, parts of handshake-based accelerators) and remain almost absent from mainstream design for one reason: **there is no tool flow**.

**Why it is still open.** Static timing analysis — the entire foundation of digital sign-off — assumes a clock. Asynchronous correctness depends on hazard freedom and relative timing assumptions that commercial tools cannot express or verify. Verification, test (scan assumes a clock), and the talent pool all compound the problem. It is a tooling and ecosystem failure, not a physics failure.

**Build this.** (a) A Yosys back end that maps a restricted synchronous subset to a bundled-data or QDI asynchronous implementation with explicit handshakes, and a formal hazard checker for the result. (b) More tractable and still valuable: **globally asynchronous, locally synchronous (GALS)** tooling — automatic generation and verification of the CDC infrastructure between many small synchronous islands. That is a realistic path to most of the benefit with today's sign-off methodology, and the generation/verification problem is well-scoped.

Gap 10frontierin-memory / analog compute

**The gap.** Compute-in-memory (resistive crossbars, SRAM-based analog MAC) offers order-of-magnitude energy improvements for matrix operations, which is the dominant cost in machine learning. There is **no HDL abstraction** for it: these are analog, stochastic, device-variation-dependent circuits, and RTL has no vocabulary for any of that.

**Why it is still open.** The abstraction that made digital design scalable — a clean 0/1 with restored noise margins at every stage — is precisely what analog in-memory compute gives up. Without it, every design decision couples to device physics, variation and temperature. Compilers, verification and even functional simulation all need re-founding, and the device technologies themselves are still moving.

**Build this.** A **behavioural crossbar model** plus a mapping compiler: take a quantised neural network layer, map it to a crossbar model with realistic variation, non-linearity and ADC quantisation, and report accuracy loss versus a digital baseline. All in software, no fab required. Then explore the design space: how much variation can be tolerated before retraining is needed, and what does the required ADC precision do to the energy advantage? That last question is where the claimed benefits most often evaporate, and careful public analysis is scarce.

### 16.4 Security, reliability and the long tail

Gap 11high impacthardware security

**The gap.** Verilog has no concept of a security property. You cannot express "this key register must never influence any externally observable signal," which is exactly the property that side-channel and information-leak vulnerabilities violate. Hardware trojan detection, information-flow enforcement and timing-side-channel freedom are all research-grade activities bolted onto a language that cannot describe them.

**Why it is still open.** Non-interference is a *hyperproperty* (a property of pairs of executions), not a trace property, so standard assertions and standard model checking do not express it directly. Research languages (SecVerilog and relatives) add security type systems with information-flow labels and show it is feasible — but adoption requires annotating a large existing codebase, and the type systems reject many programs that are in fact safe. Add microarchitectural leakage (caches, predictors, contention) and the attack surface is emergent rather than local.

**Build this.** (a) A practical **taint-tracking harness**: instrument a Verilog design (via a Yosys pass) so each bit carries a taint flag, then run existing regressions and report whether any secret-tainted bit reaches an output. Unsound in general, immediately useful in practice, and a good basis for a paper on what it catches and misses. (b) Apply it to open RISC-V cores and look for leaks through timing or shared state. (c) A trojan benchmark with realistic, *subtle* triggers — existing benchmark trojans are often easy to find, which makes detector comparisons unconvincing.

Gap 12tractabletype systems for HDLs

**The gap.** The three most common silent RTL bugs — wrong width, wrong clock domain, wrong physical unit or fixed-point scaling — are all exactly what a type system catches, and no mainstream HDL catches any of them. The information is present in the design and thrown away by the language.

**Why it is still open.** Partly inertia, partly a real design tension: a type system strict enough to be useful rejects idiomatic existing code, and nobody will retrofit a million lines. Generator HDLs (Chisel, SpinalHDL, Clash) demonstrate that clock-domain and width typing work well — but they require adopting a whole new language and flow.

**Build this.** This is the most *immediately shippable* idea in this part. A **lint-level type checker for plain Verilog driven by annotations in comments**: `// @domain clk_eth`, `// @unit metres_q16`, `// @scale 2^-8`. Propagate the annotations through assignments and flag crossings and mismatches. No language change, no flow change, incremental adoption, immediate value — and if the annotation inference works well enough, you have a strong empirical argument for what a future HDL's type system should look like. A capable engineer could build a convincing prototype in a few weeks on top of an existing Verilog parser.

Gap 13industrialchiplets & 3D

**The gap.** The industry has moved from monolithic dies to multi-chiplet packages (with UCIe emerging as a die-to-die interconnect standard), but verification, timing and thermal methodology are still largely per-die. Cross-die protocol verification, known-good-die test, thermal coupling between stacked dies and power-delivery co-design are handled by ad hoc flows.

**Why it is still open.** It is genuinely multi-physics and multi-vendor: electrical, thermal and mechanical behaviour couple across dies that may come from different companies and different processes, with no shared model format and strong confidentiality constraints. Standards are young and moving.

**Build this.** A **die-to-die link model and checker**: an open behavioural model of a link with realistic skew, lane-to-lane variation and retraining behaviour, plus a protocol checker, so RTL teams can verify their chiplet interface logic against adversarial-but-legal link behaviour. Even an approximate open model is more than most groups outside large companies currently have. Adjacent and equally open: **RTL-level thermal-aware floorplanning** — predict hotspots from activity and placement early enough to change the architecture.

Gap 14metamethodology & reproducibility

**The gap.** Hardware design productivity has improved far more slowly than software's. There is no hardware equivalent of a package manager that actually works, no standard dependency and versioning story for IP, limited continuous integration culture, and very little reproducible published research — papers report results on proprietary designs with proprietary tools at undisclosed nodes.

**Why it is still open.** The incentives are poor: tools are expensive and licence-restricted (often forbidding published benchmarks), designs are commercially sensitive, and process technology is under NDA. The open PDK and open-flow movement has changed what is *possible*, and practice has not caught up.

**Build this.** Unglamorous and arguably the highest-leverage work available to an individual: (a) a genuinely good **RTL package manager and dependency manifest** with version pinning, parameterised instantiation and automated regression on dependency updates; (b) a **reproducible benchmark repository** — designs plus scripts plus expected QoR, all on an open PDK, with CI that re-runs everything on each tool release; (c) a public **bug corpus** harvested from open-source hardware project histories, categorised by the taxonomy in this guide. Every other gap in this part is easier to attack once (b) and (c) exist, which is exactly why they are worth doing first.

If you want to start this week

Ranked by (impact ÷ effort) for one motivated person with a laptop: **1.** QoR-aware benchmark for generated RTL (Gap 03a) — days. **2.** Annotation-driven type checker for Verilog (Gap 12) — weeks, highly citable. **3.** RTL mutation-testing framework (Gap 04) — weeks, and it produces data the field actually lacks. **4.** Metastability-injection harness (Gap 02a) — days, and it will find real bugs in real open-source designs, which is the fastest route to a paper and a reputation. All four are built from the free tools in Part 13, and none of them requires permission from anyone.

Part 17

## Expert Checklists, Anti-Patterns and a Roadmap

The compressed, printable residue of everything above. Use the checklists on real code; use the roadmap to decide what to do next.

### 17.1 Code review checklist

Structure

- Every `always @(*)` assigns all its outputs on every path (default-first pattern)
- Every `case` has a `default`; every `if` chain ends in `else`
- Non-blocking `<=` in all clocked blocks; blocking `=` in all combinational blocks; never mixed
- No signal assigned from two `always` blocks
- Module outputs registered at boundaries unless there is a stated reason
- No clocks generated in RTL; enables used instead
- No `casex`; no `full_case`/`parallel_case` pragmas
- FSMs: three-block style, `localparam` states, default-to-recover branch

Correctness

- Every arithmetic expression's width is intentional; carries explicitly captured
- No mixing of signed and unsigned in one expression
- Variable shift amounts truncated to `$clog2(W)` bits
- Every asynchronous input passes through a synchroniser before use
- Multi-bit crossings use Gray code, a handshake, or a FIFO — never bit-wise sync
- Reset: one polarity project-wide, async-assert/sync-de-assert, one synchroniser per domain
- FIFO/counter bounds checked at both ends (off-by-one audit)
- `valid` is a strobe with a default-low assignment; handshake rules honoured

Build hygiene

- Lint clean (`verilator --lint-only -Wall`) with warnings as errors
- Zero inferred latches in the synthesis log
- Zero width-truncation warnings
- All clocks constrained; no unconstrained paths in the timing report
- Every `false_path` and `multicycle_path` justified in a comment
- CDC tool run and its report reviewed, not merely generated
- Memory inference report checked: expected RAM type and read latency
- Resource and timing numbers recorded per build so regressions are visible

Verification

- Testbench prints PASS/FAIL and counts what it checked
- The test has been proven able to fail (deliberately broken DUT)
- Watchdog timeout present; random seed printed
- Non-integer clock ratios in any multi-clock test
- Assertions on every protocol and every one-hot/mutual-exclusion invariant
- Code coverage reviewed; functional coverage plan exists and is measured
- Formal proofs on arbiters, FIFOs and handshakes
- Reset and power-up behaviour explicitly tested, including mid-operation reset

### 17.2 The anti-pattern catalogue

| Anti-pattern | What actually happens | Correct approach |
| --- | --- | --- |
| Blocking assignment in a clocked block | Statement-order-dependent hardware; collapsed shift registers | `<=` always |
| `always @(*)` with a missing branch | Inferred latch; untestable, glitch-sensitive | Default-first assignment |
| Dividing the clock in RTL | Skew, unconstrained domain, glitch-as-clock risk | Clock enable, or a PLL/clock-gate primitive |
| Bit-wise synchronising a bus | Reads values that never existed | Gray code / handshake / FIFO |
| Synchronising a one-cycle pulse | Pulse is silently dropped | Toggle synchroniser or handshake |
| Relying on `initial` for reset | Works on FPGA, vanishes in ASIC | Explicit reset logic |
| Magic numbers for states/opcodes | Unreadable, un-greppable, drift between files | `localparam` / `enum` |
| Copy-pasted module variants | Four places for one bug; three get fixed | Parameterised module |
| Unregistered outputs across hierarchy | Long cross-module paths found at timing closure | Register at boundaries |
| Combinational feedback (`assign a = f(a)`) | An oscillator; untestable; tool error or silent hazard | Insert a register in the loop |
| Ignoring lint warnings | The one real bug hides among 400 cosmetic ones | Zero-warning policy from day one |
| A testbench without self-checking | Nobody re-runs it; regressions go unnoticed | Scoreboard + PASS/FAIL + CI |
| "It works in simulation" | Says nothing about timing, CDC, X-propagation or reset | Lint + synth + STA + CDC + gate-level sim |

### 17.3 Debug playbook

When something is wrong, in this order

1. **Make it reproducible and minimal.** Find the smallest stimulus that fails and the earliest cycle at which anything is wrong. Bisect in time, not in theory.
2. **Find the first wrong signal, not the first wrong output.** Walk backwards through the data dependency from the bad value. Most debug time is wasted looking at symptoms twelve stages downstream.
3. **Check for `X` and for stuck values** upstream of the failure. An `X` means uninitialised state, bus contention or an out-of-range index — all of which have specific causes.
4. **Check the cycle count.** Off-by-one-cycle is the most common datapath bug. Count edges on the waveform by hand against your intended schedule.
5. **Check widths.** Print the value in hex at full width; a truncated carry is invisible in decimal.
6. **Check reset.** Was every register initialised? Was reset released cleanly relative to the clock?
7. **Suspect the clock domain** if the failure is intermittent, disappears with a different clock ratio, or vanishes when you add a print statement.
8. **Read the synthesis and timing reports** before concluding the RTL is wrong — half of "RTL bugs" on hardware are timing or constraint failures.
9. **Write an assertion that catches it** before you fix it. Then the fix is verified and the bug can never silently return.

### 17.4 A twelve-week path to competence

| Weeks | Focus | Deliverable that proves it |
| --- | --- | --- |
| 1–2 | Parts 1–3. Combinational logic, nets vs variables, widths, latch avoidance. Labs 1–3. | An ALU with a self-checking testbench and zero lint warnings; you can predict its gate count before synthesising |
| 3–4 | Parts 4–6. Flip-flops, the scheduler, FSMs. Labs 4, 10. | A UART transmitter + receiver + loopback, FSM diagram drawn first |
| 5–6 | Part 7–8. Timing, Fmax, pipelining, arithmetic. Lab 5. | A pipelined multiply-accumulate that hits a stated frequency target, with your own timing-budget spreadsheet |
| 7–8 | Part 9. Memory and CDC. Labs 6, 7. | An async FIFO written from memory, stress-tested across clock ratios |
| 9–10 | Part 10. Verification, assertions, formal, coverage. Labs 8, 9. | A formal proof of your FIFO, plus a cocotb or Verilator regression in CI |
| 11–12 | Part 12–13. A real system. Lab 12. | An RV32I core running a program, or an accelerator with measured throughput — documented, tested, on GitHub |
| Ongoing | Parts 15–16. Read other people's RTL; pick one research gap. | A contribution to an open-source hardware project or tool |

What actually distinguishes an expert — the honest answer

Not syntax. Not knowing more constructs. Three things:

**1. They see the circuit.** Reading RTL, they know the flop count, the critical path and roughly the area without running a tool, so they catch architectural mistakes in review rather than at timing closure.

**2. They know what they do not know, and they instrument it.** They do not argue about whether the CDC is safe; they compute the MTBF, run the CDC tool, and write the assertion. Every uncertainty becomes a measurement.

**3. They design for the next person.** Parameterised, commented, asserted, and verified in a way that fails loudly. Because the dominant cost in hardware is not writing it — it is the three years of other people changing it without breaking it.

### 17.5 Where to go deeper

##### Specifications (free, authoritative)

IEEE 1364 (Verilog) and IEEE 1800 (SystemVerilog) — dense, but the only final authority on scheduling semantics and the stratified event queue. Read the scheduling section once; it settles arguments permanently.

##### The Sunburst Design papers

Clifford Cummings' conference papers on non-blocking assignments, async FIFO design, FSM coding styles and reset strategies are freely available and are the de facto industry references for exactly the topics in Parts 5, 6, 7 and 9.

##### Books worth owning

*Digital Design and Computer Architecture* (Harris & Harris) for foundations; *SystemVerilog for Design* and *SystemVerilog for Verification* (Sutherland; Spear/Tumbush) for the language; *CMOS VLSI Design* (Weste & Harris) for the physics behind Part 7; *Computer Arithmetic* (Parhami) for Part 8 in depth.

##### Practice material

HDLBits for graded exercises; open-source RISC-V cores (PicoRV32, VexRiscv, Ibex, CVA6) for reading real production RTL; the riscv-tests suite as a ready-made verification target; TinyTapeout if you want your own silicon.

The last thing worth saying

Hardware design is one of the few remaining disciplines where the distance between your abstraction and physical reality is short enough that you can hold the whole stack in your head — from a Boolean expression to a picosecond of charge moving through a transistor you specified. That is unusual, and it is why the work stays interesting after twenty years.

The discipline the field demands — defaults assigned, cases complete, assertions written, equations computed rather than guessed — is not bureaucracy. It is what makes it possible for a human to be responsible for ten million simultaneous physical events. Build the habits in Part 17 while your designs are small, and they will still hold when your designs are not.

**Verilog: From First Gate to Expert.** 17 parts · 45 problems with solutions · 12 labs · 14 research gaps. Everything here runs on free, open-source tools.

Equations typeset with MathJax (SVG output); code highlighting by highlight.js. Diagrams are hand-authored SVG — hover the chart marks for values the axes cannot show. Written to be worked through, not skimmed.