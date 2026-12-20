---
problem: P8306
title: "【模板】字典树 / Trie"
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
  - "[[Data Structures]]"
link: https://www.luogu.com.cn/problem/P8306
---

# P8306 【模板】字典树 / Trie

[题目与输入输出约定](https://www.luogu.com.cn/problem/P8306) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

插入多组包含大小写字母和数字的字符串，每次查询有多少已插入字符串以给定串为前缀，重复串也计数。

## 算法介绍

Trie 的根到一个节点的路径表示一个前缀，共用前缀的字符串共用路径。插入时经过的每个节点都增加计数；查询走完前缀后读取该节点计数，而不是只查单词结尾标记。

## 解题步骤

1. 将小写、大写、数字分别映射到 0–25、26–51、52–61。
2. 插入时不存在的边新建节点，每经过一个节点令其计数加 1。
3. 查询时若某条边不存在返回 0，否则走完后返回节点计数。
4. 新测试组清空上一组已用节点的孩子与计数，再重置节点总数。

## 正确性说明

插入一个字符串只会增加它所有前缀的节点计数，且每个前缀恰好增加一次。归纳可得，任一节点计数始终等于以该路径字符串为前缀的输入串数量。查询按照相同映射找到该节点，答案因此准确。

## 小例子

插入 `abc,ab,aB,abc`。查询 `ab` 得 3，查询 `aB` 得 1，查询 `abd` 得 0；大小写不同。

## 复杂度

缓存字符串长度后，插入/查询为 $O(L)$，L 是本次字符串长度；总节点数不超过总字符数加 1。稠密孩子数组空间 $O(62S)$。两份本地代码均在循环条件反复调用 strlen，按字面执行可能导致单串 $O(L^2)$，复用时缓存长度。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：P8306.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P8306/P8306.cpp)
- [源码 2：【模板】字典树.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P8306/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E5%AD%97%E5%85%B8%E6%A0%91.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P8306/README.md)

## Related

[[String Algorithms]] · [[Data Structures]] · [[Trie]] · [[luogu P3370]]
