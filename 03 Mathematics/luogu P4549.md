---
problem: P4549
title: "【模板】裴蜀定理"
template_status: "官方标题模板（2026-10-24 核对）"
updated: 2026-10-27
tags:
  - oi
  - luogu
  - template
  - solution
indexes:
  - "[[Luogu Template Problems]]"
  - "[[Mathematics]]"
link: https://www.luogu.com.cn/problem/P4549
---

# P4549 【模板】裴蜀定理

[题目与输入输出约定](https://www.luogu.com.cn/problem/P4549) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

允许用整数系数对给定整数作线性组合，求能得到的最小正值。

## 算法介绍

裴蜀定理说明，a、b 的全部整数线性组合构成 $\gcd(a,b)$ 的整数倍。推广到多个数，其最小正线性组合就是所有数的 gcd。

## 解题步骤

1. 初始化 `g=0`。
2. 依次令 `g=gcd(g,a[i])`。
3. 输出非负 gcd；本地最终对累计值取 abs。

## 正确性说明

每个输入都是 g 的倍数，因此任意整数线性组合也都是 g 的倍数，不可能产生更小正数。反过来，两数的 gcd 可由 exgcd 构造出来，逐个合并即可把全部数的 gcd 表示为原数的整数线性组合，所以 g 本身可达。

## 小例子

6、10 的 gcd 为 2，而 $2\cdot6-1\cdot10=2$，说明 2 可达且任何正组合结果都不会小于 2。

## 复杂度

时间 $O(n\log A)$，流式计算额外空间 $O(1)$；本地保存数组，空间 $O(n)$。若所有数都是 0，则不存在正线性组合；应遵循具体题目的输入约束与定义。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：P4549.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P4549/P4549.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P4549/README.md)

## Related

[[Mathematics]] · [[luogu P5656]]
