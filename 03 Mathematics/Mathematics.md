---
aliases:
  - Mathematics Index
  - OI Mathematics
tags:
  - math
  - index
  - moc
color: yellow
---

# 🟡 Mathematics

> [!abstract] Subject map
> Replace simulation with formulas, expose divisibility or counting structure, and keep modular arithmetic separate from the combinatorial proof.

## Topic map

| Area | Core idea | Notes |
| --- | --- | --- |
| Geometry and contributions | fix a vertex and factor independent endpoint choices | [[luogu P6149]] |
| Constructive algebra | derive a necessary-and-sufficient equality | [[luogu P10444]] |
| Combinatorics | count constrained structures; simplify sums with identities | [[luogu P5014]], [[luogu P14636]] |
| Number theory | gcd/lcm, divisor transforms, Möbius inversion | [[luogu P7486]], [[luogu P5518]], [[luogu P16222]] |
| Euclidean structure | reverse additions into forced subtraction blocks | [[luogu P11841]] |
| Modular arithmetic | compute counts and expectations modulo a prime | [[luogu P5014]], [[luogu P16222]] |
| Bitwise construction | use prefix/suffix XOR invariants | [[luogu P8279]] |
| Variance and quadratic identities | convert variance to square sums and pairwise distances | [[luogu P1471]], [[luogu P7962]] |
| Inversion contribution counting | split a digit-prefix count by the first smaller position | [[mock contest2026-8-9]] T3 |

## Problem index

| Problem | Main mathematical reduction | Secondary techniques |
| --- | --- | --- |
| [[luogu P6149]] | doubled triangle area contributions factor into horizontal × vertical distance sums | coordinate compression, sorting, prefix sums |
| [[luogu P1471]] | maintain $\sum a_i$ and $\sum a_i^2$ to answer variance | lazy segment tree, range addition |
| [[luogu P10444]] | equal ranges reduce to a pair-sum equality | sorting, binary search |
| [[luogu P5014]] | triangular coordinates and ballot counting | combinations, modular inverse |
| [[luogu P14636]] | count greedy failures with Vandermonde's identity | sorting, two pointers, modular combinations |
| [[luogu P5518]] | expand gcd factors with Möbius inversion and gcd exponents with Euler’s totient | prefix products, nested division blocking |
| [[luogu P7486]] | Möbius product inversion | harmonic blocks, prefix rectangles |
| [[luogu P16222]] | divisor filtering and inclusion-exclusion | trees, DSU, expectation |
| [[luogu P11841]] | accelerated reverse Euclidean process | greedy |
| [[luogu P8279]] | total-XOR boundary invariant | constructive algorithm |
| [[luogu P7962]] | $n^2D=n\sum a_i^2-(\sum a_i)^2=\sum_{i<j}(a_i-a_j)^2$ | adjacent-exchange proof, greedy structure, DP |
| [[mock contest2026-8-9]] T3 | bubble-sort swaps equal inversions; count five pair categories | digit-prefix counting, modular arithmetic |

## Proof checklist

- Is the claimed condition necessary as well as sufficient?
- Are divisions performed only through valid modular inverses?
- Are zero, one, and empty ranges handled separately?
- Can repeated divisor loops be grouped with the harmonic lemma?
- Can an operation be reversed to expose a forced arithmetic choice?

## 洛谷模板题复习

[[Luogu Template Problems|洛谷模板题：代码索引与题解]] — 48 道题、61 份源码，含 4 道个人指定模板与 48 篇完整题解。

| 题解 | 算法 |
| --- | --- |
| [[luogu P1495]] | 中国剩余定理 CRT |
| [[luogu P2197]] | Nim 博弈 |
| [[luogu P2252]] | 威佐夫博弈 |
| [[luogu P2613]] | 模意义下的除法 |
| [[luogu P3373]] | 带乘法与加法标记的线段树 |
| [[luogu P3383]] | 线性筛素数 |
| [[luogu P3390]] | 矩阵快速幂 |
| [[luogu P3807]] | Lucas 定理 |
| [[luogu P3846]] | BSGS |
| [[luogu P4213]] | 杜教筛 |
| [[luogu P4549]] | 裴蜀定理 |
| [[luogu P4720]] | exLucas |
| [[luogu P4777]] | 扩展 CRT |
| [[luogu P5091]] | 扩展欧拉定理 |
| [[luogu P5431]] | 批量求逆 |
| [[luogu P5490]] | 扫描线 + 覆盖长度线段树 |
| [[luogu P5495]] | Dirichlet 前缀和 |
| [[luogu P5656]] | exgcd 解二元一次不定方程 |

## Navigation

[[OI Index|← OI Index]] · [[Dynamic Programming]] · [[General Techniques]]
