---
aliases:
  - "[NOIP2021] Variance"
  - "[NOIP2021] 方差"
  - Luogu P7962
  - P7962
tags:
  - dynamic-programming
  - greedy
  - math
  - variance
  - difference-array
  - knapsack
  - noip
  - luogu
indexes:
  - "[[Dynamic Programming]]"
  - "[[Mathematics]]"
  - "[[Greedy]]"
source: P7962
link: https://www.luogu.com.cn/problem/P7962
---

# P7962 [NOIP2021] 方差

> [!abstract] Method summary
> One operation swaps two adjacent differences, so every permutation of the difference multiset is reachable. A mathematical adjacent-exchange proof shows that some optimal difference order is first nonincreasing and then nondecreasing. Sort the differences and use DP to decide whether each difference is inserted at the left or right end of this single-valley order.

This is the first standalone DP problem note in the vault. It combines three ideas:

- **Mathematics:** rewrite variance and prove the single-valley structure;
- **Greedy structure:** process differences from small to large and place each at one end;
- **Dynamic programming:** remember the current sum because greedy alone cannot choose the correct end.

## Problem summary

Given a nondecreasing positive integer sequence
$$
a_1\le a_2\le\cdots\le a_n,
$$
one operation chooses $1<i<n$ and replaces
$$
a_i\gets a_{i-1}+a_{i+1}-a_i.
$$

After any number of operations, minimize the variance multiplied by $n^2$.

For all data:

$$
n\le10^4,
\qquad
1\le a_i\le600.
$$

## Mathematical reduction of the objective

Let
$$
S=\sum_{i=1}^{n}a_i,
\qquad
\bar a=\frac Sn.
$$

The variance is
$$
D=\frac1n\sum_{i=1}^{n}(a_i-\bar a)^2.
$$

The problem asks for $n^2D$. Expand it:
$$
\begin{aligned}
n^2D
&=n\sum_{i=1}^{n}(a_i-\bar a)^2\\
&=n\sum_{i=1}^{n}a_i^2
-2n\bar a\sum_{i=1}^{n}a_i
+n^2\bar a^2\\
&=n\sum_{i=1}^{n}a_i^2-2S^2+S^2\\
&=n\sum_{i=1}^{n}a_i^2-S^2.
\end{aligned}
$$

Therefore the value to minimize is
$$
F(a)=n \sum_{i=1}^{n} a_i^2-\left( \sum_{i=1}^{n}a_i \right)^2.
$$

There is no floating-point calculation; `long long` is sufficient.

### Pairwise-distance identity

The same expression has another useful form:
$$
\boxed{
n\sum_{i=1}^{n}a_i^2-\left(\sum_{i=1}^{n}a_i\right)^2
=\sum_{1\le i<j\le n}(a_i-a_j)^2
}
$$

To prove it, expand the right-hand side:
$$
\begin{aligned}
\sum_{i<j}(a_i-a_j)^2
&=\sum_{i<j}(a_i^2+a_j^2-2a_ia_j)\\
&=(n-1)\sum_i a_i^2-2\sum_{i<j}a_ia_j.
\end{aligned}
$$

Also,
$$
\left(\sum_i a_i\right)^2
=\sum_i a_i^2+2\sum_{i<j}a_ia_j.
$$

Subtracting gives the identity.

This interpretation says that minimizing variance is exactly minimizing the total squared distance between every pair of sequence values.

### Translation invariance

Adding the same constant $c$ to every element does not change any pairwise difference, so
$$
F(a_1+c,a_2+c,\ldots,a_n+c)=F(a_1,a_2,\ldots,a_n).
$$

Therefore we may subtract $a_1$ from every value and assume that the first value is zero. This is why the DP never stores the original $a_1$.

## Transform the operation into a difference swap

Define the differences
$$
d_i=a_{i+1}-a_i,
\qquad 1\le i<n.
$$

Because the original sequence is nondecreasing,
$$
d_i\ge0.
$$

An operation on $a_i$ affects only $d_{i-1}$ and $d_i$. After setting
$$
a_i'=a_{i-1}+a_{i+1}-a_i,
$$
we get
$$
\begin{aligned}
d_{i-1}'
&=a_i'-a_{i-1}\\
&=a_{i+1}-a_i\\
&=d_i,
\end{aligned}
$$

and
$$
\begin{aligned}
d_i'
&=a_{i+1}-a_i'\\
&=a_i-a_{i-1}\\
&=d_{i-1}.
\end{aligned}
$$

Thus one operation exactly performs
$$
(d_{i-1},d_i)\longrightarrow(d_i,d_{i-1}).
$$

Adjacent swaps generate arbitrary permutations, so the problem becomes:

> Permute the multiset of nonnegative differences to minimize the variance of its prefix sums.

The endpoints remain fixed because the total difference
$$
\sum_{i=1}^{n-1}d_i=a_n-a_1
$$
never changes.

## Full expansion in terms of the differences

The following two screenshots record the complete algebraic expansion. They show the same derivation with different crops, so together they preserve both ends of the long formulas.

> [!example]- Difference-form derivation — left and full-width crop
> ![[assets/P7962 variance derivation 1.png]]

> [!example]- Difference-form derivation — centered crop
> ![[assets/P7962 variance derivation 2.png]]

Starting from the normalized values
$$
x_i=a_{i+1}-a_1=\sum_{j=1}^{i}d_j,
\qquad 0\le i<n,
$$
the objective becomes
$$
\begin{aligned}
F
&=n\sum_{i=1}^{n-1}
\left(\sum_{j=1}^{i}d_j\right)^2
-\left(
\sum_{i=1}^{n-1}\sum_{j=1}^{i}d_j
\right)^2\\
&=n\sum_{j=1}^{n-1}\sum_{k=1}^{n-1}
d_jd_k\bigl(n-\max(j,k)\bigr)
-\sum_{j=1}^{n-1}\sum_{k=1}^{n-1}
d_jd_k(n-j)(n-k)\\
&=\sum_{j=1}^{n-1}\sum_{k=1}^{n-1}
d_jd_k\bigl(n\min(j,k)-jk\bigr).
\end{aligned}
$$

Separate the diagonal terms $j=k$ and combine the symmetric terms $j<k$ and $k<j$:
$$
\boxed{
F=
\sum_{i=1}^{n-1}d_i^2\,i(n-i)
+2\sum_{1\le j<k\le n-1}
d_jd_k\,j(n-k)
}.
$$

> [!warning] Correction to the screenshots
> Their final line writes the cross coefficient as $(n-j)k$. From the preceding coefficient
> $$
> n\min(j,k)-jk,
> $$
> when $j<k$ we have
> $$
> n\min(j,k)-jk=nj-jk=j(n-k).
> $$
> Therefore $j(n-k)$ is the correct coefficient. For example, when $n=3$, the cross term must be $2d_1d_2$, whereas $(n-j)k$ would incorrectly give $8d_1d_2$ after the outer factor of two.

This expanded formula makes the dependence on the order of the differences explicit. The DP below uses the simpler square-sum form for its transitions, while the exchange proof uses how the objective changes under a local adjacent swap.

## Mathematical proof of the single-valley structure

Let the normalized sequence be
$$
x_0=0,x_1,\ldots,x_{n-1},
$$
with gaps
$$
d_k=x_k-x_{k-1}\ge0.
$$

We prove that an optimal ordering of the gaps can be chosen in the form
$$
d_1\ge d_2\ge\cdots\ge d_t
\le d_{t+1}\le\cdots\le d_{n-1}.
$$

That is, the gap sequence is **single-valley**: nonincreasing, then nondecreasing.

### Effect of swapping two adjacent gaps

Consider swapping $d_k$ and $d_{k+1}$. Every prefix point except $x_k$ remains unchanged because both gaps still have the same total.

Before the swap,
$$
x_k=x_{k-1}+d_k.
$$

After the swap,
$$
x_k'=x_{k-1}+d_{k+1}.
$$

Using the pairwise-distance form of the objective, only pairs containing $x_k$ change:
$$
\begin{aligned}
\Delta_k
&=F(\text{after})-F(\text{before})\\
&=\sum_{r\ne k}
\left[(x_k'-x_r)^2-(x_k-x_r)^2\right]\\
&=(x_k'-x_k)
\left[(n-1)(x_k'+x_k)-2\sum_{r\ne k}x_r\right].
\end{aligned}
$$

Since
$$
x_k'-x_k=d_{k+1}-d_k
$$
and
$$
x_k'+x_k=x_{k-1}+x_{k+1},
$$
define
$$
B_k=(n-1)(x_{k-1}+x_{k+1})-2\sum_{r\ne k}x_r.
$$

Then
$$
\boxed{\Delta_k=(d_{k+1}-d_k)B_k}.
$$

### The swap coefficient is monotone

Let $S=\sum_r x_r$. From the definition,
$$
B_k=(n-1)(x_{k-1}+x_{k+1})-2(S-x_k).
$$

For consecutive positions,
$$
\begin{aligned}
B_{k+1}-B_k
&=(n-1)(d_k+d_{k+2})+2d_{k+1}\\
&\ge0,
\end{aligned}
$$
because every difference is nonnegative.

Therefore
$$
B_1\le B_2\le\cdots\le B_{n-2}.
$$

The coefficient can cross zero at most once.

### Conclude the valley shape

In an optimal arrangement, no adjacent swap may decrease the answer, so
$$
\Delta_k=(d_{k+1}-d_k)B_k\ge0.
$$

- While $B_k<0$, we must have $d_{k+1}\le d_k$: the gaps are nonincreasing.
- After $B_k>0$, we must have $d_{k+1}\ge d_k$: the gaps are nondecreasing.
- If $B_k=0$, that boundary may be assigned to either side of the valley. If several consecutive coefficients are zero, the formula for $B_{k+1}-B_k$ forces the intervening nonnegative gaps to be zero, so they do not obstruct the valley form.

Since $B_k$ is nondecreasing, an optimal gap order can be chosen as
$$
\text{nonincreasing}\quad\longrightarrow\quad\text{nondecreasing}.
$$

> [!important] What the greedy observation does—and does not—decide
> The proof tells us the shape of an optimal solution. It does not tell us whether a particular difference belongs on the left or right side of the valley. That remaining binary choice is exactly what the DP solves.

## From the valley structure to DP

Sort the differences:
$$
c_1\le c_2\le\cdots\le c_{n-1}.
$$

To construct any single-valley arrangement, process the differences from small to large. When considering $c_i$, place it at either:

- the left end of the current gap sequence; or
- the right end of the current gap sequence.

Because later differences are no smaller, repeated end insertions generate exactly the required decreasing-left/increasing-right shape.

Define
$$
s_i=\sum_{k=1}^{i}c_k.
$$

After processing $i-1$ differences, there are $i$ normalized sequence values. Let
$$
f_i[j]
$$
be the minimum sum of squares of these values when their sum is $j$.

The base state contains the single normalized value zero:
$$
f_0[0]=0.
$$

### Transition 1: insert $c_i$ on the right

All existing values remain unchanged. The newly appended value is the total length
$$
s_i.
$$

Therefore:
$$
\begin{aligned}
j'&=j+s_i,\\
f_i[j']&=\min\left(f_i[j'],f_{i-1}[j]+s_i^2\right).
\end{aligned}
$$

This is the code transition:

```cpp
dp[j + s] = min(dp[j + s], dp[j] + s * s);
```

### Transition 2: insert $c_i$ on the left

Prepend the new gap, then translate the new left endpoint back to zero. This adds $c_i$ to each of the $i$ existing values and adds one new zero.

The new sum is
$$
j'=j+i c_i.
$$

Call the $i$ existing values $y_1,\ldots,y_i$. Their sum is $j$. The new square sum is
$$
\begin{aligned}
\sum_{k=1}^{i}(y_k+c_i)^2
&=\sum_{k=1}^{i}y_k^2
+2c_i\sum_{k=1}^{i}y_k
+ic_i^2\\
&=f_{i-1}[j]+2jc_i+ic_i^2.
\end{aligned}
$$

Therefore:
$$
f_i[j+ic_i]
=\min\left(
f_i[j+ic_i],
f_{i-1}[j]+2jc_i+ic_i^2
\right).
$$

This is the code transition:

```cpp
dp[j + i * d[i]] = min(
    dp[j + i * d[i]],
    dp[j] + 2 * j * d[i] + i * d[i] * d[i]
);
```

### Recover the variance answer

After all differences are processed, the sequence has $n$ values. If their sum is $j$ and their minimum square sum is `dp[j]`, then
$$
F=n\cdot dp[j]-j^2.
$$

Take the minimum over all reachable sums:
$$
\boxed{
\text{answer}=\min_j\{n\cdot f_{n-1}[j]-j^2\}
}.
$$

## Why zero differences can be skipped

All differences are integers and
$$
\sum d_i=a_n-a_1.
$$

After sorting, all zero differences appear first. Inserting a zero on either side changes neither the sequence sum nor its square sum, so no DP transition is needed.

However, their positions still matter in the left-insertion coefficient $i$. The code skips their transitions but keeps the original sorted index `i`, correctly counting the zero gaps as already processed.

Let
$$
R=a_n-a_1\le599.
$$

Every positive integer difference is at least one, so the number $K$ of nonzero differences satisfies
$$
K\le R.
$$

The normalized values all lie in $[0,R]$, so their sum satisfies
$$
0\le j\le nR.
$$

Therefore:

```text
Time:  O(K · nR) ⊆ O(nR²)
Space: O(nR)
```

Here $R\le599$. The code additionally scans only through the largest state index reached so far, stored in `mx`.

## Why the one-array transition is safe

Normally this DP would use two layers. The implementation uses one array and scans `j` from high to low.

For every positive difference, both target sums are strictly greater than the source `j`:
$$
j+s_i>j,
\qquad
j+ic_i>j.
$$

Because the loop moves downward, every target index has already been passed and cannot be processed again in the same layer. After producing both transitions, the old state is erased:

```cpp
dp[j] = inf;
```

This is the same direction principle used in one-dimensional 0/1-knapsack optimization.

## Correctness proof

> [!note] Lemma 1 — Reachable sequences are exactly difference permutations
> One operation swaps two adjacent differences and changes no other difference. Adjacent swaps generate every permutation, so every reachable sequence corresponds to a permutation of the original difference multiset and every such permutation is reachable.

> [!note] Lemma 2 — Some optimal difference order is single-valley
> For adjacent gaps, the swap change is $\Delta_k=(d_{k+1}-d_k)B_k$, and $B_k$ is nondecreasing with $k$. Local optimality therefore forces gaps to be nonincreasing while $B_k<0$ and nondecreasing after $B_k>0$. Zero-coefficient swaps preserve the answer and can be arranged consistently. Hence some optimum is single-valley.

> [!note] Lemma 3 — End insertion enumerates every required candidate
> Sort the differences from small to large. In any single-valley order, the current largest remaining difference must occupy one of the two ends. Equivalently, constructing from small to large places every new difference at the left or right end. Thus the DP considers every single-valley permutation, including an optimum from Lemma 2.

> [!note] Lemma 4 — The DP value is correct
> For every processed prefix and sum $j$, `dp[j]` is the minimum square sum among all end-insertion choices producing that sum. The right transition appends the new endpoint $s_i$. The left transition shifts all $i$ existing values by $c_i$, adding $2jc_i+ic_i^2$ to the square sum. These are the only two possible end insertions, so induction proves the state definition.

> [!note] Theorem
> The algorithm outputs the minimum possible value of the variance multiplied by $n^2$.

By Lemma 1, it is sufficient to consider permutations of the differences. Lemmas 2 and 3 show that the DP examines at least one globally optimal permutation. Lemma 4 proves that it stores the minimum square sum for every possible final sum. Applying $n\sum x_i^2-(\sum x_i)^2$ to every reachable final state and taking the minimum therefore gives the global optimum.

## My implementation

The code returns `52` for the official first sample and was checked against exhaustive difference-permutation brute force on 400 small random cases.

> [!success]- P7962.cpp
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e4+10,A=6e2+10;
> const ll inf=1e18;
> ll n,a[N],d[N],dp[N*A];
> int main(){
> 	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
> 	cin>>n;
> 	for(int i=1;i<=n;i++) cin>>a[i];
> 	for(int i=2;i<=n;i++) d[i-1]=a[i]-a[i-1];
> 	sort(d+1,d+n);
> 	ll s=0,mx=0;
> 	fill(dp,dp+N*A,inf);dp[0]=0;
> 	for(ll i=1;i<=n-1;i++){
> 		if(d[i]==0) continue;
> 		s+=d[i];
> 		for(ll j=mx;j>=0;j--){
> 			if(dp[j]==inf) continue;
> 			dp[j+s]=min(dp[j+s],dp[j]+s*s);
> 			dp[j+i*d[i]]=min(dp[j+i*d[i]],dp[j]+2*j*d[i]+i*d[i]*d[i]);
> 			mx=max(mx,max(j+s,j+i*d[i]));
> 			dp[j]=inf;
> 		}
> 	}
> 	ll ans=inf;
> 	for(ll i=0;i<=mx;i++){
> 		if(dp[i]>=inf) continue;
> 		ans=min(ans,n*dp[i]-i*i);
> 	}
> 	cout<<ans;
> 	return 0;
> }
> ```

## Variable map

| Code variable | Meaning |
| --- | --- |
| `d[i]` | the $i$-th sorted difference $c_i$ |
| `s` | prefix sum $s_i$ of processed differences |
| `dp[j]` | minimum current square sum with current value sum $j$ |
| `i` | number of gaps processed after including `d[i]`; also the number of existing values before insertion |
| `mx` | largest DP sum index reached so far |
| `n * dp[i] - i * i` | final $n^2$-times-variance formula |

## Common mistakes

1. **Assuming the original sum is invariant.** The endpoints and difference multiset are invariant, but the sum of sequence values changes when the differences are reordered.
2. **Doing greedy only.** The valley shape is greedy structure, but choosing left versus right still requires DP.
3. **Sorting the final differences monotonically.** The optimal order is generally V-shaped, not simply increasing or decreasing.
4. **Forgetting translation invariance.** Keeping $a_1$ in the DP unnecessarily enlarges and complicates the state.
5. **Using `int`.** The final expression and DP square sums require `long long`.
6. **Using forward in-place iteration.** New states would be reused in the same layer; scan sums downward.
7. **Removing zero differences without preserving `i`.** Zeros add no value, but they still increase the number of current sequence elements used in the left-insertion formula.
8. **Allocating only `600` DP states.** The state is the sum of up to $n$ normalized values, so its range is $O(nR)$, not $O(R)$.

## Related

- [[Dynamic Programming]] — state design and rolling-array principles.
- [[Mathematics]] — variance identity and adjacent-exchange proof.
- [[Greedy]] — structural greedy observations that reduce the DP search space.
- [[luogu P14961]] — another problem where an operation becomes an adjacent swap of a difference array.
- [Luogu P7962 problem](https://www.luogu.com.cn/problem/P7962)
