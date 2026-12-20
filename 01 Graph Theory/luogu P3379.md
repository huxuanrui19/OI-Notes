---
problem: P3379
title: "【模板】最近公共祖先（LCA）"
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
link: https://www.luogu.com.cn/problem/P3379
---

# P3379 【模板】最近公共祖先（LCA）

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3379) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

在指定根的树上，多次查询两个点的最近公共祖先 LCA。

## 算法介绍

本地采用重链剖分。每个点选子树最大的孩子为重儿子，重边连成重链，记录每个点的链顶 `top`。沿根路径跨越一条轻边时，子树规模至少缩小一半，所以轻边数量是 $O(\log n)$。

## 解题步骤

1. 第一次 DFS 求父亲、深度、子树大小和重儿子。
2. 第二次 DFS 让重儿子继承链顶，轻儿子建立新链。
3. 查询时若链顶不同，令链顶较深的一点跳到 `fa[top[x]]`；链顶相同后返回较浅的点。

## 正确性说明

不同链且链顶更深的一侧，其链顶到该点这一段不可能包含另一个点的祖先，因此可以整体跳过而不越过 LCA。进入同一条链后，两点祖先关系确定，较浅者就是最近公共祖先。

## 小例子

树边为 $1-2,1-3,2-4,2-5$，根为 1。查询 `(4,5)` 返回 2，查询 `(4,3)` 返回 1。

## 复杂度

预处理 $O(n)$，单次查询 $O(\log n)$，空间 $O(n)$。链状树可能产生很深递归，重写时要考虑栈容量。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】最近公共祖先（LCA）(树链剖分).cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3379/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E6%9C%80%E8%BF%91%E5%85%AC%E5%85%B1%E7%A5%96%E5%85%88%EF%BC%88LCA%EF%BC%89%28%E6%A0%91%E9%93%BE%E5%89%96%E5%88%86%29.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3379/README.md)

## Related

[[Graph Theory]] · [[luogu P3384]]
