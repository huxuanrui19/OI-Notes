---
problem: P8436
title: "【模板】边双连通分量"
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
link: https://www.luogu.com.cn/problem/P8436
---

# P8436 【模板】边双连通分量

[题目与输入输出约定](https://www.luogu.com.cn/problem/P8436) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

将无向图分解为边双连通分量：在一个分量中，删除任意一条边仍保持连通。

## 算法介绍

桥是边双之间的唯一连接。先用 Tarjan 找到所有桥，再忽略桥求连通块，是最容易解释的两阶段做法。本地实现将 DFS 与点栈结合，在 `dfn[u]==low[u]` 时直接弹出一个边双。

## 解题步骤

1. 无向边保存正反两个编号，DFS 更新 `low` 时只排除当前入边的反向边。
2. 对树边 $(u,v)$，`low[v] > dfn[u]` 表示桥。
3. 教学上可再做一次 DFS/BFS，只走非桥边，对每个连通块编号；或使用本地点栈在边双根处弹栈编号。
4. 按分量收集顶点，输出每块的大小与成员。

## 正确性说明

桥不可能属于任一边双，因为删除它就会断开两侧；删掉所有桥后，剩余连通块内部没有桥，因此删除单条边不影响连通。它们就是极大的边双。重边能构成替代路线，必须用边编号判断。

## 小例子

两个三角形以一条边连接，则两组三角形分别是边双，中间那条边是桥；一个孤立点也自成一块。

## 复杂度

时间 $O(n+m)$，空间 $O(n+m)$。无 `-1` 后缀版本的 `bri` 标记用了 `in_edge` 而非当前子边编号；当前分量输出未读取该数组，但复用它输出桥时会出错，应参考 `-1` 版本或桥笔记。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】边双连通分量-1.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P8436/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E8%BE%B9%E5%8F%8C%E8%BF%9E%E9%80%9A%E5%88%86%E9%87%8F-1.cpp)
- [源码 2：【模板】边双连通分量.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P8436/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E8%BE%B9%E5%8F%8C%E8%BF%9E%E9%80%9A%E5%88%86%E9%87%8F.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P8436/README.md)

## Related

[[Graph Theory]] · [[tarjan algorithm]] · [[luogu P1656]] · [[luogu P8435]]
