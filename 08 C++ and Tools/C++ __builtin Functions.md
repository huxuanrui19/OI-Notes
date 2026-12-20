---
aliases:
  - GCC Built-in Functions
  - C++ Bit Builtins
  - __builtin Functions
  - Competitive Programming Builtins
tags:
  - cpp
  - bitwise
  - builtin
  - gcc
  - clang
  - competitive-programming
indexes:
  - "[[C++ and Tools]]"
---

# C++ `__builtin_*` Functions

> [!abstract] Summary
> Functions such as `__builtin_popcount`, `__builtin_clz`, and `__builtin_ctz` are compiler extensions provided by GCC and supported compatibly by Clang. They are available when compiling as C++14, C++17, or C++20, but they are **not part of those ISO C++ standards**. C++20 provides portable alternatives in the `<bit>` header.

GCC provides many functions whose names begin with `__builtin_`. They allow the compiler to directly use efficient machine instructions or optimized instruction sequences. This note focuses on the functions most useful in competitive programming.

## Compiler and C++ version support

The C++ language version and compiler support are separate questions.

| Function family | GCC with C++14/17/20 | Clang with C++14/17/20 | MSVC | ISO C++ standard? |
| --- | --- | --- | --- | --- |
| `__builtin_popcount*` | yes | yes | generally no | no |
| `__builtin_clz*` | yes | yes | generally no | no |
| `__builtin_ctz*` | yes | yes | generally no | no |
| `__builtin_ffs*` | yes | yes | generally no | no |
| `__builtin_parity*` | yes | yes | generally no | no |
| `__builtin_bswap*` | yes | yes | compiler-specific alternatives | no |
| `__builtin_*_overflow` | yes | yes | generally no | no |
| `<bit>` functions | C++20 or later | C++20 or later | C++20 or later | yes, since C++20 |

For example, all of these commands accept the classic GCC builtins:

```bash
g++ -std=c++14 main.cpp
g++ -std=c++17 main.cpp
g++ -std=c++20 main.cpp
```

Changing `-std=c++14` to `-std=c++20` does not make the classic builtins more or less valid under GCC. They are GCC extensions available in each mode.

> [!warning] Portability
> Code using classic `__builtin_*` functions is usually safe on judges using GCC or Clang, including Luogu, Codeforces, and most ICPC-style environments. It is not fully portable ISO C++ and may fail with Microsoft Visual C++. Use the C++20 `<bit>` functions when portability matters.

## Type suffixes

Most bit builtins have three versions:

| Suffix | Input type | Typical width |
| --- | --- | ---: |
| no suffix | `unsigned int` | 32 bits |
| `l` | `unsigned long` | 32 or 64 bits, platform-dependent |
| `ll` | `unsigned long long` | at least 64 bits, normally 64 bits |

For example:

```cpp
__builtin_popcount(x);    // unsigned int
__builtin_popcountl(x);   // unsigned long
__builtin_popcountll(x);  // unsigned long long
```

In competitive programming, use the no-suffix version for `int` and the `ll` version for `long long`:

```cpp
int x = 13;
long long y = 13;

int a = __builtin_popcount(static_cast<unsigned int>(x));
int b = __builtin_popcountll(static_cast<unsigned long long>(y));
```

> [!danger] Wrong suffix can silently lose bits
> Passing a `long long` to `__builtin_popcount` converts it to `unsigned int`, possibly discarding the upper 32 bits. Use `__builtin_popcountll` for a 64-bit value.

Using unsigned values also avoids confusion about the bit representation of negative signed integers.

## Complexity

For a fixed-width type such as 32-bit `unsigned int` or 64-bit `unsigned long long`:

```text
Time:  O(1)
Space: O(1)
```

On CPUs with the corresponding instruction, a builtin may compile to a single instruction, such as a population-count or count-leading-zeros instruction. Otherwise, the compiler may generate several instructions or call a small helper routine.

The theoretical complexity in terms of an arbitrary bit width $W$ can be written as $O(W)$, but C++ integer widths are fixed for a given program. Therefore competitive-programming analysis treats these operations as $O(1)$.

## `__builtin_popcount`: count set bits

```cpp
int __builtin_popcount(unsigned int x);
int __builtin_popcountl(unsigned long x);
int __builtin_popcountll(unsigned long long x);
```

These return the number of `1` bits in the binary representation of `x`.

```cpp
unsigned int x = 22;  // 10110₂
cout << __builtin_popcount(x);  // 3
```

For a 64-bit value:

```cpp
unsigned long long mask = (1ULL << 50) | (1ULL << 7) | 1ULL;
cout << __builtin_popcountll(mask);  // 3
```

### When to use it

- count the selected elements in a bitmask;
- enumerate subsets with exactly $k$ elements;
- compute Hamming distance;
- count differing bits using `popcount(a ^ b)`;
- solve parity and bitmask dynamic-programming problems.

```cpp
int distance = __builtin_popcountll(a ^ b);
```

Zero is safe:

```cpp
__builtin_popcount(0U);  // 0
```

## `__builtin_clz`: count leading zeros

`clz` means **count leading zeros**, starting from the most significant end of the type.

```cpp
int __builtin_clz(unsigned int x);
int __builtin_clzl(unsigned long x);
int __builtin_clzll(unsigned long long x);
```

For a 32-bit `unsigned int`:

```text
x = 00000000 00000000 00000000 00010100
                                             ^ 20
leading zeros = 27
```

```cpp
unsigned int x = 20;
cout << __builtin_clz(x);  // normally 27 when unsigned int is 32 bits
```

### Find the highest set-bit position

For a nonzero 32-bit value:

```cpp
int highest_bit = 31 - __builtin_clz(x);
```

For a nonzero 64-bit value:

```cpp
int highest_bit = 63 - __builtin_clzll(x);
```

Example:

```cpp
unsigned long long x = 20;  // 10100₂
int h = 63 - __builtin_clzll(x);
cout << h;  // 4, because bit positions are zero-based
```

### Compute $\lfloor\log_2 x\rfloor$

For positive `x`:

```cpp
int floor_log2 = 63 - __builtin_clzll(x);
```

### Compute the number of significant bits

For positive `x`:

```cpp
int bit_length = 64 - __builtin_clzll(x);
```

For example, $20=(10100)_2$ needs five bits.

### When to use it

- find the highest set bit;
- calculate integer $\lfloor\log_2 x\rfloor$ without floating point;
- determine an integer's binary length;
- divide values into buckets according to their highest set bit;
- work with binary tries, sparse tables, XOR bases, and bitwise greedy algorithms.

### Critical zero warning

> [!danger] Undefined behavior
> `__builtin_clz(0)`, `__builtin_clzl(0)`, and `__builtin_clzll(0)` have undefined behavior.

Always check zero first:

```cpp
int highest_bit(unsigned long long x) {
    if (x == 0) return -1;
    return 63 - __builtin_clzll(x);
}
```

Do not write this without proving `x != 0`:

```cpp
int h = 63 - __builtin_clzll(x);  // unsafe when x == 0
```

## `__builtin_ctz`: count trailing zeros

`ctz` means **count trailing zeros**, starting from the least significant end.

```cpp
int __builtin_ctz(unsigned int x);
int __builtin_ctzl(unsigned long x);
int __builtin_ctzll(unsigned long long x);
```

Example:

```cpp
unsigned int x = 40;  // 101000₂
cout << __builtin_ctz(x);  // 3
```

The result is also the zero-based position of the lowest set bit:

```cpp
int lowest_bit = __builtin_ctzll(x);
```

### When to use it

- find the lowest set bit's position;
- extract or process set bits one by one;
- determine the largest power of two dividing a number;
- implement Fenwick trees and bitmask algorithms;
- convert a one-bit mask to its bit index.

For positive `x`, if
$$
k=\operatorname{ctz}(x),
$$
then $2^k$ is the largest power of two dividing $x$.

```cpp
unsigned long long x = 40;
int exponent = __builtin_ctzll(x);  // 3
unsigned long long power = 1ULL << exponent;  // 8
```

### Critical zero warning

> [!danger] Undefined behavior
> `__builtin_ctz(0)`, `__builtin_ctzl(0)`, and `__builtin_ctzll(0)` have undefined behavior.

A safe wrapper is:

```cpp
int lowest_bit(unsigned long long x) {
    if (x == 0) return -1;
    return __builtin_ctzll(x);
}
```

## `__builtin_ffs`: find first set bit

`ffs` means **find first set bit**.

```cpp
int __builtin_ffs(int x);
int __builtin_ffsl(long x);
int __builtin_ffsll(long long x);
```

It returns:

- zero if `x == 0`;
- otherwise, one plus the zero-based position of the lowest set bit.

```cpp
cout << __builtin_ffs(0);   // 0
cout << __builtin_ffs(40);  // 4: the lowest 1 is at zero-based bit 3
```

For nonzero `x`:

```cpp
__builtin_ffsll(x) == __builtin_ctzll(x) + 1
```

The main difference is that `ffs(0)` is well-defined, whereas `ctz(0)` is undefined.

## `__builtin_parity`: parity of the set-bit count

```cpp
int __builtin_parity(unsigned int x);
int __builtin_parityl(unsigned long x);
int __builtin_parityll(unsigned long long x);
```

This returns the number of set bits modulo two:

```cpp
__builtin_parity(7U);   // 1 because 111₂ has three 1 bits
__builtin_parity(10U);  // 0 because 1010₂ has two 1 bits
```

It is equivalent to:

```cpp
__builtin_popcount(x) & 1
```

### When to use it

- determine whether the number of selected bits is odd or even;
- parity constraints;
- XOR-related linear-algebra or coding problems.

## `__builtin_clrsb`: redundant sign bits

```cpp
int __builtin_clrsb(int x);
int __builtin_clrsbl(long x);
int __builtin_clrsbll(long long x);
```

This counts the redundant leading sign bits after the sign bit. Unlike `clz` and `ctz`, it is defined for zero.

It is less common in contests, but can help determine how many bits are needed to represent a signed value without changing its sign.

Use `clz` for ordinary nonnegative highest-bit calculations; do not replace it with `clrsb` unless signed representation is specifically relevant.

## `__builtin_bswap*`: reverse byte order

```cpp
__builtin_bswap16(x);
__builtin_bswap32(x);
__builtin_bswap64(x);
```

These reverse the order of bytes, not individual bits.

```cpp
uint32_t x = 0x12345678U;
uint32_t y = __builtin_bswap32(x);
// y == 0x78563412U
```

### When to use it

- convert between big-endian and little-endian representations;
- parse binary file or network formats;
- reverse fixed-size groups of eight bits.

It does **not** turn binary `11010000` into `00001011`; that would be bit reversal, not byte swapping.

## Checked arithmetic: `__builtin_*_overflow`

Signed overflow in normal C++ arithmetic is undefined behavior. GCC and Clang provide checked arithmetic builtins:

```cpp
bool __builtin_add_overflow(a, b, &result);
bool __builtin_sub_overflow(a, b, &result);
bool __builtin_mul_overflow(a, b, &result);
```

They store the converted result and return `true` if it does not fit in the result type.

```cpp
long long a, b, result;
cin >> a >> b;

if (__builtin_add_overflow(a, b, &result)) {
    cout << "overflow\n";
} else {
    cout << result << '\n';
}
```

Multiplication example:

```cpp
long long product;
if (__builtin_mul_overflow(a, b, &product)) {
    // a * b does not fit in long long
}
```

### When to use them

- check whether costs, distances, or products exceed `long long`;
- avoid unsafe checks that already overflow while evaluating;
- parse or calculate values near integer limits.

These operations are $O(1)$ for fixed-width integer types and commonly compile to arithmetic followed by an overflow/carry test.

## C++20 portable alternatives in `<bit>`

C++20 introduced standard functions for common unsigned-integer bit operations:

```cpp
#include <bit>
```

| GCC/Clang builtin | C++20 standard alternative | Zero input |
| --- | --- | --- |
| `__builtin_popcount(x)` | `std::popcount(x)` | returns `0` |
| `__builtin_clz(x)` | `std::countl_zero(x)` | well-defined |
| `__builtin_ctz(x)` | `std::countr_zero(x)` | well-defined |
| highest-bit calculation | `std::bit_width(x) - 1` | guard zero before subtracting |
| power-of-two test | `std::has_single_bit(x)` | returns `false` for zero |
| largest power of two $\le x$ | `std::bit_floor(x)` | well-defined |
| smallest power of two $\ge x$ | `std::bit_ceil(x)` | see representability requirements |
| manual bit rotation | `std::rotl`, `std::rotr` | well-defined |

The C++20 functions accept unsigned integer types.

```cpp
#include <bit>
#include <iostream>
using namespace std;

int main() {
    unsigned long long x = 40;

    cout << popcount(x) << '\n';       // 2
    cout << countl_zero(x) << '\n';    // leading zeros
    cout << countr_zero(x) << '\n';    // 3
    cout << bit_width(x) << '\n';      // 6
    cout << bit_floor(x) << '\n';      // 32
    cout << bit_ceil(x) << '\n';       // 64
    cout << has_single_bit(x) << '\n'; // false
}
```

Compile with:

```bash
g++ -std=c++20 main.cpp
```

### Safer zero behavior in C++20

Unlike the classic builtins, these are well-defined for zero:

```cpp
std::countl_zero(0U);  // number of value bits in unsigned int
std::countr_zero(0U);  // number of value bits in unsigned int
std::bit_width(0U);    // 0
std::popcount(0U);     // 0
```

However, this still needs a zero check:

```cpp
int highest = static_cast<int>(std::bit_width(x)) - 1;
```

For `x == 0`, it produces `-1`, which may be intended as a sentinel but should be deliberate.

## C++14/17 safe helper functions

When the judge uses GCC/Clang with C++14 or C++17, wrappers can keep the zero checks and type conversions in one place:

```cpp
int popcount64(unsigned long long x) {
    return __builtin_popcountll(x);
}

int highest_bit64(unsigned long long x) {
    if (x == 0) return -1;
    return 63 - __builtin_clzll(x);
}

int lowest_bit64(unsigned long long x) {
    if (x == 0) return -1;
    return __builtin_ctzll(x);
}

int bit_length64(unsigned long long x) {
    if (x == 0) return 0;
    return 64 - __builtin_clzll(x);
}
```

Example use:

```cpp
unsigned long long x = 40;

cout << popcount64(x) << '\n';    // 2
cout << highest_bit64(x) << '\n'; // 5
cout << lowest_bit64(x) << '\n';  // 3
cout << bit_length64(x) << '\n';  // 6
```

## Common competitive-programming patterns

### Process every set bit

```cpp
unsigned long long mask = x;

while (mask != 0) {
    int bit = __builtin_ctzll(mask);

    // Process the set bit at position `bit`.

    mask &= mask - 1;  // remove the lowest set bit
}
```

The loop runs once per set bit, so its complexity is
$$
O(\operatorname{popcount}(x)).
$$

### Extract the lowest set-bit value

For unsigned `x`:

```cpp
unsigned long long lowbit = x & -x;
```

Or, after checking `x != 0`:

```cpp
unsigned long long lowbit = 1ULL << __builtin_ctzll(x);
```

### Find the highest power of two not exceeding `x`

C++14/17, for `x > 0`:

```cpp
unsigned long long p = 1ULL << (63 - __builtin_clzll(x));
```

C++20:

```cpp
unsigned long long p = std::bit_floor(x);
```

### Test whether `x` is a power of two

All C++ versions:

```cpp
bool is_power_of_two = x != 0 && (x & (x - 1)) == 0;
```

C++20:

```cpp
bool is_power_of_two = std::has_single_bit(x);
```

### Highest-bit bucket

This is the pattern used in [[luogu P14961]]:

```cpp
if (d != 0) {
    int h = 63 - __builtin_clzll(d);
    bucket[h].push_back(d);
}
```

The `d != 0` check is required because `__builtin_clzll(0)` is undefined.

## Common mistakes

1. **Calling `clz` or `ctz` with zero.** Their behavior is undefined; check zero first.
2. **Using the wrong suffix.** Use `...ll` for a 64-bit `long long` or `unsigned long long` value.
3. **Assuming `long` is always 64 bits.** It is 64 bits on many Linux systems but normally 32 bits on Windows. Prefer the explicit `ll` version for 64-bit contest code.
4. **Using signed shifts.** Prefer `1ULL << bit` for 64-bit masks; `1 << bit` uses a signed `int` and is unsafe for large positions.
5. **Thinking builtins belong to C++14 or C++17.** They belong to the compiler, not the ISO language version.
6. **Assuming all compilers support GCC names.** GCC and Clang normally do; MSVC generally does not.
7. **Using floating-point `log2` for exact bit positions.** `clz` or `std::bit_width` avoids rounding problems.
8. **Calling `__builtin_popcount` on a 64-bit value.** This may count only the converted lower 32 bits; use `__builtin_popcountll`.

## Quick reference

| Goal | GCC/Clang, C++14/17/20 | Portable C++20 |
| --- | --- | --- |
| number of `1` bits | `__builtin_popcountll(x)` | `std::popcount(x)` |
| highest set-bit index | `63 - __builtin_clzll(x)` | `std::bit_width(x) - 1` |
| lowest set-bit index | `__builtin_ctzll(x)` | `std::countr_zero(x)` |
| number of significant bits | `64 - __builtin_clzll(x)` | `std::bit_width(x)` |
| set-bit parity | `__builtin_parityll(x)` | `std::popcount(x) & 1` |
| first set bit, one-based | `__builtin_ffsll(x)` | no direct equivalent |
| reverse byte order | `__builtin_bswap64(x)` | `std::byteswap(x)` since C++23 |
| detect addition overflow | `__builtin_add_overflow(a,b,&r)` | no direct C++20 equivalent |
| detect multiplication overflow | `__builtin_mul_overflow(a,b,&r)` | no direct C++20 equivalent |

For `clz`, `ctz`, highest-bit, and significant-bit expressions in the GCC column, check that `x != 0` first.

## References

- [GCC documentation: Bit Operation Builtins](https://gcc.gnu.org/onlinedocs/gcc/Bit-Operation-Builtins.html)
- [GCC documentation: Integer Overflow Builtins](https://gcc.gnu.org/onlinedocs/gcc/Integer-Overflow-Builtins.html)
- [GCC documentation: Built-in Functions](https://gcc.gnu.org/onlinedocs/gcc/Built-in-Functions.html)
- [Clang documentation: Language Extensions](https://clang.llvm.org/docs/LanguageExtensions.html)
- [Microsoft documentation: C++20 `<bit>`](https://learn.microsoft.com/en-us/cpp/standard-library/bit?view=msvc-170)
