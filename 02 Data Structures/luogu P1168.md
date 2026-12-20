---
problem: P1168
title: "中位数"
template_status: "个人指定模板"
updated: 2026-10-27
tags:
  - oi
  - luogu
  - template
  - solution
indexes:
  - "[[Luogu Template Problems]]"
  - "[[Data Structures]]"
  - "[[General Techniques]]"
link: https://www.luogu.com.cn/problem/P1168
---

# P1168 中位数

[题目与输入输出约定](https://www.luogu.com.cn/problem/P1168) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 个人指定模板。这是个人模板分类，不改变洛谷官方标题。

## 题意

对序列的每个奇数长度前缀输出中位数。本地 `中位数 [权值线段树模板].cpp` 按你的指定纳入模板集合，对应 P1168。

## 算法介绍

权值线段树按**值域**划分区间，节点保存该值域中出现的元素个数，而非按原数组位置保存区间和。查询第 $k$ 小时，查看左子树计数：若不少于 $k$，向左走；否则向右走，并减去左侧计数。

## 解题步骤

1. 将所有值复制、排序并去重，得到压缩值域 `b`，通过 `lower_bound` 找到每个值的排名。
2. 按原顺序插入，每次给对应叶子的频数加 1，沿途更新总计数。
3. 插入第 $i$ 个元素后，若 $i$ 为奇数，查询第 $(i+1)/2$ 小。
4. 查询返回的是压缩下标，必须通过 `b[index]` 映射回原数值。

## 正确性说明

节点计数始终等于当前前缀落入其值域的元素数。左半值域的每个数都不大于右半的数，因此左侧有至少 $k$ 个数时答案必在左侧，否则答案就是右侧第 $k-leftCount$ 小。递归到叶子便定位所需顺序统计量。离散化保持大小和相等关系，所以不改变中位数。

## 小例子

序列 `5,1,4,2,3` 的奇数前缀中位数依次为 `5,4,3`。重复值在同一叶子累计次数，不能当作只出现一次。

## 复杂度

排序与全部插入查询共 $O(n\log n)$，空间 $O(n)$。读入全数组用于离散化，不影响按前缀查询的语义；若值事先未知，可考虑双堆或动态开点线段树。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：中位数 \[权值线段树模板\].cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P1168/%E4%B8%AD%E4%BD%8D%E6%95%B0%20%5B%E6%9D%83%E5%80%BC%E7%BA%BF%E6%AE%B5%E6%A0%91%E6%A8%A1%E6%9D%BF%5D.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P1168/README.md)

## Related

[[Data Structures]] · [[General Techniques]] · [[Segment Tree]] · [[luogu P3369]] · [[luogu P3378]]
