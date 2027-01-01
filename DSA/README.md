# 🧱 DSA — Data Structures & Algorithms in C

This folder moves beyond standalone exercises into **core algorithms and dynamic heap memory**. It holds **4 C programs** split into two focused subfolders.

```mermaid
flowchart TD
    DSA["DSA/"] --> SORT["SORTING/
3 in-place array sorts"]
    DSA --> LL["LINKED_LIST/
1 singly linked list app"]
    SORT --> B["BUBBLE_SORT.c"]
    SORT --> I["INSERTION_SORT.c"]
    SORT --> S["SELECTION_SORT.c"]
    LL --> SL["singly_link.c
Student Record Manager"]
```

---

## 📂 Subfolders

| Folder | Files | Focus | Guide |
| :--- | :---: | :--- | :--- |
| [`SORTING/`](./SORTING/README.md) | 3 `.c` | Bubble, Insertion, and Selection Sort (`O(n²)`, `O(1)` space) | [SORTING/README.md](./SORTING/README.md) |
| [`LINKED_LIST/`](./LINKED_LIST/README.md) | 1 `.c` | Dynamic `struct student` singly linked list with `malloc`/`free` | [LINKED_LIST/README.md](./LINKED_LIST/README.md) |

---

## 📊 Visual Overviews

### Sorting Comparison

<div align="center">
<img src="../assets/c_sorting_compare.svg" alt="Animated comparison of Bubble Sort, Insertion Sort, and Selection Sort" width="100%" />
</div>

### Singly Linked List Structure

<div align="center">
<img src="../assets/c_linked_list.svg" alt="Animated singly linked list pointer chain for student records" width="100%" />
</div>

---

## 🚀 Quick Compile

```bash
gcc -std=c99 DSA/SORTING/BUBBLE_SORT.c -o bubble && ./bubble
gcc -std=c99 DSA/SORTING/INSERTION_SORT.c -o insertion && ./insertion
gcc -std=c99 DSA/SORTING/SELECTION_SORT.c -o selection && ./selection
gcc -std=c99 DSA/LINKED_LIST/singly_link.c -o linked_list && ./linked_list
```
