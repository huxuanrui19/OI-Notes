---
problem: P8435
title: "【模板】点双连通分量"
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
link: https://www.luogu.com.cn/problem/P8435
---

# P8435 【模板】点双连通分量

[题目与输入输出约定](https://www.luogu.com.cn/problem/P8435) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

分解无向图的点双连通分量。一个割点可以同时属于多个点双，孤立点也要单独输出。

## 算法介绍

点双的划分发生在 `low[v] >= dfn[u]` 的 DFS 父子边上。用栈暂存尚未归入分量的点：当子树无法越过 $u$，从栈顶弹到 $v$，再加上 $u$，形成一个点双。$u$ 留在外层结构中，所以能属于多个分量。

## 解题步骤

1. DFS 时将顶点压栈，维护 `dfn,low`。
2. 子节点返回后，若满足分界条件，弹出至子节点并加入父节点，保存这个点双。
3. 无邻边顶点单独成为一个分量；对每个连通块启动搜索。
4. 本地源码还把每个点双与其中的割点连接，构造块割树结构；题目输出只需要点双列表。

## 正确性说明

分界条件表示当前子树与上方图仅通过 $u$ 相接，因此不能与上方点构成同一个更大的点双。栈中尚未被内层分界分离的点则仍在这一块中。反复弹栈恰好在每个割点边界拆分，保留共享割点而不丢失顶点。

## 小例子

两个三角形 $1-2-3-1$ 与 $3-4-5-3$ 共享点 3。点双是 `{1,2,3}` 和 `{3,4,5}`，不能把 3 只分配给其中一个。

## 复杂度

时间和空间均为 $O(n+m)$，包括输出的总顶点出现次数。自环、孤立点和 DFS 根按本题约定处理。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】点双连通分量.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P8435/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E7%82%B9%E5%8F%8C%E8%BF%9E%E9%80%9A%E5%88%86%E9%87%8F.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P8435/README.md)

## Related

[[Graph Theory]] · [[tarjan algorithm]] · [[luogu P3388]] · [[luogu P8436]]
