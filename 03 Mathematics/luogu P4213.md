---
problem: P4213
title: "【模板】杜教筛"
template_status: "官方标题模板（2026-10-24 核对）"
updated: 2026-10-27
tags:
  - oi
  - luogu
  - template
  - solution
indexes:
  - "[[Luogu Template Problems]]"
  - "[[Mathematics]]"
  - "[[General Techniques]]"
link: https://www.luogu.com.cn/problem/P4213
---

# P4213 【模板】杜教筛

[题目与输入输出约定](https://www.luogu.com.cn/problem/P4213) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

多次求欧拉函数与莫比乌斯函数的前缀和 $\Phi(n)=\sum_{i\le n}\varphi(i)$、$M(n)=\sum_{i\le n}\mu(i)$。

## 算法介绍

杜教筛利用狄利克雷卷积恒等式，将大范围前缀和递归转成更小参数。由 $\sum_{d\mid k}\varphi(d)=k$ 与 $\sum_{d\mid k}\mu(d)=[k=1]$，交换求和后得到：

$$\Phi(n)=\frac{n(n+1)}2-\sum_{i=2}^{n}\Phi(\lfloor n/i\rfloor),\qquad M(n)=1-\sum_{i=2}^{n}M(\lfloor n/i\rfloor).$$

## 解题步骤

1. 线性筛预处理较小阈值 B 内的 φ、μ 及其前缀和。
2. n<B 时查表；大 n 若缓存已有答案则直接返回。
3. 对相同商 $q=\lfloor n/l\rfloor$，最右端为 $r=\lfloor n/q\rfloor$，整段贡献是 `(r-l+1)*S(q)`，一次扣除。
4. 从 l=2 开始跳到 r+1，计算完缓存结果。

## 正确性说明

卷积恒等式保证递推精确；所有递归参数都至多 n/2，因此会终止。整除分块只是把相同项合并成次数乘值，不改变总和。预筛提供小参数基例，记忆化避免同一商反复展开。

## 小例子

n=5 时 φ 为 1、1、2、2、4，和为 10；μ 为 1、−1、−1、0、−1，和为 −2，可用来检查递推基例。

## 复杂度

单个最大查询、预筛 B 时常见界为 $O(B+n/\sqrt B)$，取 B≈n^(2/3) 得 $O(n^{2/3})$；多测与固定阈值要计入缓存复用。空间为预筛表加缓存。本地用 `if(summu[x])` 判断缓存会把合法的 0 当成未缓存，可能重复计算，应使用 find/count 判断键是否存在。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：杜教筛.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P4213/%E6%9D%9C%E6%95%99%E7%AD%9B.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P4213/README.md)

## Related

[[Mathematics]] · [[General Techniques]] · [[luogu P3383]] · [[luogu P5495]]
