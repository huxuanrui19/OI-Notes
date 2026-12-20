---
problem: P3372
title: "【模板】线段树 1"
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
link: https://www.luogu.com.cn/problem/P3372
---

# P3372 【模板】线段树 1

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3372) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

支持区间加和区间求和。本地保留两个懒标记线段树版本和一个双树状数组版本。

## 算法介绍

线段树把位置区间递归二分。节点维护整段和，整段加 $d$ 时可立即更新 `sum += d*len`，并把未对子节点执行的修改记在懒标记中。只有继续进入子区间时才下传。

双树状数组利用差分。令第一棵维护 $d_i$，第二棵维护 $(i-1)d_i$，则：

$$S(x)=\sum_{i=1}^{x}a_i=x\sum_{i=1}^{x}d_i-\sum_{i=1}^{x}(i-1)d_i.$$

## 解题步骤

1. 线段树整段被覆盖时更新 sum 和 tag；部分覆盖时先 push_down，再递归，最后 push_up。
2. 查询整段时直接返回 sum；部分查询前也要下传，让孩子的值有效。
3. 双树状数组版本对差分的 $l,r+1$ 两个端点做修改，两棵树同时更新对应权重；区间答案为 $S(r)-S(l-1)$。

## 正确性说明

线段树标记表示整段每个元素尚需向孩子落实的增量，所以长度乘法准确维护总和，标记相加又符合加法结合律。双树状数组公式来自交换求和顺序：$d_i$ 在前 $x$ 项中出现 $x-i+1$ 次。

## 小例子

`[1,2,3]` 对 `[1,2]` 加 4 后为 `[5,6,3]`，查询 `[2,3]` 得 9。整段加 4 的和应增加 $4\times len$，不能只增加 4。

## 复杂度

线段树建树 $O(n)$，双树状数组本地建树 $O(n\log n)$；两者单次操作均为 $O(\log n)$，空间 $O(n)$。文件 `【模板】线段树 1.cpp` 实际是双树状数组。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】线段树 1.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3372/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E7%BA%BF%E6%AE%B5%E6%A0%91%201.cpp)
- [源码 2：【模板】线段树 1(纯正线段树版本).cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3372/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E7%BA%BF%E6%AE%B5%E6%A0%91%201%28%E7%BA%AF%E6%AD%A3%E7%BA%BF%E6%AE%B5%E6%A0%91%E7%89%88%E6%9C%AC%29.cpp)
- [源码 3：segment_tree.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3372/segment_tree.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3372/README.md)

## Related

[[Data Structures]] · [[Segment Tree]] · [[luogu P3374]] · [[luogu P3373]]
