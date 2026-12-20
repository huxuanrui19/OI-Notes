---
aliases:
  - 洛谷模板题
  - 洛谷模板题索引
tags:
  - oi
  - luogu
  - template
  - index
updated: 2026-10-27
indexes:
  - "[[OI Index]]"
  - "[[Graph Theory]]"
  - "[[Data Structures]]"
  - "[[String Algorithms]]"
  - "[[Mathematics]]"
  - "[[General Techniques]]"
  - "[[Dynamic Programming]]"
  - "[[Greedy]]"
---

# 洛谷模板题：代码索引与题解

**48 道题，61 份 C++ 源码，48 篇独立题解。** 每篇包含算法介绍、解题步骤、正确性说明、例子、复杂度、源码链接与相关笔记。

## 收录声明

基础集合保留 2026-10-24 已确认的 44 道官方标题模板题。按你的指定，以下 4 道也作为个人模板收录，不受官方标题是否含 `【模板】` 限制：

| 个人指定模板 | 定位 |
| --- | --- |
| [[luogu P1368]] | 整数序列最小表示法 |
| [[luogu B3609]] | Tarjan 强连通分量 |
| [[luogu P1168]] | 权值线段树求前缀中位数 |
| [[luogu P1656]] | Tarjan 求桥 |

P1168 对应原文件 `c++竞赛/中位数 [权值线段树模板].cpp`；P1656 对应原文件 `c++竞赛/割边（桥）模板.cpp`。此次只加入这两个指定文件，其他同题版本保持原位置。

其他题目继续放在原处，包括 P3808、非题意匹配的 Pollard-Rho 文件，以及先前未核实标题的 T 类自建题；此次不扩展它们，也不为它们新增题解。

[GitHub 代码总索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/README.md) · [迁移清单](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/manifest.json)

## 分类导航

| 分类 | 题目 | 源码 |
| --- | ---: | ---: |
| [[#图论]] | 15 | 18 |
| [[#数据结构]] | 10 | 14 |
| [[#字符串]] | 5 | 7 |
| [[#数学]] | 16 | 19 |
| [[#基础与离线技巧]] | 2 | 3 |

## 图论

| 题解 | 算法 | 收录依据 |
| --- | --- | --- |
| [[luogu B3609]] | Tarjan 强连通分量 | 个人指定 |
| [[luogu B3647]] | Floyd 全源最短路 | 官方标题模板 |
| [[luogu P1656]] | Tarjan 求桥 | 个人指定 |
| [[luogu P3366]] | Kruskal + 并查集 | 官方标题模板 |
| [[luogu P3371]] | SPFA 单源最短路 | 官方标题模板 |
| [[luogu P3379]] | 树链剖分求 LCA | 官方标题模板 |
| [[luogu P3384]] | 重链剖分 + 懒标记线段树 | 官方标题模板 |
| [[luogu P3385]] | SPFA 判负环 | 官方标题模板 |
| [[luogu P3386]] | 增广路二分图匹配 | 官方标题模板 |
| [[luogu P3387]] | Tarjan SCC + DAG 最长路 | 官方标题模板 |
| [[luogu P3388]] | Tarjan 割点 | 官方标题模板 |
| [[luogu P4779]] | 堆优化 Dijkstra | 官方标题模板 |
| [[luogu P7771]] | Hierholzer 有向图欧拉路径 | 官方标题模板 |
| [[luogu P8435]] | Tarjan 点双连通分量 | 官方标题模板 |
| [[luogu P8436]] | Tarjan 边双连通分量 | 官方标题模板 |

## 数据结构

| 题解 | 算法 | 收录依据 |
| --- | --- | --- |
| [[luogu P1168]] | 权值线段树求前缀中位数 | 个人指定 |
| [[luogu P3367]] | 并查集 | 官方标题模板 |
| [[luogu P3368]] | 差分 + 树状数组 | 官方标题模板 |
| [[luogu P3369]] | 普通平衡树：Treap / 替罪羊树 / vector | 官方标题模板 |
| [[luogu P3372]] | 区间加、区间和：双树状数组 / 线段树 | 官方标题模板 |
| [[luogu P3373]] | 带乘法与加法标记的线段树 | 官方标题模板 |
| [[luogu P3374]] | 树状数组单点加、区间和 | 官方标题模板 |
| [[luogu P3378]] | priority_queue 小根堆 | 官方标题模板 |
| [[luogu P3865]] | Sparse Table 静态区间最大值 | 官方标题模板 |
| [[luogu P5490]] | 扫描线 + 覆盖长度线段树 | 官方标题模板 |

## 字符串

| 题解 | 算法 | 收录依据 |
| --- | --- | --- |
| [[luogu P1368]] | 整数序列最小表示法 | 个人指定 |
| [[luogu P3370]] | 字符串哈希去重 | 官方标题模板 |
| [[luogu P3375]] | KMP | 官方标题模板 |
| [[luogu P8306]] | Trie 前缀计数 | 官方标题模板 |
| [[luogu P13270]] | 最小表示法 | 官方标题模板 |

## 数学

| 题解 | 算法 | 收录依据 |
| --- | --- | --- |
| [[luogu P1495]] | 中国剩余定理 CRT | 官方标题模板 |
| [[luogu P2197]] | Nim 博弈 | 官方标题模板 |
| [[luogu P2252]] | 威佐夫博弈 | 官方标题模板 |
| [[luogu P2613]] | 模意义下的除法 | 官方标题模板 |
| [[luogu P3383]] | 线性筛素数 | 官方标题模板 |
| [[luogu P3390]] | 矩阵快速幂 | 官方标题模板 |
| [[luogu P3807]] | Lucas 定理 | 官方标题模板 |
| [[luogu P3846]] | BSGS | 官方标题模板 |
| [[luogu P4213]] | 杜教筛 | 官方标题模板 |
| [[luogu P4549]] | 裴蜀定理 | 官方标题模板 |
| [[luogu P4720]] | exLucas | 官方标题模板 |
| [[luogu P4777]] | 扩展 CRT | 官方标题模板 |
| [[luogu P5091]] | 扩展欧拉定理 | 官方标题模板 |
| [[luogu P5431]] | 批量求逆 | 官方标题模板 |
| [[luogu P5495]] | Dirichlet 前缀和 | 官方标题模板 |
| [[luogu P5656]] | exgcd 解二元一次不定方程 | 官方标题模板 |

## 基础与离线技巧

| 题解 | 算法 | 收录依据 |
| --- | --- | --- |
| [[luogu P1177]] | 快速排序、归并排序 | 官方标题模板 |
| [[luogu P3810]] | CDQ 分治 + 树状数组 | 官方标题模板 |

## 跨题学习路线

- 区间维护：[[luogu P3374]] → [[luogu P3368]] → [[luogu P3372]] → [[luogu P3373]] → [[luogu P3384]]。
- 连通性：[[luogu B3609]] → [[luogu P3387]]；[[luogu P1656]]、[[luogu P3388]] → [[luogu P8436]]、[[luogu P8435]]。
- 顺序统计：[[luogu P3378]] → [[luogu P1168]] → [[luogu P3369]]。
- 字符串：[[luogu P3370]]、[[luogu P8306]] → [[luogu P3375]]；[[luogu P1368]] 与 [[luogu P13270]] 对照。
- 数论：[[luogu P4549]] → [[luogu P5656]] → [[luogu P2613]] → [[luogu P1495]] / [[luogu P4777]] → [[luogu P3807]] / [[luogu P4720]]。
- 筛与变换：[[luogu P3383]] → [[luogu P5495]] → [[luogu P4213]]。

## 历史实现的已知注意点

- [[luogu P3846]]：BSGS 原文件含未完成语法，笔记给出边界处理参考。
- [[luogu P3390]]：固定 100 阶循环会读到输入矩阵未初始化区域。
- [[luogu P3384]]：区间长度乘增量存在 int 中间值溢出风险。
- [[luogu P3383]]：本地固定大范围预筛，内存和乘积类型需要注意。
- [[luogu P3370]]：单哈希存在碰撞；[[luogu P3385]]：入队次数不能直接等同 Bellman–Ford 轮数。

源码整理通过字节哈希检查；没有修改算法，也没有把这些历史版本统一标为 AC。其余复用限制记录在各题解中。

## Related

[[OI Index]] · [[Graph Theory]] · [[Data Structures]] · [[String Algorithms]] · [[Mathematics]] · [[General Techniques]] · [[Dynamic Programming]] · [[Greedy]]
