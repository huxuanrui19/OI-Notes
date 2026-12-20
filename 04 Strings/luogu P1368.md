---
problem: P1368
title: "工艺"
template_status: "个人指定模板"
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
link: https://www.luogu.com.cn/problem/P1368
---

# P1368 工艺

[题目与输入输出约定](https://www.luogu.com.cn/problem/P1368) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 个人指定模板。这是个人模板分类，不改变洛谷官方标题。

## 题意

不断把整数序列的第一个元素移到末尾，可得到各个循环旋转；输出其中字典序最小的序列。按你的声明，P1368 作为最小表示法模板保留，即使当前标题为“工艺”。

## 算法介绍

最小表示法并不要求元素是字符，只要求能够比较大小。将整数数组重复两遍，维护两个可能的起点 i、j，以公共前缀长度 k 查找第一次差异，一次淘汰一整段起点。

## 解题步骤

1. 将 `a[i+n]=a[i]`，准备长度 2n 的比较区间。
2. 比较 `a[i+k]` 和 `a[j+k]`；相等时增大 k，最多比较 n 项。
3. 若 i 一侧较大，令 `i+=k+1`，否则令 `j+=k+1`；相等一整圈时两者等价，可以直接停止。
4. 保证候选不同，重置 k。最后从 `min(i,j)` 开始按循环下标输出 n 项。

## 正确性说明

第一次差异之前的 k 项相等。如果 i 一侧败，则从 i+t 与 j+t 开始的旋转在更短的相同前缀后也遇到同一败因，所以所有 i 到 i+k 都可以淘汰。剩余候选永远包含最优答案，结束时输出的候选即最小旋转。

## 小例子

`3,1,2` 的三个旋转为 `3,1,2`、`1,2,3`、`2,3,1`，答案是 `1,2,3`。`2,1,2,1` 有两个相同最优旋转，输出序列相同即可。

## 复杂度

时间 $O(n)$，复制数组空间 $O(n)$。与 P13270 相互对照时，注意此处输出整数和空格，不是字符拼接。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：P1368.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P1368/P1368.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P1368/README.md)

## Related

[[String Algorithms]] · [[General Techniques]] · [[Minimal String Representation]] · [[luogu P13270]]
