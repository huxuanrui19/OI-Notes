---
problem: P13270
title: "【模板】最小表示法"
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
  - "[[General Techniques]]"
link: https://www.luogu.com.cn/problem/P13270
---

# P13270 【模板】最小表示法

[题目与输入输出约定](https://www.luogu.com.cn/problem/P13270) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

在字符串的全部循环旋转中，输出字典序最小的一个。

## 算法介绍

最小表示法维护两个候选起点 i、j，并比较它们的公共前缀长度 k。若第一次不同处 `s[i+k] > s[j+k]`，不只是 i 失败，从 i 到 i+k 的整个起点区间都能排除，于是 i 一次跳过 k+1 个位置。

## 解题步骤

1. 将字符串视为重复两遍，以便连续比较循环段。
2. 初始化两个不同候选起点，比较至第一个不同字符或已经匹配 n 个字符。
3. 较差的一侧前进 k+1，若两个候选重合则再错开一个位置，重新从 k=0 比较。
4. 某候选越过 n，或已经比较完整一圈时，取剩余较小合法候选，输出其后 n 个字符。

## 正确性说明

假设 i 一侧在第 k 个偏移处较大，对每个 $0\le t\le k$，从 i+t 与 j+t 开始比较时，前面仍相同，并在偏移 k−t 处遇到同一个败因。因此 i 到 i+k 全部不可能最优。每次只删除已证实失败的候选，最终留下最小旋转。

## 小例子

`baca` 的旋转为 `baca,acab,caba,abac`，答案 `abac`。全相同串比较一整圈后即可结束，不能无限扫描。

## 复杂度

时间 $O(n)$，本地复制字符串使用 $O(n)$ 空间。它与 P1368 完全共享候选淘汰原理，只是比较元素从整数变为字符。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：P13270.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P13270/P13270.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P13270/README.md)

## Related

[[String Algorithms]] · [[General Techniques]] · [[Minimal String Representation]] · [[luogu P1368]] · [[luogu P3375]]
