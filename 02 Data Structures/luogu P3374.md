---
problem: P3374
title: "【模板】树状数组 1"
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
link: https://www.luogu.com.cn/problem/P3374
---

# P3374 【模板】树状数组 1

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3374) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

支持数组单点增加，以及查询任意区间的元素和。

## 算法介绍

树状数组节点 `tree[i]` 保存以 $i$ 结尾、长度为 `lowbit(i)` 的一块区间和。查询不断去掉二进制最低位，使这些互不重叠的块拼出整个前缀；更新访问包含该点的所有相关块。

## 解题步骤

1. 对每个原数组元素执行 `add(i,a[i])` 建立结构。
2. 单点加 $k$：从 $x$ 开始，每次 `tree[x]+=k; x+=lowbit(x)`。
3. 区间和为 `prefix(r)-prefix(l-1)`，前缀循环中每次减去 lowbit。

## 正确性说明

每次更新都恰好改到包含该位置的树状块，使块和不变量保持成立。前缀查询访问的块无重叠且覆盖 $[1,x]$，累加就是前缀和；相减消去前 $l-1$ 项便得到区间和。

## 小例子

数组 `[1,2,3,4]`，查询 `[2,4]` 得 9；给位置 3 加 5 后，该区间和为 14。

## 复杂度

本地建树 $O(n\log n)$，单次修改/查询 $O(\log n)$，空间 $O(n)$。区间和可能超过单个输入值范围，使用 `long long`。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】树状数组 1.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3374/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E6%A0%91%E7%8A%B6%E6%95%B0%E7%BB%84%201.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3374/README.md)

## Related

[[Data Structures]] · [[luogu P3368]] · [[luogu P3372]]
