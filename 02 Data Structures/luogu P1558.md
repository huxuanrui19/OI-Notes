---
aliases:
  - 色板游戏
  - Luogu P1558
  - P1558
tags:
  - data-structure
  - segment-tree
  - lazy-propagation
  - bitmask
  - range-assignment
  - luogu
indexes:
  - "[[Data Structures]]"
  - "[[C++ and Tools]]"
source: P1558
link: https://www.luogu.com.cn/problem/P1558
---

# P1558 色板游戏

> [!abstract] Problem summary
> A board of length $L$ initially has color $1$. Support painting every position in an interval with one color and querying how many distinct colors occur in an interval. There are at most $30$ colors and $10^5$ operations.

## Core idea: represent a color set with bits

Because $T\le 30$, the set of colors in an interval fits in one integer mask. Let bit $c$ represent color $c$:

$$
\operatorname{mask}(c)=1\ll c.
$$

For a segment-tree node $p$, `tree[p]` is the bitwise OR of the colors present in its interval. Therefore two children are merged with

```cpp
tree[p] = tree[p << 1] | tree[p << 1 | 1];
```

After querying an interval, the number of distinct colors is the number of set bits in its mask:

```cpp
__builtin_popcount(mask)
```

The code uses bits $1$ through $30$ rather than bits $0$ through $29$. This still fits in the low 31 bits, so `__builtin_popcount` is sufficient here.

## Segment tree with lazy range assignment

The two operations become:

- `C A B C`: assign the mask `1LL << C` to every point in $[A,B]$;
- `P A B`: OR the masks covering $[A,B]$, then count their set bits.

`tag[p]` stores a pending color assignment for the whole interval of node $p$. A tag of `0` means that there is no pending assignment. This sentinel is safe because valid colors are numbered from $1$.

```cpp
inline void add_tag(int p, int color) {
    tag[p] = color;
    tree[p] = 1LL << color;
}
```

Assignment tags **overwrite** older tags rather than accumulating. If a whole interval is painted color $c$, every previous color in that interval disappears, so its mask becomes exactly `1LL << c`.

Before descending from a tagged node, propagate the assignment to both children:

```cpp
inline void push_down(int p) {
    if (tag[p] == 0) return;
    add_tag(p << 1, tag[p]);
    add_tag(p << 1 | 1, tag[p]);
    tag[p] = 0;
}
```

## Invariant and correctness

> [!note] Segment-tree invariant
> For every node $p$, `tree[p]` contains exactly the colors currently appearing in the interval represented by $p$. If `tag[p] != 0`, the entire interval has that one color and the same assignment is waiting to be propagated to its children.

The invariant is true after building because every leaf starts with color $1$, and every internal node is the OR of its children.

For an update that fully covers a node, `add_tag` replaces its mask with the new single color and records the pending assignment. For partial coverage, `push_down` first makes the children consistent, recursion updates the covered parts, and `push_up` restores the parent as the OR of its children. Thus every update preserves the invariant.

For a query, every fully covered node contributes exactly the set of colors in its interval. The queried pieces are disjoint and cover the requested range, so OR-ing their masks gives exactly the colors occurring in that range. `popcount` therefore returns the required number of distinct colors.

## Complexity

```text
Build:  O(L)
Update: O(log L)
Query:  O(log L)
Space:  O(L)
```

Bitwise OR and population count are constant-time operations on a fixed-width integer.

## Accepted code

> [!success]- My accepted code
> ```cpp
> #include<bits/stdc++.h>
> #define ls(p) (p)<<1
> #define rs(p) (p)<<1|1
> #define cal __builtin_popcount
> using namespace std;
> typedef long long ll;
> const int N=1e5+10,M=35;
> int n,t,q;
> ll tree[N<<2],tag[N<<2];
> inline void push_up(int p){
>     tree[p]=tree[ls(p)]|tree[rs(p)];
> }
> inline void add_tag(int p,int d){
>     tag[p]=d;
>     tree[p]=1ll<<d;
> }
> inline void push_down(int p){
>     if(tag[p]==0) return;
>     add_tag(ls(p),tag[p]);
>     add_tag(rs(p),tag[p]);
>     tag[p]=0;
> }
> void build(int p,int pl,int pr){
>     if(pl==pr){
>         tree[p]=1ll<<(1);
>         return;
>     }
>     int mid=(pl+pr)>>1;
>     build(ls(p),pl,mid);
>     build(rs(p),mid+1,pr);
>     push_up(p);
> }
> void update(int p,int pl,int pr,int L,int R,int d){
>     if(L<=pl&&pr<=R){
>         add_tag(p,d);
>         return;
>     }
>     push_down(p);
>     int mid=(pl+pr)>>1;
>     if(mid>=L) update(ls(p),pl,mid,L,R,d);
>     if(mid<R) update(rs(p),mid+1,pr,L,R,d);
>     push_up(p);
> }
> ll query(int p,int pl,int pr,int L,int R){
>     if(L<=pl&&pr<=R){
>         return tree[p];
>     }
>     push_down(p);
>     int mid=(pl+pr)>>1;ll ans=0;
>     if(mid>=L) ans|=query(ls(p),pl,mid,L,R);
>     if(mid<R) ans|=query(rs(p),mid+1,pr,L,R);
>     return ans;
> }
> int main(){
>     //freopen(".in","r",stdin);
>     //freopen(".out","r",stdout);
>     ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
>     cin>>n>>t>>q;
>     build(1,1,n);
>     for(int i=1;i<=q;i++){
>         char ch;cin>>ch;
>         if(ch=='C'){
>             int a,b,c;cin>>a>>b>>c;
>             if(a>b) swap(a,b);
>             update(1,1,n,a,b,c);
>         }
>         else{
>             int a,b;cin>>a>>b;
>             if(a>b) swap(a,b);
>             cout<<cal(query(1,1,n,a,b))<<"\n";
>         }
>     }
>     return 0;
> }
> ```

## Related

- [[Segment Tree]] — the general range-query and lazy-propagation structure.
- [[C++ __builtin Functions#__builtin_popcount count set bits|C++ `__builtin_popcount`]] — counting the colors represented by a mask.
- [[Data Structures]] — data-structure index.

