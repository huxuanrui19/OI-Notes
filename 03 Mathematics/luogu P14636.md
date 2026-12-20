---
aliases:
  - "[NOIP 2025] Clearance Sale"
  - "[NOIP 2025] 清仓甩卖"
  - Luogu P14636
  - P14636
tags:
  - math
  - combinatorics
  - counting
  - vandermonde-identity
  - two-pointers
  - noip
  - luogu
indexes:
  - "[[Mathematics]]"
source: P14636
link: https://www.luogu.com.cn/problem/P14636
---

# P14636 [NOIP 2025] 清仓甩卖

> [!abstract] Problem summary
> Every candy $i$ has original value $a_i$ and is independently assigned a sale price $w_i\in\{1,2\}$. A buyer processes the candies by decreasing value-to-price ratio $a_i/w_i$ and buys each affordable candy. Count the pricing schemes for which this greedy process obtains the maximum possible total original value.

## Count the complement

There are $2^n$ pricing schemes in total. Counting the schemes on which the greedy strategy succeeds directly is difficult, so count the schemes on which it fails and subtract:
$$
\text{answer}=2^n-\text{bad}.
$$

Sort the original values so that
$$
a_1\le a_2\le\cdots\le a_n.
$$

Because every price is either $1$ or $2$, the greedy strategy can fail only when it has exactly one yuan left and skips a 2-yuan candy that should have replaced the surrounding 1-yuan choices.

## Canonical bad pair

Enumerate two positions $i<j$:

- candy $i$ is priced at $1$ and is the last 1-yuan candy bought before only one yuan remains;
- candy $j$ is priced at $2$ and is the first important candy skipped because it is unaffordable.

Candy $i$ must appear before candy $j$ in ratio order. Since a ratio tie is resolved in favor of the larger original value, the condition is strict:
$$
a_i>\frac{a_j}{2}
\iff
2a_i>a_j.
$$

Replacing candy $i$ by candy $j$ must also strictly improve the obtained value, so $a_i<a_j$. Therefore a pair can contribute only when
$$
a_i<a_j<2a_i.
$$

These are exactly the two checks in the inner loop:

```cpp
if(a[i]==a[j]) continue;
if(2*a[i]<=a[j]) break;
```

The second condition is monotone in $j$, so after it fails, every later $j$ also fails.

## Choices after the skipped candy

After skipping candy $j$, the buyer may spend the last yuan on a lower-valued 1-yuan candy $p<i$. The greedy result is worse than buying candy $j$ precisely when
$$
a_i+a_p<a_j,
$$
or equivalently
$$
a_p<a_j-a_i.
$$

Let
$$
k=\#\{p:a_p<a_j-a_i\}.
$$

Each of these $k$ candies may independently be priced at $1$ or $2$. If at least one is priced at $1$, the first such candy in ratio order is the candy bought with the final yuan. If none is priced at $1$, the final yuan is unused, which is also a bad scheme because $a_j>a_i$. Hence this part contributes
$$
2^k.
$$

For fixed $i$, the threshold $a_j-a_i$ increases with $j$. A monotone pointer therefore maintains $k$ over the whole inner loop.

## Spending exactly $m-1$ yuan

Immediately before candy $j$ is considered, exactly $m-1$ yuan must have been spent. Candy $i$ accounts for one yuan, so all other previously bought candies must cost exactly
$$
m-2.
$$

Split the relevant positions into two groups:

- there are $j-i-1$ positions strictly between $i$ and $j$;
- there are $n-j$ positions after $j$ in sorted value order.

Let $r$ middle positions be assigned price $1$. Every position after $j$ is processed before candy $j$ regardless of whether its price is $1$ or $2$; if $s$ of them are assigned price $2$, their total cost is $(n-j)+s$. Thus
$$
r+(n-j)+s=m-2.
$$

The number of assignments is
$$
\sum_r
\binom{j-i-1}{r}
\binom{n-j}{m-2-(n-j)-r}.
$$

By Vandermonde's identity, this becomes
$$
\binom{n-i-1}{m-2-(n-j)}.
$$

The combination function returns $0$ automatically when the lower index is outside its valid range.

Therefore the number of bad schemes belonging to the pair $(i,j)$ is
$$
2^k
\binom{n-i-1}{m-2-(n-j)}.
$$

Every bad pricing scheme has a unique last purchased 1-yuan candy $i$ and first skipped 2-yuan candy $j$, so these contributions do not overlap.

## Algorithm

1. Precompute factorials, inverse factorials, and powers of two modulo $998244353$.
2. Sort $a$.
3. Enumerate $i$, then enumerate $j>i$ while $a_j<2a_i$.
4. Maintain the number $k$ of values satisfying $a_p<a_j-a_i$ with a monotone pointer.
5. Add
   $$
   2^k\binom{n-i-1}{m-2-(n-j)}
   $$
   to the number of bad schemes.
6. Output $2^n-\text{bad}$ modulo $998244353$.

## Correctness proof

> [!note] Lemma 1 — Form of a failure
> If the greedy strategy is not optimal, there is a unique pair $(i,j)$ such that candy $i$ is the last purchased 1-yuan candy before the budget becomes one and candy $j$ is the first skipped 2-yuan candy whose purchase would improve the answer.

With prices restricted to $1$ and $2$, greedy can differ from an optimal selection only after a 2-yuan candy becomes unaffordable with one yuan remaining. The last 1-yuan purchase causing this state and the first relevant skipped 2-yuan candy are uniquely determined by the processing order.

> [!note] Lemma 2 — Valid pair inequalities
> A canonical pair $(i,j)$ can cause a failure only if $a_i<a_j<2a_i$.

Candy $i$ is processed before candy $j$ exactly when $a_i>a_j/2$; equality is insufficient because the tie-breaking rule processes the larger-valued candy $j$ first. Replacing $i$ by $j$ improves the value only if $a_j>a_i$.

> [!note] Lemma 3 — Contribution of a fixed pair
> For a fixed valid pair $(i,j)$, the number of bad pricing schemes is
> $$2^k\binom{n-i-1}{m-2-(n-j)},$$
> where $k=\#\{p:a_p<a_j-a_i\}$.

The $k$ low-valued candies may be priced independently, giving $2^k$ possibilities for the suffix after candy $j$ is skipped. For the candies processed before $j$, the budget condition requires total cost $m-2$ besides candy $i$. Splitting the free choices around $j$ and applying Vandermonde's identity gives the stated binomial coefficient.

> [!note] Theorem
> The algorithm outputs the number of pricing schemes on which the greedy buying strategy is optimal.

By Lemma 1, every bad scheme belongs to one unique pair. Lemma 2 shows that the loops enumerate exactly the pairs capable of causing a failure, and Lemma 3 counts every scheme belonging to each pair. Thus `ans` after the loops is the total number of bad schemes. Subtracting it from all $2^n$ schemes gives exactly the number of successful schemes.

## Complexity

For each $i$, both $j$ and the pointer $k$ move only forward.

```text
Time:  O(n^2) per test case
Space: O(n)
```

## Code

> [!success]- Accepted code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=5e3+10;
> const ll mod=998244353;
> ll n,m,a[N];
> inline ll qp(ll n,ll k){
>     ll sum=1;
>     while(k){
>         if(k&1) sum=sum*n%mod;
>         n=n*n%mod;
>         k>>=1;
>     }
>     return sum;
> }
> #define M ((N)<<1)
> ll fac[M],inv[M],pow2[M];
> void init(){
>     pow2[0]=1;
>     for(int i=1;i<M;i++) pow2[i]=pow2[i-1]*2%mod;
>     fac[0]=1;
>     for(int i=1;i<M;i++) fac[i]=fac[i-1]*i%mod;
>     inv[M-1]=qp(fac[M-1],mod-2);
>     for(int i=M-2;i>=0;i--) inv[i]=inv[i+1]*(i+1)%mod;
> }
> inline ll C(ll n,ll m){
>     if(n<m||m<0||n<0) return 0;
>     return fac[n]*inv[m]%mod*inv[n-m]%mod;
> }
> int main(){
>     //freopen(".in","r",stdin);
>     //freopen(".out","w",stdout);
>     ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
>     int c,t;cin>>c>>t;
>     init();
>     while(t--){
>         cin>>n>>m;
>         for(int i=1;i<=n;i++) cin>>a[i];
>         sort(a+1,a+n+1);
>         ll ans=0;
>         for(int i=1;i<=n;i++){
>             for(int j=i+1,k=0;j<=n;j++){
>                 if(a[i]==a[j]) continue;
>                 if(2*a[i]<=a[j]) break;
>                 while(a[i]+a[k+1]<a[j]&&k<n) k++;
>                 ans=(ans+pow2[k]*C(n-i-1,m-2-(n-j))%mod)%mod;
>             }
>         }
>         ans=qp(2,n)-ans;ans=(ans%mod+mod)%mod;
>         cout<<ans<<"\n";
>     }
>     return 0;
> }
> ```

## Implementation notes

- `c` is the test-point identifier and is not needed by the algorithm.
- The strict inequalities match the problem's tie-breaking rules.
- `C` returning zero for invalid arguments removes the need for budget edge-case branches.
- Factorials are precomputed up to about $2N$, which safely covers every binomial coefficient used here.

## Related

- [[Mathematics#Combinatorics]] — modular combinations and counting identities.
- [[luogu P14635]] — the preceding NOIP 2025 candy-store problem.
