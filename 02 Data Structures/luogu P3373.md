---
problem: P3373
title: "【模板】线段树 2"
template_status: "官方标题模板（2026-10-24 核对）"
updated: 2026-10-27
tags:
  - oi
  - luogu
  - template
  - solution
indexes:
  - "[[Luogu Template Problems]]"
  - "[[Data Structures]]"
  - "[[Mathematics]]"
link: https://www.luogu.com.cn/problem/P3373
---

# P3373 【模板】线段树 2

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3373) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

在模 $p$ 意义下维护区间乘、区间加、区间和。

## 算法介绍

用仿射变换 $f(x)=mx+a$ 统一描述懒标记。旧标记 $mx+a$ 后再执行 $ux+v$，复合为：

$$g(f(x))=(um)x+(ua+v).$$

乘法会同时缩放旧的加法标记，这正是两种修改不能随意交换的原因。

## 解题步骤

1. 节点初始化 `mul=1, add=0`，sum 为区间和取模。
2. 整段乘 $k$：sum、mul、add 均乘 $k$ 后取模。
3. 整段加 $k$：sum 加 $k\cdot len$，add 加 $k$。
4. 下传时按复合公式作用到孩子，再清空父亲标记；部分更新之后重新合并区间和。

## 正确性说明

仿射变换对求和满足 $\sum(mx_i+a)=m\sum x_i+a\cdot len$。复合公式与真实操作顺序一致，所以延迟执行不改变结果。按递归树归纳，每个节点的和始终代表全部已发生操作后的区间值。

## 小例子

先加 3 再乘 2，标记应为 $2x+6$，不是 $2x+3$。区间 `[1,2]` 变成 `[8,10]`，和为 18。

## 复杂度

建树 $O(n)$，每次操作 $O(\log n)$，空间 $O(n)$。取模之前的乘积也需要足够宽的类型。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】线段树 2.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3373/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E7%BA%BF%E6%AE%B5%E6%A0%91%202.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3373/README.md)

## Related

[[Data Structures]] · [[Mathematics]] · [[Segment Tree]] · [[luogu P3372]] · [[luogu P3384]]
