# Spes181 — MARIE Matrix Calculator

Computer Architecture — Project 2
Deadline: 17 December 2026
Repository: `AnasAbdelraouf128/Spes181---MARIE`

A matrix calculator written entirely in MARIE Assembly Language. The user picks a
matrix size, enters two square matrices, and then performs addition, subtraction or
multiplication on them from a menu, as many times as they like, without re-entering
the data.

---

## 1. Project at a glance

| Item | Value |
|---|---|
| Language | MARIE Assembly (16-bit words, 4096-word memory) |
| Entry point | `Main` at address `0x001` |
| Program size | 575 words of 4096 (14%) |
| Supported sizes | 2×2 and 3×3, chosen once at start-up |
| Required operations | Addition, subtraction |
| Bonus operation | Multiplication |
| Storage order | Row-major, 9 words reserved per matrix |
| Matrices in memory | `MatA` `0x157`, `MatB` `0x160`, `Res` `0x169` |
| Subroutine mechanism | `JnS` to call, `JumpI` to return |
| String format | Zero-terminated (`DEC 0` terminator) |
| Tested on | [marie.js.org](https://marie.js.org) |

---

## 2. The idea: what the program does

### 2.1 Problem statement

MARIE has one accumulator, one address register and no notion of an array, a stack or a
function call with arguments. Everything a high-level language gives for free has to be
built by hand:

- a matrix is not a type, so it becomes nine consecutive words read with `LoadI` / `StoreI`
  through a pointer register that the program increments itself;
- there is no `for` loop, so every loop becomes a counter plus `Skipcond` plus two jumps;
- there is no `call`, so subroutines use `JnS` (which stores the return address in the
  first word of the subroutine) and `JumpI` (which jumps to that stored address);
- there is no `printf`, so text is a run of `DEC` character codes ending in `DEC 0`, printed
  one word at a time by a single routine;
- there is no multiplication instruction, so `A × B` is computed by repeated addition.

The project is therefore as much about these five substitutions as about matrix algebra.

### 2.2 User walkthrough

A complete session, with the numbers the user types:

    MATRIX CALCULATOR
    Size 2 or 3: 2
    Enter A:
    1 2 3 4
    Enter B:
    5 6 7 8
    1 Add  2 Sub  3 Exit  4 Mul: 1
    ADD (A+B)
    6 8
    10 12

    1 Add  2 Sub  3 Exit  4 Mul: 4
    MUL (A*B)
    19 22
    43 50

    1 Add  2 Sub  3 Exit  4 Mul: 3
    EXIT

The size is asked once. The two matrices are read once. Every later operation reuses the
same `MatA` and `MatB`, which are never written after input, and overwrites `Res`.

---

## 3. Requirements traceability

| Requirement (Project2.pdf) | Where it is implemented | Address |
|---|---|---|
| Ask for size 2×2 or 3×3 at the start | `AskSize` … `SizeOK` | `0x00D`–`0x01F` |
| Size fixed until termination | `N` written once, never again | `0x181` |
| Read Matrix A then Matrix B | `SqDone` → `ReadMat` twice | `0x02E`, `0x03B` |
| Menu with 1 Addition, 2 Subtraction, 3 Exit | `Menu` | `0x056` |
| Addition A + B, displayed | `DoAdd` → `CalcAdd` → `PrintMatrix` | `0x06F`, `0x086` |
| Subtraction A − B, displayed | `DoSub` → `CalcSub` → `PrintMatrix` | `0x074`, `0x0A5` |
| Return to menu after each operation | `Jump Menu` at the end of `DoAdd`/`DoSub`/`DoMul` | — |
| Menu repeats until Exit | `DoExit` is the only `Halt` | `0x082` |
| Several operations on the same matrices | `MatA`/`MatB` are read-only after input | `0x157`, `0x160` |
| Original matrices unchanged | Results go to `Res` only | `0x169` |
| Invalid menu choice → message, back to menu | `DoInvalid` | `0x07E` |
| Result shown as a matrix, rows preserved | `PGrid` grid printer, `NewLine` every `N` elements | `0x136` |
| Loops and conditional branching | 14 loops, all counter + `Skipcond` | — |
| Bonus: multiplication in the menu | `DoMul` → `Multiply`, menu option 4 | `0x079`, `0x0C4` |

---

## 4. Architecture

### 4.1 Single entry point

The four modules were written independently and each began at address 0 with its own
`Halt`. They cannot coexist that way. The integrated file has exactly one entry:

    Jump Main

Everything after it is either a labelled routine reached by `JnS`/`Jump`, or data. There
is exactly one `Halt`, in `DoExit`.

### 4.2 Subroutine contracts

| Routine | Address | Called by | Input | Output | Clobbers |
|---|---|---|---|---|---|
| `PrintAt` | `0x04B` | everyone | string address in AC | characters to `Output` | AC, `Ptr` |
| `ReadMat` | `0x03B` | `SqDone` | `Total`, `Dst` | `Total` values stored from `Dst` | AC, `Cnt`, `Dst` |
| `CalcAdd` | `0x086` | `DoAdd` | `BaseA`, `BaseB`, `BaseRes`, `Total` | `Res` = A + B | AC, `Index`, `PtrA/B/R`, `TempA` |
| `CalcSub` | `0x0A5` | `DoSub` | same | `Res` = A − B | AC, `Index`, `PtrA/B/R`, `TempB` |
| `Multiply` | `0x0C4` | `DoMul` | `BaseA`, `BaseB`, `BaseRes`, `N` | `Res` = A × B | AC, all `Mul*` words |
| `PrintMatrix` | `0x11E` | `DoAdd/Sub/Mul` | `OpCode`, `Total`, `N`, `BaseRes` | header + grid | AC, `Rem*`, `CurPtr` |

### 4.3 Calling convention

`JnS Sub` does two things in one instruction: it stores the address of the next
instruction into the first word of `Sub`, and it jumps to `Sub + 1`. That is why every
subroutine starts with a placeholder word:

    PrintAt, HEX 0        / slot that JnS overwrites with the return address
             Store Ptr    / first real instruction, at PrintAt + 1
             ...
             JumpI PrintAt  / return: jump to the address held in PrintAt

The `HEX 0` is not data — it is the return-address slot. A subroutine that is never
called with `JnS` will not return correctly, and a subroutine called twice in a row
simply overwrites the slot, which is safe because each call returns before the next one.

---

## 5. Memory map

| Region | Label | Address | Words | Purpose |
|---|---|---|---|---|
| Entry | — | `0x000` | 1 | `Jump Main` |
| M1 code | `Main`…`SqDone` | `0x001`–`0x02D` | 45 | size prompt, validation, `Total = N²` |
| M1 code | `ReadMat` | `0x03B`–`0x04A` | 16 | read `Total` values into `Dst` |
| M1 code | `PrintAt` | `0x04B`–`0x055` | 11 | print zero-terminated string |
| M2 code | `Menu`…`DoExit` | `0x056`–`0x085` | 48 | menu, dispatch, exit |
| M3 code | `CalcAdd` | `0x086`–`0x0A4` | 31 | element-wise addition |
| M3 code | `CalcSub` | `0x0A5`–`0x0C3` | 31 | element-wise subtraction |
| Bonus code | `Multiply` | `0x0C4`–`0x11D` | 90 | triple loop, repeated addition |
| M4 code | `PrintMatrix` | `0x11E`–`0x156` | 57 | header selection + grid |
| Matrix A | `MatA` | `0x157`–`0x15F` | 9 | row-major, read-only after input |
| Matrix B | `MatB` | `0x160`–`0x168` | 9 | row-major, read-only after input |
| Result | `Res` | `0x169`–`0x171` | 9 | overwritten by every operation |
| Address table | `RefMatA`…`RefExit` | `0x172`–`0x17F` | 14 | `Load <label>` words |
| Constant | `LoadOp` | `0x180` | 1 | `HEX 1000`, the `Load` opcode |
| Scalars | `N`…`OpCode` | `0x181`–`0x187` | 7 | size, `Total`, counters, choice |
| Base pointers | `BaseA`…`BaseRes` | `0x188`–`0x18A` | 3 | resolved matrix addresses |
| M3 working | `PtrA`…`TempB` | `0x18B`–`0x190` | 6 | pointers, index, temporaries |
| Bonus working | `MulRowA`…`MulCellSum` | `0x191`–`0x19C` | 12 | loop state for multiplication |
| M4 working | `RemTotal`…`CurPtr` | `0x19D`–`0x19F` | 3 | grid printer state |
| Constants | `Zero`…`NewLine` | `0x1A0`–`0x1A6` | 7 | 0, 1, 2, 3, 4, space, newline |
| Strings | `PMsgTitle`…`PMsgExit` | `0x1A7`–`0x23E` | 88 | zero-terminated messages |

Total: 575 words. The three matrices occupy 27 words and are contiguous, which is what
lets one pointer walk them.

---

## 6. Code walkthrough

### 6.1 M1 — input and storage

**Resolving matrix addresses.** MARIE has no `Load #MatA` immediate form, so the address
of a label is obtained by assembling a `Load` of that label and stripping the opcode:

    RefMatA, Load MatA      / assembles to 0x1157  (opcode 1, address 0x157)
    LoadOp,  HEX 1000       / 0x1000
    ...
    Load RefMatA            / AC = 0x1157
    Subt LoadOp             / AC = 0x0157  = address of MatA
    Store BaseA

This is the only way to get a label's address into a variable in MARIE, and it is why the
`Ref*` table exists. It also means the code keeps working if anything above it grows.

**Size validation.** Two comparisons, both using the `Skipcond 400` idiom
"skip if AC = 0", which reads as *equal → take the second jump*:

    AskSize, Load RefSize
             Subt LoadOp
             JnS PrintAt
             Input
             Store N
             Subt Two          / N - 2
             Skipcond 400      / equal?
             Jump Chk3         / no  -> try 3
             Jump SizeOK       / yes -> accept

    Chk3,    Load N
             Subt Three
             Skipcond 400
             Jump BadSize      / neither 2 nor 3
             Jump SizeOK

`BadSize` prints `Invalid size`, then `Jump AskSize` re-prompts. The size is never asked
again after `SizeOK`.

**Computing N².** `Total` is the element count, built by adding `N` to itself `N` times:

    SizeOK, Clear
            Store Total
            Load N
            Store Cnt
    SqLoop, Load Cnt
            Skipcond 400      / Cnt = 0 -> done
            Jump SqBody
            Jump SqDone
    SqBody, Load Total
            Add N
            Store Total
            Load Cnt
            Subt One
            Store Cnt
            Jump SqLoop

The earlier M1 draft had `Skipcond 800` and `Jump MulDone` swapped here, which left
`Total = N` and made the program read only 2 or 3 elements. The count-down form above is
correct for both sizes: 2 → 4, 3 → 9.

**Reading a matrix.** One routine serves both matrices; the caller only sets `Dst`:

    SqDone, Load RefMsgA
            Subt LoadOp
            JnS PrintAt
            Load BaseA
            Store Dst
            JnS ReadMat
            ...                / same block again with BaseB and RefMsgB

    ReadMat, HEX 0
             Load Total
             Store Cnt
    RdLoop,  Load Cnt
             Skipcond 400
             Jump RdBody
             JumpI ReadMat
    RdBody,  Input
             StoreI Dst        / memory[Dst] = AC
             Load Dst
             Add One
             Store Dst
             Load Cnt
             Subt One
             Store Cnt
             Jump RdLoop

`StoreI` is indirect store: the operand is the address of a pointer, and the value goes to
the address held in that pointer. This is the whole array mechanism.

### 6.2 M2 — menu and control flow

    Menu,   Load RefMenu
            Subt LoadOp
            JnS PrintAt
            Input
            Store Choice

            Load Choice
            Subt One
            Skipcond 400
            Jump MChkSub
            Jump DoAdd

Four chained equality tests dispatch 1, 2, 3, 4; anything else falls through to
`DoInvalid`. Note the deliberate separation of concerns: the menu number and the operation
code are different variables. `Choice` is what the user typed (1–4); `OpCode` is what the
arithmetic did (1 add, 2 sub, 3 mul). M4's original draft reused 3 for multiplication,
which collided with 3 = Exit; splitting the two removed the collision and let the menu keep
the numbering required by the project description.

Each operation follows the same three-step shape:

    DoAdd,  Load One
            Store OpCode
            JnS CalcAdd
            JnS PrintMatrix
            Jump Menu

`DoExit` prints `EXIT` and is the only `Halt` in the program.

### 6.3 M3 — addition and subtraction

Both routines are the same loop with one instruction changed. Addition:

    CalcAdd, HEX 0
             Load BaseA
             Store PtrA
             Load BaseB
             Store PtrB
             Load BaseRes
             Store PtrR
             Clear
             Store Index

    AddLoop, Load Index
             Subt Total
             Skipcond 000       / Index - Total < 0 -> keep going
             JumpI CalcAdd      / otherwise return
             LoadI PtrA
             Store TempA
             LoadI PtrB
             Add TempA
             StoreI PtrR
             ...                / increment Index and all three pointers
             Jump AddLoop

The loop bound is `Index - Total < 0`, so it runs exactly `Total` times (4 or 9) without a
separate counter. Subtraction replaces `Add TempA` with `Subt TempB`, loading B into
`TempB` first because MARIE's `Subt` takes a memory operand and the accumulator can only
hold one value at a time.

Because `BaseA` and `BaseB` are re-read from the resolved addresses at every call, and
`PtrA`/`PtrB` are local to the routine, repeated operations always start from the original
matrices.

### 6.4 Bonus — multiplication

`R[i][j] = Σ A[i][k] · B[k][j]`, three nested loops, all counters counting down:

| Loop | Counter | Pointer movement | Meaning |
|---|---|---|---|
| Row | `MulRowsLeft` = N | `MulRowA += N` | which row of A |
| Column | `MulColsLeft` = N | `MulColB += 1` | which column of B |
| Inner | `MulKLeft` = N | `MulPtrA += 1`, `MulPtrB += N` | walk A across, B down |

The inner loop walks A left-to-right (`+1`) and B top-to-bottom (`+N`), which is exactly
the row-times-column product. `MulPtrR` advances by 1 per stored cell, so results land in
row-major order.

Since MARIE has no `MUL`, each scalar product is repeated addition with sign handling:

    MulReadPair, LoadI MulPtrA
                 Store MulValueA
                 LoadI MulPtrB
                 Store MulCounter     / counter = B[k][j], may be negative
                 Clear
                 Store MulProduct

    MulScalarLoop, Load MulCounter
                   Skipcond 400       / counter = 0 -> finished
                   Jump MulCheckNeg
                   Jump MulScalarDone

    MulCheckNeg,   Load MulCounter
                   Skipcond 000       / counter < 0 -> subtract path
                   Jump MulPositive

    MulNegative,   Load MulProduct
                   Subt MulValueA     / product -= A[i][k]
                   Store MulProduct
                   Load MulCounter
                   Add One            / counter moves toward 0
                   Store MulCounter
                   Jump MulScalarLoop

    MulPositive,   Load MulProduct
                   Add MulValueA      / product += A[i][k]
                   Store MulProduct
                   Load MulCounter
                   Subt One           / counter moves toward 0
                   Store MulCounter
                   Jump MulScalarLoop

Driving the counter to zero from either side handles positive, negative and zero
multipliers with one loop and no sign flag. Cost is `|B[k][j]|` iterations per scalar
product, so the routine is O(N³ · |value|) rather than O(N³) — the price of having no
multiply instruction.

### 6.5 M4 — output

`PrintMatrix` first selects a header from `OpCode`, then prints the grid:

    PGrid,  Load Total
            Store RemTotal
            Load N
            Store RemRow
            Load BaseRes
            Store CurPtr

    GridLoop, Load RemTotal
              Skipcond 400
              Jump PrintElem
              Jump GridDone

    PrintElem, LoadI CurPtr
               Output
               Load Space
               Output
               ...                 / advance CurPtr, decrement RemTotal and RemRow
               Skipcond 400        / RemRow = 0 -> end of a row
               Jump GridLoop
               Load N
               Store RemRow
               Load NewLine
               Output
               Jump GridLoop

`RemRow` counts down from `N`; when it hits zero a newline is emitted and it is reloaded.
That is what preserves the row-and-column arrangement for both 2×2 and 3×3 without any
size-specific code. `GridDone` emits one final newline so the next menu starts on a fresh
line.

### 6.6 Data and strings

Every message is a run of `DEC` character codes terminated by `DEC 0`, printed by
`PrintAt`:

    PrintAt, HEX 0
             Store Ptr
    PLoop,   LoadI Ptr
             Skipcond 400      / 0 terminator -> return
             Jump PCont
             JumpI PrintAt
    PCont,   Output
             Load Ptr
             Add One
             Store Ptr
             Jump PLoop

One routine, one format, used by all four modules. M4's original fixed-length strings were
incompatible with M1's terminator scheme; this replaced both.

MARIE's `Output` prints the accumulator as a **decimal number**, so a message appears in
the output window as a column of ASCII codes (77 65 84 82 73 88 … for `MATRIX`). That is
correct behaviour, not a bug, and should be stated in the report.

---

## 7. MARIE techniques used

| Technique | Instruction | Used in | Why |
|---|---|---|---|
| Subroutine call | `JnS X` | all routines | stores return address in `X`, jumps to `X+1` |
| Subroutine return | `JumpI X` | all routines | jumps to the stored return address |
| Indirect load | `LoadI Ptr` | `ReadMat`, `CalcAdd/Sub`, `Multiply`, `PGrid` | array element access |
| Indirect store | `StoreI Ptr` | `ReadMat`, `CalcAdd/Sub`, `Multiply` | array element write |
| Address of label | `Load RefX` / `Subt LoadOp` | `Main` | no immediate addressing in MARIE |
| Equality test | `Subt k` + `Skipcond 400` | size check, menu dispatch | skip-if-zero |
| Less-than test | `Subt k` + `Skipcond 000` | all loops | skip-if-negative |
| Count-down loop | counter + `Skipcond 400` | 14 loops | no `for` construct |
| Zero-terminated string | `DEC 0` sentinel | all messages | no string type |

`Skipcond` semantics, for reference:

| Operand | Skips next instruction when |
|---|---|
| `000` | AC < 0 |
| `400` | AC = 0 |
| `800` | AC > 0 |

---

## 8. Worked traces

**2×2 addition**, A = [1 2; 3 4], B = [5 6; 7 8]. `Total = 4`. Four iterations of
`AddLoop`, `Index` = 0…3:

| Index | `PtrA` | `PtrB` | `TempA` | AC after `Add` | `Res` |
|---|---|---|---|---|---|
| 0 | `0x157` | `0x160` | 1 | 6 | `0x169` = 6 |
| 1 | `0x158` | `0x161` | 2 | 8 | `0x16A` = 8 |
| 2 | `0x159` | `0x162` | 3 | 10 | `0x16B` = 10 |
| 3 | `0x15A` | `0x163` | 4 | 12 | `0x16C` = 12 |

Printed as `6 8` newline `10 12`.

**2×2 multiplication**, same matrices. Cell (0,0): `MulPtrA` walks `0x157, 0x158` giving
1, 2; `MulPtrB` walks `0x160, 0x162` giving 5, 7. Products 1×5 = 5 and 2×7 = 14, sum 19.
Cell (0,1): `MulPtrB` starts at `0x161` → 6, 8; 1×6 + 2×8 = 22. Row 2 gives 43 and 50.

---

## 9. Testing

Open [marie.js.org](https://marie.js.org), paste `src/matrix-calculator.mas`, click
**Assemble**, then supply inputs one at a time and step or run.

| # | Case | Inputs in order | Expected output |
|---|---|---|---|
| 1 | 2×2 all operations | `2`, `1 2 3 4`, `5 6 7 8`, `1`, `2`, `4`, `3` | Add `6 8 / 10 12`; Sub `-4 -4 / -4 -4`; Mul `19 22 / 43 50` |
| 2 | 3×3 all operations | `3`, `1`…`9`, `9 8 7 6 5 4 3 2 1`, `4`, `1`, `2`, `3` | Mul `30 24 18 / 84 69 54 / 138 114 90`; Add all 10; Sub `-8 -6 -4 / -2 0 2 / 4 6 8` |
| 3 | Invalid size | `5`, then `2`, … | `Invalid size`, size asked again, program continues |
| 4 | Invalid menu choice | `2`, `1 2 3 4`, `5 6 7 8`, `9`, `3` | `INVALID CHOICE`, menu reappears, then `EXIT` |
| 5 | Negative elements | `2`, `-1 2 -3 4`, `5 -6 7 -8`, `1`, `2`, `4`, `3` | Add `4 -4 / 4 -4`; Sub `-6 8 / -10 12`; Mul `9 -10 / 13 -14` |
| 6 | Matrices unchanged | any sequence, then Exit | `MatA` still `1 2 3 4`, `MatB` still `5 6 7 8` |
