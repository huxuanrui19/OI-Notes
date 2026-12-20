---
problem: P3846
title: "【模板】BSGS / [TJOI2007] 可爱的质数"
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
link: https://www.luogu.com.cn/problem/P3846
---

# P3846 【模板】BSGS / [TJOI2007] 可爱的质数

[题目与输入输出约定](https://www.luogu.com.cn/problem/P3846) · [[Luogu Template Problems|返回模板题索引]]

**收录声明：** 官方标题模板（2026-10-24 核对）。

## 题意

求满足 $b^x\equiv n\pmod p$ 的最小非负整数 x，无解时输出 `no solution`。

## 算法介绍

BSGS 将指数拆成“大步与小步”。取 $m=\lceil\sqrt p\rceil$，写 $x=im-j$，则 $b^{im}\equiv n b^j\pmod p$。预存右侧的 m 个值，再枚举左侧即可相遇。普通推导要求 b 在模 p 下可逆；本题质数模数下先单独处理 b≡0。

## 解题步骤

1. 若 n≡1，最小 x=0。否则若 b≡0，n≡0 时 x=1，其余无解。
2. 保存 $nb^j\bmod p$ 对应 j，$0\le j<m$；相同键保留最大的 j，使同一大步内的 x 最小。
3. 从 i=1 递增枚举 $b^{im}$，命中表时返回 im−j。
4. 所有大步均未命中则无解。对不互质合数模数应改用 exBSGS。

## 正确性说明

可逆时，方程变形不改变解。每个非负指数都落在某个连续长度 m 的块中，枚举覆盖可能指数；i 递增意味着依次检查从小到大的指数块，同块保留最大 j 得到最小 x。

## 小例子

$2^x\equiv3\pmod5$，依次为 1、2、4、3，所以最小 x=3。m=3 时，可由 i=1、j=0 得到 x=3。

## 复杂度与本地代码状态

哈希表期望 $O(\sqrt p)$ 时间和空间；最坏哈希复杂度没有相同保证。**原文件含未写完的 `if(b%p==0&&) return -1`，目前无法编译**；以下是对应边界处理的参考片段，原文件未自动修改：

```cpp
b %= p;
n %= p;
if (n == 1) return 0;
if (b == 0) return n == 0 ? 1 : -1;
// 后续构造 nb^j 的哈希表并枚举 b^(im)。
```

## 参考实现（GitHub）

以下链接指向保留的历史源码；笔记中的正确性说明针对所述算法，不等同于宣称每个历史文件均已通过评测。

- [源码 1：【模板】BSGS  \[TJOI2007\] 可爱的质数.cpp](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3846/%E3%80%90%E6%A8%A1%E6%9D%BF%E3%80%91BSGS%20%20%5BTJOI2007%5D%20%E5%8F%AF%E7%88%B1%E7%9A%84%E8%B4%A8%E6%95%B0.cpp)

[打开项目中的该题目录索引](https://github.com/huxuanrui19/oi-code/blob/main/luogu_templates/P3846/README.md)

## Related

[[Mathematics]] · [[luogu P5091]]
