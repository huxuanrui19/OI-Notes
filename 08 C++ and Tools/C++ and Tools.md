---
aliases:
  - C++ Tools Index
  - Implementation Reference
tags:
  - cpp
  - tools
  - index
  - moc
---

# C++ and Tools

> [!abstract] Subject map
> Language and implementation references that support algorithms but are not algorithms themselves.

## Current references

| Note | Use |
| --- | --- |
| [[luogu P1080]] | decimal large-integer arithmetic, complete digit comparison, and safe zero-quotient normalization |
| [[C++ __builtin Functions]] | bit builtins, complexity, zero-input safety, and C++20 alternatives |
| [[luogu P1558]] | `popcount` applied to color sets maintained as bitmasks in a segment tree |

## Implementation checklist

- choose integer widths from the maximum possible result, not only the input value;
- prefer unsigned values for low-level bit operations;
- avoid `__builtin_clz(0)` and `__builtin_ctz(0)`;
- size arrays from the actual maximum $n$, including one-based indexing;
- keep reusable containers local to each test when practical;
- compile with warnings during debugging;
- test minimum, maximum, all-equal, and adversarial cases.

## Useful future references

- complexity and integer-limit table;
- debugging with sanitizers;
- fast I/O and custom hashing;
- modular arithmetic template;
- stress testing and brute-force comparison;
- C++ standard-version compatibility.

## Navigation

[[OI Index|← OI Index]] · [[General Techniques]]
