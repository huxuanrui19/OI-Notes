---
problem: P3388
title: "【模板】割点"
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
link: https://www.luogu.com.cn/problem/P3388
---

# P3388 【模板】割点

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3388) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

求无向图的所有割点：删除一个顶点及相关边后，连通块数量增加。

## 算法介绍

对 DFS 树中的父子 $u,v$，若 `low[v] >= dfn[u]`，说明 $v$ 的子树无法绕过 $u$ 回到 $u$ 的祖先。对于非根 $u$，删除它便会把这棵子树隔开。根没有上方部分，必须单独看 DFS 子树数量。

## 解题步骤

1. DFS 设置 `dfn` 和 `low`，递归子节点后回传最小值。
2. 非根只要有一个孩子满足 `low[v] >= dfn[u]`，标记为割点。
3. DFS 根当且仅当有至少两个 DFS 孩子时为割点。
4. 对所有连通块启动 DFS，最后按编号扫描输出。

## 正确性说明

非根的上述条件保证某个子树只能经 $u$ 通向其余部分；反过来，若每棵子树都能绕到祖先，删去 $u$ 仍能彼此连通。根的不同 DFS 子树之间没有横向连边，否则它们会被同一次递归访问，因此两个以上子树才会因删根分离。

## 小例子

链 $1-2-3$ 中只有 2 是割点。三角形没有割点，即使任选一个点为 DFS 根，它也只有一个 DFS 孩子。

## 复杂度

时间 $O(n+m)$，空间 $O(n+m)$。与桥的严格大于条件区分；某个顶点被多个孩子证明是割点，也只能统计一次。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：P3388.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3388/P3388.cpp)
- [源码 2：【模板】割点（割顶）.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3388/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E5%89%B2%E7%82%B9%EF%BC%88%E5%89%B2%E9%A1%B6%EF%BC%89.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3388/README.md)

## Related

[[Graph Theory]] · [[tarjan algorithm]] · [[luogu P1656]] · [[luogu P8435]]
