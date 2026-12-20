---
aliases:
  - 方差
  - Luogu P1471
  - P1471
tags:
  - data-structure
  - segment-tree
  - lazy-propagation
  - range-addition
  - mathematics
  - variance
  - luogu
indexes:
  - "[[Data Structures]]"
  - "[[Mathematics]]"
source: P1471
link: https://www.luogu.com.cn/problem/P1471
---

# P1471 方差

> [!abstract] Problem summary
> Maintain a sequence of real numbers under range addition. For any queried interval, output either its average or its variance. Both $n$ and the number of operations are at most $10^5$.

## What the segment tree must maintain

For every node representing an interval $I$, the code stores two moments:

$$
S_1(I)=\sum_{i\in I}a_i,
\qquad
S_2(I)=\sum_{i\in I}a_i^2.
$$

These quantities are mergeable because both are additive over disjoint intervals:

```cpp
tree1[p] = tree1[p << 1] + tree1[p << 1 | 1];
tree2[p] = tree2[p << 1] + tree2[p << 1 | 1];
```

If a query interval has length $len$, its average is immediately

$$
\overline a=\frac{S_1}{len}.
$$

## Deriving the variance formula

By definition,

$$
\operatorname{Var}
=\frac1{len}\sum_i(a_i-\overline a)^2.
$$

Expanding the square gives

$$
\begin{aligned}
\operatorname{Var}
&=\frac1{len}\left(
\sum_i a_i^2
-2\overline a\sum_i a_i
+len\cdot\overline a^2
\right)\\
&=\frac{S_2-2\overline aS_1+len\cdot\overline a^2}{len}.
\end{aligned}
$$

This is exactly what `get_var` evaluates:

```cpp
ld ave = get_ave(L, R);
ld sum = ave * ave * len
       + query2(1, 1, n, L, R)
       - 2 * query1(1, 1, n, L, R) * ave;
return sum / len;
```

Since $S_1=len\cdot\overline a$, the same formula can also be simplified to

$$
\operatorname{Var}=\frac{S_2}{len}-\overline a^2.
$$

## Updating the two moments

Suppose every number in a node's interval is increased by $d$, and let its length be $len$.

The ordinary sum changes as

$$
S_1'=\sum_i(a_i+d)=S_1+len\cdot d.
$$

For the square sum, expand $(a_i+d)^2$:

$$
\begin{aligned}
S_2'
&=\sum_i(a_i+d)^2\\
&=\sum_i(a_i^2+2da_i+d^2)\\
&=S_2+2dS_1+len\cdot d^2.
\end{aligned}
$$

Therefore the lazy-tag application is

```cpp
inline void add_tag(int p, int pl, int pr, ld d) {
    tree2[p] += (pr - pl + 1) * d * d + 2 * d * tree1[p];
    tree1[p] += (pr - pl + 1) * d;
    tag[p] += d;
}
```

> [!warning] Update order matters
> `tree2[p]` must be updated before `tree1[p]`. The formula for the new square sum uses the **old** value of $S_1$. Updating `tree1[p]` first would incorrectly use $S_1'$ in the term $2dS_1$.

## Lazy-tag composition

`tag[p]` is the total addition that still needs to be passed to the children. Two pending updates by $x$ and then $y$ are equivalent to one update by $x+y$, so additive tags compose with

```cpp
tag[p] += d;
```

When descending, the same pending addition is applied to both children using their own interval lengths, after which the parent's tag is cleared.

Unlike the assignment tag in [[luogu P1558]], this tag accumulates rather than overwrites: painting twice keeps only the newest color, but adding twice must retain both additions.

## Invariant and correctness

> [!note] Segment-tree invariant
> For every node $p$, `tree1[p]` equals the current sum of its interval, `tree2[p]` equals the current square sum of its interval, and `tag[p]` equals the accumulated addition already reflected in that node but not yet propagated to its children.

The invariant holds after building because each leaf stores $a_i$ and $a_i^2$, while each internal node stores the sum of its children.

For a fully covered update, the derived formulas replace $S_1$ and $S_2$ with their correct values after adding $d$, and the lazy tag records the deferred child update. For partial coverage, `push_down` first synchronizes the children, recursion updates the covered pieces, and `push_up` reconstructs both parent sums. Thus updates preserve the invariant.

A range query decomposes the requested interval into disjoint segment-tree nodes. Adding their stored $S_1$ or $S_2$ values therefore returns the exact first or second moment of the query interval. The derived average and variance formulas then produce the required answers.

## Complexity

```text
Build:   O(n)
Update:  O(log n)
Query:   O(log n)
Space:   O(n)
```

An average needs one sum query. The current variance function performs three segment-tree queries—two for `tree1` and one for `tree2`—but this is still $O(\log n)$.

## Accepted code

> [!success]- My accepted code
> ```cpp
> #include<bits/stdc++.h>
> #define ls(p) (p)<<1
> #define rs(p) (p)<<1|1
> using namespace std;
> typedef double ld;
> const int N=1e5+10;
> int n,m;
> ld a[N],tree1[N<<2],tree2[N<<2],tag[N<<2];
> inline void push_up(int p){
>     tree1[p]=tree1[ls(p)]+tree1[rs(p)];
>     tree2[p]=tree2[ls(p)]+tree2[rs(p)];
> }
> inline void add_tag(int p,int pl,int pr,ld d){
>     tree2[p]+=(pr-pl+1)*d*d+2*d*tree1[p];
>     tree1[p]+=(pr-pl+1)*d;
>     tag[p]+=d;
> }
> inline void push_down(int p,int pl,int pr){
>     if(tag[p]==0) return;
>     int mid=(pl+pr)>>1;
>     add_tag(ls(p),pl,mid,tag[p]);
>     add_tag(rs(p),mid+1,pr,tag[p]);
>     tag[p]=0;
> }
> inline void build(int p,int pl,int pr){
>     if(pl==pr){
>         tree1[p]=a[pl];
>         tree2[p]=a[pl]*a[pl];
>         return;
>     }
>     int mid=(pl+pr)>>1;
>     build(ls(p),pl,mid);
>     build(rs(p),mid+1,pr);
>     push_up(p);
> }
> inline void update(int p,int pl,int pr,int L,int R,ld k){
>     if(L<=pl&&pr<=R){
>         add_tag(p,pl,pr,k);
>         return;
>     }
>     push_down(p,pl,pr);
>     int mid=(pl+pr)>>1;
>     if(L<=mid) update(ls(p),pl,mid,L,R,k);
>     if(mid<R) update(rs(p),mid+1,pr,L,R,k);
>     push_up(p);
> }
> inline ld query1(int p,int pl,int pr,int L,int R){
>     if(L<=pl&&pr<=R) return tree1[p];
>     push_down(p,pl,pr);
>     int mid=(pl+pr)>>1;
>     ld ans=0;
>     if(L<=mid) ans+=query1(ls(p),pl,mid,L,R);
>     if(R>mid) ans+=query1(rs(p),mid+1,pr,L,R);
>     return ans;
> }
> inline ld query2(int p,int pl,int pr,int L,int R){
>     if(L<=pl&&pr<=R) return tree2[p];
>     push_down(p,pl,pr);
>     int mid=(pl+pr)>>1;
>     ld ans=0;
>     if(L<=mid) ans+=query2(ls(p),pl,mid,L,R);
>     if(R>mid) ans+=query2(rs(p),mid+1,pr,L,R);
>     return ans;
> }
> inline ld get_ave(int L,int R){
>     return query1(1,1,n,L,R)/(R-L+1);
> }
> inline ld get_var(int L,int R){
>     ld ave=get_ave(L,R);
>     ld sum=ave*ave*(R-L+1)+query2(1,1,n,L,R)-2*query1(1,1,n,L,R)*ave;
>     return sum/(R-L+1);
> }
> int main(){
>     //freopen(".in","r",stdin);
>     //freopen(".out","r",stdout);
>     cin>>n>>m;
>     for(int i=1;i<=n;i++) cin>>a[i];
>     build(1,1,n);
>     while(m--){
>         int op;cin>>op;
>         if(op==1){
>             int x,y;ld k;cin>>x>>y>>k;
>             update(1,1,n,x,y,k);
>         }
>         else if(op==2){
>             int x,y;cin>>x>>y;
>             printf("%.4lf\n",get_ave(x,y));
>         }
>         else{
>             int x,y;cin>>x>>y;
>             printf("%.4lf\n",get_var(x,y));
>         }
>     }
>     return 0;
> }
> ```

## Related

- [[Segment Tree]] — the general range-query and lazy-propagation structure.
- [[luogu P1558]] — assignment tags and bitmask aggregation; compare its tag composition with this problem's additive tags.
- [[luogu P2572]] — a harder example with interacting cover and inversion tags plus nontrivial interval merging.
- [[luogu P7962]] — another use of variance identities, converting variance into square sums and pairwise distances.
- [[Data Structures]] and [[Mathematics]] — relevant indexes.
