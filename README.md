# LEETCODE-Arrays-3446--II-
The function is sorting each diagonal of a square matrix (`n x n`) depending on whether it’s **main-diagonal or below (i ≥ j)** or **above (i < j)**:

* If diagonal index `(i - j) >= 0` → sort ascending.
* Else (above main diagonal) → sort descending.

---

### Example Input

Suppose:

```java
int[][] grid = {
    {4, 3, 1},
    {2, 5, 7},
    {6, 8, 9}
};
```

Here `n = 3`.

---

### Step 1: Group elements by diagonals (i - j)

* (0,0): diag = 0 → maps\[0] = \[4]

* (0,1): diag = -1 → maps\[-1] = \[3]

* (0,2): diag = -2 → maps\[-2] = \[1]

* (1,0): diag = 1 → maps\[1] = \[2]

* (1,1): diag = 0 → maps\[0] = \[4,5]

* (1,2): diag = -1 → maps\[-1] = \[3,7]

* (2,0): diag = 2 → maps\[2] = \[6]

* (2,1): diag = 1 → maps\[1] = \[2,8]

* (2,2): diag = 0 → maps\[0] = \[4,5,9]

👉 Final `maps`:

```
-2 → [1]
-1 → [3,7]
 0 → [4,5,9]
 1 → [2,8]
 2 → [6]
```

---

### Step 2: Sort diagonals

* diag = -2 (<0) → sort desc → \[1] (only 1 element)
* diag = -1 (<0) → sort desc → \[7,3]
* diag = 0 (≥0) → sort asc → \[4,5,9]
* diag = 1 (≥0) → sort asc → \[2,8]
* diag = 2 (≥0) → sort asc → \[6]

👉 After sorting:

```
-2 → [1]
-1 → [7,3]
 0 → [4,5,9]
 1 → [2,8]
 2 → [6]
```

---

### Step 3: Refill grid (removing from end of each list)

We traverse row by row, col by col.

* (0,0): diag=0 → take last from \[4,5,9] → put **9** → list becomes \[4,5]

* (0,1): diag=-1 → take last from \[7,3] → put **3** → list becomes \[7]

* (0,2): diag=-2 → take last from \[1] → put **1** → list becomes \[]

* (1,0): diag=1 → last from \[2,8] → put **8** → list becomes \[2]

* (1,1): diag=0 → last from \[4,5] → put **5** → list becomes \[4]

* (1,2): diag=-1 → last from \[7] → put **7** → list becomes \[]

* (2,0): diag=2 → last from \[6] → put **6** → list becomes \[]

* (2,1): diag=1 → last from \[2] → put **2** → list becomes \[]

* (2,2): diag=0 → last from \[4] → put **4** → list becomes \[]

---

### Final Grid

```
9 3 1
8 5 7
6 2 4
```
