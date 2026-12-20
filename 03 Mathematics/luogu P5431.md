---
problem: P5431
title: "【模板】模意义下的乘法逆元 2"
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
link: https://www.luogu.com.cn/problem/P5431
---

# P5431 【模板】模意义下的乘法逆元 2

[题目与输入输出约定](https://www.luogu.com.cn/problem/P5431) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

计算 $\sum_{i=1}^{n}k^i/a_i\bmod p$，分母在模 p 下可逆，数据量大，不能逐个快速幂求逆。

## 算法介绍

批量求逆只需对全部数的乘积求一次逆元。令 $P_i=\prod_{j=1}^{i}a_j$。知道 $P_n^{-1}$ 后可倒推 $P_{i-1}^{-1}=a_iP_i^{-1}$，再由 $a_i^{-1}=P_{i-1}P_i^{-1}$ 得到每一项。

## 解题步骤

1. 预处理 `pre[0]=1` 和各前缀积。
2. 用快速幂求 `invpre[n]=pre[n]^(p-2)`，由后向前恢复前缀积逆元。
3. 从 `power=k` 开始，累加 `pre[i-1]*invpre[i]*power`。
4. 每步令 `power=power*k mod p`。

## 正确性说明

前缀积的相邻比值就是 a_i，因此其逆元可由相邻前缀积与逆前缀积相乘获得。所有乘积均可逆时，倒推关系恒成立，逐项乘 k 的幂便准确实现原求和。

## 小例子

模 7，a=[2,3]，k=2。逆元分别为 4、5，答案为 $2\cdot4+4\cdot5=28\equiv0$。

## 复杂度

时间 $O(n+\log p)$，空间 $O(n)$。不能包含模 p 为 0 的分母；大数组的元素类型和内存总量要一起估算。

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】模意义下的乘法逆元 2.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P5431/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91%E6%A8%A1%E6%84%8F%E4%B9%89%E4%B8%8B%E7%9A%84%E4%B9%98%E6%B3%95%E9%80%86%E5%85%83%202.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P5431/README.md)

## Related

[[Mathematics]] · [[luogu P2613]]
