---
aliases:
  - Range Pairing DSU
  - 分层并查集
tags:
  - data-structure
  - disjoint-set-union
  - binary-decomposition
  - range-pairing
indexes:
  - "[[Data Structures]]"
  - "[[General Techniques]]"
---

# Layered Range DSU

> [!abstract] Core idea
> When an operation connects two equal-length ranges **position by position**, represent power-of-two blocks at multiple levels. Union corresponding blocks at a high level, and propagate a newly established connection to their two pairs of child blocks. This shares repeated range work.

## The class problem

In P15352, an operation pairs

$$
l+t\quad\text{with}\quad r+t,
\qquad 0\le t<\ell,
$$

for two disjoint ranges of equal length $\ell$. Repeated swaps make elements in the same connected component interchangeable. A direct update would union $\ell$ pairs, costing $O(\ell)$ per operation.

The range operation must preserve **offsets**: joining only the two range endpoints, or treating each whole range as one ordinary DSU vertex, loses the pairwise connections.

## Power-of-two block nodes

Create a node $(j,s)$ representing the block

$$
[s,s+2^j-1].
$$

Level 0 nodes are individual positions. To connect two length-$2^j$ blocks starting at $s$ and $t$, attempt to union $(j,s)$ with $(j,t)$ in a DSU for level $j$.

If they were **already connected at that level**, return: their corresponding child relationships were propagated when that connection was first established. If this is a new union and $j>0$, recursively connect the matching halves:

$$
\begin{aligned}
(j-1,s)&\leftrightarrow(j-1,t),\\
(j-1,s+2^{j-1})&\leftrightarrow(j-1,t+2^{j-1}).
\end{aligned}
$$

At level 0, the union is an actual connection between positions. The level-$j$ DSU records that the corresponding positions of the two blocks have already been linked; it is a memoization device for the recursive propagation.

For arbitrary $\ell$, split the two ranges into the same sequence of power-of-two lengths and pair corresponding blocks. This needs $O(\log\ell)$ initial block pairs.

## Why the repeated work is bounded

At each level, there are at most $n$ block starts. Each successful DSU union decreases the number of components, so there can be only $O(n)$ successful unions at that level. A successful union triggers at most two child calls. Across $O(\log n)$ levels, the total number of successful unions and resulting recursive calls is $O(n\log n)$, in addition to $O(q\log n)$ starting block calls for $q$ operations.

With path compression and union by size, the bound is approximately

$$
O\bigl((n+q)\log n\,\alpha(n\log n)\bigr)
$$

time and $O(n\log n)$ space. Maintain component minimum and maximum positions in the level-0 DSU to answer the class problem's queries.

## When this applies

Use this technique for repeated **aligned, pointwise** links between pairs of ranges, when relations only accumulate. Ordinary range assignment, arbitrary shifts, or operations that remove links need a different structure.

## Related

- [[Data Structures#Disjoint-set union]] — ordinary DSU invariants.
- [[Binary Lifting]] — another use of power-of-two decomposition, with different state semantics.
- [[2026-10-01 进阶算法思想]] — class slides 40–45.
