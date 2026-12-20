---
problem: P5490
title: "【模板】扫描线 & 矩形面积并"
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
link: https://www.luogu.com.cn/problem/P5490
---

# P5490 【模板】扫描线 & 矩形面积并

[题目与输入输出约定](https://www.luogu.com.cn/problem/P5490) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

求若干轴对齐矩形覆盖区域的面积，重叠部分只计算一次。

## 算法介绍

沿 y 轴扫描，矩形下边界产生进入事件，上边界产生离开事件。相邻事件高度之间，横向覆盖集合不变，所以该条带面积为“x 轴并集长度 × 高度差”。线段树动态维护并集长度。

## 解题步骤

1. 收集全部 x 端点并离散化，每个矩形拆成两个 `(y,x1,x2,delta)` 事件。
2. 节点代表真实坐标区间，维护覆盖次数 cover 与实际覆盖长度 len。
3. cover 大于 0 时整段被覆盖，len 等于两端坐标差；否则叶子长为 0，非叶子合并孩子长度。
4. 按 y 排序，先把上一状态的根长度乘高度差加入答案，再应用当前进入/离开事件。

## 正确性说明

事件之间没有矩形开始或结束，覆盖长度恒定。cover 正值表示至少一个完整覆盖该节点区间的矩形；cover 为零时覆盖只能来自孩子。这个递归规则恰好计算一维区间并，积分式的条带累加便得到二维面积并。

## 小例子

矩形 `[0,2]×[0,2]` 与 `[1,3]×[0,2]` 的面积并为 $3\times2=6$，不是两块面积之和 8。

## 复杂度

时间 $O(n\log n)$，空间 $O(n)$。本地节点使用坐标端点区间 `[pl,pr]`，叶子条件是 `pl+1==pr`；不能混用普通数组线段树的长度 `pr-pl+1`。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】扫描线 & 矩形面积并.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P5490/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E6%89%AB%E6%8F%8F%E7%BA%BF%20%26%20%E7%9F%A9%E5%BD%A2%E9%9D%A2%E7%A7%AF%E5%B9%B6.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P5490/README.md)

## Related

[[Data Structures]] · [[Mathematics]] · [[Segment Tree]] · [[luogu P3372]] · [[luogu P3810]]
