---
aliases:
  - Graph Theory Index
  - Graph Algorithms
tags:
  - graph
  - index
  - moc
color: red
---

# 🔴 Graph Theory

> [!abstract] Subject map
> Model objects as vertices and relationships as edges, then identify whether the real task is reachability, connectivity, shortest path, a tree property, or component decomposition.

## Core roadmap

| Area | Questions to ask | Notes |
| --- | --- | --- |
| Tree ancestors | Can deterministic parent jumps answer an ancestor or LCA query? | [[Binary Lifting]] |
| Directed reachability | Can an allowed reassignment be completed into an exchange cycle? | [[luogu P8186]] — permutation cycles, Boolean Floyd, SCCs |
| Traversal | Is plain reachability or layer distance enough? | [[luogu P15547]], [[luogu T778421]] |
| Shortest paths | Are weights nonnegative? Are there many sources? | [[luogu T778423]] |
| Connectivity | Are edges only added, or must changes be undone? | [[luogu P12274]] |
| Low-link algorithms | Do we need SCCs, bridges, articulation points, or contraction? | [[tarjan algorithm]], [[tarjan algorithm#Luogu P1656 — 炸铁路]] |
| Trees | Is the path unique? Can it be reduced to root information? | [[luogu P4551]], [[luogu P16222]], [[luogu T778421]] |

## Algorithm notes

- [[tarjan algorithm]] — connectivity definitions, SCC, articulation points, bridges, biconnected components, and contraction.
- [[Data Structures#Disjoint-set union]] — DSU and rollback DSU connections.
- [[01-Trie]] — useful after converting tree paths into root-prefix XOR values.

## Problem index

| Problem | Main graph idea | Secondary techniques |
| --- | --- | --- |
| [[luogu P8186]] | acceptable gift assignments form permutation cycles; a chosen edge needs a return path | Boolean Floyd, inverse preference ranks, SCC interpretation |
| [[luogu P6005]] | add time layers to make a cyclic graph acyclic | dynamic programming, quadratic-cost time bound |
| [[luogu P12274]] | dynamic connectivity with rollback DSU | stack, data structure |
| [[tarjan algorithm#Luogu P1656 — 炸铁路\|P1656 炸铁路]] | find every bridge in an undirected graph | Tarjan low-link; small-data DSU alternative |
| [[luogu P15547]] | component structure, bipartiteness, cycles | BFS |
| [[luogu P16222]] | count valid paths in induced tree components | DSU, inclusion-exclusion, number theory |
| [[luogu P4551]] | tree-path XOR becomes two root XORs | binary trie |
| [[luogu T778423]] | closest pair of key vertices | multi-source Dijkstra |
| [[luogu T778421]] | detect uniqueness of a tree diameter | BFS, tree structure |
| [[mock contest2026-7-30]] T4 partial | count bridges after deleting zero or one edge | Tarjan low-link, $O(m(n+m))$ brute force for small $m$ |

## Recognition checklist

- Does a known feasible one-to-one assignment let us model changes as disjoint cycles? See [[luogu P8186]].
- Does the input describe relationships rather than an ordered sequence?
- Is there a unique path, indicating a tree?
- Does an operation change connectivity over time?
- Can many sources be inserted into one shortest-path search?
- Can a difficult path value be written using two root-prefix values?

## 洛谷模板题复习

[[Luogu Template Problems|洛谷模板题：代码索引与题解]] — 48 道题、61 份源码，含 4 道个人指定模板与 48 篇完整题解。

| 题解 | 算法 |
| --- | --- |
| [[luogu B3609]] | Tarjan 强连通分量 |
| [[luogu B3647]] | Floyd 全源最短路 |
| [[luogu P1656]] | Tarjan 求桥 |
| [[luogu P3366]] | Kruskal + 并查集 |
| [[luogu P3371]] | SPFA 单源最短路 |
| [[luogu P3379]] | 树链剖分求 LCA |
| [[luogu P3384]] | 重链剖分 + 懒标记线段树 |
| [[luogu P3385]] | SPFA 判负环 |
| [[luogu P3386]] | 增广路二分图匹配 |
| [[luogu P3387]] | Tarjan SCC + DAG 最长路 |
| [[luogu P3388]] | Tarjan 割点 |
| [[luogu P4779]] | 堆优化 Dijkstra |
| [[luogu P7771]] | Hierholzer 有向图欧拉路径 |
| [[luogu P8435]] | Tarjan 点双连通分量 |
| [[luogu P8436]] | Tarjan 边双连通分量 |

## Navigation

[[OI Index|← OI Index]] · [[Data Structures]] · [[Mathematics]]
