---
aliases:
  - 水の三角(修改版)
  - Luogu P5014
  - P5014
tags:
  - combinatorics
  - catalan-numbers
  - ballot-theorem
  - modular-arithmetic
  - luogu
indexes:
  - "[[Mathematics]]"
source: P5014
link: https://www.luogu.com.cn/problem/P5014
---

# P5014 水の三角(修改版)

> [!abstract] Problem summary
> Vertices of an infinite triangular graph are numbered row by row. For each query vertex $u$, count the paths from vertex $1$ to vertex $u$, modulo $998244353$.

## Locate the target vertex

Let
$$
T_k=\frac{k(k+1)}2
$$
be the number of vertices in the first $k$ rows. The row containing $u$ is the smallest `num` satisfying
$$
T_{\text{num}}\ge u.
$$

Its one-based position inside that row is
$$
x=u-T_{\text{num}-1}.
$$

The code then changes both coordinates to zero-based values:
$$
R=\text{num}-1,\qquad X=x-1.
$$

The triangular-number array `siz` and `lower_bound` perform this conversion.

## Classify paths by the third type of move

In the triangular graph, encode a path using the three possible move directions. Suppose the path uses the third direction exactly $i$ times. For a path ending at $(R,X)$, the other two move counts are
$$
r=R-i,\qquad c=X-i.
$$

Both must be nonnegative, so
$$
0\le i\le X.
$$

After temporarily removing the $i$ third-direction moves, the remaining path consists of $r$ moves of one type and $c$ moves of another. To stay inside the triangular boundary, every prefix must contain at least as many first-type moves as second-type moves.

## Ballot counting

The number of sequences with $r$ first-type moves and $c$ second-type moves that never cross the boundary is the ballot number
$$
B(r,c)=\binom{r+c}{c}-\binom{r+c}{c-1}.
$$

This follows from the reflection principle: there are $\binom{r+c}{c}$ unrestricted sequences, and reflecting the prefix through the first boundary violation gives $\binom{r+c}{c-1}$ invalid sequences.

Now insert the $i$ removed third-direction moves into the valid sequence. The total length becomes $r+c+i$, and their positions can be selected in
$$
\binom{r+c+i}{i}
$$
ways. These moves do not affect the ballot boundary.

Therefore, for fixed $i$, the number of paths is
$$
\left(\binom{r+c}{c}-\binom{r+c}{c-1}\right)
\binom{r+c+i}{i}.
$$

Summing over all possible values of $i$ gives
$$
\boxed{
\sum_{i=0}^{X}
\left(\binom{R+X-2i}{X-i}
-\binom{R+X-2i}{X-i-1}\right)
\binom{R+X-i}{i}
}.
$$

This is exactly the loop in the code.

## Computing combinations

All factorial arguments are below $3\times10^6$ under the given constraints. Precompute
$$
\operatorname{fac}_k=k!
$$
and inverse factorials modulo $998244353$. Fermat's little theorem gives
$$
(k!)^{-1}\equiv(k!)^{998244353-2}\pmod{998244353}.
$$

Then
$$
\binom nm=\operatorname{fac}_n
\operatorname{ifac}_m
\operatorname{ifac}_{n-m}\pmod{998244353}.
$$

The helper returns zero for an invalid lower index, which also handles $\binom{r+c}{c-1}$ when $c=0$.

## Correctness proof

Every path has a unique number $i$ of third-direction moves, so the classes in the sum are disjoint and exhaustive. For fixed $i$, removing those moves leaves exactly a two-direction path with counts $(R-i,X-i)$. The ballot theorem counts precisely those remaining paths that stay inside the graph. Choosing positions for the removed moves reconstructs every original path uniquely. Hence each valid path is counted exactly once.

## Complexity

The factorial preprocessing limit is a constant determined by the maximum input size.

```text
Preprocessing: O(3 * 10^6) time and space
Each query:    O(sqrt(u)) time and O(1) extra space
```

The query bound follows because the target row and therefore $X$ are $O(\sqrt u)$.

## Code

> [!success]- Accepted code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=3e6+10;
> const ll mod=998244353;
> ll fac[N],inv[N],siz[N];
> inline ll qp(ll n,ll k){
> 	ll sum=1;
> 	while(k){
> 		if(k&1) sum=sum*n%mod;
> 		n=n*n%mod;
> 		k>>=1;
> 	}
> 	return sum;
> }
> inline void init(){
> 	fac[0]=1;for(ll i=1;i<N;i++) fac[i]=fac[i-1]*i%mod;
> 	inv[N-1]=qp(fac[N-1],mod-2);for(ll i=N-2;i>=0;i--) inv[i]=inv[i+1]*(i+1)%mod;
> 	siz[0]=0;for(ll i=1;i<N;i++) siz[i]=siz[i-1]+i;
> }
> inline ll cob(ll n,ll m){
> 	if(m>n||n<0||m<0) return 0;
> 	return fac[n]*inv[m]%mod*inv[n-m]%mod;
> }
> int main() {
> 	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
> 	//freopen(".in","r",stdin);
> 	//freopen(".out","w",stdout);
> 	init();
> 	int t;cin>>t;
> 	while(t--){
> 		ll u;
> 		cin>>u;
> 		ll num=lower_bound(siz+1,siz+N,u)-siz;
> 		ll x=num-(siz[num]-u);
> 		ll ans=0;
> 		num--;x--;
> 		for(ll i=0;i<=x;i++){
> 			ll row=num-i,col=x-i;
> 			ll cat=(cob(row+col,col)-cob(row+col,col-1)+mod)%mod;
> 			ans=(ans+cat*cob(row+i+col,i)%mod)%mod;
> 			//cout<<ans<<" ";
> 		}
> 		cout<<ans<<"\n";
> 	}
> 	return 0;
> }
> ```
