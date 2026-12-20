---
problem: P3807
title: "【模板】卢卡斯定理 / Lucas 定理"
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
link: https://www.luogu.com.cn/problem/P3807
---

# P3807 【模板】卢卡斯定理 / Lucas 定理

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3807) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

求 $\binom{n+m}{n}\bmod p$，其中 p 为质数，n、m 可能大于 p。

## 算法介绍

Lucas 定理将组合数按 p 进制逐位分解：

$$\binom NM\equiv\binom{N\bmod p}{M\bmod p}\binom{\lfloor N/p\rfloor}{\lfloor M/p\rfloor}\pmod p.$$

每个小组合数的上下标小于 p，阶乘不存在 p 因子，可以用模逆元计算。

## 解题步骤

1. 预处理 $0!$ 到 $(p-1)!$ 对 p 的余数。
2. 若某位 $M_i>N_i$，该小组合数为 0；否则用阶乘和逆元求值。
3. 不断令 `N/=p, M/=p`，把各位的小组合数相乘。
4. 本题带入 N=n+m、M=n，多测按当前质数重新预处理。

## 正确性说明

模 p 下 $(1+x)^p\equiv1+x^p$。把 N 写成 p 进制后，$(1+x)^N$ 分解为各位因子 $(1+x^{p^i})^{N_i}$；比较 $x^M$ 的系数，就得到各位组合数的乘积。

## 小例子

$\binom82\bmod5$：8 的五进制为 13，2 为 02，结果为 $\binom32\binom10=3$，也等于 28 mod 5。

## 复杂度

本地预处理 $O(p)$，每个小组合数单独快速幂求逆，总约 $O(p+\log_pN\log p)$；空间 $O(p)$。不能对合数模数直接使用费马逆元。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：卢卡斯定理.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3807/%E5%8D%A2%E5%8D%A1%E6%96%AF%E5%AE%9A%E7%90%86.cpp)
- [源码 2：卢卡斯定理 Lucas 定理.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3807/%E5%8D%A2%E5%8D%A1%E6%96%AF%E5%AE%9A%E7%90%86%20Lucas%20%E5%AE%9A%E7%90%86.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3807/README.md)

## Related

[[Mathematics]] · [[luogu P4720]] · [[luogu P2613]]
