---
problem: P3865
title: "【模板】ST 表 & RMQ 问题"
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
link: https://www.luogu.com.cn/problem/P3865
---

# P3865 【模板】ST 表 & RMQ 问题

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3865) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

数组不再修改，多次查询区间最大值。

## 算法介绍

Sparse Table 预处理所有长度为二次幂的区间答案。定义 `st[i][k]` 是从 $i$ 开始、长度 $2^k$ 的最大值，可以合并两个长度为 $2^{k-1}$ 的半段得到。

## 解题步骤

1. 设置 `st[i][0]=a[i]`。
2. 对合法区间转移 `st[i][k]=max(st[i][k-1],st[i+2^(k-1)][k-1])`。
3. 查询 $[l,r]$ 时取 $k=\lfloor\log_2(r-l+1)\rfloor$，返回 `max(st[l][k],st[r-2^k+1][k])`。

## 正确性说明

预处理的两半恰好覆盖整段。查询选出的左右两段共同覆盖 $[l,r]$，可能重叠；但重复取最大值不会改变结果，即 max 有幂等性。因此无需拆成许多不重叠区间。

## 小例子

查询长度 6 的区间，取左端长度 4 与右端长度 4 两段。中间虽重复覆盖 2 个位置，对最大值无影响；若改成求和，就会重复计算。

## 复杂度

预处理 $O(n\log n)$ 时间与空间，查询 $O(1)$。只适用于静态数据及相应可重叠合并的运算。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：ST 表 && RMQ 问题.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3865/ST%20%E8%A1%A8%20%26%26%20RMQ%20%E9%97%AE%E9%A2%98.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3865/README.md)

## Related

[[Data Structures]] · [[Sparse Table]] · [[luogu P3372]]
