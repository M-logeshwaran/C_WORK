# 📘 BASICS — 29 Sequential C Programs

This folder contains **29 beginner-to-intermediate C exercises** (`STEP_1.c` to `STEP_29.c`) arranged in the order you typically learn C: input/output, conditionals, loops, number problems, 1D arrays, binary search, string sorting, and 2D/3D matrices.

<div align="center">
<img src="../assets/c_learning_path.svg" alt="Animated C learning progression diagram" width="100%" />
</div>

---

## 🚀 How to Compile & Run

From the repository root:

```bash
# Standard file
gcc -std=c99 -Wall BASICS/STEP_1.c -o step1 && ./step1

# Files that call math.h functions (Linux/macOS need -lm)
gcc -std=c99 -Wall BASICS/STEP_5.c -lm -o step5 && ./step5
gcc -std=c99 -Wall BASICS/STEP_12.c -lm -o step12 && ./step12
```

On Windows PowerShell / CMD, run `step1.exe` instead of `./step1`.

---

## 📂 Complete Program Index

### Stage 1: I/O & Decisions (`STEP_1.c` – `STEP_8.c`)

| File | Lines | What It Does | Headers | Notes |
| :--- | :---: | :--- | :--- | :--- |
| [`STEP_1.c`](./STEP_1.c) | 13 | Reads two integers and prints their sum | `stdio.h` | First `scanf`/`printf` exercise |
| [`STEP_2.c`](./STEP_2.c) | 22 | Checks if a number is positive, negative, or zero | `stdio.h` | `if` / `else if` / `else` |
| [`STEP_3.c`](./STEP_3.c) | 26 | Finds the largest of three numbers (`A`, `B`, `C`) | `stdio.h` | Compound comparisons |
| [`STEP_4.c`](./STEP_4.c) | 26 | Converts a student's mark into a grade | `stdio.h` | Range checks (`mark>=90 && mark<=100`, etc.) |
| [`STEP_5.c`](./STEP_5.c) | 25 | Checks whether three angles can form a triangle | `stdio.h`, `math.h` | Calls `sqrt()` -> link with `-lm` on Linux/macOS |
| [`STEP_6.c`](./STEP_6.c) | 22 | Checks whether a given year is a leap year | `stdio.h` | Modulo rules (`%100`, `%400`, `%4`) |
| [`STEP_7.c`](./STEP_7.c) | 37 | Two-number calculator using `if` / `else if` | `stdio.h` | Reads `num1`, `num2`, and operator `op` |
| [`STEP_8.c`](./STEP_8.c) | 31 | Two-number calculator using `switch` | `stdio.h` | Same task as `STEP_7.c` with `switch` |

### Stage 2: Loops & Number Logic (`STEP_9.c` – `STEP_14.c`)

| File | Lines | What It Does | Headers | Notes |
| :--- | :---: | :--- | :--- | :--- |
| [`STEP_9.c`](./STEP_9.c) | 27 | Inspects even/odd numbers across a range `[a, b]` | `stdio.h` | Tracks sums and counts with a `for` loop |
| [`STEP_10.c`](./STEP_10.c) | 21 | Reads roll number and 5 subject marks for `n` students | `stdio.h` | `math`, `cs`, `phy`, `chem`, `eng` |
| [`STEP_11.c`](./STEP_11.c) | 20 | Calculates factorial of a number | `stdio.h`, `math.h` | Loop accumulator (`fact=1`); `<math.h>` unused |
| [`STEP_12.c`](./STEP_12.c) | 30 | Checks whether a number is an Armstrong number | `stdio.h`, `math.h` | Calls `pow()` -> link with `-lm` on Linux/macOS |
| [`STEP_13.c`](./STEP_13.c) | 33 | Finds prime/composite numbers in range `[a, b]` | `stdio.h`, `math.h` | Nested loop divisor check; `<math.h>` unused |
| [`STEP_14.c`](./STEP_14.c) | 36 | Prints multiplication tables across columns | `stdio.h`, `math.h` | Uses `for` and `while`; `<math.h>` unused |

### Stage 3: 1D Arrays & Searching (`STEP_15.c` – `STEP_24.c`)

| File | Lines | What It Does | Headers | Notes |
| :--- | :---: | :--- | :--- | :--- |
| [`STEP_15.c`](./STEP_15.c) | 20 | Computes average height of students using `a[50]` | `stdio.h`, `math.h` | Fixed-size array; `<math.h>` unused |
| [`STEP_16.c`](./STEP_16.c) | 51 | Finds largest and smallest elements via nested loops | `stdio.h`, `math.h` | `O(n²)` comparison approach; `<math.h>` unused |
| [`STEP_17.c`](./STEP_17.c) | 31 | Finds max and min elements in a single linear pass | `stdio.h`, `math.h` | Improved `O(n)` version of `STEP_16.c`; `<math.h>` unused |
| [`STEP_18.c`](./STEP_18.c) | 36 | Inserts an element at a 1-based position in `a[100]` | `stdio.h`, `math.h` | Shifts elements right; `<math.h>` unused |
| [`STEP_19.c`](./STEP_19.c) | 33 | Deletes an element at a 1-based position in VLA `a[n]` | `stdio.h`, `math.h` | Shifts elements left; `<math.h>` unused |
| [`STEP_20.c`](./STEP_20.c) | 43 | Binary search on a sorted ascending array | `stdio.h`, `math.h` | Known quirk: `while(mid!=0)` should be `while(low<=max)` |
| [`STEP_21.c`](./STEP_21.c) | 61 | Finds max, second max, and checks for duplicates | `stdio.h` | Uses C99 VLA `arr[n]` |
| [`STEP_22.c`](./STEP_22.c) | 30 | Counts palindrome numbers in an array | `stdio.h`, `math.h` | Digit reversal loop; `<math.h>` unused |
| [`STEP_23.c`](./STEP_23.c) | 32 | Counts prime numbers in an array | `stdio.h`, `math.h` | Nested divisor check; `<math.h>` unused |
| [`STEP_24.c`](./STEP_24.c) | 40 | Finds longest streak of continuous even numbers | `stdio.h` | Uses C99 VLA `arr[a]` |

### Stage 4: Strings, 2D & 3D Matrices (`STEP_25.c` – `STEP_29.c`)

| File | Lines | What It Does | Headers | Notes |
| :--- | :---: | :--- | :--- | :--- |
| [`STEP_25.c`](./STEP_25.c) | 39 | Sorts characters of a string in ascending/descending order | `stdio.h`, `stdlib.h`, `string.h` | Uses `char a[100]` |
| [`STEP_26.c`](./STEP_26.c) | 30 | Reads and displays a 2D matrix (`row × col`) | `stdio.h`, `conio.h` | Remove unused `#include <conio.h>` on Linux/macOS |
| [`STEP_27.c`](./STEP_27.c) | 61 | Reads a matrix and prints its transpose | `stdio.h` | Uses C99 2D VLA |
| [`STEP_28.c`](./STEP_28.c) | 91 | Two-matrix display, transpose, sum, and multiplication | `stdio.h`, `math.h` | Loops use `r` for columns in sum/multiply (square matrices only); `<math.h>` unused |
| [`STEP_29.c`](./STEP_29.c) | 80 | Sorts array, prints distinct elements, then 3D array I/O | `stdio.h` | Combines 1D dedup + 3D `arr1[row][col][face]` |

---

## 💡 Ideas to Practice Further

- Remove unused `#include <math.h>` lines and the unused `#include <conio.h>` in `STEP_26.c`.
- Fix `STEP_20.c`'s binary search loop condition from `while(mid!=0)` to `while(low<=max)`.
- Update `STEP_28.c` so matrix sum uses `c` for columns and multiplication supports non-square compatible dimensions (`r1 × c1` by `r2 × c2` where `c1 == r2`).
- Rewrite `STEP_1`–`STEP_29` using helper functions and add bounds checks on array sizes and positions.
