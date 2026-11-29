# Design and Analysis of Algorithms (DAA) - Practicals

Python 3 implementations of 12 DAA practicals, written as Google Colab / Jupyter notebooks (`.ipynb`).
Each section below gives the aim, the technique, how it works, a sample run and the complexity.

## Table of Contents

| # | Practical | Technique | Time complexity | Notebook |
|---|-----------|-----------|-----------------|----------|
| 1 | [Bubble, Selection, Insertion, Merge, Quick Sort](#practical-1---sorting-algorithms) | Sorting | O(n²) / O(n log n) | `DAA_PRACTICAL1.ipynb` |
| 2 | [Linear and Binary Search](#practical-2---linear-search-and-binary-search) | Searching | O(n) / O(log n) | `DAA_PRACTICAL2.ipynb` |
| 3 | [Heap Sort](#practical-3---heap-sort-max-heap) | Heap | O(n log n) | `DAA_PRACTICAL3.ipynb` |
| 4 | [Coin Change](#practical-4---coin-change-minimum-coins) | Dynamic Programming | O(amount × coins) | `DAA_PRACTICAL4.ipynb` |
| 5 | [0/1 Knapsack](#practical-5---01-knapsack) | Dynamic Programming | O(n × W) | `PRACTICAL_05.ipynb` |
| 6 | [Matrix Chain Multiplication](#practical-6---matrix-chain-multiplication) | Dynamic Programming | O(n³) | `DAA_PRACTICAL6.ipynb` |
| 7 | [Coin Change (repeat of 4)](#practical-7---coin-change-same-as-practical-4) | Dynamic Programming | O(amount × coins) | `DAA_PRACTICAL7.ipynb` |
| 8 | [DFS and BFS](#practical-8---dfs-and-bfs-traversal) | Graph traversal | O(V + E) | `DAA_PRACTICAL8.ipynb` |
| 9 | [Prim's MST](#practical-9---prims-algorithm-mst) | Greedy + min-heap | O(E log V) | `DAA_PRACTICAL_09.ipynb` |
| 10 | [Kruskal's MST](#practical-10---kruskals-algorithm-mst) | Greedy + Union-Find | O(E log E) | `DAA_PRACTICAL_10.ipynb` |
| 11 | [Floyd-Warshall](#practical-11---floyd-warshall-all-pairs-shortest-path) | Dynamic Programming | O(V³) | `DAA_PRACTICAL_11.ipynb` |
| 12 | [TSP (Nearest Neighbour)](#practical-12---travelling-salesman-nearest-neighbour) | Greedy heuristic | O(n²) | `DAA_PRACTICAL_12.ipynb` |

## How to Run

1. Open a notebook in [Google Colab](https://colab.research.google.com/) (File → Upload / Open from GitHub) or in Jupyter.
2. Choose **Runtime → Run all**.
3. Python 3 with the standard library only; no extra packages needed.
4. Practicals 1, 2, 3, 6, 8, 11 and 12 ask for keyboard input. Practicals 4, 5, 7, 9 and 10 use built-in sample data.

> Execution times shown below come from Colab runs and will differ on other machines.

---

## Practical 1 - Sorting Algorithms

**Aim:** Implement five sorting algorithms and compare their running time.

| Algorithm | Best | Average | Worst | Space |
|-----------|------|---------|-------|-------|
| Bubble | O(n) | O(n²) | O(n²) | O(1) |
| Selection | O(n²) | O(n²) | O(n²) | O(1) |
| Insertion | O(n) | O(n²) | O(n²) | O(1) |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Quick | O(n log n) | O(n log n) | O(n²) | O(n) (list version) |

**How it works**
- **Bubble:** swaps adjacent out-of-order items; stops early if a pass has no swaps.
- **Selection:** moves the minimum of the unsorted part to the front.
- **Insertion:** shifts larger elements right and inserts the key.
- **Merge:** splits in half, sorts each half recursively, merges.
- **Quick:** middle element as pivot; splits into less / equal / greater lists.

**Sample run**
```text
Bubble     3 2 8 9 4            -> [2, 3, 4, 8, 9]            226.87 µs
Selection  25 36 96 5 56        -> [5, 25, 36, 56, 96]        184.25 µs
Insertion  23 2 145 5 98 756    -> [2, 5, 23, 98, 145, 756]   185.48 µs
Merge      215 632 58 95 456    -> [58, 95, 215, 456, 632]    145.06 µs
Quick      23 25 36 25 45 59    -> [23, 25, 25, 36, 45, 59]   110.08 µs
```

## Practical 2 - Linear Search and Binary Search

**Aim:** Search for a key using both methods and compare.

- **Linear search:** scans from index 0 until found. Best O(1), average/worst O(n), space O(1).
- **Binary search:** needs a sorted list; halves the range each step. Best O(1), average/worst O(log n), space O(1).

```text
Linear: [23, 36, 56, 10, 2, 66], key 56 -> found at index 2   (0.0002656830 s)
Binary: [3, 6, 36, 65, 69, 98],  key 65 -> found at index 3   (0.0001207020 s)
```

## Practical 3 - Heap Sort (Max Heap)

**Aim:** Sort an array using a max heap; print ascending and descending order.

**Complexity:** build heap O(n), heapify O(log n), overall O(n log n) in all cases; space O(1).

**How it works**
1. Build a max heap by heapifying from index `n/2 - 1` down to 0.
2. Swap the root with the last heap element, shrink the heap, heapify the root.
3. Descending order is the reversed ascending array.

```text
Input     : [23, 6, 3, 25, 12, 69]
Ascending : [3, 6, 12, 23, 25, 69]
Descending: [69, 25, 23, 12, 6, 3]
Execution time: 85.0 µs
```

## Practical 4 - Coin Change (Minimum Coins)

**Aim:** Minimum number of coins that sum to a given amount.
**Technique:** bottom-up Dynamic Programming. **Time:** O(amount × coins). **Space:** O(amount).

`dp[i] = min(dp[i], dp[i - coin] + 1)` for every coin ≤ i, with `dp[0] = 0`. Returns `-1` if the amount cannot be formed.

```text
Coins: [1, 2, 5]   Amount: 11
Minimum number of coins: 3      (5 + 5 + 1)
Execution Time: 168087 ns
```

## Practical 5 - 0/1 Knapsack

**Aim:** Maximize total value without exceeding capacity; each item is taken whole or not at all.
**Technique:** bottom-up tabulation with traceback. **Time:** O(n × W). **Space:** O(n × W) (O(W) with a 1-D array).

- `dp[i][w]` = best value using the first `i` items with capacity `w`.
- If item fits: `max(value + dp[i-1][w-weight], dp[i-1][w])`, else `dp[i-1][w]`.

```text
Capacity W = 5
Item 1 Laptop (w=2, v=3)   Item 2 Camera (w=3, v=4)
Item 3 Watch  (w=4, v=5)   Item 4 Headphones (w=5, v=6)

Maximum value : 7
Selected items: Laptop and Camera      Weight used: 5 / 5
Execution time: 0.0222 ms
```

## Practical 6 - Matrix Chain Multiplication

**Aim:** Parenthesize a matrix product to minimize scalar multiplications.
**Technique:** Dynamic Programming over chain length with a split table. **Time:** O(n³). **Space:** O(n²).

`dp[i][j] = min over k of dp[i][k] + dp[k+1][j] + p[i] * p[k+1] * p[j+1]`

```text
5 matrices, all 3 x 3  ->  p = [3, 3, 3, 3, 3, 3]
Minimum number of multiplications: 108
Optimal parenthesization: (A1 x (A2 x (A3 x (A4 x A5))))
Execution time: 0.000168 s
```

## Practical 7 - Coin Change (same as Practical 4)

Same program and output as Practical 4 (only the space-complexity print line is omitted).

```text
Coins: [1, 2, 5]   Amount: 11
Minimum number of coins: 3
Execution Time: 69068 ns
```

## Practical 8 - DFS and BFS Traversal

**Aim:** Traverse an undirected graph from a start vertex with DFS and BFS and time both.
**Representation:** adjacency list. **Time:** O(V + E). **Space:** O(V).

- **DFS:** recursive, goes as deep as possible before backtracking.
- **BFS:** uses a `deque` as queue, visits level by level.

```text
Vertices: 10   Edges: 5   (5-6, 3-6, 2-6, 1-2, 3-5)   Start: 5
DFS Traversal: 5 6 3 2 1      (12452 ns)
BFS Traversal: 5 6 3 2 1      (14114 ns)
```

## Practical 9 - Prim's Algorithm (MST)

**Aim:** Minimum Spanning Tree of a connected weighted undirected graph.
**Technique:** greedy, grows the tree from a start vertex using a min-heap (`heapq`).
**Time:** O(E log V) (O(V²) with adjacency matrix). **Space:** O(V + E).

```text
Edges: A-B 4, A-C 4, B-C 2, B-D 5, C-D 8, C-E 6, D-E 3, D-F 6, E-F 2
MST  : A-B 4, B-C 2, B-D 5, D-E 3, E-F 2
Total MST cost: 16          Execution time: 0.0287 ms
```

## Practical 10 - Kruskal's Algorithm (MST)

**Aim:** MST of the same graph as Practical 9 by sorting edges.
**Technique:** greedy with Disjoint Set Union (path compression + union by rank).
**Time:** O(E log E) = O(E log V). **Space:** O(V + E).

```text
Sorted edges: B-C 2, E-F 2, D-E 3, A-B 4, A-C 4, B-D 5, C-E 6, D-F 6, C-D 8
MST edges   : B-C 2, E-F 2, D-E 3, A-B 4, B-D 5
Total MST cost: 16
```

## Practical 11 - Floyd-Warshall (All-Pairs Shortest Path)

**Aim:** Shortest distance between every pair of vertices.
**Technique:** Dynamic Programming using each vertex `k` as an intermediate point.
**Time:** O(V³). **Space:** O(V²).

A `0` off the diagonal means no direct edge and is replaced by `INF` (9999). Unreachable pairs print as `INF`.

```text
Input (4 vertices)        Shortest distance matrix
0 5 1 8                   0 5 1 5
0 6 5 8 0                 6 6 5 8
1 6 3 4                   1 6 2 4
1 5 6 4                   1 5 2 4
```

## Practical 12 - Travelling Salesman (Nearest Neighbour)

**Aim:** Find a short tour visiting every city once and returning to city 0.
**Technique:** greedy nearest-neighbour heuristic (not guaranteed optimal). **Time:** O(n²). **Space:** O(n).

```text
4 cities, cost matrix:
0 10 20 30
10 0 30 40
40 50 0 60
60 70 80 0

Tour: 0 -> 1 -> 2 -> 3 -> 0        Cost = 160
```

---

## Known Issues and Fixes

| Practical | Issue | Fix |
|-----------|-------|-----|
| 1 (Quick Sort) | Never recurses on `left`/`right`, so only one partition step runs. | `return quick_sort(left) + middle + quick_sort(right)` |
| 2 (Linear Search) | Stray `3` after `time.perf_counter()` causes a SyntaxError. | Remove the `3`. |
| 4 and 7 | Same program and output. | Confirm whether Practical 7 should be a different problem. |
| 10 (Kruskal) | Notebook saved without output. | Run all cells and save again. |
| 11 (Floyd-Warshall) | Sample input has a 5-number row and non-zero diagonal. | Enter exactly `n` numbers per row, 0 on the diagonal. |
| 12 (TSP) | Output says "Minimum Cost" but nearest neighbour is only a heuristic. | Label it "Tour cost (heuristic)" or use an exact method. |

## Suggested Repository Layout

```text
.
├── README.md
├── DAA_PRACTICAL1.ipynb
├── DAA_PRACTICAL2.ipynb
├── ...
└── DAA_PRACTICAL_12.ipynb
```
