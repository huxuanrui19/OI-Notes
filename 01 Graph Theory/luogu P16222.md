---
aliases:
  - Moonlight over the Lotus Pond
  - Luogu P16222
  - P16222
tags:
  - graph
  - tree
  - counting
  - inclusion-exclusion
  - disjoint-set-union
  - number-theory
  - luogu
indexes:
  - "[[Graph Theory]]"
  - "[[Data Structures]]"
  - "[[Mathematics]]"
source: P16222
link: https://www.luogu.com.cn/problem/P16222
---

# P16222 "Moonlight over the Lotus Pond"

> [!abstract] Problem summary
> A tree has a positive weight $a_i$ on every vertex. For a pair of distinct vertices $(x,y)$, let $S$ be the multiset of weights on their path. If
> $$\gcd(S)=\min(S)=k,$$
> the pair contributes $k$ lanterns. Find the expected number of lanterns obtained from a uniformly random unordered pair of vertices, modulo $998244353$.

## Core idea

Fix a value $k$ and consider the following two quantities:

- $A_k$: the number of paths on which every weight is divisible by $k$;
- $B_k$: the number of paths on which every weight is divisible by $k$, but no weight is exactly $k$.

Then
$$C_k=A_k-B_k$$
is exactly the number of $k$-point pairs.

This is because:

- every value on the path is divisible by $k$, so the path gcd is a multiple of $k$;
- at least one value on the path equals $k$, so both the minimum and the gcd are at most $k$.

Consequently,
$$\gcd(S)=\min(S)=k.$$

Thus the required sum of lanterns over all pairs is
$$\sum_{k=1}^{n} k(A_k-B_k).$$

## Counting $A_k$

For every edge $(u,v)$, put it into the bucket of each divisor of
$$\gcd(a_u,a_v).$$

Therefore, the bucket $E_k$ contains exactly the edges whose two endpoint weights are divisible by $k$.

Consider the forest formed by the edges in $E_k$. Two distinct vertices are in the same connected component if and only if every weight on their path is divisible by $k$.

The reason is that the original graph is a tree, so there is only one path between any two vertices. Every edge of this path belongs to $E_k$ exactly when both of its endpoints are divisible by $k$.

Hence, if the component sizes are $s_1,s_2,\dots$, then
$$A_k=\sum_i \binom{s_i}{2}.$$

We can obtain these component sizes with a disjoint-set union structure.

## Counting $B_k$

Now use the same edge bucket $E_k$, but ignore every edge $(u,v)$ for which
$$a_u=k\quad\text{or}\quad a_v=k.$$

This is equivalent to deleting all vertices whose weight is exactly $k$. The remaining connected components contain precisely the paths such that:

- every weight is divisible by $k$;
- no weight is equal to $k$.

Therefore, if their sizes are $t_1,t_2,\dots$, then
$$B_k=\sum_i \binom{t_i}{2}.$$

Subtracting $B_k$ from $A_k$ forces the path to contain at least one occurrence of $k$. This is the inclusion-exclusion step.

## Why every valid pair is counted once

Suppose a path satisfies
$$\gcd(S)=\min(S)=k.$$

Every path weight is divisible by $k$, and because the minimum equals $k$, the path contains a vertex of weight exactly $k$. Thus it is counted by $A_k$ but not by $B_k$.

It cannot be counted for another value $d\ne k$: being counted by $A_d-B_d$ would imply that all path values are divisible by $d$ and that one of them equals $d$, forcing both the gcd and the minimum to equal $d$.

Hence each valid pair contributes its value exactly once.

## Computing the expectation

There are
$$\binom n2=\frac{n(n-1)}2$$
unordered pairs of distinct vertices. If
$$W=\sum_{k=1}^{n} k(A_k-B_k),$$
then the answer is
$$W\cdot\binom n2^{-1}\pmod{998244353}.$$

The modular inverse is computed using Fermat's little theorem:
$$x^{-1}\equiv x^{998244353-2}\pmod{998244353}.$$

## Complexity

Let
$$D=\sum_{(u,v)\in E}\tau(\gcd(a_u,a_v)),$$
where $\tau(x)$ is the number of divisors of $x$.

- Enumerating the divisors of every edge gcd takes $O(n\sqrt n)$ time in the original code.
- Inserting all divisors into `set<int> s` takes $O(D\log n)$ time.
- There are $O(D)$ merge operations in the two DSU passes.
- The edge buckets use $O(D)$ memory.

After adding path compression and union by size, the bounds are:

```text
Time:  O(n sqrt(n) + D log(n) + D alpha(n))
Space: O(n + D)
```

Without these DSU optimizations, a badly ordered sequence of merges can create a long parent chain, so the same time bound is not guaranteed by the original `find` function.

## Lowering the time complexity

There are three useful improvements to the original implementation.

### 1. Precompute every number's divisors

The original code finds the divisors of every $\gcd(a_u,a_v)$ separately in $O(\sqrt n)$ time.

Because all weights satisfy $a_i\le n$, we can use a sieve to precompute the divisor list of every number:

```cpp
vector<int> divisor[N];

for(int d=1;d<N;d++){
    for(int multiple=d;multiple<N;multiple+=d){
        divisor[multiple].push_back(d);
    }
}
```

Then replace the square-root enumeration with:

```cpp
int x=get_gcd(a[i],a[d]);
for(int k:divisor[x]){
    e[k].push_back({i,d});
    s.insert(k);
}
```

The preprocessing takes
$$O(N\log N),$$
and distributing all tree edges takes $O(D)$ instead of $O(n\sqrt n)$.

This changes the divisor-enumeration part from $O(n\sqrt n)$ to $O(N\log N+D)$.

### 2. Remove the ordered set

`set<int> s` adds an unnecessary $O(\log n)$ factor to every insertion. Since $\sum n\le 3\times 10^5$, we can simply process all possible values:

```cpp
for(int k=1;k<=n;k++){
    if(e[k].empty()) continue;
    // Calculate A_k and B_k.
}
```

Alternatively, maintain a `vector<int> used` and add $k$ only when `e[k]` changes from empty to nonempty. Both approaches remove the $O(D\log n)$ set cost.

### 3. Optimize the DSU

The original `find` has no path compression, and `merge` always attaches one root to the other. On a badly ordered tree, the DSU can become a long chain.

Use path compression:

```cpp
int find(int x){
    return fa[x]==x?x:fa[x]=find(fa[x]);
}
```

and union by size:

```cpp
inline void merge(int u,int v){
    u=find(u);
    v=find(v);
    if(u==v) return;
    if(siz[u]>siz[v]) swap(u,v);
    fa[u]=v;
    siz[v]+=siz[u];
}
```

This reduces the amortized cost of each DSU operation to $O(\alpha(n))$.

### 4. Clear the set between test cases

The set `s` stores all divisors that need to be processed. It must be cleared after each test case:

```cpp
s.clear();
```

Otherwise, divisors from earlier test cases remain in the set. Their edge buckets may already be empty, but every later test case still wastes time visiting them. With many test cases, this can make the total running time much larger.

After applying divisor precomputation, removing the ordered set, and optimizing the DSU, the total complexity becomes
$$O(N\log N+D\alpha(n))$$
with $O(N\log N+D)$ memory for the precomputed divisor lists and edge buckets.

## Code

> [!success]- Accepted code
> ```cpp
> #include<bits/stdc++.h>
> #define pii pair<int,int>
> using namespace std;
> typedef long long ll;
> template < typename T >
> void read(T &x){
> 	x=0;int f=1;char ch=getchar();
> 	while(!isdigit(ch)){
> 		if(ch=='-') f*=-1;
> 		ch=getchar();
> 	}
> 	while(isdigit(ch)){
> 		x=(x<<1)+(x<<3)+(ch&15);
> 		ch=getchar(); 
> 	}
> 	x*=f;
> }
> const int N = 1e5 + 10;
> const ll mod=998244353;
> ll n,ans,a[N],fa[N],siz[N],flag[N];
> vector<int> g[N];
> inline ll qp(ll n,ll k){
> 	ll sum=1;
> 	while(k){
> 		if(k&1) sum=sum*n%mod;
> 		n=n*n%mod;
> 		k>>=1;
> 	}
> 	return sum;
> }
> 
> vector<pii> e[N];
> set<int> s;
> 
> int find(int x){return (fa[x]==x)?x:find(fa[x]);}
> inline void merge(int u,int v){
> 	u=find(u);v=find(v);
> 	fa[u]=v;siz[v]+=siz[u];
> }
> int main(){
> 	// freopen(".in","r",stdin);
> 	// freopen(".out","w",stdout);
> 	ios::sync_with_stdio(false);
> 	cin.tie(nullptr); cout.tie(nullptr);
> 	int t;read(t);
> 	while(t--){
> 		read(n);
> 		for(int i=1;i<n;i++){
> 			int u,v;read(u);read(v);
> 			g[u].push_back(v);
> 		}
> 		for(int i=1;i<=n;i++) read(a[i]);
> 		for(int i=1;i<=n;i++){
> 			for(auto d:g[i]){
> 				ll x=__gcd(a[i],a[d]);
> 				for(int t=1;t*t<=x;t++){
> 					if(x%t) continue;
> 					e[t].push_back({i,d});
> 					s.insert(t);
> 					if(t*t==x) continue;
> 					e[x/t].push_back({i,d});
> 					s.insert(x/t);
> 				}
> 			} 
> 		}
> 		ll ans=0;
> 		for(auto t:s){
> 			ll A=0,B=0;
> 			for(auto d:e[t]){
> 				int u=d.first,v=d.second;
> 				fa[u]=u;fa[v]=v;siz[u]=1;siz[v]=1;flag[u]=flag[v]=0;
> 			}
> 			for(auto d:e[t]){
> 				int u=d.first,v=d.second;
> 				merge(u,v);
> 			}
> 			for(auto d:e[t]){
> 				int u=d.first,v=d.second;
> 				if(fa[v]==v&&!flag[v]) A=(A+siz[v]*(siz[v]-1)/2%mod)%mod,flag[v]=1;
> 				if(fa[u]==u&&!flag[u]) A=(A+siz[u]*(siz[u]-1)/2%mod)%mod,flag[u]=1;
> 			}
> 			for(auto d:e[t]){
> 				int u=d.first,v=d.second;
> 				fa[u]=u;fa[v]=v;siz[u]=1;siz[v]=1;flag[u]=flag[v]=0;
> 			}
> 			for(auto d:e[t]){
> 				int u=d.first,v=d.second;
> 				if(a[u]==t||a[v]==t) continue;
> 				merge(u,v);
> 			}
> 			for(auto d:e[t]){
> 				int u=d.first,v=d.second;
> 				if(fa[v]==v&&!flag[v]) B=(B+siz[v]*(siz[v]-1)/2%mod)%mod,flag[v]=1;
> 				if(fa[u]==u&&!flag[u]) B=(B+siz[u]*(siz[u]-1)/2%mod)%mod,flag[u]=1;
> 			}
> 			ans=(ans+(A-B+mod)*t%mod)%mod;
> 		}
> 		cout<<(ans*qp(n*(n-1)/2%mod,mod-2)%mod)<<"\n";
> 		ans=0;
> 		for(int i=1;i<=n;i++) g[i].clear();
> 		for(int i=1;i<=n;i++) e[i].clear();
> 		for(int i=1;i<=n;i++) flag[i]=0;
> 		s.clear();
> 	}
> 	return 0;
> }
> ```

> [!success]- Optimized code
> ```cpp
> #include<bits/stdc++.h>
> #define pii pair<int,int>
> using namespace std;
> typedef long long ll;
> 
> template<typename T>
> void read(T &x){
> 	x=0;int f=1;char ch=getchar();
> 	while(!isdigit(ch)){
> 		if(ch=='-') f=-1;
> 		ch=getchar();
> 	}
> 	while(isdigit(ch)){
> 		x=(x<<1)+(x<<3)+(ch&15);
> 		ch=getchar();
> 	}
> 	x*=f;
> }
> 
> const int N=1e5+10;
> const ll mod=998244353;
> 
> int n,a[N],fa[N],siz[N],flag[N];
> vector<int> g[N],divisor[N];
> vector<pii> e[N];
> 
> inline ll qp(ll x,ll k){
> 	ll ans=1;
> 	while(k){
> 		if(k&1) ans=ans*x%mod;
> 		x=x*x%mod;
> 		k>>=1;
> 	}
> 	return ans;
> }
> 
> int get_gcd(int x,int y){
> 	while(y){
> 		int t=x%y;
> 		x=y;
> 		y=t;
> 	}
> 	return x;
> }
> 
> void init_divisor(){
> 	for(int d=1;d<N;d++){
> 		for(int x=d;x<N;x+=d){
> 			divisor[x].push_back(d);
> 		}
> 	}
> }
> 
> int find(int x){
> 	return fa[x]==x?x:fa[x]=find(fa[x]);
> }
> 
> inline void merge(int u,int v){
> 	u=find(u);v=find(v);
> 	if(u==v) return;
> 	if(siz[u]>siz[v]) swap(u,v);
> 	fa[u]=v;
> 	siz[v]+=siz[u];
> }
> 
> ll count_pairs(int k,bool remove_k){
> 	for(auto d:e[k]){
> 		int u=d.first,v=d.second;
> 		fa[u]=u;fa[v]=v;
> 		siz[u]=siz[v]=1;
> 		flag[u]=flag[v]=0;
> 	}
> 
> 	for(auto d:e[k]){
> 		int u=d.first,v=d.second;
> 		if(remove_k&&(a[u]==k||a[v]==k)) continue;
> 		merge(u,v);
> 	}
> 
> 	ll ans=0;
> 	for(auto d:e[k]){
> 		int u=find(d.first),v=find(d.second);
> 		if(!flag[u]){
> 			ans=(ans+1LL*siz[u]*(siz[u]-1)/2)%mod;
> 			flag[u]=1;
> 		}
> 		if(!flag[v]){
> 			ans=(ans+1LL*siz[v]*(siz[v]-1)/2)%mod;
> 			flag[v]=1;
> 		}
> 	}
> 	return ans;
> }
> 
> int main(){
> 	init_divisor();
> 
> 	int T;read(T);
> 	while(T--){
> 		read(n);
> 		for(int i=1;i<n;i++){
> 			int u,v;read(u);read(v);
> 			g[u].push_back(v);
> 		}
> 		for(int i=1;i<=n;i++) read(a[i]);
> 
> 		for(int u=1;u<=n;u++){
> 			for(int v:g[u]){
> 				int x=get_gcd(a[u],a[v]);
> 				for(int k:divisor[x]){
> 					e[k].push_back({u,v});
> 				}
> 			}
> 		}
> 
> 		ll ans=0;
> 		for(int k=1;k<=n;k++){
> 			if(e[k].empty()) continue;
> 			ll A=count_pairs(k,false);
> 			ll B=count_pairs(k,true);
> 			ans=(ans+(A-B+mod)*k)%mod;
> 		}
> 
> 		ll pairs=1LL*n*(n-1)/2%mod;
> 		printf("%lld\n",ans*qp(pairs,mod-2)%mod);
> 
> 		for(int i=1;i<=n;i++){
> 			g[i].clear();
> 			e[i].clear();
> 		}
> 	}
> 	return 0;
> }
> ```
