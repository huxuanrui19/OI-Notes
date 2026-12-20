---
problem: B3609
title: "[图论与代数结构 701] 强连通分量"
template_status: "个人指定模板"
updated: 2026-10-27
tags:
  - oi
  - luogu
  - template
  - solution
indexes:
  - "[[Luogu Template Problems]]"
  - "[[Graph Theory]]"
link: https://www.luogu.com.cn/problem/B3609
---

# B3609 [图论与代数结构 701] 强连通分量

[题目与输入输出约定](https://www.luogu.com.cn/problem/B3609) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 个人指定模板。这是个人模板分类，不改变洛谷官方标题。

## 题意

将有向图划分成全部强连通分量。每个分量内部按顶点编号递增输出，分量之间按最小顶点编号递增输出。本题按你的指定纳入模板集合。

## 算法介绍

强连通分量（SCC）是两两互相可达的极大点集。Tarjan 用一次 DFS、发现时间 `dfn`、回溯值 `low` 和一个尚未确定归属的点栈提取这些集合。`instk` 区分仍属于当前搜索过程的点与已经输出的分量。

## 解题步骤

1. 进入 $u$ 时设置 `dfn[u]=low[u]=++timer`，并入栈。
2. 未访问的邻点先递归，再用 `low[v]` 更新 `low[u]`；已访问且在栈中的邻点，用 `dfn[v]` 更新。
3. 当 `low[u]==dfn[u]`，从栈顶弹到 $u$，这些点组成一个 SCC。
4. 对所有未访问顶点启动 DFS。将每个分量排序，再按分量最小元素排序输出。

## 正确性说明

栈保存已经发现、但尚不能与祖先分开的点。若 $u$ 的回溯值等于自身发现时间，当前尚未弹出的相关后代已不能回到更早的栈内点；它们经 DFS 树从 $u$ 可达，并能回到该分量，因此恰好在此闭合为一个极大强连通集合。

## 小例子

$1\to2\to1$、$2\to3$、$3\to4\to3$ 得到两个分量：`1 2` 和 `3 4`。单向的 $2\to3$ 不能把它们合并。

## 复杂度

Tarjan 为 $O(n+m)$，空间 $O(n+m)$。满足输出顺序的排序通常为 $O(n\log n)$；本地 `cmp(vector<int> a, vector<int> b)` 按值传参，会额外复制分量，若优化应改为常量引用。SCC 与无向图的点双、边双不能混用判定。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：B3609.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/B3609/B3609.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/B3609/README.md)

## Related

[[Graph Theory]] · [[tarjan algorithm]] · [[luogu P3387]] · [[luogu P3388]]
