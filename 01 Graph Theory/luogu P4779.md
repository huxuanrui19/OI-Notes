---
problem: P4779
title: "【模板】单源最短路径（标准版）"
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
link: https://www.luogu.com.cn/problem/P4779
---

# P4779 【模板】单源最短路径（标准版）

[题目与输入输出约定](https://www.luogu.com.cn/problem/P4779) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

求非负边权有向图的单源最短距离，规模要求使用高效实现。

## 算法介绍

Dijkstra 每次确定当前距离最小的未确定顶点。小根堆维护 `(距离, 顶点)` 候选；改进某点时重新入堆，不必直接删除旧条目。本地通过 `vis` 跳过已经确定的顶点。

## 解题步骤

1. 源点距离设为 0 并入堆，其余为 INF。
2. 弹出距离最小的顶点；若已确定则跳过，否则确定它。
3. 用它的每条出边松弛邻点，将新距离入堆，直到堆空。

## 正确性说明

设弹出的最小候选 $u$ 还能被改小。改进路径第一次离开已确定集合时到达某个未确定点 $v$；由于边权非负，这条路径后面不可能降低总长度，所以 $v$ 的候选应比 $u$ 更小，矛盾。这也是负边会破坏算法的原因。

## 小例子

$s\to a=10$、$s\to b=2$、$b\to a=3$。先确定 $b$，把 $a$ 改成 5；堆中原来的 `(10,a)` 日后直接跳过。

## 复杂度

常用记法为 $O((n+m)\log n)$；允许很多平行边时，懒删除堆的直接界为 $O((n+m)\log(m+1))$。空间 $O(n+m)$。本地 INF 是 $2^{31}-1$，迁移题目时核对最大可能距离。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】单源最短路径（标准版）.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P4779/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E5%8D%95%E6%BA%90%E6%9C%80%E7%9F%AD%E8%B7%AF%E5%BE%84%EF%BC%88%E6%A0%87%E5%87%86%E7%89%88%EF%BC%89.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P4779/README.md)

## Related

[[Graph Theory]] · [[luogu P3371]] · [[luogu B3647]]
