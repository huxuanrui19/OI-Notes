---
problem: P2197
title: "【模板】Nim 游戏"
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
link: https://www.luogu.com.cn/problem/P2197
---

# P2197 【模板】Nim 游戏

[题目与输入输出约定](https://www.luogu.com.cn/problem/P2197) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

标准 Nim：每步选一堆移走至少一颗石子，不能行动者输，判断先手是否必胜。

## 算法介绍

Nim 和是所有堆大小的按位异或。异或和为 0 的局面是必败态，非零是必胜态；只需计算一次异或，无需搜索博弈树。

## 解题步骤

1. 每组将异或累计值初始化为 0。
2. 读入每堆大小，累积 `xor_sum ^= a[i]`。
3. 非零输出 Yes，零输出 No。

## 正确性说明

从异或和 0 出发，只改变一堆从 a 到 b，且 a≠b，新异或为 a xor b，必非零。从非零异或 X 出发，取 X 最高的 1 位，在该位为 1 的一堆 a 上改成 a xor X；新值小于 a，是合法减少，并使总异或变为 0。两种性质共同刻画必败态。

## 小例子

`1,2,3` 异或为 0，先手必败。`1,2,4` 异或为 7，可把 4 改为 3，使对方面对零异或局面。

## 复杂度

时间 $O(n)$，额外空间 $O(1)$。最后取完者输的 misère Nim 规则不同，不能直接套用结论。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：Nim 游戏.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P2197/Nim%20%E6%B8%B8%E6%88%8F.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P2197/README.md)

## Related

[[Mathematics]] · [[luogu P2252]]
