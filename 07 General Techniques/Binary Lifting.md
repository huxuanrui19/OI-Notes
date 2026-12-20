---
aliases:
  - 倍增
tags:
  - general-technique
  - binary-lifting
  - doubling
  - lca
indexes:
  - "[[General Techniques]]"
  - "[[Graph Theory]]"
---

# Binary Lifting

> [!abstract] Core idea
> Precompute what happens after $2^j$ repeated steps. Any number of steps is a sum of powers of two, so a jump or a monotone-threshold search can use $O(\log n)$ blocks.

## Repeated jumps

If `next[v]` is a deterministic one-step transition, define

$$
\operatorname{jump}[0][v]=\operatorname{next}[v],\qquad
\operatorname{jump}[j][v]
=\operatorname{jump}[j-1]
   [\operatorname{jump}[j-1][v]].
$$

Each level doubles the number of steps. To jump $t$ times, inspect the set bits of $t$ and apply those jump lengths. Preprocessing costs $O(n\log T)$ and each query $O(\log T)$ for maximum needed jump count $T$. Use a sentinel for a nonexistent successor.

## Tree ancestors and LCA

For a rooted tree, let `next[v]` be its parent. To find the lowest common ancestor of $u$ and $v$:

1. Raise the deeper vertex until both depths match.
2. If they coincide, that vertex is the LCA.
3. From the highest power down, raise both vertices whenever their $2^j$ ancestors differ.
4. Their shared parent is the LCA.

This is $O(\log n)$ per query after $O(n\log n)$ preprocessing.

## Search for a monotone threshold

Suppose a property remains false for short prefixes of a process and becomes true forever after some first step. Start at a known-false position. Try powers of two from large to small; keep a jump only if the property is still false afterward. The answer is one step beyond the furthest known-false position. This requires a real monotone property and a known search bound.

The class handout uses this pattern for CF1848F. Its XOR transformation is linear: if $S$ rotates the array, one step is $I+S$ over XOR, and $2^j$ steps simplify to $I+S^{2^j}$. Once the array is all zero, it stays zero, making the target monotone in time.

## Examples from class

- **CF1142B:** Each text position has a deterministic earliest next position matching the next element of the cyclic pattern. Binary lifting finds where $n-1$ such jumps end. A suffix minimum then answers whether any valid start fits in a query interval.
- **CF1848F:** Jump over blocks of transformation steps while the array remains nonzero, then identify the first all-zero state.

## Related

- [[Sparse Table]] — the same power-of-two decomposition for static intervals.
- [[Graph Theory]] — tree ancestors and LCA.
- [[2026-10-01 进阶算法思想]] — class slides 30–39.
