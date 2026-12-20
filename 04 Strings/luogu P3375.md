---
problem: P3375
title: "【模板】KMP"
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
link: https://www.luogu.com.cn/problem/P3375
---

# P3375 【模板】KMP

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3375) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

输出模式串在文本串中的所有出现位置，包括重叠匹配，并输出模式串的前缀函数。

## 算法介绍

前缀函数 $\pi[i]$ 表示以 i 结尾的前缀中，最长的、同时也是后缀的真前缀长度。匹配失败时，已匹配部分的后缀若还能作为模式前缀，只可能位于这条 border 链上，因此可沿 $\pi$ 跳转，无需倒退文本指针。

## 解题步骤

1. 计算模式前缀函数：从前一位置的 border 长度出发，失配则跳到更短 border，成功则增加 1。
2. 扫描文本，维护当前已匹配长度 j；失配时持续回退，匹配时增加。
3. j 达到模式长度 m 就输出当前起点，并令 `j=pi[m-1]` 继续找重叠匹配。
4. 输出整个 pi 数组。两份本地版本分别使用 0 下标与补空格的 1 下标，不能混用公式。

## 正确性说明

失配后，任何仍可能成功的对齐必须让已匹配部分的一个后缀等于模式前缀，故沿 border 链不会漏解。每次保留最长仍可能成立的匹配长度，完整匹配时正好输出一次合法出现。

## 小例子

文本 `ababa`、模式 `aba`，匹配位置为 1 和 3；模式 pi 为 `0,0,1`。第一次匹配后保留长度 1 的 border `a`，才能继续处理重叠。

## 复杂度

时间 $O(n+m)$，额外前缀数组空间 $O(m)$；包含保存文本则为 $O(n+m)$。本地控制指针方式与标准“完整匹配后立即回退”写法不同，重写时建议选定一种下标约定再完整实现。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：P3375.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3375/P3375.cpp)
- [源码 2：【模板】KMP.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3375/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91KMP.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3375/README.md)

## Related

[[String Algorithms]] · [[KMP]] · [[luogu P13270]] · [[luogu P3370]]
