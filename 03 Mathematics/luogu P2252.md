---
problem: P2252
title: "【模板】威佐夫博弈 / [SHOI2002] 取石子游戏"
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
link: https://www.luogu.com.cn/problem/P2252
---

# P2252 【模板】威佐夫博弈 / [SHOI2002] 取石子游戏

[题目与输入输出约定](https://www.luogu.com.cn/problem/P2252) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

两堆石子，每步可从任一堆取任意正数颗，或从两堆取相同正数颗。取完者胜，判断最优策略下先手胜负。

## 算法介绍

威佐夫博弈的必败对为 $(A_k,B_k)$：

$$A_k=\lfloor k\phi\rfloor,\quad B_k=A_k+k,\quad\phi=(1+\sqrt5)/2,\quad k\ge0.$$

把两堆排序为 a≤b，其差 k=b−a 唯一确定候选必败对，因此只需比较 a 与 $\lfloor k\phi\rfloor$。

## 解题步骤

1. 令 `a=min(n,m), k=abs(n-m)`。
2. 求 `floor(k*phi)`；相等输出 0，否则输出 1。
3. 游戏每次减少总石子数，不会无限进行；双方最优时结果可判定，不需要输出无法确定。

## 正确性说明

必败对也可构造为：A_k 是之前所有 A、B 中没出现的最小非负整数，B_k=A_k+k。它们的差各不相同，且每个正整数在两列恰出现一次，所以必败对之间不能通过减一堆或等量减少两堆互达；任意其他局面则可以减少到某个必败对。互补 Beatty 序列公式给出上述黄金比例闭式，由此得到判定。

## 小例子

最初的必败对是 `(0,0),(1,2),(3,5),(4,7)`。`(2,2)` 可以一次取空，所以必胜；`(3,5)` 为必败。

## 复杂度

固定宽度计算为 $O(1)$ 时间和空间。本地使用 long double；若推广到很大整数，应使用高精度或整数方法保证 floor 边界正确，而不能只增加一个经验 epsilon。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：取石子游戏【模板】威佐夫博弈.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P2252/%E5%8F%96%E7%9F%B3%E5%AD%90%E6%B8%B8%E6%88%8F%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E5%A8%81%E4%BD%90%E5%A4%AB%E5%8D%9A%E5%BC%88.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P2252/README.md)

## Related

[[Mathematics]] · [[luogu P2197]]
