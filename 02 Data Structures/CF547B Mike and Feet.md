---
aliases:
  - CF547B
  - Codeforces 547B
  - Mike and Feet
tags:
  - data-structure
  - monotonic-stack
  - nearest-smaller-element
  - all-window-lengths
  - codeforces
indexes:
  - "[[Data Structures]]"
  - "[[General Techniques]]"
source: CF547B
link: https://codeforces.com/problemset/problem/547/B
---

# CF547B — Mike and Feet

> [!abstract] Method summary
> For each height $a_i$, find the longest interval containing $i$ in which every value is at least $a_i$. A monotonic stack finds its nearest strictly smaller value on each side, giving the interval's length $L_i$. Record $a_i$ as a candidate for length $L_i$, then propagate the best candidates from longer lengths to shorter lengths. Total time is $O(n)$.

## Problem summary

For each length $k=1,2,\ldots,n$, consider every contiguous subarray of length $k$. Its strength is its minimum element. Output the largest strength among those subarrays:

$$
F(k)=\max_{1\le l\le n-k+1}\ \min_{l\le j<l+k}a_j.
$$

The constraints are $n\le2\times10^5$ and $1\le a_i\le10^9$. See the [Codeforces statement](https://codeforces.com/problemset/problem/547/B).

Trying every length and every window directly repeats a lot of work. The useful change of viewpoint is to ask how **many window lengths a particular value can serve as the minimum for**.

## Give each value its widest valid interval

For position $i$, let:

- `pre[i]` be the nearest index left of $i$ with value **strictly smaller** than $a_i$, or 0 if none;
- `nxt[i]` be the nearest index right of $i$ with value **strictly smaller** than $a_i$, or $n+1$ if none.

Every value in the interval

$$
[\operatorname{pre}[i]+1,\operatorname{nxt}[i]-1]
$$

is at least $a_i$, and the interval contains $i$. Its length is

$$
\boxed{L_i=\operatorname{nxt}[i]-\operatorname{pre}[i]-1.}
$$

This is the widest contiguous interval containing $i$ where $a_i$ can be a minimum. Moving one step beyond either end reaches a strictly smaller value, if that side exists.

For **every** $k\le L_i$, choose a length-$k$ subinterval inside this maximal interval that contains $i$. Such an interval exists because $L_i\ge k$. All its values are at least $a_i$, and it contains $a_i$, so its minimum is **exactly $a_i$**.

Consequently,

$$
\boxed{F(k)=\max_{i:L_i\ge k}a_i.}
$$

The reverse direction also holds: take any length-$k$ window and choose an occurrence $i$ of its minimum. All values in that window are at least $a_i$, so the window lies inside the maximal interval for $i$ and $L_i\ge k$. Thus its minimum appears among the candidates on the right-hand side.

## Find the boundaries with two monotonic-stack passes

Scan left to right. Before answering position $i$, pop indices whose values are at least $a_i$:

```cpp
while(!st.empty()&&a[st.top()]>=a[i]) st.pop();
pre[i]=(st.empty())?0:st.top();
st.push(i);
```

After the pops, the top, if present, is the nearest strictly smaller value on the left. The stack's values are strictly increasing from bottom to top.

Clear the stack and scan right to left with the same rule:

```cpp
while(!st.empty()&&a[st.top()]>=a[i]) st.pop();
nxt[i]=(st.empty())?(n+1):st.top();
st.push(i);
```

This finds the nearest strictly smaller value on the right.

The `>=` in **both** passes is important. Equal values are allowed inside the interval where $a_i$ is the minimum. If the passes stopped at an equal value, a constant array such as $[5,5,5]$ would fail to expose length 3 as a valid window with minimum 5.

Each index is pushed once and popped at most once per pass, so both passes together take $O(n)$ time.

## Record the best value by width, then fill shorter widths

First put each height at the width of its maximal interval:

```cpp
ans[nxt[i]-pre[i]-1]
    =max(ans[nxt[i]-pre[i]-1],a[i]);
```

At this point, `ans[w]` contains the best $a_i$ with **exactly** $L_i=w$. Some widths may have no direct candidate. But a value valid for length $w$ is also valid for every shorter length. Propagate from right to left:

```cpp
for(int i=n;i>=1;i--)
    ans[i]=max(ans[i],ans[i+1]);
```

After this pass,

$$
\operatorname{ans}[k]
=\max_{w\ge k}\ \max_{i:L_i=w}a_i
=\max_{i:L_i\ge k}a_i
=F(k).
$$

The array is global, so `ans[n+1]` starts at zero. Because all heights are positive, it is a harmless sentinel when the loop begins at $n$.

> [!important] Two different monotonicities
> The stack maintains increasing **heights** to find boundaries. The final suffix pass enforces nonincreasing **answers** as window length grows: a larger window cannot have a better maximum minimum than every shorter window inside it.

## Example

For $a=[2,1,4,3]$:

| Position $i$ | $a_i$ | `pre[i]` | `nxt[i]` | $L_i$ |
| --- | --- | --- | --- | --- |
| 1 | 2 | 0 | 2 | 1 |
| 2 | 1 | 0 | 5 | 4 |
| 3 | 4 | 2 | 4 | 1 |
| 4 | 3 | 2 | 5 | 2 |

Direct candidates give `ans[1]=4`, `ans[2]=3`, and `ans[4]=1`; length 3 has no direct candidate. The suffix pass fills it using the length-4 candidate, producing

$$
F(1),F(2),F(3),F(4)=(4,3,1,1).
$$

## Correctness proof

The two stack passes find exactly the nearest strictly smaller elements on either side of each position. Hence $L_i$ is the greatest length of an interval containing $i$ whose minimum is $a_i$.

For any length $k\le L_i$, a length-$k$ window containing $i$ can be selected within that interval, so $a_i$ is an attainable strength. Conversely, the minimum of any length-$k$ window occurs at some position $i$ whose maximal interval contains the window, so $L_i\ge k$. Therefore the desired answer is exactly $\max_{i:L_i\ge k}a_i$.

The direct assignment records each $a_i$ at $L_i$, and the suffix maximum includes it at every smaller $k$. It therefore computes this expression for every $k$.

## Complexity

Each stack pass is linear, as are candidate placement, suffix propagation, and output:

$$
\boxed{\text{Time: }O(n),\qquad\text{Space: }O(n).}
$$

The heights and outputs fit in `int` under the problem's $10^9$ bound. No sums of heights are needed.

## My implementation

> [!example]- Original code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=2e5+10;
> int n,a[N],pre[N],nxt[N],ans[N];
> int main(){
>     //freopen(".in","r",stdin);
>     //freopen(".out","w",stdout);
>     ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
>     cin>>n;
>     for(int i=1;i<=n;i++) cin>>a[i];
>     stack<int> st;
>     for(int i=1;i<=n;i++){
>         while(!st.empty()&&a[st.top()]>=a[i]) st.pop();
>         pre[i]=(st.empty())?0:st.top();
>         st.push(i);
>     }
>     while(!st.empty()) st.pop();
>     for(int i=n;i>=1;i--){
>         while(!st.empty()&&a[st.top()]>=a[i]) st.pop();
>         nxt[i]=(st.empty())?(n+1):st.top();
>         st.push(i);
>     }
>     for(int i=1;i<=n;i++) ans[nxt[i]-pre[i]-1]=max(ans[nxt[i]-pre[i]-1],a[i]);
>     for(int i=n;i>=1;i--) ans[i]=max(ans[i],ans[i+1]);
>     for(int i=1;i<=n;i++) cout<<ans[i]<<" ";
>     return 0;
> }
> ```

## Validation

The original code passed the Codeforces sample, seven targeted cases covering equal heights, monotone arrays, alternating heights, and the $10^9$ value bound, plus 120 random cases checked by direct enumeration of every window. It also passed two $n=200000$ cases with known answers. These are local checks, not an online-judge acceptance result.

## Related

- [[Data Structures]] — the monotonic stack pattern for nearest smaller boundaries.
- [[General Techniques]] — turning per-window queries into contributions by each element, then using a suffix maximum.
- [[mock contest2026-7-30]] — another use of monotonic stacks to identify extremum boundaries.
