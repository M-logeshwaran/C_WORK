<div align="center">

<img src="./assets/c_hero.svg" alt="C_WORK animated banner showing 29 Basics programs, 4 DSA programs, and 33 total C files" width="100%" />

# C_WORK

**A step-by-step collection of 33 C programs covering fundamentals, arrays, matrices, sorting, and linked lists.**

![Language](https://img.shields.io/badge/Language-C%20(C99%2B)-00599C?style=flat-square&logo=c&logoColor=white)
![Compiler](https://img.shields.io/badge/Compiler-GCC%20%2F%20Clang-38bdf8?style=flat-square)
![Basics](https://img.shields.io/badge/BASICS-29%20programs-34d399?style=flat-square)
![DSA](https://img.shields.io/badge/DSA-4%20programs-fbbf24?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-a78bfa?style=flat-square)

[Quick Start](#-quick-start) · [Learning Path](#-learning-path) · [Folders](#-folders--file-map) · [Portability Notes](#-portability--known-quirks) · [Extend](#-how-to-use--improve)

</div>

---

## 📘 What is this?

**C_WORK** is a beginner-friendly practice repository containing **33 standalone C source files** organized in learning order:

- **29 fundamentals exercises** (`BASICS/STEP_1.c` through `STEP_29.c`) that build from `printf`/`scanf` and `if`/`else` up to loops, 1D arrays, binary search, string sorting, and 2D/3D matrices.
- **4 data structures & algorithms programs** (`DSA/`) covering **Bubble Sort**, **Insertion Sort**, **Selection Sort**, and a menu-driven **Singly Linked List** for student records.

Every program is self-contained (standard C library only — no third-party dependencies).

## 🧭 Which folder do I need?

- I am brand new to C and want short exercises in order -> [`BASICS/`](./BASICS/README.md) (`STEP_1.c` to `STEP_29.c`)
- I want to practice sorting algorithms -> [`DSA/SORTING/`](./DSA/SORTING/README.md) (`Bubble`, `Insertion`, `Selection`)
- I want a pointer & `malloc` linked list example -> [`DSA/LINKED_LIST/`](./DSA/LINKED_LIST/README.md) (`singly_link.c`)
- I want to browse all visual diagrams -> [`assets/`](./assets/README.md)

---

## 🚀 Quick Start

Install a C compiler (`gcc` via MinGW/MSYS2 on Windows, `sudo apt install gcc` on Ubuntu, or Xcode Command Line Tools on macOS), then clone and compile any file:

```bash
git clone https://github.com/M-logeshwaran/C_WORK.git
cd C_WORK
```

### Compile & run a Basics program

```bash
gcc -std=c99 -Wall -Wextra BASICS/STEP_1.c -o step1
./step1
```

On Windows PowerShell / CMD, run `step1.exe` instead of `./step1`.

### Compile programs that call `<math.h>` functions

On Linux and macOS, link the math library with `-lm` for `STEP_5.c` (`sqrt`) and `STEP_12.c` (`pow`):

```bash
gcc -std=c99 BASICS/STEP_5.c -lm -o step5 && ./step5
gcc -std=c99 BASICS/STEP_12.c -lm -o step12 && ./step12
```

### Compile & run a DSA program

```bash
gcc -std=c99 DSA/SORTING/BUBBLE_SORT.c -o bubble && ./bubble
gcc -std=c99 DSA/LINKED_LIST/singly_link.c -o linked_list && ./linked_list
```

---

## 🧱 Learning Path

<div align="center">
<img src="./assets/c_learning_path.svg" alt="Animated learning progression from STEP_1-8 I/O and decisions to DSA sorting and linked lists" width="100%" />
</div>

```mermaid
flowchart LR
    A["STEP 1-8
I/O & Decisions"] --> B["STEP 9-14
Loops & Number Logic"]
    B --> C["STEP 15-24
1D Arrays & Search"]
    C --> D["STEP 25-29
Strings & Matrices"]
    D --> E["DSA/SORTING
Bubble, Insertion, Selection"]
    E --> F["DSA/LINKED_LIST
Student Record List"]
```

---

## 📂 Folders & File Map

```text
C_WORK/
├── assets/                   # Animated SVG diagrams used in these READMEs
│   ├── c_hero.svg
│   ├── c_learning_path.svg
│   ├── c_linked_list.svg
│   ├── c_sorting_compare.svg
│   └── README.md
├── BASICS/                   # 29 sequential C fundamentals programs
│   ├── STEP_1.c .. STEP_29.c
│   └── README.md
├── DSA/                      # Data structures & algorithms
│   ├── LINKED_LIST/
│   │   ├── singly_link.c     # Menu-driven student singly linked list (209 lines)
│   │   └── README.md
│   ├── SORTING/
│   │   ├── BUBBLE_SORT.c     # Bubble sort with early-exit flag (45 lines)
│   │   ├── INSERTION_SORT.c  # Insertion sort (44 lines)
│   │   ├── SELECTION_SORT.c  # Selection sort (44 lines)
│   │   └── README.md
│   └── README.md
├── LICENSE                   # MIT License
└── README.md
```

| Folder | Files | What You Learn | Guide |
| :--- | :---: | :--- | :--- |
| `BASICS/` | 29 `.c` | `printf`/`scanf`, conditionals, `switch`, loops, number logic, 1D arrays, binary search, string sorting, 2D/3D matrices | [BASICS/README.md](./BASICS/README.md) |
| `DSA/SORTING/` | 3 `.c` | In-place comparison sorts (`Bubble`, `Insertion`, `Selection`) using C99 variable-length arrays | [DSA/SORTING/README.md](./DSA/SORTING/README.md) |
| `DSA/LINKED_LIST/` | 1 `.c` | `struct`, `malloc`/`free`, pointer chaining, CRUD menu operations | [DSA/LINKED_LIST/README.md](./DSA/LINKED_LIST/README.md) |
| `assets/` | 4 `.svg` | Pure SVG + SMIL animated diagrams (zero external dependencies) | [assets/README.md](./assets/README.md) |

---

## 💡 Portability & Known Quirks

Because these programs were written as real coursework/practice exercises, a few small quirks exist in the original code:

- **Windows-safe rename:** On the `DSA` branch the linked list file was named `singly>link.c`. The `>` character is invalid in Windows filenames, so on `main` it is saved as `DSA/LINKED_LIST/singly_link.c` with the exact same source code.
- **Unused `<conio.h>` header:** `BASICS/STEP_26.c` has `#include <conio.h>` even though it does not call any `conio.h` function. Linux/macOS GCC users should remove that line before compiling.
- **Variable-length arrays (VLAs):** Several programs (`STEP_19.c`, `STEP_21.c`, `STEP_24.c`, `STEP_26.c`–`STEP_29.c`, and all 3 sorting files) declare `int arr[n];` at runtime. Compile with GCC/Clang (`-std=c99` or newer); MSVC does not support C99 VLAs.
- **Original branch preservation:** All programs from the `BASICS` and `DSA` branches are consolidated here on `main`, while the original branches remain untouched for history.
- **Minor logic/print bugs documented per folder:** See [BASICS/README.md](./BASICS/README.md), [DSA/SORTING/README.md](./DSA/SORTING/README.md), and [DSA/LINKED_LIST/README.md](./DSA/LINKED_LIST/README.md) for exact notes (such as `scanf("%s", &op)` in `singly_link.c` and `while(mid!=0)` in `STEP_20.c`) so you can practice debugging them yourself.

---

## 🔧 How to Use & Improve

1. **Practice debugging with warnings on:** Compile with `gcc -std=c99 -Wall -Wextra -pedantic <file.c>` to catch subtle issues (missing `return` statements, unused headers, format-specifier mismatches).
2. **Refactor into functions:** Move repeated array input/print loops inside `BASICS/` into reusable `read_array()` and `print_array()` helpers.
3. **Add `O(n log n)` sorts:** Extend `DSA/SORTING/` with Merge Sort and Quick Sort, then time them against Bubble, Insertion, and Selection Sort on larger inputs.
4. **Upgrade the linked list:** Fix the menu input buffer (`scanf(" %c", &op)`), add `free_list()` cleanup before exit, and implement sorting by `mark` or `roll_no`.
5. **Add a `Makefile` or test suite:** Automate compiling all 33 programs and checking outputs with sample stdin files.

---

## 📄 License

This repository is licensed under the [MIT License](./LICENSE).
