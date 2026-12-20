---
problem: P3385
title: "【模板】负环"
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
link: https://www.luogu.com.cn/problem/P3385
---

# P3385 【模板】负环

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3385) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

判断是否存在**从顶点 1 可达**的负权环。输入中非负权记录建立双向边，负权记录只建立给定方向的边。

## 算法介绍

负环可以不断绕行，使路径长度无限减小。Bellman–Ford 的可靠判定是：只从源点开始，执行 $n$ 轮完整的边松弛；若第 $n$ 轮仍能改进可达点，就存在可达负环。SPFA 可以用队列调度同类松弛。

## 解题步骤

1. 按正负权规则建图；多组测试清空邻接表和状态。
2. `dis[1]=0`，其余 INF。对可达边不断尝试松弛。
3. 教学实现可直接用完整的 Bellman–Ford 轮数判定；若某轮没有更新，提前输出 `NO`，第 $n$ 轮仍更新则输出 `YES`。
4. 本地源码是 SPFA，并以顶点入队次数达到 $n$ 提前返回；入队次数不是 Bellman–Ford 轮数，不能把上述证明直接套到该计数器上。

## 正确性说明

不存在可达负环时，每个最短路都能去掉非负回路而变为至多 $n-1$ 条边的简单路，$n-1$ 轮已足够。第 $n$ 轮还改进则说明改进依赖重复顶点形成的负环。反之，可达负环上的距离不会全部稳定。

## 小例子

$1\to2$ 权 1、$2\to3$ 权 -3、$3\to2$ 权 1，环总权 -2，答案为 YES。若负环位于从 1 不可达的另一连通部分，本题答案仍为 NO。

## 复杂度

Bellman–Ford 最坏 $O(nm)$；SPFA 也无更好的最坏复杂度保证。空间 $O(n+m)$。本地入队次数版本保留作历史实现，不作为上述正确性证明的直接实现。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】负环.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3385/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E8%B4%9F%E7%8E%AF.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3385/README.md)

## Related

[[Graph Theory]] · [[luogu P3371]]
