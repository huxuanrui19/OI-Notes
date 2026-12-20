---
aliases:
  - 单调栈
tags:
  - data-structure
  - monotonic-stack
  - nearest-smaller-element
  - contribution-counting
indexes:
  - "[[Data Structures]]"
---

# Monotonic Stack

> [!abstract] Core idea
> Keep only earlier elements that can still be the nearest smaller or greater element for a future position. When a new value dominates the stack top, pop that top permanently. Each index is pushed and popped at most once, so all boundaries are found in $O(n)$.

## Nearest strictly smaller elements

For each position $i$, let $L_i$ be the nearest index on the left with $a_{L_i}<a_i$, or 0. Scan from left to right:

```cpp
for (int i = 1; i <= n; ++i) {
    while (!st.empty() && a[st.top()] >= a[i]) st.pop();
    L[i] = st.empty() ? 0 : st.top();
    st.push(i);
}
```

The stack contains indices in increasing order, with strictly increasing values. A popped index cannot be the nearest strictly smaller value for any future position: the newer index is closer and no larger. Reverse the scan to find the nearest strictly smaller position $R_i$ on the right, using $n+1$ when absent.

The maximal interval containing $i$ in which $a_i$ is a minimum is $[L_i+1,R_i-1]$. Its length is $R_i-L_i-1$. See [[CF547B Mike and Feet]]: each $a_i$ is a candidate for every window length up to this bound.

## Ties depend on the question

Using `>=` in **both** boundary passes makes equal values belong to the same maximal interval. This is right for CF547B, where we only need an attainable minimum for each length.

For **counting** subarrays by the occurrence that supplies their minimum, equal values must have one designated owner. Use one strict boundary and one non-strict boundary. For example, choose the nearest **strictly smaller** value on the left and the nearest **smaller-or-equal** value on the right. Then index $i$ owns exactly

$$
(i-L_i)(R_i-i)
$$

subarrays. Equal minima are assigned to the rightmost occurrence, avoiding double counting. Reverse the strictness to assign them to the leftmost occurrence. The same rule with inequalities reversed counts maximum contributions.

This is useful in the handout's CF817D example: the sum of all subarray maxima minus the sum of all subarray minima can be computed by adding each element's maximum and minimum contributions.

## Recognition and cost

Use a monotonic stack when a question asks for a nearest smaller/greater blocker, the maximal interval where an element remains an extremum, or the number of intervals for which it is an extremum. Decide the exact treatment of equal values **before** writing the pop condition.

Time is $O(n)$ and stack space is $O(n)$.

## Related

- [[CF547B Mike and Feet]] — maximal minimum interval for every window length.
- [[Cartesian Tree]] — an ordered tree view of the same extremum structure.
- [[Monotonic Deque]] — the sliding-window version, which also expires elements from the front.
- [[2026-10-01 进阶算法思想]] — class slides 2–11 and 47–53.
