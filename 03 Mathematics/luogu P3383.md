---
problem: P3383
title: "【模板】线性筛素数"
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
link: https://www.luogu.com.cn/problem/P3383
---

# P3383 【模板】线性筛素数

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3383) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

在给定范围内筛出素数，回答第 k 个素数的查询。

## 算法介绍

线性筛让每个合数只由它的最小质因子筛掉。递增处理 i：若尚未被标记则是新素数；依次枚举已知素数 p，标记 i·p，并在 p 整除 i 时停止。

## 解题步骤

1. 标记 1 不是素数，准备素数表。
2. 对 $i=2\ldots n$，若未标记，将它加入素数表。
3. 对质数 p，在乘积不越界时标记 i·p；若 `i%p==0`，立即 break。
4. 查询时直接读取素数表第 k 项。

## 正确性说明

内层循环中，被处理的 p 不大于 i 的最小质因子，因此 p 就是 i·p 的最小质因子。任一合数 x 都可唯一写成“x 除以最小质因子”乘“最小质因子”，故恰好被筛一次。

## 小例子

处理 i=6 时先用 p=2 标记 12，随后停止；18 会在 i=9、p=2 时标记，不应在 i=6、p=3 时重复筛。

## 复杂度

标准算法时间 $O(n)$、空间 $O(n)$，查询 $O(1)$。本地实际固定筛到 N≈10⁸，未使用输入 n 限制循环；两个 int 大数组约占 800 MB，且 `i*pri[j]` 先按 int 相乘有溢出风险，复用时要按 n 分配并用 `1LL*i*p` 判断。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】线性筛素数.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3383/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E7%BA%BF%E6%80%A7%E7%AD%9B%E7%B4%A0%E6%95%B0.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3383/README.md)

## Related

[[Mathematics]] · [[luogu P4213]] · [[luogu P5495]]
