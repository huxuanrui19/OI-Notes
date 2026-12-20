---
problem: P3368
title: "【模板】树状数组 2"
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
link: https://www.luogu.com.cn/problem/P3368
---

# P3368 【模板】树状数组 2

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3368) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

维护数组，支持给区间 $[l,r]$ 的每个元素加 $k$，以及查询某个位置的当前值。

## 算法介绍

用差分 $d_i=a_i-a_{i-1}$ 把区间修改转成两个端点修改。因为 $a_x=\sum_{i=1}^{x}d_i$，只需一棵树状数组维护差分的前缀和。

## 解题步骤

1. 读入原数组，将每个差分值加入树状数组。
2. 区间加执行 `add(l,k)` 与 `add(r+1,-k)`。
3. 单点查询返回 `sum(x)`。更新沿 `i += lowbit(i)`，查询沿 `i -= lowbit(i)`。

## 正确性说明

当 $x<l$ 时前缀和不包含修改端点；当 $l\le x\le r$ 时只包含 $+k$；当 $x>r$ 时同时包含 $+k,-k$ 并抵消。因此恰好修改目标区间。

## 小例子

`a=[2,4,1]`，差分为 `[2,2,-3]`。给 `[2,3]` 加 5 后，查询 2 的前缀差分和为 9，查询 1 仍为 2。

## 复杂度

本地初始化 $O(n\log n)$，每次操作 $O(\log n)$，空间 $O(n)$。数组要容纳 `r+1` 的边界；下标不得从 0 更新。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】树状数组 2.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3368/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E6%A0%91%E7%8A%B6%E6%95%B0%E7%BB%84%202.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3368/README.md)

## Related

[[Data Structures]] · [[luogu P3374]] · [[luogu P3372]]
