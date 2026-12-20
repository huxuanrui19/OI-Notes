---
problem: P5495
title: "【模板】Dirichlet 前缀和"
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
link: https://www.luogu.com.cn/problem/P5495
---

# P5495 【模板】Dirichlet 前缀和

[题目与输入输出约定](https://www.luogu.com.cn/problem/P5495) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

按题给随机生成器产生数组 a，计算 $b_k=\sum_{d\mid k}a_d\pmod{2^{32}}$，最后输出全部 b 的异或和。

## 算法介绍

这是按整除关系进行的前缀变换。按每个质数 p 处理其指数方向：令 j 递增，执行 `b[p*j]+=b[j]`，就能把低次 p 因子的贡献向高次累积。处理所有质数后，每个约数的贡献恰好传到倍数位置。

## 解题步骤

1. 严格按题面的 xorshift 操作生成 a，初始 `b=a`，使用 32 位无符号类型。
2. 逐个处理质数 p，对 j 从 1 到 floor(n/p) 递增执行加法。
3. 本地将筛质数和变换合并：尚未标记的 i 是质数，处理其倍数时同时作标记。
4. 遍历 b，异或得到最终输出。

## 正确性说明

处理一个质数时，递增 j 使 `b[p*j]` 读取到 b[j] 已包含的更低 p 次幂贡献，形成这个指数维度的前缀和。整数的质因数分解唯一，逐个质数完成这些独立维度的累积后，正好覆盖所有约数且没有重复。无符号溢出实现模 $2^{32}$ 的加法。

## 小例子

设初始 a=[1,2,3,4]，变换结果为 `[1,3,4,7]`，因为 4 的约数为 1、2、4，其值是 1+2+4=7。这里展示的是变换，不是题面随机生成器的一组输入。

## 复杂度

$\sum_{p\le n}n/p=O(n\log\log n)$ 时间，空间 $O(n)$。循环方向不可倒置，否则会漏掉质数幂链的累积。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】Dirichlet 前缀和.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P5495/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91Dirichlet%20%E5%89%8D%E7%BC%80%E5%92%8C.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P5495/README.md)

## Related

[[Mathematics]] · [[luogu P3383]] · [[luogu P4213]]
