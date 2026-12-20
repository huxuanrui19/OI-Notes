---
problem: P3384
title: "【模板】重链剖分 / 树链剖分"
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
link: https://www.luogu.com.cn/problem/P3384
---

# P3384 【模板】重链剖分 / 树链剖分

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3384) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

在带点权的树上支持路径加、路径和、子树加、子树和，结果按指定模数取模。

## 算法介绍

重链剖分把树上路径切成 $O(\log n)$ 个连续区间。重儿子优先的 DFS 序还保证每棵子树整体连续，于是可以用同一棵懒标记线段树维护四类操作。

## 解题步骤

1. 求 `fa,dep,siz,son`，再求 `top,dfn`，将点权放入 `w[dfn[u]]`。
2. 路径端点不在同链时，处理较深链顶到端点的区间，再跳到链顶父亲；最后处理同链区间。
3. 子树 $u$ 对应 `[dfn[u], dfn[u]+siz[u]-1]`。
4. 线段树整段加 $d$ 时令 `sum += d*len`，维护并下传加法标记。

## 正确性说明

每次路径跳链都会取走一段互不重叠的路径，直到两端相遇所在链，恰好覆盖原路径。DFS 在结束 $u$ 前会访问它的所有后代，所以子树区间也完整且没有其他点。线段树按区间长度更新和，因此四类操作均正确。

## 小例子

树为 $1-2,1-3,2-4$。路径 $4\to3$ 恰好覆盖 4、2、1、3；对子树 2 加值则只影响 2 和 4。

## 复杂度

预处理 $O(n)$；路径操作 $O(\log^2 n)$，子树操作 $O(\log n)$；空间 $O(n)$。本地 `addtag` 的参数为 `int`，且 `len*d` 先按 int 计算，存在大数溢出风险；本文解释目标算法，未改动历史源码。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】重链剖分&树链剖分.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3384/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E9%87%8D%E9%93%BE%E5%89%96%E5%88%86%26%E6%A0%91%E9%93%BE%E5%89%96%E5%88%86.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3384/README.md)

## Related

[[Graph Theory]] · [[Data Structures]] · [[Segment Tree]] · [[luogu P3379]] · [[luogu P3372]]
