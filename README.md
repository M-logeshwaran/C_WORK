<p align="center">
  <img src="./assets/banner.svg" alt="C_WORK Animated Banner" width="100%" />
</p>

# C_WORK
## C Programming Fundamentals, Matrix Operations & Data Structures

[![Language](https://img.shields.io/badge/Language-C_(C99%2FC11)-00599C.svg?style=flat-square&logo=c)](https://en.cppreference.com/w/c)
[![Compiler](https://img.shields.io/badge/Compiler-GCC_%7C_Clang-4EAA25.svg?style=flat-square)](https://gcc.gnu.org/)
[![Basics](https://img.shields.io/badge/BASICS_Branch-29_Exercises-38BDF8.svg?style=flat-square)](https://github.com/M-logeshwaran/C_WORK/tree/BASICS)
[![DSA](https://img.shields.io/badge/DSA_Branch-4_Implementations-818CF8.svg?style=flat-square)](https://github.com/M-logeshwaran/C_WORK/tree/DSA)
[![Platform](https://img.shields.io/badge/Platform-Windows_%7C_Linux_%7C_macOS-lightgrey.svg?style=flat-square)](#6-compilation--execution-guide)

---

## Table of Contents
1. [Executive Summary & Learning Objective](#1-executive-summary--learning-objective)
2. [Implementation Taxonomy](#2-implementation-taxonomy)
3. [System & Learning Architecture](#3-system--learning-architecture)
4. [End-to-End Execution Flow](#4-end-to-end-execution-flow)
5. [Branch Architecture & Repository Structure](#5-branch-architecture--repository-structure)
6. [Compilation & Execution Guide](#6-compilation--execution-guide)
7. [BASICS Branch — Complete File Inventory (STEP_1 to STEP_29)](#7-basics-branch--complete-file-inventory-step_1-to-step_29)
8. [DSA Branch — Data Structures & Algorithms Breakdown](#8-dsa-branch--data-structures--algorithms-breakdown)
9. [Time & Space Complexity Reference](#9-time--space-complexity-reference)
10. [Known Notes & Compatibility Troubleshooting](#10-known-notes--compatibility-troubleshooting)
11. [Developer Navigation Guide](#11-developer-navigation-guide)
12. [Status & License](#12-status--license)

---

## 1. Executive Summary & Learning Objective

**C_WORK** is a structured, progressive C programming repository documenting hands-on mastery from first-principles console I/O and control flow through multi-dimensional arrays, string manipulation, dynamic memory linked lists, and foundational sorting algorithms.

Instead of storing everything in a single flat folder, the repository organizes code cleanly across **dedicated Git branches**:
- **`main`**: Repository overview, animated architecture visuals, and complete cross-branch documentation.
- **`BASICS`**: 29 sequential, self-contained C programs (`STEP_1.c` through `STEP_29.c`) covering arithmetic, conditionals, loops, number theory, 1D arrays, string sorting, and 2D matrix math.
- **`DSA`**: Core Data Structures & Algorithms implementations separated into `LINKED_LIST/` (dynamic student record singly linked list) and `SORTING/` (Bubble, Insertion, and Selection Sort).

<p align="center">
  <img src="./assets/architecture.svg" alt="C_WORK Live Flow Architecture" width="100%" />
</p>

---

## 2. Implementation Taxonomy

All programs in this repository follow these classification tags:

- `[IMPLEMENTED]`: Complete, standalone C source file with interactive `stdin`/`stdout` prompts.
- `[CONSOLE I/O]`: Uses standard `stdio.h` (`printf` / `scanf`) for user-driven testing.
- `[DYNAMIC MEMORY]`: Uses `malloc` / pointer manipulation on heap-allocated `struct` nodes.
- `[PLATFORM NOTE]`: Contains legacy Windows header (`<conio.h>`) or filename character requiring minor handling on Linux/macOS.

---

## 3. System & Learning Architecture

```mermaid
flowchart TD
    subgraph MAIN_BRANCH ["main Branch (Documentation Hub)"]
        ROOT_README["README.md (Complete Overview)"]
        ASSETS["assets/ (banner.svg & architecture.svg)"]
    end

    subgraph BASICS_BRANCH ["BASICS Branch (29 Progressive Exercises)"]
        IO["Stage 1: I/O & Conditionals (STEP_1 - STEP_8)"]
        LOOPS["Stage 2: Loops & Number Theory (STEP_9 - STEP_14)"]
        ARRAYS["Stage 3: 1D Arrays & Search (STEP_15 - STEP_24)"]
        STRINGS["Stage 4: String Manipulation (STEP_25)"]
        MATRIX["Stage 5: 2D Matrices & Advanced Array (STEP_26 - STEP_29)"]
    end

    subgraph DSA_BRANCH ["DSA Branch (Data Structures & Algorithms)"]
        LL["LINKED_LIST/singly>link.c (Student CRUD List)"]
        BS["SORTING/BUBBLE_SORT.c"]
        IS["SORTING/INSERTION_SORT.c"]
        SS["SORTING/SELECTION_SORT.c"]
    end

    ROOT_README --> BASICS_BRANCH
    ROOT_README --> DSA_BRANCH
    IO --> LOOPS --> ARRAYS --> STRINGS --> MATRIX --> LL & BS & IS & SS
```

---

## 4. End-to-End Execution Flow

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer / Learner
    participant Git as Git Repository
    participant GCC as GCC / Clang Compiler
    participant Bin as Compiled Executable

    Dev->>Git: git checkout BASICS (or DSA)
    Dev->>GCC: gcc -std=c11 -Wall <program>.c -lm -o app
    GCC-->>Dev: Binary artifact (app)
    Dev->>Bin: ./app
    Bin->>Dev: Interactive printf() prompt
    Dev->>Bin: User input via scanf()
    Bin-->>Dev: Computed result / sorted output / list display
```

---

## 5. Branch Architecture & Repository Structure

```text
C_WORK/
├── [branch: main]
│   ├── README.md                       # Master cross-branch documentation
│   └── assets/
│       ├── banner.svg                  # Animated UI hero banner
│       └── architecture.svg            # Animated pipeline flow diagram
│
├── [branch: BASICS]
│   ├── README.md                       # Detailed BASICS branch guide
│   ├── STEP_1.c  .. STEP_8.c           # Arithmetic, conditionals, switch calculators
│   ├── STEP_9.c  .. STEP_14.c          # Loops, factorials, Armstrong, primes, tables
│   ├── STEP_15.c .. STEP_24.c          # 1D array aggregation, search, prime/palindrome filters
│   ├── STEP_25.c                       # String sorting (ascending & descending)
│   └── STEP_26.c .. STEP_29.c          # 2D matrix input/display/ops & array sorting
│
└── [branch: DSA]
    ├── README.md                       # Detailed DSA branch guide
    ├── LINKED_LIST/
    │   └── singly>link.c               # Student record singly linked list (209 lines)
    └── SORTING/
        ├── BUBBLE_SORT.c               # Bubble Sort implementation (45 lines)
        ├── INSERTION_SORT.c            # Insertion Sort implementation (44 lines)
        └── SELECTION_SORT.c            # Selection Sort implementation (44 lines)
```

---

## 6. Compilation & Execution Guide

### Prerequisites
- **GCC** (`gcc --version`) or **Clang** on Linux, macOS, or Windows (MinGW / WSL).
- Standard C libraries (`stdio.h`, `stdlib.h`, `string.h`, `math.h`).

### Clone & Switch Branches
```bash
git clone https://github.com/M-logeshwaran/C_WORK.git
cd C_WORK

# Explore C fundamentals
git checkout BASICS

# Explore Data Structures & Algorithms
git checkout DSA
```

### Compile & Run Any Program
```bash
# General compilation command (include -lm if math.h is used)
gcc -std=c11 -Wall STEP_12.c -lm -o step12 && ./step12

# DSA sorting example
gcc -std=c11 -Wall SORTING/BUBBLE_SORT.c -o bubble && ./bubble

# DSA linked list example (quote filename because of '>')
gcc -std=c11 -Wall "LINKED_LIST/singly>link.c" -o linked_list && ./linked_list
```

---

## 7. BASICS Branch — Complete File Inventory (`STEP_1` to `STEP_29`)

| File | Lines | Category | Functional Summary | Status |
| :--- | :---: | :--- | :--- | :---: |
| `STEP_1.c` | 13 | Basic I/O | Reads two integers and prints their sum (`a + b`) | `[IMPLEMENTED]` |
| `STEP_2.c` | 22 | Conditionals | Checks whether a number is positive, negative, or zero | `[IMPLEMENTED]` |
| `STEP_3.c` | 26 | Conditionals | Finds the largest among three integers (`A`, `B`, `C`) | `[IMPLEMENTED]` |
| `STEP_4.c` | 26 | Conditionals | Computes student grade band (A / B / C / ...) from marks | `[IMPLEMENTED]` |
| `STEP_5.c` | 25 | Geometry / Math | Validates triangle angle sum and computes area from 3 sides (`math.h`) | `[IMPLEMENTED]` |
| `STEP_6.c` | 22 | Conditionals | Checks if a given year is a leap year (`% 4`, `% 100`, `% 400`) | `[IMPLEMENTED]` |
| `STEP_7.c` | 37 | Calculator | Arithmetic calculator (`+`, `-`, `*`, `/`) using conditional branching | `[IMPLEMENTED]` |
| `STEP_8.c` | 31 | Calculator | Streamlined arithmetic calculator (`+`, `-`, `*`, `/`) | `[IMPLEMENTED]` |
| `STEP_9.c` | 27 | Loops | Classifies and counts even and odd numbers across a range | `[IMPLEMENTED]` |
| `STEP_10.c` | 21 | Loops | Multi-student marks entry (Math, CS, Phy, Chem, Eng) & total calculation | `[IMPLEMENTED]` |
| `STEP_11.c` | 20 | Loops / Math | Computes factorial of an input integer | `[IMPLEMENTED]` |
| `STEP_12.c` | 30 | Number Theory | Checks whether an input number is an Armstrong number | `[IMPLEMENTED]` |
| `STEP_13.c` | 33 | Number Theory | Classifies and counts prime vs. composite numbers in range `[a, b]` | `[IMPLEMENTED]` |
| `STEP_14.c` | 36 | Nested Loops | Prints formatted multiplication tables for a custom column range | `[IMPLEMENTED]` |
| `STEP_15.c` | 20 | 1D Arrays | Reads student heights into an array and computes average height | `[IMPLEMENTED]` |
| `STEP_16.c` | 51 | 1D Arrays | Finds largest and smallest elements inside a user-defined array | `[IMPLEMENTED]` |
| `STEP_17.c` | 31 | 1D Arrays | Compact min/max finder across an integer array | `[IMPLEMENTED]` |
| `STEP_18.c` | 36 | 1D Arrays | Array traversal, indexing, and formatted display | `[IMPLEMENTED]` |
| `STEP_19.c` | 33 | 1D Arrays | Variable-length array (VLA) input and display operations | `[IMPLEMENTED]` |
| `STEP_20.c` | 43 | Searching | Searches a sorted ascending array for a target element | `[IMPLEMENTED]` |
| `STEP_21.c` | 61 | 1D Arrays | Finds both the first largest and second largest values in an array | `[IMPLEMENTED]` |
| `STEP_22.c` | 30 | 1D Arrays | Counts how many palindrome numbers appear in an integer array | `[IMPLEMENTED]` |
| `STEP_23.c` | 32 | 1D Arrays | Counts prime and composite elements inside an integer array | `[IMPLEMENTED]` |
| `STEP_24.c` | 40 | 1D Arrays | Computes maximum length of consecutive even numbers in an array | `[IMPLEMENTED]` |
| `STEP_25.c` | 39 | Strings | Sorts characters of an input string in ascending & descending order | `[IMPLEMENTED]` |
| `STEP_26.c` | 30 | 2D Matrices | Reads and prints a user-sized `row x col` matrix | `[PLATFORM NOTE]` |
| `STEP_27.c` | 61 | 2D Matrices | Extended 2D matrix input, formatting, and manipulation | `[IMPLEMENTED]` |
| `STEP_28.c` | 91 | 2D Matrices | Dual matrix input (`r x c`) and matrix computation | `[IMPLEMENTED]` |
| `STEP_29.c` | 80 | Arrays / Sorting | Reads an integer array and performs full array sorting | `[IMPLEMENTED]` |

---

## 8. DSA Branch — Data Structures & Algorithms Breakdown

```mermaid
flowchart LR
    subgraph LL ["LINKED_LIST/singly>link.c"]
        HEAD["head -> struct student"] --> N1["roll_no | name | mark | next"] --> N2["roll_no | name | mark | next"] --> NULL_NODE["NULL"]
    end

    subgraph SORT ["SORTING/"]
        B["BUBBLE_SORT.c\nAdjacent Swaps"]
        I["INSERTION_SORT.c\nSorted Prefix Insert"]
        S["SELECTION_SORT.c\nMin-Index Select"]
    end
```

| File | Lines | Structure / Algorithm | Description |
| :--- | :---: | :--- | :--- |
| `LINKED_LIST/singly>link.c` | 209 | Singly Linked List | Menu-driven student database using `struct student { int roll_no; char name[20]; int mark; struct student *next; }` with node insertion and traversal |
| `SORTING/BUBBLE_SORT.c` | 45 | Bubble Sort | Reads `n` elements and sorts ascending by repeatedly swapping adjacent out-of-order pairs |
| `SORTING/INSERTION_SORT.c` | 44 | Insertion Sort | Reads `n` elements and inserts each element into its proper position inside the sorted prefix |
| `SORTING/SELECTION_SORT.c` | 44 | Selection Sort | Reads `n` elements and selects the minimum element in each pass to place at the sorted boundary |

---

## 9. Time & Space Complexity Reference

| Algorithm | Best Time | Average Time | Worst Time | Extra Space |
| :--- | :---: | :---: | :---: | :---: |
| **Bubble Sort** (`BUBBLE_SORT.c`) | `O(n)` / `O(n²)` | `O(n²)` | `O(n²)` | `O(1)` |
| **Insertion Sort** (`INSERTION_SORT.c`) | `O(n)` | `O(n²)` | `O(n²)` | `O(1)` |
| **Selection Sort** (`SELECTION_SORT.c`) | `O(n²)` | `O(n²)` | `O(n²)` | `O(1)` |
| **Singly Linked List Traversal** (`singly>link.c`) | `O(n)` | `O(n)` | `O(n)` | `O(1)` |

---

## 10. Known Notes & Compatibility Troubleshooting

1. **`<conio.h>` on Linux/macOS (`BASICS/STEP_26.c`)**:
   - `conio.h` is a Windows/DOS header and is not available in standard GCC on Linux. Comment out `#include <conio.h>` when compiling on Unix-like systems.
2. **Special character `>` in filename (`DSA/LINKED_LIST/singly>link.c`)**:
   - Always quote the path in Bash/Zsh (`"LINKED_LIST/singly>link.c"`) so the shell does not interpret `>` as output redirection.
3. **Math library linking**:
   - Pass `-lm` to `gcc` when compiling files that include `<math.h>` (e.g., `STEP_5.c`, `STEP_12.c`, `STEP_28.c`).
4. **Windows filename restriction**:
   - On Windows NTFS, `>` is a reserved character; rename `singly>link.c` locally to `singly_link.c` if checking out on Windows.

---

## 11. Developer Navigation Guide

- **Need beginner C syntax & loops?** Switch to branch `BASICS` and start at `STEP_1.c` through `STEP_14.c`.
- **Need array & matrix problem practice?** Switch to branch `BASICS` and open `STEP_15.c` through `STEP_29.c`.
- **Need linked list pointer practice?** Switch to branch `DSA` and inspect `LINKED_LIST/singly>link.c`.
- **Need sorting algorithm implementations?** Switch to branch `DSA` and inspect `SORTING/`.

---

## 12. Status & License

> [!NOTE]
> Maintained as part of **M-logeshwaran**'s personal programming learning & practice archive. All programs are educational implementations open for study and reference.
