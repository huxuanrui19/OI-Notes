---
problem: P3386
title: "【模板】二分图最大匹配"
template_status: "官方标题模板（2026-10-24 核对）"
updated: 2026-10-27
tags:
  - oi
  - luogu
  - template
  - solution
indexes:
  - "[[Luogu Template Problems]]"
  - "[[Graph Theory]]"
link: https://www.luogu.com.cn/problem/P3386
---

# P3386 【模板】二分图最大匹配

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3386) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

给定二分图，选尽量多条边，使每个顶点最多属于一条选中的边。

## 算法介绍

增广路从一个未匹配左点出发，交替走未匹配边与已匹配边，最终到达未匹配右点。将沿路的匹配状态全部翻转，匹配数恰好增加 1。本地用 DFS 递归实现“给原来的左点换一个位置”。

## 解题步骤

1. `match[v]` 记录右点 $v$ 当前匹配的左点，初始为 0。
2. 对每个左点启动一次 DFS，每轮清空右点访问标记。
3. 遇到未访问右点时，如果它空闲，或其原匹配左点能递归找到新位置，就把它匹配给当前左点。
4. 每次 DFS 成功，答案加 1。

## 正确性说明

增广始终保持每点至多一个匹配。若当前匹配不是最大匹配，将它与一个更大匹配作对称差，必定出现一条相对当前匹配的增广路。穷尽增广后不存在这种路，因此匹配已经最大。

## 小例子

左点 A 连 1、2，左点 B 只连 1。先把 A 配给 1；处理 B 时将 A 改配 2，B 配 1，得到大小为 2 的匹配。

## 复杂度

设左部点数为 $n_L$、边数为 $E$，时间 $O(n_LE)$，空间 $O(n_L+n_R+E)$。访问标记只在一次增广内有效。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】二分图最大匹配.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3386/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E4%BA%8C%E5%88%86%E5%9B%BE%E6%9C%80%E5%A4%A7%E5%8C%B9%E9%85%8D.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3386/README.md)

## Related

[[Graph Theory]] · [[luogu P3367]]
