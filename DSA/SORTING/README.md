# 📊 Sorting Algorithms (`DSA/SORTING/`)

Three classic in-place comparison sorts written in standard C99 using runtime variable-length arrays (`int arr[a];`). Each program asks for the array length and values, prints the array before sorting, runs the algorithm, and prints the sorted output.

<div align="center">
<img src="../../assets/c_sorting_compare.svg" alt="Comparison of Bubble Sort, Insertion Sort, and Selection Sort" width="100%" />
</div>

---

## 📂 Files & Complexity

| File | Lines | Key Mechanism | Best | Average | Worst | Extra Space |
| :--- | :---: | :--- | :---: | :---: | :---: | :---: |
| [`BUBBLE_SORT.c`](./BUBBLE_SORT.c) | 45 | Repeated adjacent swaps with early-exit flag `b` | `O(n)` | `O(n²)` | `O(n²)` | `O(1)` |
| [`INSERTION_SORT.c`](./INSERTION_SORT.c) | 44 | Picks `num = arr[i]`, shifts larger sorted items right | `O(n)` | `O(n²)` | `O(n²)` | `O(1)` |
| [`SELECTION_SORT.c`](./SELECTION_SORT.c) | 44 | Scans unsorted suffix for minimum index `pos`, swaps once | `O(n²)` | `O(n²)` | `O(n²)` | `O(1)` |

---

## 🧱 How Each Algorithm Flows

```mermaid
flowchart LR
    IN["Input n & arr[n]"] --> B["Bubble Sort
Swap neighbors until flag b == 0"]
    IN --> I["Insertion Sort
Shift sorted prefix right, place key"]
    IN --> S["Selection Sort
Find min in i..n-1, swap with arr[j]"]
    B --> OUT["Print Sorted Array"]
    I --> OUT
    S --> OUT
```

---

## 🚀 Compile & Run

```bash
gcc -std=c99 -Wall DSA/SORTING/BUBBLE_SORT.c -o bubble && ./bubble
gcc -std=c99 -Wall DSA/SORTING/INSERTION_SORT.c -o insertion && ./insertion
gcc -std=c99 -Wall DSA/SORTING/SELECTION_SORT.c -o selection && ./selection
```

---

## 💡 Known Minor Quirks (Good Starter Fixes)

- **`BUBBLE_SORT.c`:** Prints literal `"/n"` instead of `"
"` on the final line.
- **`INSERTION_SORT.c`:** `printf("Enter at [ %d ] INDEX : ");` is missing the `i` argument, so it prints an uninitialized placeholder value.
- **`SELECTION_SORT.c`:** Print labels say `"BEFORE BUBBLE SORT"` / `"AFTER BUBBLE SORTED"` (copy-paste typo) and the final line prints literal `"/n"`.
- **Headers:** All three include `<stdlib.h>` and `<string.h>` even though only `<stdio.h>` is needed.
- **Next step:** Add `MERGE_SORT.c` and `QUICK_SORT.c`, and count swaps/comparisons inside each program to compare performance empirically.
