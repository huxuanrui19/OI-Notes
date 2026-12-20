---
problem: P3390
title: "【模板】矩阵快速幂"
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
link: https://www.luogu.com.cn/problem/P3390
---

# P3390 【模板】矩阵快速幂

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3390) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

计算方阵 A 的 k 次幂，元素按题目模数取模。

## 算法介绍

快速幂将指数按二进制拆解，矩阵乘法虽不交换，但满足结合律，因此同样可用“平方、按位累乘”。答案初值为单位矩阵 I，满足 $IA=AI=A$。

## 解题步骤

1. 矩阵乘法定义 $C_{ij}=\sum_t A_{it}B_{tj}\bmod p$，结果矩阵先全部清零。
2. 初始化 `ans=I, base=A`。
3. k 的最低位为 1 时令 `ans=ans*base`，然后 `base=base*base; k>>=1`。
4. 输出 ans；k=0 时直接得到单位矩阵。

## 正确性说明

循环始终保持“已累积答案乘上尚未处理的 base 幂”等于原始 $A^k$。偶数指数通过平方合并成一半，奇数指数先取出一个 base，结合律保证值不变。指数为 0 时剩下的答案就是目标。

## 小例子

$A=\begin{pmatrix}1&1\\1&0\end{pmatrix}$，$A^2=\begin{pmatrix}2&1\\1&1\end{pmatrix}$，常用于斐波那契递推。

## 复杂度

d 阶方阵时间 $O(d^3\log k)$，空间 $O(d^2)$。本地乘法固定循环到 100，但输入矩阵 `mx a;` 未初始化未读区域，d<100 时会读取未初始化值；正确实现应全矩阵清零或始终只遍历实际维数。历史源码原样保留。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】矩阵快速幂.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3390/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E7%9F%A9%E9%98%B5%E5%BF%AB%E9%80%9F%E5%B9%82.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3390/README.md)

## Related

[[Mathematics]] · [[luogu P5091]]
