# Spes181 — MARIE Matrix Calculator

Computer Architecture — Project 2
Deadline: 17 December 2026
Repository: `AnasAbdelraouf128/Spes181---MARIE`

A matrix calculator written entirely in MARIE Assembly Language. The user chooses a
matrix size, enters two square matrices, and then performs addition, subtraction or
multiplication from a menu. Every result is printed back to the output window.

The whole project is one file: `src/matrix-calculator.mas`. It assembles to **575
memory words** (addresses `0x000`–`0x23E`) and runs unmodified on
[marie.js.org](https://marie.js.org).

---

## 1. What the program does

1. Prints a title.
2. Asks for the matrix size. Only `2` or `3` is accepted; anything else prints
   `INVALID SIZE:` and asks again.
3. Computes the element count `N x N` by repeated addition (no multiply instruction
   is used for this).
4. Reads `N x N` values into `MatA`, then `N x N` values into `MatB`.
5. Shows the menu `1 ADD 2 SUB 3 EXIT 4 MUL:` and dispatches on the choice.
6. Prints the result matrix, one row per line, then returns to the menu.
7. Choice `3` prints `BYE` and halts.

## 2. Requirement coverage

| Requirement | Where it is implemented |
|---|---|
| Read a matrix size from the user | `AskSize`, `Chk3`, `BadSize` |
| Validate the size (2 or 3 only) | `Chk3` / `BadSize` |
| Store two matrices in memory | `MatA` at `0x157`, `MatB` at `0x160` |
| Matrix addition | `CalcAdd` |
| Matrix subtraction | `CalcSub` |
| Matrix multiplication | `Multiply` + `MulHelper` |
| Print a matrix | `PrintMatrix` |
| Menu-driven repetition | `Menu` and the `MChk*` chain |
| Single entry point, single `Halt` | `Jump Main` at `0x000`, `DoExit` at `0x076` |
| No floating point, integers only | all arithmetic is `Add` / `Subt` |

## 3. Repository layout

