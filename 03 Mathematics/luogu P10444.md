---
aliases:
  - Range
  - Luogu P10444
  - P10444
tags:
  - math
  - constructive
  - binary-search
  - luogu
indexes:
  - "[[Mathematics]]"
  - "[[General Techniques]]"
source: P10444
link: https://www.luogu.com.cn/problem/P10444
---

# P10444 "Range"

> [!abstract] Problem summary
> Given a sequence $c$, define its range as $\operatorname{R}(c)=\max c-\min c$. Determine whether the sequence can be partitioned into $m\ge 2$ subsequences $c_1,c_2,\dots,c_m$, each containing at least two elements, such that all subsequences have the same range.

## Key idea

First sort the sequence so that $a_1\le a_2\le\dots\le a_n$.

> [!important] Core lemma
> A valid partition exists if and only if there are indices $2\le i<j\le n$ such that
> $$a_i+a_j=a_1+a_n.$$

### Necessity ($\Rightarrow$)

Assume a valid partition into $m$ groups exists, and let their common range be $d$.

Because $a_1$ and $a_n$ are the global minimum and maximum and $m\ge 2$, they cannot belong to the same group. Otherwise, that group would have range $a_n-a_1$, while no other group could achieve the same range without also containing both extremes.

Let $G_1$ be the group containing $a_1$. Since $a_1$ is its minimum, its maximum must be $a_1+d$; call that element $a_p$, where $p\ge2$.

Let $G_2$ be the group containing $a_n$. Since $a_n$ is its maximum, its minimum must be $a_n-d$; call that element $a_q$, where $q\le n-1$.

Clearly $a_p\ne a_q$, because one element cannot belong to two different groups.

- If $p<q$, then $a_p=a_1+d$ and $a_q=a_n-d$, so
  $$a_p+a_q=a_1+a_n.$$
- If $p>q$, pair $a_q$ with $a_1$ and $a_n$ with $a_p$:
  $$a_q-a_1=(a_n-d)-a_1=a_n-(a_1+d)=a_n-a_p,$$
  which again gives $a_q+a_p=a_1+a_n$.

Therefore, the condition is necessary.

### Sufficiency ($\Leftarrow$)

Assume there are indices $2\le i<j\le n$ satisfying $a_i+a_j=a_1+a_n$. Let
$$d=a_j-a_1=a_n-a_i.$$

Construct two subsequences:

- The first contains $a_1$ and $a_j$, plus any other elements in $[a_1,a_j]$. Its range is $d$.
- The second contains $a_i$ and $a_n$, plus any other elements in $[a_i,a_n]$. Its range is also $d$.

Since $i<j$, we have $a_i\le a_j$. Therefore,
$$[a_1,a_j]\cup[a_i,a_n]=[a_1,a_n],$$
so the two intervals cover the entire sequence. Elements in their intersection may be assigned to either group without changing its range. This produces a valid partition into two subsequences.

## Reduced check

After sorting, the problem becomes checking whether some $i\in[2,n-1]$ has a matching value
$$a_1+a_n-a_i$$
among $a_{i+1},\dots,a_n$.

Enumerate $i$ and use binary search for the required value.

## Complexity

- Time: $O(n\log n)$
- Extra space: $O(1)$ apart from the input array

## Code

> [!success]- Accepted code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e6+10;
> int n,a[N];
> int main() {
> 	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
> 	int t,id;cin>>t>>id;
> 	while(t--){
> 		cin>>n;for(int i=1;i<=n;i++) cin>>a[i];
> 		sort(a+1,a+n+1);
> 		bool flag=0;
> 		for(int i=2;i<=n-1;i++) flag=flag||binary_search(a+i+1,a+n,a[1]+a[n]-a[i]);
> 		cout<<(flag?"Yes":"No")<<"\n";
> 	}
> 	return 0;
> }
> ```
