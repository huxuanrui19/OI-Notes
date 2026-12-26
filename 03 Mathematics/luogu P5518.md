---
aliases:
  - 幽灵乐团
  - Luogu P5518
  - P5518
tags:
  - number-theory
  - mobius-inversion
  - harmonic-lemma
  - modular-arithmetic
  - luogu
indexes:
  - "[[Mathematics]]"
source: P5518
link: https://www.luogu.com.cn/problem/P5518
---

# P5518 [MtOI2019] 幽灵乐团 / 莫比乌斯反演基础练习题

[Problem statement](https://www.luogu.com.cn/problem/P5518) · [C++ source (P5518.cpp)](https://github.com/huxuanrui19/oi-code/blob/main/P5518/P5518.cpp) · [[Mathematics]] · Related problem [[luogu P7486]]

For each query $(A,B,C)$, compute three products modulo a prime $p$.

$$
P_t(A,B,C)=\prod_{i=1}^A\prod_{j=1}^B\prod_{k=1}^C
F(i,j,k)^{w_t(i,j,k)},\qquad
F(i,j,k)=\frac{\operatorname{lcm}(i,j)}{\gcd(i,k)}.
$$

| Type | Weight $w_t$ | Function | Key idea |
| --- | --- | --- | --- |
| 0 | $1$ | `solve1` | Count pairs of multiples |
| 1 | $ijk$ | `solve2` | Sum the weights of those pairs |
| 2 | $\gcd(i,j,k)$ | `solve3` | Divide out a common factor and reuse $P_0$ |

Write $X_d=\lfloor X/d\rfloor$ for any bound $X$. Since $A,B,C\le 10^5<p$, every factor we divide by is invertible modulo $p$. We can reduce exponents modulo $p-1$ by Fermat's little theorem.

## Types 0 and 1 share the same decomposition

Use $\operatorname{lcm}(i,j)\gcd(i,j)=ij$ to get

$$
F(i,j,k)=\frac{ij}{\gcd(i,j)\gcd(i,k)}.
$$

For bounds $(X,Y,Z)$, let $U_t$ be the product of $i^{w_t}$ over the box and $D_t$ the product of $\gcd(i,j)^{w_t}$ over the same box. The weights are symmetric, so swapping variables gives

$$
P_t(A,B,C)=
\frac{U_t(A,B,C)\,U_t(B,A,C)}
{D_t(A,B,C)\,D_t(A,C,B)}.
$$

This explains the argument order in `getprod1` and `getgcd1`. In particular, the second denominator pairs $i$ with $k$, leaving $j$ as the third variable.

### Multiplicative Möbius inversion · 乘法形式的莫比乌斯反演

We want a factor $f(d)$ that appears once whenever $d$ divides both $i$ and $j$. Define

$$
f(d)=\prod_{e\mid d}e^{\mu(d/e)}.
$$

To check this choice, collect the exponent of each $e$ in the product over divisors of $m$.

$$
\prod_{d\mid m} f(d)
=\prod_{e\mid m}e^{\sum_{q\mid m/e}\mu(q)}
=\prod_{e\mid m}e^{[e=m]}=m.
$$

Taking $m=\gcd(i,j)$ gives the identity used in both types.

$$
\boxed{\gcd(i,j)=\prod_{d\mid i,\ d\mid j}f(d)}
$$

For example, $f(2)=2$, $f(3)=3$, $f(4)=4/2=2$ and $f(6)=6/(2\cdot3)=1$. For $\gcd(12,8)=4$, the common divisors $1,2,4$ contribute $1\cdot2\cdot2=4$.

## Type 0 · Count occurrences

Each $i$ occurs $YZ$ times, hence

$$
U_0(X,Y,Z)=(X!)^{YZ}.
$$

For a fixed $d$, there are $X_d$ choices of $i$ divisible by $d$, $Y_d$ choices of $j$ divisible by $d$, and $Z$ unrestricted choices of $k$. Thus

$$
\begin{aligned}
D_0(X,Y,Z)
&=\prod_{i=1}^X\prod_{j=1}^Y
  \left(\prod_{d\mid i,\ d\mid j}f(d)\right)^Z\\
&=\left(\prod_{d=1}^{\min(X,Y)}f(d)^{X_dY_d}\right)^Z.
\end{aligned}
$$

This is why `getgcd1` raises the accumulated product to $Z$ only once, after the loop.

## Type 1 · Sum the weights

Let $S(x)=x(x+1)/2$ and $H(x)=\prod_{u=1}^x u^u$. For a fixed $i$, the total exponent is $\sum_{j,k}ijk=iS(Y)S(Z)$. Therefore

$$
U_1(X,Y,Z)=\prod_{i=1}^X(i^i)^{S(Y)S(Z)}
=H(X)^{S(Y)S(Z)}.
$$

For the gcd term, fix $d$ again. Write $i=du$ and $j=dv$. The exponent of $f(d)$ is now

$$
\begin{aligned}
E_d&=\sum_{u=1}^{X_d}\sum_{v=1}^{Y_d}\sum_{k=1}^Z(du)(dv)k\\
&=d^2 S(X_d)S(Y_d)S(Z).
\end{aligned}
$$

The factor $d^2$ varies even when both quotients stay constant. Move it into the base by precomputing $g(d)=f(d)^{d^2}$. Then

$$
D_1(X,Y,Z)=
\left(\prod_{d=1}^{\min(X,Y)}
g(d)^{S(X_d)S(Y_d)}\right)^{S(Z)}.
$$

The two copies of $d$ come from $i$ and $j$. There is no divisibility condition on $k$.

### Evaluating both products · 整除分块

Starting at $l$, the last index with the same pair of quotients is

$$
r=\min\left(\left\lfloor X/X_l\right\rfloor,
             \left\lfloor Y/Y_l\right\rfloor\right).
$$

For either base $b=f$ or $b=g$, store $B(0)=1$, $B(x)=\prod_{d\le x}b(d)$ and its modular inverse at every index. If the exponent is $E$ throughout the block, its contribution is

$$
\prod_{d=l}^r b(d)^E=\left(B(r)B(l-1)^{-1}\right)^E.
$$

Use `fprod[r] * finv[l-1]` or `gprod[r] * ginv[l-1]` modulo $p$. Advance to $r+1$. The inverse prefixes need only one exponentiation per array since $B(i-1)^{-1}=B(i)^{-1}b(i)$.

## Type 2 · Remove the common scale

Euler's identity $\sum_{d\mid m}\varphi(d)=m$ turns the exponent into a sum over common divisors.

$$
\gcd(i,j,k)=\sum_{d\mid i,\ d\mid j,\ d\mid k}\varphi(d).
$$

Split the power into a product, exchange the order of multiplication, and substitute $(i,j,k)=(du,dv,dw)$. With $M=\min(A,B,C)$ this gives

$$
P_2=\prod_{d=1}^M
\left(\prod_{u=1}^{A_d}\prod_{v=1}^{B_d}\prod_{w=1}^{C_d}
F(du,dv,dw)\right)^{\varphi(d)}.
$$

Keep the fraction together here. Both its numerator and denominator scale by $d$.

$$
F(du,dv,dw)=
\frac{d\operatorname{lcm}(u,v)}{d\gcd(u,w)}
=F(u,v,w).
$$

The inner product is exactly type 0 on a smaller box.

$$
\boxed{P_2(A,B,C)=\prod_{d=1}^M
P_0(A_d,B_d,C_d)^{\varphi(d)}}
$$

For example, with $(A,B,C)=(6,6,6)$, the divisors $4,5,6$ all give the box $(1,1,1)$. Their exponents add to $2+4+2=8$. In general, store $\Phi(x)=\sum_{d\le x}\varphi(d)\pmod{p-1}$ and call `solve1` once per distinct quotient triple.

```cpp
inline ll solve3(ll a,ll b,ll c){
    ll ans=1,up=min({a,b,c});
    for(ll l=1,r;l<=up;l=r+1){
        ll x=a/l,y=b/l,z=c/l;
        r=min({a/x,b/y,c/z});
        ll e=(sumphi[r]-sumphi[l-1]+mod-1)%(mod-1);
        ans=ans*qp(solve1(x,y,z),e)%mod;
    }
    return ans;
}
```

## Complexity · 为什么是 $n^{3/4}$？

Let $N$ be the preprocessing bound and $n=\max(A,B,C)$ for one query.

**Preprocessing.** A linear sieve computes $\mu$ and $\varphi$ in $O(N)$. Enumerating each $e$ and its multiples to build $f$ takes $\sum_{e\le N}\lfloor N/e\rfloor=O(N\log N)$ operations using precomputed inverses. Computing $i^i$ and $f(i)^{i^2}$ by binary exponentiation costs $O(N\log p)$ after exponent reduction. All prefix arrays take linear space.

**Types 0 and 1.** Each quotient $\lfloor X/d\rfloor$ has at most $O(\sqrt X)$ distinct values. There are at most $\sqrt X$ small indices and at most $\sqrt X$ distinct quotients for larger indices. A joint block ends whenever any one quotient changes, so the numbers of changes add. Each block uses $O(\log p)$ time for modular exponentiation.

**Type 2.** For a block starting at $l$, the largest argument passed to `solve1` is $\lfloor n/l\rfloor$. Including the outer power, this call costs $O(\sqrt{n/l}\log p)$. Split the block starts at $\sqrt n$.

1. **Small starts**, $l\le\sqrt n$. Summing over every integer in this range only increases the bound.

$$
\begin{aligned}
T_{\rm small}
&=O\left(\sqrt n\log p\sum_{l\le\sqrt n}l^{-1/2}\right)\\
&=O\left(\sqrt n\log p\cdot n^{1/4}\right)
=O(n^{3/4}\log p).
\end{aligned}
$$

Here $\sum_{l=1}^m l^{-1/2}\le 1+\int_1^m x^{-1/2}\,dx=2\sqrt m-1$.

2. **Large starts**, $l>\sqrt n$. All three quotients are at most $\sqrt n$. Each decreases at most $\sqrt n$ times, so there are $O(\sqrt n)$ joint blocks. Each inner call costs at most $O(n^{1/4}\log p)$.

$$
T_{\rm large}=O(\sqrt n\cdot n^{1/4}\log p)=O(n^{3/4}\log p).
$$

| Stage | Time |
| --- | --- |
| Preprocessing | $O(N\log N+N\log p)$ |
| Type 0 or type 1 per query | $O(\sqrt n\log p)$ |
| Type 2 per query | $O(n^{3/4}\log p)$ |
| All three types over $T$ queries, including preprocessing | $O(N\log N+N\log p+TN^{3/4}\log p)$ |

Total auxiliary space is $O(N)$.

## Implementation checks

- Set $\mu(1)=\varphi(1)=1$ and mark composites with `vis[i*pri[j]]=1`.
- Compute $S(x)$ as `1LL*x*(x+1)/2` before reducing modulo $p-1$. Since $p-1$ is even, $2$ has no inverse modulo $p-1$.
- Reduce each triangular sum modulo $p-1$ before multiplying two sums. Use 64-bit arithmetic for $d^2$ and modular products.
- When $C=1$, every triple has gcd $1$, so type 2 must equal type 0. For $(2,2,1)$, the four bases are $1,2,2,2$ and the three answers are $8,256,8$.
