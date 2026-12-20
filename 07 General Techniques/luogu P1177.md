---
problem: P1177
title: "【模板】排序"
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
link: https://www.luogu.com.cn/problem/P1177
---

# P1177 【模板】排序

[题目与输入输出约定](https://www.luogu.com.cn/problem/P1177) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

将整数序列按非降序输出。本地有快速排序与归并排序两个版本。

## 算法介绍

快速排序选一个枢轴，用左右指针交换不在正确侧的元素，再分别排序两个部分。归并排序先递归排好左右半段，再使用两个指针把较小元素依次输出到临时数组。

## 解题步骤

1. 快排：取中间位置的值为 pivot，左指针跳过较小值、右指针跳过较大值，交错前交换并同时推进，再递归剩余区间。
2. 归并：先处理 `[l,mid]` 和 `[mid+1,r]`，比较两段当前最小未用元素，较小者进入临时数组，最后复制回原数组。
3. 输出排序后的整个数组；相等元素也必须让指针前进，避免死循环。

## 正确性说明

快排划分后，左部分不大于右部分；递归排好两边即可得到全局有序。归并时，两个有序段的当前首元素中较小者一定是全部剩余元素的最小值，逐次选择得到完整有序段，再由归纳得到整数组有序。

## 小例子

`3,1,2,1` 排序为 `1,1,2,3`。归并遇到相等值时先取左边可以保持稳定性。

## 复杂度

快排平均 $O(n\log n)$、最坏 $O(n^2)$，递归空间平均 $O(\log n)$、最坏 $O(n)$；归并 $O(n\log n)$ 时间和 $O(n)$ 辅助空间。本地归并额外用 int 累计逆序对 cnt，虽然没输出，计数仍可能溢出；重用时删除无关计数或改成 long long。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：排序.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P1177/%E6%8E%92%E5%BA%8F.cpp)
- [源码 2：排序_1.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P1177/%E6%8E%92%E5%BA%8F_1.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P1177/README.md)

## Related

[[General Techniques]] · [[luogu P3810]]
