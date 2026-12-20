---
problem: P2613
title: "【模板】有理数取余"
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
link: https://www.luogu.com.cn/problem/P2613
---

# P2613 【模板】有理数取余

[题目与输入输出约定](https://www.luogu.com.cn/problem/P2613) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

求 $bx\equiv a\pmod{19260817}$ 的解，其中 a、b 的十进制位数很长；无解输出 `Angry!`。题面保证 a、b 不同时为模数的倍数。

## 算法介绍

模意义下除法不是普通整数除法，而是乘逆元。先逐位求余可处理超长数：读到数字 d 时令 $r=(10r+d)\bmod p$。exgcd 求出 $bu+pv=g$，只有 g 整除 a 时方程才有解。

## 解题步骤

1. 逐字符读取 a、b 并取模，不保存完整大整数。
2. 求 `exgcd(b,p)` 得 g 与系数 u。
3. 若 a 不能被 g 整除，输出 Angry!；否则求 $x\equiv u(a/g)\pmod{p/g}$。
4. 本题 p 为质数且排除两者同时为 0 的情况，有解分支就是 g=1，即 $a\cdot b^{-1}\bmod p$。

## 正确性说明

逐位取模等价于原大整数取模，因为同余在乘 10 和加一位时保持。把 exgcd 等式乘以 a/g 后便有 $b\cdot u(a/g)\equiv a\pmod p$；无整除条件则左侧所有可能值都受 g 限制，不能等于 a。

## 小例子

模 7 下 $3x\equiv5$，3 的逆元是 5，故 x=25 mod 7=4；普通整数除法 5/3 不能给出这个答案。

## 复杂度

总输入位数 L 时，时间 $O(L+\log p)$，除 exgcd 递归外只需常量存储。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：有理数取余.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P2613/%E6%9C%89%E7%90%86%E6%95%B0%E5%8F%96%E4%BD%99.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P2613/README.md)

## Related

[[Mathematics]] · [[luogu P5656]] · [[luogu P5431]]
