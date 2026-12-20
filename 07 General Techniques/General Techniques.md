---
aliases:
  - General Techniques Index
  - Construction and Simulation
tags:
  - technique
  - constructive
  - simulation
  - index
  - moc
---

# General Techniques

> [!abstract] Subject map
> Reusable problem-solving tools that do not yet belong primarily to one of the six color subjects.

## Current notes

| Problem | Technique | Reusable lesson |
| --- | --- | --- |
| [[Binary Lifting]] | power-of-two jumps | compose repeated transitions or find a monotone threshold |
| [[Sequence Divide and Conquer]] | recursive interval split | solve each half, then count precisely the crossing cases |
| [[Layered Range DSU]] | binary range decomposition | share pointwise range unions across power-of-two levels |
| [[Cartesian Tree]] | extremum-based recursive structure | connect array order, range extrema, and stack construction |
| [[ABC352 D Permutation Subsequence\|ABC352 D]] | inverse permutation and sliding value window | consecutive values become adjacent inverse-array entries |
| [[CF547B Mike and Feet\|CF547B]] | contribution by maximal valid width, then suffix maxima | answer every window length from nearest-smaller spans |
| [[luogu P6149]] | coordinate grouping, compression, and sorted prefix sums | separate independent choices and evaluate sums of absolute differences |
| [[luogu B4274]] | frequency compression and two pointers | simulate equal values in batches instead of one operation at a time |
| [[luogu P8279]] | XOR construction | connect prefix and suffix constraints through one total invariant |
| [[luogu P10444]] | constructive condition | prove an iff condition, then search for its witnesses |
| [[luogu P14961]] | representation transformation | turn the original operation into adjacent swaps of XOR-differences |
| [[luogu P12877]] | invariant transformation | remove a global offset with circular differences, then match rotations |
| [[luogu P17001]] | interval construction | maximize shared placements before filling private positions |
| [[luogu P9460]] | answer decomposition | combine sorting, prefix sums, and binary search around a candidate maximum |
| [[luogu T521148]] | binary search, priority queues, and event sweep | activate valid supports by threshold; optimize the lookup from $O(n\log n)$ to $O(n)$ |
| [[mock contest2026-8-9]] | bounded enumeration and prefix contribution counting | enumerate a tiny target space; audit every branch multiplicity in digit DP |

## Common technique families

- coordinate compression;
- prefix sums and difference arrays;
- two pointers and sliding windows;
- binary search on the answer;
- offline processing;
- meet in the middle;
- constructive algorithms;
- batch simulation;
- randomized checking.

## Filing rule

If a technique later gains several substantial notes, promote it into its own algorithm note or subject index. Until then, keep the problem in its clearest primary folder and link it here.

## 洛谷模板题复习

[[Luogu Template Problems|洛谷模板题：代码索引与题解]] — 48 道题、61 份源码，含 4 道个人指定模板与 48 篇完整题解。

| 题解 | 算法 |
| --- | --- |
| [[luogu P1168]] | 权值线段树求前缀中位数 |
| [[luogu P1177]] | 快速排序、归并排序 |
| [[luogu P1368]] | 整数序列最小表示法 |
| [[luogu P3810]] | CDQ 分治 + 树状数组 |
| [[luogu P4213]] | 杜教筛 |
| [[luogu P13270]] | 最小表示法 |

## Navigation

[[OI Index|← OI Index]] · [[C++ and Tools]]
