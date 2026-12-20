---
aliases:
  - Strings Index
  - String Algorithms Index
tags:
  - string
  - index
  - moc
color: green
---

# 🟢 String Algorithms

> [!abstract] Subject map
> Exploit shared prefixes, limited alphabets, periodicity, or preprocessed occurrence information instead of comparing substrings character by character.

## Current notes

| Note | Main idea | Supporting technique |
| --- | --- | --- |
| [[KMP]] | reuse matched prefix information after a mismatch | prefix function, string matching |
| [[Minimal String Representation]] | discard losing blocks of cyclic rotations | two pointers, lexicographic order |
| [[luogu P12877]] | match circular difference sequences | KMP, difference array, cycle doubling |
| [[Trie]] | store shared string prefixes in a tree | counting, prefix queries |
| [[luogu P14577]] | each character contributes at most one survivor | bitmask, sparse table, range query |
| [[01-Trie]] | trie structure over binary digits | XOR optimization; primarily data structures |
| [[mock contest2026-8-9]] | compare equality patterns under letter bijections | per-letter double hashing, substring queries |

## Roadmap for future notes

- collision control and alternatives to string hashing;
- Z-function;
- Manacher's algorithm;
- suffix array and LCP;
- Aho–Corasick automaton;
- suffix automaton.

## Recognition checklist

- Does the alphabet size give a small constant such as 26?
- Can occurrences be preprocessed per character?
- Are many queries asking about the same static string?
- Is the comparison determined by the first differing position?
- Can common prefixes be shared in a trie or automaton?
- Does a mismatch reveal a shorter prefix that can still match?
- Is the task asking for the smallest cyclic rotation of a sequence?

## 洛谷模板题复习

[[Luogu Template Problems|洛谷模板题：代码索引与题解]] — 48 道题、61 份源码，含 4 道个人指定模板与 48 篇完整题解。

| 题解 | 算法 |
| --- | --- |
| [[luogu P1368]] | 整数序列最小表示法 |
| [[luogu P3370]] | 字符串哈希去重 |
| [[luogu P3375]] | KMP |
| [[luogu P8306]] | Trie 前缀计数 |
| [[luogu P13270]] | 最小表示法 |

## Navigation

[[OI Index|← OI Index]] · [[Data Structures]]
