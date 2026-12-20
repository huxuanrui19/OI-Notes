---
problem: P5656
title: "【模板】二元一次不定方程 (exgcd)"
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
link: https://www.luogu.com.cn/problem/P5656
---

# P5656 【模板】二元一次不定方程 (exgcd)

[题目与输入输出约定](https://www.luogu.com.cn/problem/P5656) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

解 $ax+by=c$：无整数解输出 -1；有正整数解时输出数量及 x、y 各自最小最大值；有整数解但无同时为正的解时，分别输出 x 和 y 在全部整数解中能够取得的最小正值。

## 算法介绍

扩展欧几里得不仅求 $g=\gcd(a,b)$，还求 $au+bv=g$。乘以 $c/g$ 得一组特解 $(x_0,y_0)$。全部整数解为：

$$x=x_0+t\frac bg,\qquad y=y_0-t\frac ag,\qquad t\in\mathbb Z.$$

## 解题步骤

1. 检查 $g\mid c$，否则无整数解。
2. 用 exgcd 求特解，令 $A=a/g,B=b/g$。
3. 正整数约束给出 $L=\lceil(1-x_0)/B\rceil$、$R=\lfloor(y_0-1)/A\rfloor$。
4. 若 $L\le R$，数量为 R−L+1；x 随 t 增大、y 随 t 减小，端点即可得到四个极值。
5. 否则分别将 $x_0\bmod B$、$y_0\bmod A$ 调整为最小正代表；代表为 0 时取 B 或 A。

## 正确性说明

将任意两组解相减，有 $A\Delta x=-B\Delta y$；A、B 互质，因此 $\Delta x$ 必为 B 的倍数，全部解恰好由 t 枚举。两个正数条件分别限制 t 的下界和上界，所以交集中的每个整数对应且只对应一组正整数解。

## 小例子

$2x+3y=13$ 的正整数解为 `(2,3)`、`(5,1)`，输出数量 2，最小 x=2、最小 y=1、最大 x=5、最大 y=3。各个极值未必来自同一组解。

## 复杂度

每组 $O(\log\min(a,b))$ 时间，递归空间同阶。本地用 double 做 ceil/floor，通用实现应使用处理负数的整数向上/向下取整，避免大数精度问题。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】二元一次不定方程 (exgcd).cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P5656/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E4%BA%8C%E5%85%83%E4%B8%80%E6%AC%A1%E4%B8%8D%E5%AE%9A%E6%96%B9%E7%A8%8B%20%28exgcd%29.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P5656/README.md)

## Related

[[Mathematics]] · [[luogu P4549]] · [[luogu P4777]]
