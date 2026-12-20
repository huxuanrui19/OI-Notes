---
aliases:
  - 「Stoi2031」彩虹
  - Luogu P7486
  - P7486
tags:
  - number-theory
  - mobius-inversion
  - harmonic-lemma
  - modular-arithmetic
  - luogu
indexes:
  - "[[Mathematics]]"
source: P7486
link: https://www.luogu.com.cn/problem/P7486
---

# P7486 「Stoi2031」彩虹

> [!abstract] Problem summary
> For each query $[l,r]$, calculate
> $$
> \prod_{i=l}^{r}\prod_{j=l}^{r}
> \operatorname{lcm}(i,j)^{\operatorname{lcm}(i,j)}
> \pmod{32465177}.
> $$

## Convert interval queries into prefix rectangles

Define the rectangular prefix product
$$
S(n,m)=\prod_{i=1}^{n}\prod_{j=1}^{m}
\operatorname{lcm}(i,j)^{\operatorname{lcm}(i,j)}.
$$

Because the expression is symmetric in $i$ and $j$, multiplicative inclusion-exclusion gives
$$
\operatorname{Ans}(l,r)
=\frac{S(r,r)S(l-1,l-1)}{S(l-1,r)^2}.
$$

The modulus
$$
P=32465177
$$
is prime, so division by a nonzero value $x$ is multiplication by
$$
x^{P-2}\pmod P.
$$

The main task is now to evaluate $S(n,m)$ quickly.

## A product without the gcd restriction

Let
$$
F(k)=k^k,\qquad
F_{\mathrm{pre}}(n)=\prod_{k=1}^{n}F(k),\qquad
T(n)=\frac{n(n+1)}2.
$$

Define
$$
Y(n,m)=\prod_{i=1}^{n}\prod_{j=1}^{m}(ij)^{ij}.
$$

For a fixed $i$, its contribution is
$$
\prod_{j=1}^{m}i^{ij}=(i^i)^{T(m)}.
$$
Doing the same for $j$ gives
$$
Y(n,m)
=F_{\mathrm{pre}}(n)^{T(m)}
F_{\mathrm{pre}}(m)^{T(n)}.
$$

This is the function `yy` in the code.

## Möbius product inversion

Since
$$
\operatorname{lcm}(i,j)=\frac{ij}{\gcd(i,j)},
$$
we must remove the common-divisor contribution from the unrestricted product.

Let $\mu$ be the Möbius function and define
$$
h(k)=\sum_{d\mid k}d\mu(d)
$$
and
$$
q(k)=k^{h(k)}\prod_{d\mid k}(d^d)^{\mu(d)}.
$$

Applying Möbius inversion to the common divisor of every pair yields the divisor-product identity
$$
\boxed{
S(n,m)=
\prod_{k=1}^{\min(n,m)}
Y\!\left(\left\lfloor\frac nk\right\rfloor,
         \left\lfloor\frac mk\right\rfloor\right)^{kh(k)}
q(k)^{kT(\lfloor n/k\rfloor)T(\lfloor m/k\rfloor)}
}.
$$

To see why the floor quotients appear, fix a common divisor $k$. The pairs divisible by $k$ can be written as
$$
i=kx,\qquad j=ky,
$$
where
$$
1\le x\le\left\lfloor\frac nk\right\rfloor,\qquad
1\le y\le\left\lfloor\frac mk\right\rfloor.
$$
The product of all $xy$ terms becomes $Y$, while the powers depending only on $k$ sum over
$$
\sum_x\sum_yxy=T(\lfloor n/k\rfloor)T(\lfloor m/k\rfloor).
$$
The coefficients $h(k)$ and $q(k)$ are the Möbius-inverted correction that leaves every pair with base and exponent $ij/\gcd(i,j)$.

## Precomputation

The code prepares all quantities up to $n$.

### Möbius function

A linear sieve computes $\mu(k)$ in $O(n)$ time.

### The values $h(k)$

The divisor sum
$$
h(k)=\sum_{d\mid k}d\mu(d)
$$
is accumulated by enumerating multiples:

```cpp
for(ll d=1;d<=n;d++)
    for(ll k=d;k<=n;k+=d)
        x1[k]+=d*mu[d];
```

Exponents are stored modulo $P-1$ by Fermat's little theorem.

### The values $q(k)$

The second part is
$$
\prod_{d\mid k}(d^d)^{\mu(d)}.
$$

When $\mu(d)=1$, multiply by $d^d$; when $\mu(d)=-1$, multiply by its modular inverse. This is stored in `x2[k]`. Therefore
$$
q(k)=k^{x1[k]}x2[k].
$$

Two prefix products/sums are then built:
$$
H(t)=\sum_{k=1}^{t}kh(k)pmod{P-1},
$$
$$
G(t)=\prod_{k=1}^{t}q(k)^kpmod P.
$$

They are named `sumx1` and `g` in the code. `ginv` stores the modular inverse of every $G(t)$.

## Harmonic blocks

In the formula for $S(n,m)$, both
$$
\left\lfloor\frac nk\right\rfloor
\quad\text{and}\quad
\left\lfloor\frac mk\right\rfloor
$$
take only $O(\sqrt n+\sqrt m)$ distinct pairs of values.

If their values stay constant on $k\in[L,R]$, the whole block is
$$
Y(N,M)^{H(R)-H(L-1)}
\left(\frac{G(R)}{G(L-1)}\right)^{T(N)T(M)},
$$
where
$$
N=\left\lfloor\frac nL\right\rfloor,\qquad
M=\left\lfloor\frac mL\right\rfloor.
$$

The right endpoint is
$$
R=\min\left(
\left\lfloor\frac{n}{\lfloor n/L\rfloor}\right\rfloor,
\left\lfloor\frac{m}{\lfloor m/L\rfloor}\right\rfloor
\right).
$$

This reduces one prefix-rectangle query from $O(n)$ factors to $O(\sqrt n)$ blocks.

## Correctness proof

> [!note] Lemma 1
> `yy(n,m)` equals $Y(n,m)=\prod_{i\le n,j\le m}(ij)^{ij}$.

Collecting the exponent of every $i$ gives $(i^i)^{T(m)}$, and collecting every $j$ gives $(j^j)^{T(n)}$, exactly as computed by `yy`.

> [!note] Lemma 2
> The Möbius product formula computes $S(n,m)$.

Group contributions according to common divisors $k\mid\gcd(i,j)$. Möbius inversion assigns coefficient $\mu(d)$ to each divisor correction. Expanding $h(k)$ and $q(k)$ in the boxed formula and collecting all factors belonging to one fixed pair $(i,j)$ cancels every improper common-divisor contribution, leaving exactly
$$
\left(\frac{ij}{\gcd(i,j)}\right)^{ij/\gcd(i,j)}.
$$
Multiplying this over all pairs gives $S(n,m)$.

> [!note] Lemma 3
> Harmonic blocking does not change the prefix-product formula.

Within a block, both floor quotients are constant. Prefix differences combine all $Y$ exponents, while prefix-product ratios combine all $q(k)^k$ factors. Thus the block expression is exactly the product of its individual terms.

> [!note] Theorem
> `solve(l,r)` returns the required obstacle value.

By Lemmas 1–3, `s(n,m)` correctly computes every prefix rectangle $S(n,m)$. Multiplicative inclusion-exclusion removes the two off-range rectangles and restores their overlap, so `solve` leaves precisely the ordered pairs $(i,j)\in[l,r]^2$.

## Complexity

The divisor-enumeration preprocessing takes $O(n\log n)$ time. Modular exponentiations add an $O(n\log P)$ term.

```text
Preprocessing time:  O(n log n + n log P)
Per query:           O(sqrt(n) log P)
Space:               O(n)
```

## Code

> [!success]- Accepted code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e6+10;
> const ll mod=32465177;
> ll t,n;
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
> void write(int x)
> {
>     if(x<0)
>         putchar('-'),x=-x;
>     if(x>9)
>         write(x/10);
>     putchar(x%10+'0');
>     return;
> }
> inline ll qp(ll a,ll b){
> 	ll sum=1;
> 	while(b){
> 		if(b&1) sum=sum*a%mod;
> 		a=a*a%mod;
> 		b>>=1;
> 	}
> 	return sum;
> }
> ll cnt,mu[N],vis[N],pri[N],f[N],finv[N],fprod[N],sum[N],x1[N],x2[N],g[N],ginv[N],sumx1[N];
> inline void pre(){
> 	mu[1]=1;
> 	vis[1]=1;
> 	for(int i=2;i<=n;i++){
> 		if(!vis[i]){
> 			mu[i]=-1;
> 			pri[++cnt]=i;
> 		}
> 		for(int j=1;j<=cnt&&i*pri[j]<=n;j++){
> 			vis[i*pri[j]]=1;
> 			if(i%pri[j]==0){
> 				mu[i*pri[j]]=0;
> 				break;
> 			}
> 			mu[i*pri[j]]=-mu[i];
> 		}
> 	}
> 	
> 	fprod[0]=1;
> 	for(int i=1;i<=n;i++){
> 		f[i]=qp(i,i);
> 		finv[i]=qp(f[i],mod-2);
> 		fprod[i]=fprod[i-1]*f[i]%mod;
> 		sum[i]=1ll*i*(i+1)/2;
> 		x2[i]=1;
> 	} 
> 	for(ll i=1;i<=n;i++){
> 		for(ll j=1;j*i<=n;j++){
> 			x1[i*j]=((x1[i*j]+i*mu[i])%(mod-1)+mod-1)%(mod-1);
> 			if(mu[i]>0){
> 				x2[i*j]=x2[i*j]*f[i]%mod;
> 			}
> 			else if(mu[i]<0){
> 				x2[i*j]=x2[i*j]*finv[i]%mod;
> 			}
> 		}
> 	}
> 	g[0]=ginv[0]=1;
> 	for(int i=1;i<=n;i++){
> 		sumx1[i]=(sumx1[i-1]+i*x1[i])%(mod-1);
> 		g[i]=g[i-1]*qp(qp(i,x1[i])*x2[i]%mod,i)%mod;
> 		ginv[i]=qp(g[i],mod-2);
> 	}
> }
> inline ll yy(ll n,ll m){
> 	return qp(fprod[n],sum[m]%(mod-1))*qp(fprod[m],sum[n]%(mod-1))%mod;
> }
> inline ll s(ll n,ll m){
> 	ll ans=1;
> 	if(n>=m) swap(n,m);
> 	for(ll l=1,r;l<=n;l=r+1){
> 		r=min(n/(n/l),m/(m/l));
> 		ans=ans*(qp(yy(n/l,m/l),((sumx1[r]-sumx1[l-1])%(mod-1)+mod-1)%(mod-1))*qp(g[r]*ginv[l-1]%mod,(__int128)sum[n/l]*sum[m/l]%(mod-1))%mod)%mod;
> 	}
> 	return ans;
> }
> inline ll solve(ll l,ll r){
> 	ll ans1=s(r,r);
> 	ll ans2=s(l-1,l-1);
> 	ll ans3=s(l-1,r);
> 	return (ans1*ans2%mod)*qp(ans3,2*(mod-2))%mod;
> }
> int main(){
> 	//freopen(".in","r",stdin);
> 	//freopen(".out","w",stdout);
> 	ios::sync_with_stdio(false);
> 	cin.tie(NULL);
> 	cout.tie(NULL);
> 	read(t);read(n);
> 	pre(); 
> 	while(t--){
> 		int l,r;
> 		read(l);read(r);
> 		write(solve(l,r));
> 		putchar('\n');
> 	}
> 	return 0;
> }
> ```
