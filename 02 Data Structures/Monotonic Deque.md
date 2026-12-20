---
aliases:
  - 单调队列
  - Sliding Window Extrema
tags:
  - data-structure
  - monotonic-deque
  - sliding-window
indexes:
  - "[[Data Structures]]"
---

# Monotonic Deque

> [!abstract] Core idea
> A sliding window changes at both ends. A deque stores only candidates that are still inside the window and are not dominated by a newer, better value. Its front is the window minimum or maximum.

## Sliding maximum

For a window of length $k$ ending at $i$, the active indices are $[i-k+1,i]$. Store **indices**, because an index tells us when its value expires.

```cpp
for (int i = 1; i <= n; ++i) {
    while (!q.empty() && q.front() < i-k+1) q.pop_front();
    while (!q.empty() && a[q.back()] <= a[i]) q.pop_back();
    q.push_back(i);
    if (i >= k) maximum[i] = a[q.front()];
}
```

Deque indices increase from front to back, while their values strictly decrease. A removed back index is older and no larger than the new value. In every future window containing both, the newer value is at least as good and remains valid longer. The front is therefore the maximum among current candidates. Reverse the value comparison to maintain minima.

Each index enters once and can leave from either end only once, so a full scan takes $O(n)$ time and $O(k)$ deque space.

## How it differs from a stack

A monotonic stack removes dominated elements from one end. A sliding window also has an **expiry boundary**: old indices must be removed from the front. That is why a deque is needed.

## Two-dimensional windows

For an $r\times c$ matrix and a window of height $h$ and width $w$, first compute every row's width-$w$ sliding minima. Then compute height-$h$ sliding minima down each resulting column. The result at $(i,j)$ is the minimum of the original $h\times w$ rectangle ending there, because

$$
\min_{x\text{ in rows}}\min_{y\text{ in columns}} a_{x,y}
=\min_{(x,y)\text{ in rectangle}}a_{x,y}.
$$

This reduces CF1195E in the class handout to two one-dimensional passes and $O(rc)$ total work. The order of the two passes can be reversed for minima or maxima.

## Related

- [[ABC352 D Permutation Subsequence]] — two deques track the minimum and maximum original positions in a window of consecutive values.
- [[Monotonic Stack]] — nearest-boundary problems without a moving expiry edge.
- [[2026-10-01 进阶算法思想]] — class slides 12–18.
