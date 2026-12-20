---
aliases:
  - ABC352D
  - ABC352 D
  - Permutation Subsequence
tags:
  - data-structure
  - monotonic-deque
  - sliding-window
  - inverse-permutation
  - atcoder
indexes:
  - "[[Data Structures]]"
  - "[[General Techniques]]"
source: ABC352 D
link: https://atcoder.jp/contests/abc352/tasks/abc352_d
---

# ABC352 D — Permutation Subsequence

> [!abstract] Method summary
> Invert the permutation: let `a[v]` be the position of value $v$ in $P$. Every eligible set of $K$ values is a consecutive window in `a`. Its cost is the maximum position minus the minimum position in that window. Two monotonic deques find all window maxima and minima in $O(N)$ time.

## Problem summary

Given a permutation $P$ of $1,2,\ldots,N$, choose $K$ indices in increasing order. Their values must be some set of $K$ consecutive integers, in any order. Minimize the difference between the last and first chosen indices.

The constraints are $1\le K\le N\le2\times10^5$. See the [AtCoder statement](https://atcoder.jp/contests/abc352/tasks/abc352_d).

## Invert the permutation

Because $P$ is a permutation, every value occurs exactly once. Define

$$
\operatorname{pos}[v]=\text{the index where }P_i=v.
$$

Your code builds exactly this inverse:

```cpp
for(int i=1;i<=n;i++) a[p[i]]=i;
```

Any valid subsequence selects the values

$$
s,s+1,\ldots,s+K-1
$$

for some $1\le s\le N-K+1$. Their indices in the original permutation are

$$
\operatorname{pos}[s],\operatorname{pos}[s+1],\ldots,
\operatorname{pos}[s+K-1].
$$

Once these values are fixed, the selected indices are fixed too; sort them to form the required increasing index sequence. Its first and last indices are the minimum and maximum of those positions. Thus the objective is

$$
\boxed{
\min_{1\le s\le N-K+1}
\left(
\max_{s\le v<s+K}\operatorname{pos}[v]
-\min_{s\le v<s+K}\operatorname{pos}[v]
\right).
}
$$

The problem has become a sliding-window minimum-and-maximum problem on the inverse permutation.

> [!important] The window moves through **values**
> The selected indices need not be consecutive in $P$. The $K$ values are consecutive, so the window is on `a[1..N]`, where `a[v]` is an original position.

## Example

Let

$$
P=[1,4,2,5,3,6],\qquad K=3.
$$

The inverse-position array is

$$
a=[1,3,5,2,4,6].
$$

| Value window | Positions in $P$ | Position span |
| --- | --- | --- |
| $1,2,3$ | $1,3,5$ | $5-1=4$ |
| $2,3,4$ | $3,5,2$ | $5-2=3$ |
| $3,4,5$ | $5,2,4$ | $5-2=3$ |
| $4,5,6$ | $2,4,6$ | $6-2=4$ |

The answer is 3. For the value set $\{2,3,4\}$, the selected original indices are $2,3,5$ after sorting, so their span is $5-2$.

## Sliding minimum with a monotonic deque

Scan `a` from left to right, with `i` as the right endpoint. For a complete window, the active value indices are $[i-K+1,i]$.

The deque `q` stores **indices into `a`**, in increasing index order. Their `a` values are increasing from front to back. On each step:

1. Pop expired indices from the front.
2. Pop indices from the back whose `a` value exceeds `a[i]`.
3. Push `i` at the back.

```cpp
while(!q.empty()&&(i-q.front()+1)>k) q.pop_front();
while(!q.empty()&&a[q.back()]>a[i]) q.pop_back();
q.push_back(i);
minn[i]=a[q.front()];
```

The expiry test is equivalent to `q.front() < i-K+1`. A removed back element has a larger original position than `a[i]` and is older than `i`; in every future window containing both, `i` is at least as good for the minimum and survives at least as long. Thus that element can never again be the minimum.

After the updates, the deque front has the smallest `a` value in the active window, so `minn[i]` is correct.

## Sliding maximum and the final answer

Clear the deque and repeat the scan, this time popping back elements with `a[q.back()] < a[i]`. The remaining `a` values decrease from front to back, so the front is the maximum:

```cpp
while(!q.empty()&&(i-q.front()+1)>k) q.pop_front();
while(!q.empty()&&a[q.back()]<a[i]) q.pop_back();
q.push_back(i);
maxn[i]=a[q.front()];
```

For each complete window, where $i\ge K$, the candidate answer is

$$
\operatorname{maxn}[i]-\operatorname{minn}[i].
$$

Take the minimum of these candidates. Values stored for $i<K$ represent incomplete prefixes and are simply ignored.

The strict comparisons in your code are fine because `a` is an inverse permutation: all its values are distinct. For $K=1$, every span is 0; for $K=N$, the only span is $N-1$.

## Correctness proof

Every good index sequence has one set of $K$ consecutive values, $s..s+K-1$. Since $P$ is a permutation, it selects exactly the positions $a[s..s+K-1]$. Their largest minus smallest position equals the sequence's last minus first index. Conversely, every such value window defines a valid index sequence by sorting its positions. Therefore checking all value windows covers exactly all possibilities.

In the first deque pass, expired indices are removed and any older index dominated by a newer, smaller `a` value is discarded. Among the remaining active indices, the front has the smallest `a` value. The analogous invariant in the second pass gives the largest `a` value. Hence `minn[i]` and `maxn[i]` are correct for every complete window.

The final loop takes the minimum of the exact spans of all complete value windows, which is the required answer.

## Complexity

Each index enters each deque once and leaves it at most once. Building the inverse permutation and scanning the candidates are also linear:

$$
\boxed{\text{Time: }O(N),\qquad\text{Space: }O(N).}
$$

The answer is at most $N-1$, so `int` suffices.

## My implementation

> [!example]- Original code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=2e5+10;
> int p[N],a[N],maxn[N],minn[N];
> int main(){
>     //freopen(".in","r",stdin);
>     //freopen(".out","w",stdout);
>     ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
>     int n,k;cin>>n>>k;
>     for(int i=1;i<=n;i++) cin>>p[i];
>     for(int i=1;i<=n;i++) a[p[i]]=i;
>     deque<int> q;int ans=1e9;
>     for(int i=1;i<=n;i++){
>         while(!q.empty()&&(i-q.front()+1)>k) q.pop_front();
>         while(!q.empty()&&a[q.back()]>a[i]) q.pop_back();
>         q.push_back(i);
>         minn[i]=a[q.front()];
>     }
>     q.clear();
>     for(int i=1;i<=n;i++){
>         while(!q.empty()&&(i-q.front()+1)>k) q.pop_front();
>         while(!q.empty()&&a[q.back()]<a[i]) q.pop_back();
>         q.push_back(i);
>         maxn[i]=a[q.front()];
>     }
>     for(int i=k;i<=n;i++) ans=min(maxn[i]-minn[i],ans);
>     cout<<ans;
>     return 0;
> }
> ```

## Validation

The original code passed all three AtCoder samples, four targeted boundary examples, and 160 random cases checked by directly enumerating every value block. It also passed a random permutation with $N=200000$ against an independent heap-based sliding-extrema implementation. These are local checks, not an online-judge acceptance result.

## Related

- [[Data Structures]] — the monotonic deque pattern for sliding-window extrema.
- [[General Techniques]] — invert a permutation to turn a condition on selected values into a contiguous window.
- [[CF547B Mike and Feet]] — another all-window problem, but with answers for every window length rather than extrema for one fixed length.
