---
aliases:
  - "「MCOI-08」Fill In REMATCH"
  - Luogu P8279
  - P8279
tags:
  - constructive-algorithms
  - bitwise-xor
  - prefix-xor
  - luogu
indexes:
  - "[[General Techniques]]"
  - "[[Mathematics]]"
source: P8279
link: https://www.luogu.com.cn/problem/P8279
---

# P8279 「MCOI-08」Fill In REMATCH

> [!abstract] Problem summary
> An unknown nonnegative array $a_1,\dots,a_n$ has prefix XOR values $p_i$ and suffix XOR values $s_i$. Some of the given $p_i$ and $s_i$ are replaced by $-1$. Construct any array consistent with every known value. A valid solution is guaranteed to exist.

## Connect a prefix and a suffix

Introduce the two empty XOR values
$$
p_0=0,\qquad s_{n+1}=0.
$$

For every boundary $i$ between positions $i$ and $i+1$,
$$
p_i\oplus s_{i+1}
=(a_1\oplus\cdots\oplus a_i)
\oplus(a_{i+1}\oplus\cdots\oplus a_n)
=a_1\oplus\cdots\oplus a_n.
$$

The right-hand side is the XOR of the entire array, so it is the same constant at every boundary. Denote it by $X$.

## Finding the total XOR

The input contains exactly $n$ missing values among the $2n$ internal values $p_1,\dots,p_n,s_1,\dots,s_n$. After adding the known virtual values $p_0$ and $s_{n+1}$, there are $n+2$ known values distributed among $n+1$ boundary pairs $(p_i,s_{i+1})$.

By the pigeonhole principle, at least one boundary has both values known. We can therefore obtain
$$
X=p_i\oplus s_{i+1}.
$$

## Filling the missing values

Process every boundary independently:

- if only $p_i$ is missing, set $p_i=X\oplus s_{i+1}$;
- if only $s_{i+1}$ is missing, set $s_{i+1}=X\oplus p_i$;
- if both are missing, choose any nonnegative value for $p_i$.

The code uses `400` in the last case. Its exact value is irrelevant because neither value at that boundary was constrained by the input.

After every prefix XOR has been determined, recover the array by
$$
a_i=p_i\oplus p_{i-1}.
$$

## Why the constructed array also matches the suffixes

The recovered array has prefix XOR $p_i$ by construction. In particular, its total XOR is $p_n=X$, because the final boundary contains the known value $s_{n+1}=0$.

For every known suffix value $s_i$, the boundary relation was enforced:
$$
p_{i-1}\oplus s_i=X.
$$
Therefore the actual suffix XOR of the constructed array is
$$
X\oplus p_{i-1}=s_i.
$$
Thus every known prefix and suffix constraint is satisfied.

## Complexity

Each test case is scanned a constant number of times.

```text
Time:  O(n)
Space: O(n)
```

## Code

> [!success]- Accepted code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e5+10;
> const ll cspjs400noip400=400;
> ll n,p[N],s[N];
> int main() {
> 	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
> 	//freopen(".in","r",stdin);
> 	//freopen(".out","w",stdout);
> 	int t;cin>>t;
> 	while(t--){
> 		cin>>n;
> 		for(int i=1;i<=n;i++) cin>>p[i];
> 		for(int i=1;i<=n;i++) cin>>s[i];
> 		ll sum=0;s[n+1]=p[0]=0;
> 		for(int i=0;i<=n;i++){
> 			if(p[i]!=-1&&s[i+1]!=-1){
> 				sum=p[i]^s[i+1];break;
> 			}
> 		}
> 		for(int i=0;i<=n;i++){
> 			if(p[i]==-1&&s[i+1]!=-1) p[i]=sum^s[i+1];
> 			else if(p[i]!=-1&&s[i+1]==-1) s[i+1]=sum^p[i];
> 			else if(p[i]==-1&&s[i+1]==-1) p[i]=cspjs400noip400;
> 		}
> 		for(int i=1;i<=n;i++) cout<<(p[i]^p[i-1])<<" ";
> 		cout<<"\n";
> 	}
> 	return 0;
> }
> ```
