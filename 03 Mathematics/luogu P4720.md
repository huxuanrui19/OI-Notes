---
problem: P4720
title: "【模板】扩展卢卡斯定理 / exLucas"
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
link: https://www.luogu.com.cn/problem/P4720
---

# P4720 【模板】扩展卢卡斯定理 / exLucas

[题目与输入输出约定](https://www.luogu.com.cn/problem/P4720) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

求 $\binom nm\bmod M$，M 不保证为质数。

## 算法介绍

exLucas 先将模数分解为互质质数幂 $q=p^e$。在模 q 下，把阶乘中的 p 因子全部单独计数，剩余部分与 q 互质，可以求逆；最后将每个质数幂下的答案用 CRT 合并。

## 解题步骤

1. 分解 M。对每个 q，计算 $E=v_p(n!)-v_p(m!)-v_p((n-m)!)$，其中 $v_p(n!)=\sum_{j\ge1}\lfloor n/p^j\rfloor$。
2. 定义 F(n) 为 n! 去除所有 p 因子后的乘积模 q。令 $G=\prod_{1\le i\le q,p\nmid i}i$，则

$$F(n)=G^{\lfloor n/q\rfloor}\!\prod_{1\le i\le n\bmod q,p\nmid i}i\cdot F(\lfloor n/p\rfloor)\pmod q.$$

3. 若 E≥e，本质数幂下结果为 0；否则计算 $F(n)F(m)^{-1}F(n-m)^{-1}p^E\bmod q$。
4. CRT 合并所有 q 的结果。

## 正确性说明

阶乘因子可分成不含 p 的因子和含 p 的因子。后者去掉一层 p 后正好变成较小阶乘，给出 F 的递归；前者按长度 q 的同余块相乘。组合数中的 p 指数作减法，剩余分母全部可逆。各 q 互质，CRT 唯一还原模 M 的答案。

## 小例子

$\binom52=10\bmod12$。分别算模 4 为 2、模 3 为 1，CRT 合并得到 10。直接在模 12 下求 2! 的逆元会失败。

## 复杂度

试除分解约 $O(\sqrt M)$。本地 F 每层遍历到 q，递归深度 $O(\log_p n)$，还含快速幂，因此每个 q 的上界可写 $O((q+\log n)\log_p n)$；不是与模数无关的纯对数算法。递归空间 $O(\log n)$，另加因子表。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】扩展卢卡斯定理  exLucas.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P4720/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E6%89%A9%E5%B1%95%E5%8D%A2%E5%8D%A1%E6%96%AF%E5%AE%9A%E7%90%86%20%20exLucas.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P4720/README.md)

## Related

[[Mathematics]] · [[luogu P3807]] · [[luogu P1495]]
