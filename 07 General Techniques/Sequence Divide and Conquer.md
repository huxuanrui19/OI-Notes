---
aliases:
  - 序列分治
tags:
  - general-technique
  - divide-and-conquer
  - sequence
  - cross-interval-counting
indexes:
  - "[[General Techniques]]"
---

# Sequence Divide and Conquer

> [!abstract] Core idea
> Divide an array interval at a midpoint. Solve the left and right halves, then handle exactly those objects that use elements from **both** halves. The cross-half work determines the final complexity.

For a segment $[L,R]$ with midpoint $M$, every subarray lies entirely in $[L,M]$, entirely in $[M+1,R]$, or starts on the left and ends on the right. The first two classes are recursive; the third must be counted once at this level.

## Example: sum of subarray maxima

For a crossing subarray $[l,r]$, where $l\le M<r$, define

$$
U_l=\max_{l\le t\le M}a_t,
\qquad
V_r=\max_{M<t\le r}a_t.
$$

Then its maximum is $\max(U_l,V_r)$. As $l$ moves leftward, $U_l$ is nondecreasing; as $r$ moves rightward, $V_r$ is nondecreasing. For each $l$, binary-search the boundary where $V_r$ first reaches $U_l$. Prefix sums of the $V_r$ values give the sum over both sides of that boundary.

The cross work is $O(m\log m)$ on a segment of length $m$, leading to $O(n\log^2 n)$ overall. A monotone pointer can replace repeated binary searches and reduce the cross work to $O(m)$, yielding $O(n\log n)$ overall.

Apply the same calculation to subarray minima and subtract. This is the divide-and-conquer approach to CF817D in the class handout. A monotonic-stack contribution formula can solve that particular problem in $O(n)$; the divide-and-conquer pattern is useful beyond it.

## Constructive recursion

The handout's CF873D example uses the same split structure in reverse: construct an array that forces a particular recursion tree of merge-sort calls. One call happens at the root; every further expanded call produces two child calls, so the total call count must be odd. The construction allocates pairs of calls to child intervals and makes a segment sorted precisely when recursion should stop.

The reusable lesson is to think of the **recursion tree as the object being designed**, then translate that tree into an input array.

## Complexity checklist

Write the recurrence $T(n)=T(\lfloor n/2\rfloor)+T(\lceil n/2\rceil)+C(n)$ and identify the cross-term cost $C(n)$. Also check that each object is assigned to exactly one level's cross case; otherwise counting can duplicate or omit cases.

## Related

- [[Cartesian Tree]] — an extremum-based, value-dependent decomposition of a sequence.
- [[Monotonic Stack]] — the alternative contribution method for CF817D.
- [[2026-10-01 进阶算法思想]] — class slides 46–56.
