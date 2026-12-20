---
problem: P3367
title: "【模板】并查集"
template_status: "官方标题模板（2026-10-24 核对）"
updated: 2026-10-27
tags:
  - oi
  - luogu
  - template
  - solution
indexes:
  - "[[Luogu Template Problems]]"
  - "[[Data Structures]]"
link: https://www.luogu.com.cn/problem/P3367
---

# P3367 【模板】并查集

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3367) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

维护一些互不相交的集合，支持合并两个元素所在集合，以及查询两个元素是否属于同一集合。

## 算法介绍

并查集用一片父指针森林表示集合，每棵树的根是代表元。`find(x)` 返回代表元；路径压缩把搜索途中顶点直接连向根，加快后续访问。合并必须连接两个根，不能只修改任意普通节点。

## 解题步骤

1. 初始化 `fa[i]=i`，每个元素单独成集。
2. 合并时先求 `rx=find(x), ry=find(y)`，若不同则令一个根的父亲为另一个根。
3. 查询时比较两个代表元，相同输出 Y，否则 N。

## 正确性说明

初始化正确表示单点集合。路径压缩只改变同一棵树内部的父指针，不改变成员；连接两个根恰好合并两个完整集合。归纳可得任意时刻，同代表元当且仅当同集合。

## 小例子

合并 1、2，再合并 2、3，则 `find(1)==find(3)`；没有和它们合并过的 4 仍独立。

## 复杂度

空间 $O(n)$。标准的“路径压缩 + 按大小/秩合并”有均摊 $O(\alpha(n))$ 单次复杂度；本地只有路径压缩、未维护秩，不能直接宣称满足这个组合的证明条件。回滚版本通常禁用路径压缩。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】并查集.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3367/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E5%B9%B6%E6%9F%A5%E9%9B%86.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3367/README.md)

## Related

[[Data Structures]] · [[luogu P3366]]
