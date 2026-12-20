---
problem: P1656
title: "炸铁路"
template_status: "个人指定模板"
updated: 2026-10-27
tags:
  - oi
  - luogu
  - template
  - solution
indexes:
  - "[[Luogu Template Problems]]"
  - "[[Graph Theory]]"
link: https://www.luogu.com.cn/problem/P1656
---

# P1656 炸铁路

[题目与输入输出约定](https://www.luogu.com.cn/problem/P1656) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 个人指定模板。这是个人模板分类，不改变洛谷官方标题。

## 题意

找出无向图中删去后会增加连通块数量的边（桥），端点先按从小到大排列，再按端点对的字典序输出。此次只收录你指定的 `割边（桥）模板.cpp`；项目原有的其他同题文件保持原位。

## 算法介绍

DFS 树边 $(u,v)$ 是桥，当且仅当 $v$ 的子树无法绕过这条边回到 $u$ 或 $u$ 的祖先。`low[v]` 记录子树经过树边以及至多一条回边能到达的最早发现时间，因此条件是：

$$low[v]>dfn[u].$$

## 解题步骤

1. 每条无向边拆成两个连续编号的有向边，让反向边编号为 `id ^ 1`。
2. DFS 未访问的邻点并回传 `low`；访问到已发现顶点时，排除入边的反向边再更新。
3. 每条 DFS 树边在返回后检查严格大于条件；满足时保存 `(min(u,v),max(u,v))`。
4. 本地实现用小根堆按端点对顺序输出，并对所有连通块启动搜索。

## 正确性说明

若 `low[v] <= dfn[u]`，存在一条绕开的回路，删除树边仍可连通两侧；若严格大于，子树所有出口都无法越过该树边，删除它必定断开。非树边处于一个回路中，不可能是桥。

## 小例子

三角形 $1-2-3-1$ 再接边 $3-4$：三角形三条边都有替代路线，只有 `(3,4)` 是桥。使用边编号也能正确处理平行边。

## 复杂度

DFS 时间 $O(n+m)$，排序输出 $b$ 条桥需要 $O(b\log b)$；空间 $O(n+m)$。注意桥用 `>`，割点用 `>=`。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：割边（桥）模板.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P1656/%E5%89%B2%E8%BE%B9%EF%BC%88%E6%A1%A5%EF%BC%89%E6%A8%A1%E6%9D%BF.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P1656/README.md)

## Related

[[Graph Theory]] · [[tarjan algorithm]] · [[luogu P8436]] · [[luogu P3388]]
