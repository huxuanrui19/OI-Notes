---
aliases:
  - DP Index
  - Dynamic Programming Index
tags:
  - dp
  - dynamic-programming
  - index
  - moc
color: blue
---

# 🔵 Dynamic Programming

> [!abstract] Subject map
> Define a state that contains exactly the information the future needs, derive transitions from the final decision, and prove that overlapping subproblems replace exponential enumeration.

## Design checklist

1. What prefix, interval, subtree, or subset has already been processed?
2. What information from the past can affect future choices?
3. What is the final decision that leads into one state?
4. What are the base cases and impossible states?
5. In what order must states be calculated?
6. Can memory or transitions be optimized without losing dependencies?

## Roadmap

| Family | Typical state |
| --- | --- |
| Linear DP | first $i$ elements and a small status |
| Knapsack | first $i$ objects and used capacity |
| LIS-style DP | best answer ending at a position/value |
| Interval DP | answer for interval $[l,r]$ |
| Tree DP | answer for a subtree plus connection state |
| Digit DP | processed prefix, tight flag, and digit state |
| State-compression DP | processed subset represented by a bitmask |
| DAG DP | best answer ending at a vertex in topological order |

## Problem index

| Problem | DP state | Transition choice | Supporting ideas |
| --- | --- | --- | --- |
| [[luogu P6005]] | maximum revenue for each exact day and ending city | arrive from an incoming neighbor in the previous day | layered DAG, quadratic cost, finite time bound |
| [[luogu P7962]] | minimum square sum for each current sequence sum | insert the next sorted difference on the left or right | variance identity, difference swaps, single-valley greedy structure |
| [[mock contest2026-7-30]] T3 partial | distinct subsequences after each position of the explicit string | skip or end at the current character, removing duplicates | recursive construction, last-character counts, $O(2^n)$ partial solution |
| [[mock contest2026-8-9]] T3 | processed upper-bound prefix, its inversion count, digit frequencies, and digit sum | choose the first smaller digit or continue equal to the bound | combinatorial suffix contributions, modular arithmetic |

## First case study: P7962

[[luogu P7962]] is a useful example of how DP often begins only after other subjects simplify the search space:

1. mathematics rewrites variance as $n\sum a_i^2-(\sum a_i)^2$;
2. a difference array turns every operation into an adjacent swap;
3. an exchange proof shows that an optimum has a single-valley difference order;
4. DP decides the remaining left-or-right choices.

The state stores the current sequence sum because the left-insertion square contribution contains the term $2jd_i$. This illustrates the rule:

> Store exactly the past quantity needed to calculate the next transition's contribution.

## Proof skeleton

- **State meaning:** define every dimension precisely.
- **Coverage:** every valid solution corresponds to at least one transition path.
- **No overcount or invalid state:** every transition preserves the constraints.
- **Optimality:** the recurrence considers the final decision of an optimal solution.

## 洛谷模板题复习

[[Luogu Template Problems|洛谷模板题：代码索引与题解]] — 48 道题、61 份源码，含 4 道个人指定模板与 48 篇完整题解。

| 题解 | 算法 |
| --- | --- |
| [[luogu P3387]] | Tarjan SCC + DAG 最长路 |

## Navigation

[[OI Index|← OI Index]] · [[Mathematics]] · [[Graph Theory]]
