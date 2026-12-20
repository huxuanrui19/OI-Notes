---
problem: P4777
title: "【模板】扩展中国剩余定理（EXCRT）"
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
link: https://www.luogu.com.cn/problem/P4777
---

# P4777 【模板】扩展中国剩余定理（EXCRT）

[题目与输入输出约定](https://www.luogu.com.cn/problem/P4777) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

求若干同余方程的公共解，允许模数不互质。

## 算法介绍

维护已经合并的条件 $x\equiv R\pmod M$。加入 $x\equiv r\pmod m$ 时，代入 $x=R+Mt$ 得 $Mt\equiv r-R\pmod m$。这转化为一次线性同余方程。

## 解题步骤

1. 令 $g=\gcd(M,m)$，若 g 不整除 $r-R$，则无解。
2. exgcd 求 $uM+vm=g$，取 $t\equiv u(r-R)/g\pmod{m/g}$。
3. 更新 $R\leftarrow R+Mt$，新模数为 $M\leftarrow M(m/g)$，再把 R 规范到 $[0,M)$。
4. 从 $R=0,M=1$ 开始逐条合并。

## 正确性说明

g 的整除条件是线性丢番图方程可解的充要条件。得到的 t 满足新同余式，而 $R+Mt$ 自动保留旧式。所有 t 相差 $m/g$，所以所有公共解相差 $M(m/g)$，恰好是新的周期。

## 小例子

$x\equiv1\pmod4$、$x\equiv3\pmod6$ 合并为 $x\equiv9\pmod{12}$；若第二式改为 $x\equiv2\pmod6$，差值 1 不能被 gcd=2 整除，无解。

## 复杂度

n 次 exgcd，约 $O(n\log M)$，流式做法额外空间 $O(1)$，本地先存数组为 $O(n)$。TJ 版的无解分支写成 `if(0)`，依赖有解前提；作为通用模板应参考带 gcd 检查的版本。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】扩展中国剩余定理（EXCRT）TJ版.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P4777/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E6%89%A9%E5%B1%95%E4%B8%AD%E5%9B%BD%E5%89%A9%E4%BD%99%E5%AE%9A%E7%90%86%EF%BC%88EXCRT%EF%BC%89TJ%E7%89%88.cpp)
- [源码 2：【模板】扩展中国剩余定理（EXCRT）.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P4777/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E6%89%A9%E5%B1%95%E4%B8%AD%E5%9B%BD%E5%89%A9%E4%BD%99%E5%AE%9A%E7%90%86%EF%BC%88EXCRT%EF%BC%89.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P4777/README.md)

## Related

[[Mathematics]] · [[luogu P1495]] · [[luogu P5656]]
