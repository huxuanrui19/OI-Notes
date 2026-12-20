---
aliases:
  - Data Structures Index
  - OI Data Structures
tags:
  - data-structure
  - index
  - moc
color: orange
---

# 🟠 Data Structures

> [!abstract] Subject map
> Choose a data structure only after identifying the operations, update/query direction, required complexity, and whether history must be preserved.

## Core structures

| Structure | Best for | Notes and examples |
| --- | --- | --- |
| Layered range DSU | pointwise links between pairs of equal-length ranges | [[Layered Range DSU]] |
| Cartesian tree | recursive extrema with original array order preserved | [[Cartesian Tree]] |
| Monotonic deque | sliding-window minima and maxima in linear time | [[Monotonic Deque]], [[ABC352 D Permutation Subsequence\|ABC352 D]] |
| Segment tree | range aggregation with updates | [[Segment Tree]], [[luogu P1558]], [[luogu P1471]], [[luogu P2572]] |
| Trie | prefix lookup over strings | [[Trie]] |
| Binary trie | XOR maximization and bitwise lookup | [[01-Trie]], [[luogu P4551]] |
| DSU | merging connectivity components | [[luogu P12274]], [[luogu P16222]], [[tarjan algorithm#Small-data alternative: remove each edge and rebuild DSU\|P1656 small-data solution]] |
| Rollback DSU | undoable offline connectivity | [[luogu P12274]] |
| Sparse table | static idempotent range queries | [[Sparse Table]], [[luogu P10798]], [[luogu P14577]] |
| Monotonic stack | nearest greater/smaller boundary and endpoint counting | [[Monotonic Stack]], [[CF547B Mike and Feet\|CF547B]] |
| Priority queue | repeatedly select an extreme value; activate candidates as a threshold changes | [[luogu P1090 and P6033\|P1090]], [[luogu T521148]] |
| Two ordered queues | select minima from sorted originals and nondecreasing generated values | [[luogu P1090 and P6033\|P6033]] |

## Before choosing a structure

1. List every required operation precisely.
2. Decide whether data is static or dynamic.
3. Check whether queries are online or may be reordered offline.
4. Determine whether updates must be undone.
5. Estimate the necessary per-operation complexity from the constraints.

## Disjoint-set union

Normal DSU compresses paths, but rollback DSU normally avoids path compression because every changed parent would otherwise need to be recorded. Union by size/rank keeps tree height logarithmic and makes each merge easy to undo.

See [[luogu P12274]] for the complete rollback pattern and [[luogu P16222]] for DSU used as a counting tool on filtered tree components.

## Cross-topic problems

| Problem | Data structure | Primary folder |
| --- | --- | --- |
| [[ABC352 D Permutation Subsequence\|ABC352 D]] | two monotonic deques for sliding minima and maxima of inverse positions | Data Structures |
| [[CF547B Mike and Feet\|CF547B]] | two monotonic-stack passes for nearest strictly smaller values | Data Structures |
| [[luogu P1090 and P6033\|P1090 / P6033]] | min-heap; counting sort + two ordered queues | Greedy |
| [[luogu P2572]] | lazy segment tree with cover/flip tag composition and longest-run merging | Data Structures |
| [[luogu P1471]] | lazy segment tree maintaining first and second moments | Data Structures |
| [[luogu P1558]] | lazy segment tree whose aggregate is a color bitmask | Data Structures |
| [[luogu P10798]] | sparse table for range maximum | Greedy |
| [[luogu P14577]] | sparse table and bitmasks | Strings |
| [[luogu P4551]] | binary trie | Graph theory |
| [[luogu T521148]] | priority queues and linear activation-event scans for nearest supporting columns | General techniques |
| [[tarjan algorithm#Small-data alternative: remove each edge and rebuild DSU\|P1656]] | rebuild DSU after removing each candidate edge | Graph theory |
| [[mock contest2026-7-30]] | sparse table for circular minima; monotonic stacks for extremum boundaries | Contests |

## 洛谷模板题复习

[[Luogu Template Problems|洛谷模板题：代码索引与题解]] — 48 道题、61 份源码，含 4 道个人指定模板与 48 篇完整题解。

| 题解 | 算法 |
| --- | --- |
| [[luogu P1168]] | 权值线段树求前缀中位数 |
| [[luogu P3366]] | Kruskal + 并查集 |
| [[luogu P3367]] | 并查集 |
| [[luogu P3368]] | 差分 + 树状数组 |
| [[luogu P3369]] | 普通平衡树：Treap / 替罪羊树 / vector |
| [[luogu P3372]] | 区间加、区间和：双树状数组 / 线段树 |
| [[luogu P3373]] | 带乘法与加法标记的线段树 |
| [[luogu P3374]] | 树状数组单点加、区间和 |
| [[luogu P3378]] | priority_queue 小根堆 |
| [[luogu P3384]] | 重链剖分 + 懒标记线段树 |
| [[luogu P3810]] | CDQ 分治 + 树状数组 |
| [[luogu P3865]] | Sparse Table 静态区间最大值 |
| [[luogu P5490]] | 扫描线 + 覆盖长度线段树 |
| [[luogu P8306]] | Trie 前缀计数 |

## Navigation

[[OI Index|← OI Index]] · [[Graph Theory]] · [[String Algorithms]]
