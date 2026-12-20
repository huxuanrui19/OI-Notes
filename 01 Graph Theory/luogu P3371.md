---
problem: P3371
title: "【模板】单源最短路径（弱化版）"
template_status: "官方标题模板（2026-10-24 核对）"
updated: 2026-10-27
tags:
  - oi
  - luogu
  - template
  - solution
indexes:
  - "[[Luogu Template Problems]]"
  - "[[Graph Theory]]"
link: https://www.luogu.com.cn/problem/P3371
---

# P3371 【模板】单源最短路径（弱化版）

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3371) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

给定有向带权图及源点 $s$，输出从 $s$ 到各顶点的最短距离。本地使用 SPFA。

## 算法介绍

SPFA 是用队列组织 Bellman–Ford 松弛的实现。只有距离刚变小的顶点，才可能让其出边终点进一步变小，因此将这些顶点排入队列；`inq` 防止一个顶点同时重复排队。

## 解题步骤

1. `dis[s]=0`，其他距离为 INF，源点入队。
2. 弹出 $u$ 并清除入队标记。对每条 $u\to v$，若 `dis[u]+w < dis[v]` 就更新。
3. 被更新的 $v$ 若不在队列中则入队。重复直到队列为空，输出距离。

## 正确性说明

每个有限距离始终是某条实际路径的长度，因此不会小于最短距离。无可达负环时，队列为空意味着所有可达边均无法继续松弛；沿任意最短路径逐边应用这个不等式，可得最终距离不大于该最短路径长度，两侧合起来即为最短距离。

## 小例子

$s\to a$ 权 5，$s\to b$ 权 1，$b\to a$ 权 1。即使先把 $a$ 更新为 5，之后仍会被 $b$ 更新为 2。

## 复杂度

最坏 $O(nm)$，空间 $O(n+m)$；不能把常见数据上较快当成复杂度保证。有可达负环时需要额外检测；标准版非负边权题优先使用 Dijkstra。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】单源最短路径（弱化版）.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3371/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E5%8D%95%E6%BA%90%E6%9C%80%E7%9F%AD%E8%B7%AF%E5%BE%84%EF%BC%88%E5%BC%B1%E5%8C%96%E7%89%88%EF%BC%89.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3371/README.md)

## Related

[[Graph Theory]] · [[luogu P4779]] · [[luogu P3385]]
