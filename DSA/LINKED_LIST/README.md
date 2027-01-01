# 🔗 Singly Linked List (`DSA/LINKED_LIST/`)

A menu-driven student record manager implemented with dynamic heap allocation (`malloc` / `free`) and pointer chaining.

> **Filename note:** On the original `DSA` branch this file was named `singly>link.c`. Because `>` is illegal in Windows filenames, it is stored here as [`singly_link.c`](./singly_link.c) with unchanged contents.

<div align="center">
<img src="../../assets/c_linked_list.svg" alt="Animated singly linked list memory diagram" width="100%" />
</div>

---

## 📂 File & Data Structure

| File | Lines | Headers | Node Struct |
| :--- | :---: | :--- | :--- |
| [`singly_link.c`](./singly_link.c) | 209 | `stdio.h`, `stdlib.h`, `string.h` | `struct student { int roll_no; char name[20]; int mark; struct student* next; };` |

Global pointer: `struct student* head = NULL;`

---

## 🧱 Program Flow

```mermaid
flowchart TD
    START["Start main()"] --> INIT["Read initial n students
Append nodes via createStudent()"]
    INIT --> DISP["display() initial list"]
    DISP --> MENU{"Menu Loop
Enter operation"}
    MENU -->|1| INS["insertAtPos(pos)
Insert one or more nodes"]
    MENU -->|2| DEL["node_roll() + DeleteByRoll(roll)
Remove by roll number"]
    MENU -->|3| SRC["searchByroll(roll)
Linear search by roll_no"]
    MENU -->|4| SHW["display()
Print all student records"]
    MENU -->|5| CNT["nodeCount()
Count total nodes"]
    MENU -->|Any other key| EXIT["Close menu & exit"]
    INS --> MENU
    DEL --> MENU
    SRC --> MENU
    SHW --> MENU
    CNT --> MENU
```

---

## 📘 Functions in `singly_link.c`

| Function | Purpose |
| :--- | :--- |
| `createStudent(int roll_no, char name[], int mark)` | Allocates a new `struct student` node on the heap with `malloc`, copies fields, sets `next = NULL` |
| `display()` | Traverses from `head` to `NULL` and prints index, `roll_no`, `name`, and `mark` for each node |
| `insertAtPos(int pos)` | Prompts for student data and inserts at 1-based position `pos` (handles `pos == 1` at `head` or traverses to `pos - 1`) |
| `DeleteByRoll(int roll_no)` | Deletes the first node matching `roll_no` (handles empty list, head deletion, middle/tail deletion, and not-found message) and calls `free()` |
| `searchByroll(int roll_no)` | Linearly searches for `roll_no` and prints the student record if found |
| `nodeCount()` | Traverses the list and returns the total number of nodes |
| `node_roll()` | Prints all currently stored `roll_no` values before deletion |
| `main()` | Reads initial student nodes, then runs the interactive menu loop (`1`–`5`, any other key to exit) |

---

## 🚀 Compile & Run

```bash
gcc -std=c99 -Wall DSA/LINKED_LIST/singly_link.c -o linked_list
./linked_list
```

Sample interaction:
1. Enter the initial number of students (e.g., `2`).
2. Enter each student as `roll_no Name Mark` (single-word name, max 19 characters, e.g., `101 Asha 92`).
3. Choose menu option `1`–`5`, or any other character to exit.

---

## 💡 Known Bugs & Improvement Ideas

Reading this code with `gcc -Wall` highlights great real-world C improvements:

1. **Menu input buffer overflow:** `char op; scanf("%s", &op);` writes a null-terminated string into a single `char`. Change it to `scanf(" %c", &op);`.
2. **Missing return in `node_roll()`:** Declared as `int node_roll()` without a `return` statement. Change its return type to `void`.
3. **Empty-list guard in `insertAtPos(pos)`:** If `head == NULL` and `pos != 1`, `temp->next` dereferences `NULL`. Check `if (pos == 1 || head == NULL)` first.
4. **Input width limit on `name`:** Use `scanf("%d %19s %d", &roll_no, name, &mark);` so names longer than 19 characters cannot overflow `char name[20]`.
5. **Memory cleanup & `malloc` check:** Check if `createStudent()` returns `NULL`, and free all remaining nodes before exiting `main()`.
