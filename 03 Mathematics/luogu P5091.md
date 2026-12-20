---
problem: P5091
title: "【模板】扩展欧拉定理"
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
link: https://www.luogu.com.cn/problem/P5091
---

# P5091 【模板】扩展欧拉定理

[题目与输入输出约定](https://www.luogu.com.cn/problem/P5091) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

给定 a、m 和位数很多的非负指数 b，计算 $a^b\bmod m$，不保证 a、m 互质。

## 算法介绍

欧拉定理在互质时允许按 φ(m) 缩减指数。非互质时，必须保留指数是否已经足够大的信息。可使用扩展形式：当 $b\ge\varphi(m)$，$a^b\equiv a^{b\bmod\varphi(m)+\varphi(m)}\pmod m$；较小指数则直接使用原值。

## 解题步骤

1. 质因数分解 m，用 $\varphi(m)=m\prod_{p\mid m}(1-1/p)$ 求 φ。
2. 逐位读取指数，维护对 φ 的余数，同时维护“原指数已达到 φ”的标志，一旦为真就保持。
3. 未达阈值时用原指数；已达到时用余数加 φ。
4. 对缩减后的指数做二进制快速幂。

## 正确性说明

把 m 按质数幂分解。对于与 a 互质的部分，指数差为 φ(m) 的倍数，欧拉周期保持余数；对于与 a 共享质因子的部分，指数足够大时对应质数幂已经整除幂值，加回 φ(m) 保证不错误回到尚未饱和的小指数。各质数幂下同余，故模 m 也同余。

## 小例子

$a=2,m=4,b=2$。φ(4)=2，直接取 b mod φ=0 会得到 1；加回 φ 后计算 $2^2\bmod4=0$ 才正确。

## 复杂度

试除求 φ 为 $O(\sqrt m)$，读入指数 O(L)，快速幂 $O(\log m)$；常量额外空间。m=1 时结果恒为 0，通用实现宜显式处理。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】扩展欧拉定理.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P5091/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E6%89%A9%E5%B1%95%E6%AC%A7%E6%8B%89%E5%AE%9A%E7%90%86.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P5091/README.md)

## Related

[[Mathematics]] · [[luogu P3846]] · [[luogu P2613]]
