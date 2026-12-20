---
problem: P3366
title: "【模板】最小生成树"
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
  - "[[Data Structures]]"
  - "[[Greedy]]"
link: https://www.luogu.com.cn/problem/P3366
---

# P3366 【模板】最小生成树

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3366) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

求无向带权图的最小生成树权值和；无法连接全部顶点时输出 `orz`。

## 算法介绍

Kruskal 把已选边视为一片森林。按照边权由小到大扫描，用并查集判断两端是否已连通，只接纳连接不同连通块的边。这样不会产生环。

## 解题步骤

1. 初始化每个顶点单独一个并查集，所有边按权值排序。
2. 若两个端点的代表元不同，合并集合、加入边权并增加已选边数。
3. 选满 $n-1$ 条即可结束；全部边处理后不足 $n-1$ 条则无生成树。

## 正确性说明

一条被接纳的边跨越当前两个连通块，且是扫描到的最轻可用跨割边。若某棵最优生成树没有这条边，加入后形成的环中存在另一条跨割边，其权重不小于当前边；交换不会变差。逐次交换即可得到 Kruskal 的结果。

## 小例子

三角形边权为 1、2、5。先选 1 和 2，第三条形成环被跳过，总权值为 3。

## 复杂度

排序 $O(m\log m)$ 主导时间，空间 $O(n+m)$。本地权值和为 `int`，推广到更大权值范围时应改用 `long long`。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】最小生成树.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3366/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E6%9C%80%E5%B0%8F%E7%94%9F%E6%88%90%E6%A0%91.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3366/README.md)

## Related

[[Graph Theory]] · [[Data Structures]] · [[Greedy]] · [[luogu P3367]]
