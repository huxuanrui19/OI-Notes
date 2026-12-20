---
problem: B3647
title: "【模板】Floyd"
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
link: https://www.luogu.com.cn/problem/B3647
---

# B3647 【模板】Floyd

[题目与输入输出约定](https://www.luogu.com.cn/problem/B3647) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

给定带权无向图，求任意两点间的最短距离并输出距离矩阵。

## 算法介绍

Floyd 是按“允许作为中间点的集合”划分阶段的动态规划。令 $D_k(i,j)$ 表示中间点只能从前 $k$ 个点中选时的最短距离。新加入点 $k$ 后，最优路径要么不经过它，要么拆成 $i\to k$ 与 $k\to j$ 两段：

$$D_k(i,j)=\min(D_{k-1}(i,j),D_{k-1}(i,k)+D_{k-1}(k,j)).$$

## 解题步骤

1. 对角线置零，其他位置置为足够大的 INF；读入重边时保留最小权值。
2. 最外层枚举中间点，内层枚举起点和终点，进行上述转移。
3. 输出最终矩阵。源码虽然把外层变量命名为 `i`，它承担的仍是中间点角色。

## 正确性说明

按阶段归纳。任一最短路若不含新中间点，旧答案已经覆盖；若含它，在无负环的前提下可拆成两条不再以它为内部点的最短路。因此转移穷尽情况。中间点必须位于最外层，不能按变量名机械交换循环。

## 小例子

边 $1\!-!2$ 权为 2，$2\!-!3$ 权为 3，$1\!-!3$ 权为 9。允许 2 作中间点时，$d[1][3]$ 从 9 变为 5。

## 复杂度

时间 $O(n^3)$，空间 $O(n^2)$。迁移到可能不可达或带负边的图时，先判断两段距离有效，再相加，避免 INF 参与错误转移。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】Floyd.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/B3647/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91Floyd.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/B3647/README.md)

## Related

[[Graph Theory]] · [[luogu P4779]]
