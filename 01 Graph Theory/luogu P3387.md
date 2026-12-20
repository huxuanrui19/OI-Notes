---
problem: P3387
title: "【模板】缩点 / 强连通分量"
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
  - "[[Dynamic Programming]]"
link: https://www.luogu.com.cn/problem/P3387
---

# P3387 【模板】缩点 / 强连通分量

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3387) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

在有向带点权图上选择一条可重复经过顶点和边的路线，每个点的权值只计一次，求最大总权值。

## 算法介绍

环使普通 DAG 动态规划无法直接使用。先求强连通分量，将每个 SCC 压成一个点并累加点权；缩点图必为 DAG，于是转为 DAG 最大权路径。

## 解题步骤

1. 用 Tarjan 求 `sccno[u]`，令 `weight[C]` 为分量内权值和。
2. 原边两端属于不同 SCC 时建立对应的缩点边，同分量内的边丢弃。
3. 按拓扑序维护以 $C$ 结尾的最优值，初值可设 `dp[C]=weight[C]`；转移 `dp[V]=max(dp[V],dp[U]+weight[V])`。
4. 输出最大 dp。本地另一版本使用逆拓扑序，维护“从该点出发”的最大值，方向要对应。

## 正确性说明

本题点权非负，SCC 内可以从任一入口走遍需要的点再到任一出口，因此整体累加不会丢失最优方案。若缩点后还有环，环上各 SCC 应互相可达，违背极大性。DAG 中按拓扑序转移时，所有前驱已处理完毕。

## 小例子

1、2 互相可达，点权分别 2、3，并有 $2\to3$，点 3 权为 4。先缩成权 5 的分量，再走到 3，答案为 9。

## 复杂度

Tarjan、建图和队列拓扑 DP 为 $O(n+m)$；本地逆拓扑版本额外排序拓扑编号，为 $O(n\log n)$。空间 $O(n+m)$。负点权或不允许重复走边的变体不能直接照搬“分量权值求和”。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：P3387.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3387/P3387.cpp)
- [源码 2：【模板】缩点.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3387/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E7%BC%A9%E7%82%B9.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3387/README.md)

## Related

[[Graph Theory]] · [[Dynamic Programming]] · [[tarjan algorithm]] · [[luogu B3609]]
