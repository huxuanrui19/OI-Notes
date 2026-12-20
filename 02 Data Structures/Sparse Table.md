---
aliases:
  - ST Table
  - ST 表
tags:
  - data-structure
  - sparse-table
  - static-range-query
  - doubling
indexes:
  - "[[Data Structures]]"
---

# Sparse Table

> [!abstract] Core idea
> Precompute an answer for every static interval whose length is a power of two. Idempotent operations such as `min`, `max`, and `gcd` then answer any range query from two possibly overlapping blocks in $O(1)$.

For an associative operation $\circ$, let

$$
\operatorname{st}[j][i]
=a_i\circ a_{i+1}\circ\cdots\circ a_{i+2^j-1}.
$$

The recurrence joins two consecutive halves:

$$
\operatorname{st}[j][i]
=\operatorname{st}[j-1][i]\circ
\operatorname{st}[j-1][i+2^{j-1}].
$$

Preprocessing takes $O(n\log n)$ time and space. The array must stay unchanged after construction.

## Constant-time range minimum

For query $[l,r]$, set $j=\lfloor\log_2(r-l+1)\rfloor$. The blocks

$$
[l,l+2^j-1],\qquad[r-2^j+1,r]
$$

together cover $[l,r]$; they may overlap. For an **idempotent** operation, overlapping elements do not change the result, so

$$
\min(a_l,\ldots,a_r)
=\min\bigl(\operatorname{st}[j][l],
           \operatorname{st}[j][r-2^j+1]\bigr).
$$

The same two-block method works for `max`, `gcd`, and bitwise OR/AND. It does **not** work for sums: elements in the overlap would be counted twice. For a non-idempotent associative operation, decompose the range into disjoint power-of-two blocks in $O(\log n)$ instead.

## Connection to binary lifting

Both techniques precompute powers of two. A sparse table stores information about **intervals**; [[Binary Lifting]] stores the result of repeated **jumps**. The shared habit is to build a large power from two smaller ones.

## Related

- [[Data Structures]] — static-range-query choices.
- [[luogu P10798]] and [[luogu P14577]] — existing sparse-table uses in the vault.
- [[2026-10-01 进阶算法思想]] — class slide 31.
