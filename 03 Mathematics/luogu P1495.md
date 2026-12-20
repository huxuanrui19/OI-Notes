---
problem: P1495
title: "【模板】中国剩余定理（CRT）/ 曹冲养猪"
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
link: https://www.luogu.com.cn/problem/P1495
---

# P1495 【模板】中国剩余定理（CRT）/ 曹冲养猪

[题目与输入输出约定](https://www.luogu.com.cn/problem/P1495) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

给定模数两两互质的同余方程 $x\equiv r_i\pmod{m_i}$，求公共解的最小非负代表。

## 算法介绍

中国剩余定理构造一组模意义下的“基”。令 $M=\prod m_i$、$M_i=M/m_i$，再求 $t_i=M_i^{-1}\bmod m_i$。于是 $M_it_i$ 在模 $m_i$ 下为 1，在其他模数下为 0。

## 解题步骤

1. 求全部模数乘积 M。
2. 用 exgcd 求每个 $M_i$ 对 $m_i$ 的逆元，规范到非负范围。
3. 计算 $x=\sum r_iM_it_i\bmod M$，最后取最小非负代表。

## 正确性说明

对任意模数 $m_j$，求和中除第 j 项以外全部为 0，第 j 项等于 $r_j$，所以所有同余式同时成立。任意两个解之差被全部互质模数整除，因而被 M 整除，故模 M 的解唯一。

## 小例子

$x\equiv2\pmod3$、$x\equiv3\pmod5$。M=15，构造后得到 $x\equiv8\pmod{15}$。

## 复杂度

n 次 exgcd，按固定机器整数运算计约 $O(n\log M)$，存储 $O(n)$。非互质模数应使用 P4777。本地 new 版用 __int128 承载中间量，但输出又转为 long long，仍需确认最终范围。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】中国剩余定理（CRT） 曹冲养猪(new).cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P1495/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E4%B8%AD%E5%9B%BD%E5%89%A9%E4%BD%99%E5%AE%9A%E7%90%86%EF%BC%88CRT%EF%BC%89%20%E6%9B%B9%E5%86%B2%E5%85%BB%E7%8C%AA%28new%29.cpp)
- [源码 2：【模板】中国剩余定理（CRT） 曹冲养猪.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P1495/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E4%B8%AD%E5%9B%BD%E5%89%A9%E4%BD%99%E5%AE%9A%E7%90%86%EF%BC%88CRT%EF%BC%89%20%E6%9B%B9%E5%86%B2%E5%85%BB%E7%8C%AA.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P1495/README.md)

## Related

[[Mathematics]] · [[luogu P4777]] · [[luogu P5656]]
