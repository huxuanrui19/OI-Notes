---
aliases:
  - 笛卡尔树
tags:
  - data-structure
  - cartesian-tree
  - monotonic-stack
  - range-extremum
indexes:
  - "[[Data Structures]]"
  - "[[General Techniques]]"
---

# Cartesian Tree

> [!abstract] Core idea
> Combine two orders in one binary tree: the inorder traversal is the original array order, while parent-child values satisfy a min-heap or max-heap rule. It represents the recursive split at each range's extremum.

For a **min-Cartesian tree** of $a[L..R]$, choose a minimum element as root, recursively build its left subtree from elements before it and its right subtree from elements after it. The inorder traversal restores the array. For equal values, choose a consistent tie rule, such as the leftmost minimum.

Example: for $[3,5,2,4,1]$, the minimum 1 is the root. The minimum 2 of the remaining left interval is its left child; that node's left interval has root 3 with right child 5, and its right interval has root 4. The resulting tree records the extremum-driven recursive decomposition.

## Linear construction with a stack

An increasing-value stack can build a min-Cartesian tree in $O(n)$. Process array positions in order. Pop larger values; the last popped node becomes the new node's left child. If an older stack node remains, the new node becomes that node's right child. Push the new node.

Using a strict `>` comparison while popping keeps earlier equal elements above later equal elements, implementing a leftmost-minimum tie rule. Each node is pushed once and popped once.

## Connection to interval contributions

For subarray minimum or maximum counting, an element's nearest extremum blockers determine the interval over which it can be the chosen extremum. The Cartesian tree gives a structural picture of those relationships. With duplicates, use a consistent tie rule: one strict and one non-strict boundary assign each interval to one occurrence, as explained in [[Monotonic Stack]].

The class handout connects CF817D's divide-and-conquer solution with this tree. A Cartesian tree is especially useful when the decomposition by extremum matters beyond one formula; for a simple sum of subarray extrema, the monotonic-stack contribution calculation is often shorter.

## Related

- [[Monotonic Stack]] — nearest extrema and duplicate ownership.
- [[Sequence Divide and Conquer]] — recursive splitting of a sequence.
- [[2026-10-01 进阶算法思想]] — class slides 52–53.
