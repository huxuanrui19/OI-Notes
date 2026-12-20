---
aliases:
  - "[USACO20FEB] Triangles S"
  - Luogu P6149
  - P6149
tags:
  - mathematics
  - geometry
  - contribution-counting
  - prefix-sum
  - sorting
  - coordinate-compression
  - usaco
  - luogu
indexes:
  - "[[Mathematics]]"
  - "[[General Techniques]]"
source: P6149
link: https://www.luogu.com.cn/problem/P6149
---

# P6149 [USACO20FEB] Triangles S

> [!abstract] Method summary
> Fix the right-angle vertex. Its contribution is the product of the sum of horizontal distances to points on its row and the sum of vertical distances to points on its column. Sort each row and column, then use prefix sums to calculate these distance sums. Total time is $O(n\log n)$.

## Problem summary

Given $n$ distinct points, sum the areas of all triangles with one horizontal side and one vertical side. Output **twice** the total area modulo $10^9+7$.

The constraints are $3\le n\le10^5$ and $-10^4\le x_i,y_i\le10^4$. See [Luogu](https://www.luogu.com.cn/problem/P6149) or the [original USACO statement](https://usaco.org/index.php?cpid=1015&page=viewproblem2).

This was straightforward for me; the reusable ideas are contribution counting and sums of absolute differences.

## Fix the right-angle vertex and separate the choices

For a point $P=(x,y)$, choose $Q=(u,y)$ on the same row and $R=(x,v)$ on the same column. The doubled area is

$$
2A=|u-x|\,|v-y|.
$$

Define

$$
H(P)=\sum_{Q:\ y_Q=y}|x_Q-x|,
\qquad
V(P)=\sum_{R:\ x_R=x}|y_R-y|.
$$

The horizontal and vertical endpoints can be chosen independently. By distributivity,

$$
\sum_Q\sum_R|x_Q-x|\,|y_R-y|
=\left(\sum_Q|x_Q-x|\right)
 \left(\sum_R|y_R-y|\right)
=H(P)V(P).
$$

Therefore

$$
\boxed{\text{answer}=\sum_P H(P)V(P)\pmod{10^9+7}.}
$$

Including $P$ in its own row and column sums is harmless because its distance is zero. Any nonzero pair of distances selects three distinct points: a row point and a column point can coincide only at $P$.

Each valid triangle has a unique right-angle vertex where its horizontal and vertical sides meet. Thus every triangle contributes exactly once. Since the task already asks for doubled area, no division by 2 is needed.

## Calculate a distance sum using sorted coordinates

Let one row or column contain sorted coordinates

$$
t_0\le t_1\le\cdots\le t_{m-1},
$$

and let the current coordinate be $z=t_k$. Define inclusive prefix sums

$$
s_k=\sum_{j=0}^{k}t_j.
$$

Split the absolute differences at $k$. The left part, including the current point, is

$$
\sum_{j=0}^{k}(z-t_j)=(k+1)z-s_k.
$$

The right part is

$$
\sum_{j=k+1}^{m-1}(t_j-z)
=(s_{m-1}-s_k)-(m-k-1)z.
$$

Adding them gives

$$
\boxed{
\sum_{j=0}^{m-1}|t_j-z|
=(k+1)z-s_k+s_{m-1}-s_k-(m-k-1)z.
}
$$

After locating $k$ by binary search, this formula takes $O(1)$ time. Negative coordinates need no special geometric handling: sorting still identifies which differences to subtract in each direction.

## How the code stores the groups

The compressed coordinate arrays identify rows and columns. The grouped vectors retain the **original coordinates**, because compressed indices do not preserve distances.

| Code variable | Meaning |
| --- | --- |
| `xlis`, `ylis` | sorted distinct original $x$ and $y$ coordinates |
| `vx[xpos]` | sorted $y$ coordinates on the column with this $x$ |
| `xsum[xpos]` | inclusive prefix sums of that column's $y$ coordinates |
| `vy[ypos]` | sorted $x$ coordinates on the row with this $y$ |
| `ysum[ypos]` | inclusive prefix sums of that row's $x$ coordinates |
| `yid`, `xid` | current point's position within its column and row |
| `Sy`, `Sx` | vertical and horizontal distance sums |

For example, the column vectors are named `vx` because they are grouped by $x$, even though their entries are $y$ coordinates. Consequently `xsum` is used to calculate `Sy`.

Your two long expressions are exactly the boxed distance formula, applied once to the column and once to the row. The answer then accumulates

```cpp
ans=(ans+Sy*Sx%mod)%mod;
```

## Modular arithmetic

The distance formula uses only addition, subtraction, and multiplication, so prefix sums may be stored modulo `mod` without changing the final residue. C++ can produce negative remainders, especially with negative coordinates, so the code normalizes each distance sum:

```cpp
Sy=(Sy%mod+mod)%mod;
Sx=(Sx%mod+mod)%mod;
```

Both factors are then below $10^9+7$, so their product fits in signed `long long`.

For clearer signed arithmetic, the group sizes could be stored in `int` or `long long` before using them in the distance expressions. `vector::size()` returns an unsigned type; the current program also produces two signed/unsigned loop-comparison warnings. The supplied implementation is reproduced below.

## Correctness proof

For each point, sorting its row and column lets the prefix-sum formula evaluate every absolute distance exactly, so the algorithm obtains the correct $H(P)$ and $V(P)$ modulo the modulus.

For a fixed right-angle vertex, horizontal and vertical endpoint choices are independent, and distributivity makes their total doubled area equal to $H(P)V(P)$. Every nondegenerate valid triangle has exactly one such vertex. Summing these contributions therefore counts every triangle once and returns the required doubled area sum.

## Complexity

Coordinate compression takes $O(n\log n)$. Across all row groups, and separately across all column groups, there are exactly $n$ entries. Their total sorting cost is at most $O(n\log n)$, and building all prefix sums takes $O(n)$.

Each point performs a constant number of binary searches and arithmetic operations:

$$
\boxed{\text{Time: }O(n\log n),\qquad\text{Space: }O(n).}
$$

## My implementation

> [!example]- Original code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e5+10;
> const ll mod=1e9+7;
> int n;
> ll xlen,ylen,xlis[N],ylis[N];
> struct node{
>     ll x,y;
> }a[N];
> vector<ll> vx[N],xsum[N];
> vector<ll> vy[N],ysum[N];
> int main(){
>     //freopen(".in","r",stdin);
>     //freopen(".out","w",stdout);
>     ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
>     cin>>n;
>     for(int i=1;i<=n;i++){
>         cin>>a[i].x>>a[i].y;
>         xlis[i]=a[i].x;ylis[i]=a[i].y;
>     }
>     sort(xlis+1,xlis+n+1);
>     sort(ylis+1,ylis+n+1);
>     xlen=unique(xlis+1,xlis+n+1)-xlis-1;
>     ylen=unique(ylis+1,ylis+n+1)-ylis-1;
>     for(int i=1;i<=n;i++){
>         int xpos=lower_bound(xlis+1,xlis+xlen+1,a[i].x)-xlis;
>         int ypos=lower_bound(ylis+1,ylis+ylen+1,a[i].y)-ylis;
>         vx[xpos].push_back(a[i].y);
>         vy[ypos].push_back(a[i].x);
>     }
>     for(int i=1;i<=xlen;i++) sort(vx[i].begin(),vx[i].end());
>     for(int i=1;i<=ylen;i++) sort(vy[i].begin(),vy[i].end());
>     for(int i=1;i<=xlen;i++){
>         xsum[i].resize(vx[i].size());
>         for(int j=0;j<vx[i].size();j++){
>             if(j==0) xsum[i][j]=vx[i][j];
>             else xsum[i][j]=(xsum[i][j-1]+vx[i][j])%mod;
>         }
>     }
>     for(int i=1;i<=ylen;i++){
>         ysum[i].resize(vy[i].size());
>         for(int j=0;j<vy[i].size();j++){
>             if(j==0) ysum[i][j]=vy[i][j];
>             else ysum[i][j]=(ysum[i][j-1]+vy[i][j])%mod;
>         }
>     }
>     ll ans=0;
>     for(int i=1;i<=n;i++){
>         int xpos=lower_bound(xlis+1,xlis+xlen+1,a[i].x)-xlis;
>         int ypos=lower_bound(ylis+1,ylis+ylen+1,a[i].y)-ylis;
>         int xid=lower_bound(vy[ypos].begin(),vy[ypos].end(),a[i].x)-vy[ypos].begin();
>         int yid=lower_bound(vx[xpos].begin(),vx[xpos].end(),a[i].y)-vx[xpos].begin();
>         ll Sy=(yid+1)*a[i].y-xsum[xpos][yid]+xsum[xpos][vx[xpos].size()-1]-xsum[xpos][yid]-(vx[xpos].size()-1-yid)*a[i].y;
>         ll Sx=(xid+1)*a[i].x-ysum[ypos][xid]+ysum[ypos][vy[ypos].size()-1]-ysum[ypos][xid]-(vy[ypos].size()-1-xid)*a[i].x;
>         Sy=(Sy%mod+mod)%mod;
>         Sx=(Sx%mod+mod)%mod;
>         ans=(ans+Sy*Sx%mod)%mod;
>     }
>     cout<<ans;
>     return 0;
> }
> ```

## Validation

The original implementation passed the official sample, six targeted cases covering negative coordinates, collinear points, rectangles, and coordinate extremes, and 100 random cases checked by directly enumerating all point triples. It also passed a complete grid with $n=10^5$ and a 40001-point cross spanning the full coordinate range. These are local checks, not an online-judge acceptance result.

## Related

- [[Mathematics]] — geometric area formulas and contribution counting.
- [[General Techniques]] — grouping, coordinate compression, sorting, and prefix sums.
- [[luogu P9460]] — another use of sorted prefix sums to replace repeated scans with an arithmetic formula.
