---
problem: P3378
title: "【模板】堆"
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
link: https://www.luogu.com.cn/problem/P3378
---

# P3378 【模板】堆

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3378) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

支持插入一个整数、读取最小值、删除一个最小值。

## 算法介绍

二叉小根堆是一棵完全二叉树，父节点不大于孩子。因此根一定是最小值。插入放在最后并向上调整；删除根后把末尾元素移到根，再向下调整。

## 解题步骤

1. 使用 `priority_queue<int, vector<int>, greater<int>>` 建立小根堆。
2. 操作 1 读取值并 `push`；操作 2 输出 `top`；操作 3 执行 `pop`。
3. 如果题目不保证合法调用，应先判断非空。本题历史代码依赖操作合法的输入条件。

## 正确性说明

堆序沿父子关系传递，因此根小于等于所有节点。上浮或下沉只修复新元素经过的路径，其他父子关系未变，恢复堆序后根仍是最小值。

## 小例子

插入 4、1、3，最小值为 1；删除一次后最小值为 3。重复的 1 会分别存储，不会自动去重。

## 复杂度

插入、删除 $O(\log n)$，读取堆顶 $O(1)$，空间 $O(n)$。C++ 默认 priority_queue 是大根堆，比较器必须注意。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：堆.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3378/%E5%A0%86.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3378/README.md)

## Related

[[Data Structures]] · [[luogu P1168]]
