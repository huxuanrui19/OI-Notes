---
problem: P3810
title: "【模板】三维偏序 / 陌上花开"
template_status: "官方标题模板（2026-10-24 核对）"
updated: 2026-10-27
tags:
  - oi
  - luogu
  - template
  - solution
indexes:
  - "[[Luogu Template Problems]]"
  - "[[General Techniques]]"
  - "[[Data Structures]]"
link: https://www.luogu.com.cn/problem/P3810
---

# P3810 【模板】三维偏序 / 陌上花开

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3810) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

对三元组 $(a_i,b_i,c_i)$，统计其他点同时满足三维不大于它的数量 $f(i)$，再输出每个可能数量出现了多少次。

## 算法介绍

CDQ 分治把三维偏序拆成：排序保证第一维、分治限定贡献方向、双指针保证第二维、树状数组查询第三维。完全相同的点互相支配，需要先合并成一个带频数的点。

## 解题步骤

1. 按 $(a,b,c)$ 字典序排序，合并相同三元组，记录权重 cnt。
2. CDQ 分别处理左右两半，再按 b 从小到大合并；对右点，把所有 `b_left <= b_right` 的左点权重加到树状数组的 c 位置。
3. 查询 `prefix(c_right)` 并加入右点答案，统计完撤销本层添加。
4. 若一个压缩点得到外部贡献 ans，则它的每个副本有 `ans+cnt-1` 个支配点，令 `hist[ans+cnt-1]+=cnt`。

## 正确性说明

任意两个不同的压缩点，在分治树上恰好有一个最小区间把它们分到两侧，贡献只在这一层统计。字典序保证潜在支配者在前，b 扫描与 c 前缀查询又准确筛出剩余条件。重复点单独加 cnt−1，避免遗漏同组贡献。

## 小例子

两个 `(1,1,1)` 与一个 `(2,2,2)`：前两个各有 1 个支配点，第三个有 2 个，因此 `hist[1]=2,hist[2]=1`。

## 复杂度

树状数组值域为 K 时常用界为 $O(n\log n\log K)$，常简写为 $O(n\log^2 n)$；空间 $O(n+K)$。撤销更新和相等 b 的处理顺序是关键。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：P3810.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3810/P3810.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3810/README.md)

## Related

[[General Techniques]] · [[Data Structures]] · [[luogu P3374]] · [[luogu P5490]]
