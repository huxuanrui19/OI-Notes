---
problem: P3369
title: "【模板】普通平衡树"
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
link: https://www.luogu.com.cn/problem/P3369
---

# P3369 【模板】普通平衡树

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3369) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

维护含重复值的有序多重集合，支持插入、删除一次、排名、第 k 小、严格前驱、严格后继六种操作。

## 算法介绍

二叉搜索树按键值维护有序性，节点再保存子树元素个数，便可进行顺序统计。Treap 给每个节点随机优先级，用旋转同时维护键值的搜索树性质和优先级的堆性质。替罪羊树通过周期性重建过度失衡子树控制高度。有序 vector 则用数组直接保存排序结果。

## 解题步骤

1. 插入或删除后维护子树大小；重复值可以另开节点，也可以计数，但 size 必须统计元素数。
2. 排名是严格小于 $x$ 的元素数加 1；搜索时往右走才累计左子树和当前节点。
3. 第 k 小：比较 k 与左子树大小，决定向左、返回当前值、或扣除左边后向右。
4. 前驱取严格小于 x 的最大值，后继取严格大于 x 的最小值。vector 用 lower_bound/upper_bound 实现相同语义。

## 正确性说明

搜索树中序遍历是整个多重集合的有序序列。左右子树大小因此准确描述排名区间，查询每次选择的区间恰好包含目标。旋转只重排父子关系，不改变中序顺序；重建也是从中序序列构造，所以集合与查询语义不变。

## 小例子

集合 `{2,2,5}` 中，5 的排名为 3，第 2 小为 2，5 的前驱为 2。删除一次 2 后仍保留另一个 2。

## 复杂度

Treap 期望 $O(\log n)$；标准替罪羊树均摊 $O(\log n)$；vector 查找 $O(\log n)$、第 k 小 $O(1)$、插删 $O(n)$。空间 $O(n)$。本地 Treap 用 0 表示没有前驱/后继，复用到允许合法值 0 时应改为显式存在标记。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】普通平衡树(rotate treap实现).cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3369/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E6%99%AE%E9%80%9A%E5%B9%B3%E8%A1%A1%E6%A0%91%28rotate%20treap%E5%AE%9E%E7%8E%B0%29.cpp)
- [源码 2：【模板】普通平衡树(替罪羊树实现).cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3369/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E6%99%AE%E9%80%9A%E5%B9%B3%E8%A1%A1%E6%A0%91%28%E6%9B%BF%E7%BD%AA%E7%BE%8A%E6%A0%91%E5%AE%9E%E7%8E%B0%29.cpp)
- [源码 3：【模板】普通平衡树(STL实现).cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3369/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E6%99%AE%E9%80%9A%E5%B9%B3%E8%A1%A1%E6%A0%91%28STL%E5%AE%9E%E7%8E%B0%29.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3369/README.md)

## Related

[[Data Structures]] · [[luogu P1168]] · [[luogu P3378]]
