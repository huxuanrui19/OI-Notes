---
aliases:
  - "[NOIP 2012 提高组] 国王游戏"
  - Luogu P1080
  - P1080
  - 国王游戏
tags:
  - greedy
  - sorting
  - exchange-argument
  - big-integer
  - noip
  - luogu
indexes:
  - "[[Greedy]]"
  - "[[C++ and Tools]]"
source: P1080
link: https://www.luogu.com.cn/problem/P1080
---

# P1080 [NOIP 2012 提高组] 国王游戏

> [!abstract] Method summary
> Keep the king first and sort the ministers by increasing $a_i b_i$. Scan this order while maintaining the product of all previous left-hand numbers. Divide that product by the current minister's right-hand number to obtain their reward, update the maximum, and then multiply by their left-hand number. An adjacent-exchange argument proves the ordering; arbitrary-precision arithmetic handles the prefix products.

## Problem summary

The king has numbers $(a_0,b_0)$, and each minister has numbers $(a_i,b_i)$. The king always stands first. A minister receives the product of all preceding people's left-hand numbers divided by their own right-hand number, rounded down.

Reorder the ministers to minimize the largest reward. The constraints are $1\le n\le1000$ and $1\le a_i,b_i<10000$, including the king's numbers. See the [Luogu problem statement](https://www.luogu.com.cn/problem/P1080).

For a permutation $p_1,p_2,\ldots,p_n$, the objective is

$$
\min_{p}\max_{1\le k\le n}
\left\lfloor\frac{a_0\prod_{j<k}a_{p_j}}{b_{p_k}}\right\rfloor.
$$

The king's right-hand number $b_0$ is read but never used: the king receives no reward, and only left-hand numbers enter later prefix products.

## Derive the sorting rule by exchanging adjacent ministers

Let $P$ be the product before two adjacent ministers $i$ and $j$.

If $i$ comes before $j$, their maximum reward is

$$
M_{ij}=\max\left(
\left\lfloor\frac{P}{b_i}\right\rfloor,
\left\lfloor\frac{Pa_i}{b_j}\right\rfloor
\right).
$$

If $j$ comes before $i$, it becomes

$$
M_{ji}=\max\left(
\left\lfloor\frac{P}{b_j}\right\rfloor,
\left\lfloor\frac{Pa_j}{b_i}\right\rfloor
\right).
$$

Assume

$$
a_i b_i\le a_j b_j.
$$

Since the denominators are positive,

$$
\frac{Pa_i}{b_j}\le\frac{Pa_j}{b_i}.
$$

Also, $a_j\ge1$, so

$$
\frac{P}{b_i}\le\frac{Pa_j}{b_i}.
$$

Taking floors preserves both inequalities. Thus **both rewards in order $ij$ are at most the second reward in order $ji$**, giving

$$
\boxed{M_{ij}\le
\left\lfloor\frac{Pa_j}{b_i}\right\rfloor
\le M_{ji}.}
$$

Therefore putting the smaller product $a_i b_i$ first never makes the pair's maximum worse.

### Why the local exchange proves the global result

Swapping adjacent ministers affects only these two rewards:

- Earlier ministers have the same predecessors.
- Later ministers still have both $a_i$ and $a_j$ in their prefix product, and multiplication is commutative.

If an ordering contains an adjacent inversion in $a_i b_i$, exchange it. The pair maximum does not increase, and all other rewards stay unchanged, so the overall maximum does not increase. Repeating this process sorts any ordering, including an optimal one, into nondecreasing product order without worsening it. Hence that sorted order is optimal.

When the products are equal, the inequality applies in both directions, so either order is valid. Your tie-break by smaller `a` is therefore safe but unnecessary for correctness.

```cpp
bool operator <(const node &x)const{
    if(a*b!=x.a*x.b) return (a*b)<(x.a*x.b);
    else return a<x.a;
}
```

> [!important] The key is the product, not a ratio
> The cross-multiplied inequality comes from comparing $Pa_i/b_j$ and $Pa_j/b_i$. It gives $a_i b_i\le a_j b_j$. Sorting only by one hand, or by $a_i/b_i$, is not justified by this exchange argument.

## Scan the sorted ministers

Maintain the following invariant just before processing minister $i$:

- `ans` is the product of all preceding left-hand numbers, including the king's.
- `cnt` is the maximum reward among ministers already processed.

Although its name is `ans`, your variable `ans` stores the **prefix product**; `cnt` stores the actual answer.

Initialize the product to $a_0$ and the maximum to 0. Then perform

```cpp
cnt=get_max(cnt,ans/arr[i].b);
ans=ans*arr[i].a;
```

The division must happen before multiplication: a minister's own left-hand number does not contribute to their reward.

For example, with king's left-hand number 1 and ministers $(2,3),(7,4),(4,6)$, sorting gives products $6,24,28$:

| Minister | Prefix product before them | Reward | Product after them |
| --- | --- | --- | --- |
| $(2,3)$ | 1 | $\lfloor1/3\rfloor=0$ | 2 |
| $(4,6)$ | 2 | $\lfloor2/6\rfloor=0$ | 8 |
| $(7,4)$ | 8 | $\lfloor8/4\rfloor=2$ | 56 |

The maximum is 2. In general rewards need not be nondecreasing, so we must preserve the maximum instead of taking only the last reward.

## Why large integers are necessary

Even though every input is below 10000, a prefix product may contain around 4000 decimal digits. Ordinary `long long` cannot store it.

Only three large-integer operations are needed:

1. Multiply a large integer by a small positive integer.
2. Divide a large integer by a small positive integer, rounding down.
3. Compare two nonnegative large integers.

Your `Bint` stores decimal digits in reverse order: `a[1]` is the units digit, and `a[len]` is the most significant digit. For example, 123 is stored as $(3,2,1)$. Zero is represented by `len == 0`.

### Multiplication by a small integer

Process digits from least significant to most significant. If the carry is $r$, calculate

$$
t=a_i x+r,\qquad
\text{new digit}=t\bmod10,\qquad
\text{new carry}=\lfloor t/10\rfloor.
$$

Append any remaining carry digits. This is ordinary decimal multiplication.

### Division by a small integer

Long division runs from the most significant digit down. With current remainder $r$, calculate

$$
t=10r+a_i,\qquad
\text{quotient digit}=\lfloor t/x\rfloor,\qquad
\text{new remainder}=t\bmod x.
$$

Because the old remainder is below $x$, each quotient digit is between 0 and 9. Your code initially writes quotient digits in most-significant-first order, then reverses them to match the `Bint` representation. Remove leading zero digits afterward, allowing the result to have length 0.

### Comparison

For normalized nonnegative integers, compare lengths first. If lengths match, compare **every digit from most significant to least significant**, stopping at the first difference. Equal leading digits alone do not imply equal values.

## Bugs in the supplied implementation

The greedy ordering and the scan order are correct. Two issues in the large-integer helpers need fixing.

### 1. Comparing only the leading digit

The original `get_max` uses only `x.a[x.len]` and `y.a[y.len]` when the lengths match. It can therefore replace a larger maximum with a smaller value that has the same leading digit.

Counterexample:

```text
2
39 1
1 2
1 3
```

The sorted rewards are $\lfloor39/2\rfloor=19$ and $\lfloor39/3\rfloor=13$. The answer is **19**, but the original program outputs **13**: the two values have equal length and equal leading digit 1, so it returns the newer value.

Correct comparison:

```cpp
inline Bint get_max(const Bint &x,const Bint &y){
    if(x.len!=y.len) return x.len<y.len ? y : x;
    for(int i=x.len;i>=1;i--){
        if(x.a[i]!=y.a[i]) return x.a[i]<y.a[i] ? y : x;
    }
    return x;
}
```

This also handles two zeros: both lengths are 0, the loop is skipped, and zero is returned.

### 2. Removing leading zeros without a lower bound

The original division ends with

```cpp
while(b.a[l]==0) l--;
```

If the quotient is zero, all its digits are zero. The loop reaches `l == 0`, then continues to negative indices, causing an out-of-bounds read and undefined behavior.

Minimal counterexample:

```text
1
1 1
1 2
```

The correct answer is 0. Tracing the original loop shows that it attempts to read index $-1$ after passing index 0. Whether an ordinary run happens to print 0 does not make the access valid.

Stop at the representation's zero length:

```cpp
while(l>0 && b.a[l]==0) l--;
```

## Complexity and capacity

Let $D$ be the maximum number of decimal digits and $C$ the allocated digit-array capacity. Sorting costs $O(n\log n)$. Multiplication, division, and comparison each scan at most $D$ digits.

With storage proportional to the digits used, the arithmetic costs $O(nD)$ overall. In this implementation, each `init()` clears the entire fixed array, so a precise bound is

$$
\text{Time: }O(n\log n+nC),\qquad
\text{Space: }O(n+C).
$$

Here $C=8(1000+10)=8080$. Even after the final multiplication, the product has at most $1001$ input factors and is less than $10000^{1001}=10^{4004}$, so at most 4004 digits are required. The allocated capacity is sufficient.

Small multipliers and divisors are at most 9999, keeping carry and remainder calculations well within `long long`. The sorting key is also small: $a_i b_i\le9999^2$.

## Corrected implementation

This keeps the supplied algorithm and representation, fixing the two helper functions above. The original `P1080.cpp` is preserved; a separate `P1080.corrected.cpp` contains this version.

> [!example]- Corrected code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e3+10;
> ll n,aa,bb;
> struct node{
>     ll a,b;
>     bool operator <(const node &x)const{
>         if(a*b!=x.a*x.b) return (a*b)<(x.a*x.b);
>         else return a<x.a;
>     }
> }arr[N];
> struct Bint{
>     int len,a[N<<3];
>     void init(){
>         memset(a,0,sizeof(a));
>         len=0;
>     }
>     Bint operator *(const ll x)const{
>         ll cnt=0;Bint b;b.init();
>         for(int i=1;i<=len;i++){
>             b.a[i]=(a[i]*x+cnt)%10;
>             cnt=(a[i]*x+cnt)/10;
>         }
>         ll l=len;
>         while(cnt!=0){
>             b.a[++l]=cnt%10;
>             cnt/=10;
>         }
>         b.len=l;
>         return b;
>     }
>     Bint operator /(const ll x)const{
>         ll cnt=0;Bint b;b.init();
>         ll l=0;
>         for(int i=len;i>=1;i--){
>             cnt=cnt*10+a[i];
>             b.a[++l]=cnt/x;
>             cnt%=x;
>         }
>         reverse(b.a+1,b.a+l+1);
>         while(l>0 && b.a[l]==0) l--;
>         b.len=l;
>         return b;
>     }
> };
> inline Bint get_max(const Bint &x,const Bint &y){
>     if(x.len!=y.len) return x.len<y.len ? y : x;
>     for(int i=x.len;i>=1;i--){
>         if(x.a[i]!=y.a[i]) return x.a[i]<y.a[i] ? y : x;
>     }
>     return x;
> }
> int main(){
>     //freopen(".in","r",stdin);
>     //freopen(".out","w",stdout);
>     ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
>     cin>>n>>aa>>bb;
>     for(int i=1;i<=n;i++) cin>>arr[i].a>>arr[i].b;
>     sort(arr+1,arr+n+1);
>     Bint ans;ans.init();
>     while(aa){
>         ans.a[++ans.len]=aa%10;
>         aa/=10;
>     }
>     Bint cnt;cnt.init();
>     for(int i=1;i<=n;i++){
>         cnt=get_max(cnt,ans/arr[i].b);
>         ans=ans*arr[i].a;
>     }
>     if(cnt.len==0) cout<<"0";
>     else for(int i=cnt.len;i>=1;i--) cout<<cnt.a[i];
>     return 0;
> }
> ```

## Validation

The corrected source compiled with warnings enabled. It passed seven targeted cases, including both counterexamples, equal sorting keys, all-zero rewards, and 1000 ministers producing a result with thousands of digits.

It additionally passed 60 small random cases checked against every permutation of the ministers and 80 larger random cases checked against Python arbitrary-precision arithmetic. These are local checks, not an online-judge acceptance result. A sanitizer run timed out in the local environment, so no sanitizer result is claimed.

## Related

- [[Greedy#1. Exchange argument]] — compare two adjacent decisions, then remove inversions without worsening the objective.
- [[C++ and Tools]] — integer limits, digit-array arithmetic, comparisons, and zero-value boundary checks.
- [[luogu P1090 and P6033]] — another greedy solution proved by exchange, using a merge-tree argument instead of adjacent ordering.
