---
problem: P3370
title: "【模板】字符串哈希"
template_status: "官方标题模板（2026-10-24 核对）"
updated: 2026-10-27
tags:
  - oi
  - luogu
  - template
  - solution
indexes:
  - "[[Luogu Template Problems]]"
  - "[[String Algorithms]]"
link: https://www.luogu.com.cn/problem/P3370
---

# P3370 【模板】字符串哈希

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3370) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

给出若干字符串，统计不同字符串的数量。

## 算法介绍

多项式哈希将字符依次累积为整数：$h\leftarrow(hB+c)\bmod M$。它把比较整串转化为比较定长指纹。本地使用基数 131 和模数 $10^9+7$，之后对哈希数组排序去重。

## 解题步骤

1. 对每个字符串逐字符计算哈希。
2. 排序所有哈希值，统计相邻不相等的数量，或调用 sort 后的 unique。
3. 若要求严格无碰撞保证，改为直接排序原字符串，或在哈希相同的桶内核对原串。

## 正确性说明

相同字符串经过相同递推一定有相同哈希。若所有不同字符串的哈希也不同，哈希去重与原串去重等价。但是有限模数不可避免存在碰撞，单哈希只能给出有碰撞风险的做法，不能证明对所有输入绝对正确。桶内验证或直接比较原串可消除这一缺口。

## 小例子

`abc,ab,abc` 应计为 2 类；即使两个不同字符串偶然哈希相同，也不能据此认定它们相同。

## 复杂度

总字符数为 L、字符串数为 n 时，本地方法时间 $O(L+n\log n)$，额外哈希存储 $O(n)$。unsigned long long 在本地主要用于承载计算，实际仍显式对 $10^9+7$ 取模，并非自然溢出的 64 位哈希。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】字符串哈希.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3370/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E5%AD%97%E7%AC%A6%E4%B8%B2%E5%93%88%E5%B8%8C.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3370/README.md)

## Related

[[String Algorithms]] · [[luogu P8306]] · [[luogu P3375]]
