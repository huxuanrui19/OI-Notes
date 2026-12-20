---
aliases:
  - "[SCOI2010] 序列操作"
  - 序列操作
  - Luogu P2572
  - P2572
tags:
  - data-structure
  - segment-tree
  - lazy-propagation
  - binary-sequence
  - range-assignment
  - range-inversion
  - longest-consecutive-run
  - luogu
indexes:
  - "[[Data Structures]]"
source: P2572
link: https://www.luogu.com.cn/problem/P2572
---

# P2572 [SCOI2010] 序列操作

> [!abstract] Problem summary
> Maintain a binary sequence under range assignment to $0$, range assignment to $1$, and range inversion. Answer the number of $1$s and the longest consecutive run of $1$s in a queried interval. Both $n$ and $m$ are at most $10^5$.

## Why a segment tree works

All five operations concern intervals, so a lazy segment tree is natural. Counting $1$s is directly additive, but the longest consecutive run cannot be obtained from only the two children's answers: the best run may cross their boundary.

For each bit $b\in\{0,1\}$, a node therefore needs:

- the longest prefix consisting only of $b$;
- the longest suffix consisting only of $b$;
- the longest consecutive run of $b$ anywhere in the interval.

The implementation compresses the prefix and suffix information by storing their bit values separately.

## Meaning of every node field

| Field | Meaning |
| --- | --- |
| `num` | number of $1$s in the interval |
| `maxn[b]` | longest consecutive run of bit $b$ |
| `ls`, `llen` | bit at the left endpoint and the length of its initial run |
| `rs`, `rlen` | bit at the right endpoint and the length of its final run |
| `flag` | whether the entire interval consists of one bit |
| `tag1` | pending cover: `-1` means none; otherwise assign every value to `0` or `1` |
| `tag2` | pending inversion |

For a leaf whose value is $x$:

```cpp
num = x;
maxn[x] = 1;
maxn[x ^ 1] = 0;
ls = rs = x;
llen = rlen = 1;
flag = 1;
```

## Merging two adjacent intervals

Let $X$ be the left interval and $Y$ the right interval.

### Number of ones

$$
\operatorname{ones}(X+Y)=\operatorname{ones}(X)+\operatorname{ones}(Y).
$$

### Longest run

For either bit $b$, the best run is one of three possibilities:

1. completely inside $X$;
2. completely inside $Y$;
3. the suffix of $X$ joined to the prefix of $Y$.

Thus

$$
mx_b(X+Y)=\max\left(mx_b(X),mx_b(Y),
\begin{cases}
suf(X)+pre(Y),&X.rs=Y.ls=b,\\
0,&\text{otherwise}.
\end{cases}\right)
$$

This is implemented by

```cpp
ans.maxn[bit] = max(x.maxn[bit], y.maxn[bit]);
if (x.rs == bit && y.ls == bit)
    ans.maxn[bit] = max(ans.maxn[bit], x.rlen + y.llen);
```

### Prefix and suffix

The merged prefix normally equals $X$'s prefix. It can extend into $Y$ only if all of $X$ is uniform and its bit equals $Y$'s left bit.

Symmetrically, the merged suffix extends from $Y$ into $X$ only if all of $Y$ is uniform and the boundary bits agree.

The merged interval is uniform exactly when both children are uniform and their bits agree.

> [!important] Merge order matters
> This merge is associative but not commutative: prefix and suffix depend on which interval is on the left. During a partial query, results must be merged in left-to-right order. The `mark` variable in `query2` ensures exactly that.

## Applying a cover tag

Covering a node of length $len$ with bit $b$ destroys all older information:

```text
num      = len if b = 1, otherwise 0
maxn[b]  = len
maxn[b^1]= 0
ls = rs  = b
llen = rlen = len
flag     = true
```

A cover also supersedes every pending operation below this node, so

```cpp
tag1 = b;
tag2 = 0;
```

## Applying an inversion tag

Inversion exchanges the roles of $0$ and $1$. Therefore:

```cpp
swap(maxn[0], maxn[1]);
num = len - num;
ls ^= 1;
rs ^= 1;
```

The run lengths and `flag` do not change: inversion changes each bit's value but not the boundaries between equal and unequal adjacent bits.

The lazy-tag update depends on whether a cover is already pending:

- if `tag1 != -1`, toggle the covered bit with `tag1 ^= 1`;
- otherwise, toggle the inversion tag with `tag2 ^= 1`.

Because two inversions cancel, `tag2` is a Boolean parity rather than a counter.

## Lazy-tag composition

Reading a row as the old pending operation and a column as the new operation:

| Old tag | New `cover 0` | New `cover 1` | New `flip` |
| --- | --- | --- | --- |
| none | `cover 0` | `cover 1` | `flip` |
| `cover 0` | `cover 0` | `cover 1` | `cover 1` |
| `cover 1` | `cover 0` | `cover 1` | `cover 0` |
| `flip` | `cover 0` | `cover 1` | none |

The implementation keeps tags in a canonical form:

- a node has either a cover tag or an inversion tag, never both;
- a new cover clears inversion;
- inversion toggles an existing cover instead of creating a second tag.

Consequently, `push_down` only needs to propagate one kind of operation.

## Correctness proof

> [!note] Lemma 1 — Merge correctness
> Merging two adjacent valid node summaries produces a valid summary for their union.

The number of $1$s is the sum of the two child counts. For each bit, every consecutive run lies wholly in one child or crosses the boundary, in which case it is exactly the left child's suffix followed by the right child's prefix. The prefix can cross the boundary only when the complete left child is uniform; the suffix argument is symmetric. Finally, the union is uniform exactly when both children are uniform with the same bit. Hence every merged field is correct.

> [!note] Lemma 2 — Lazy-operation correctness
> `addtag1` and `addtag2` transform every stored field and pending tag exactly as the corresponding sequence operation would.

A cover makes the entire interval one known bit, so all counts and runs follow directly from its length and any previous tag is irrelevant. An inversion bijectively exchanges zeros and ones, so their maximum-run values swap, endpoint bits toggle, and the one count becomes $len-num$. Cover and inversion tags compose according to the table above. Thus both functions preserve the meaning of the node summary and its deferred operation.

> [!note] Theorem
> Every query returns the required answer after any sequence of updates.

Initially, leaves are correct and Lemma 1 makes every internal node correct. Every update applies a correct lazy operation to fully covered nodes; before descending through partial coverage, `push_down` applies the same operation to both children, after which Lemma 1 rebuilds their ancestors. Therefore all summaries remain correct. A query merges a left-to-right partition of its requested interval, so Lemma 1 proves that the resulting `num` and `maxn[1]` are exactly the number of ones and longest consecutive run of ones.

## Complexity

Each update or query visits $O(\log n)$ segment-tree nodes and performs constant work per node.

```text
Build:  O(n)
Update: O(log n)
Query:  O(log n)
Space:  O(n)
```

## Why the implementation is long

The algorithm itself is only “merge summaries, compose tags, recurse.” Most of the 185 lines implement the summary fields explicitly.

The code could be shortened without changing the algorithm by:

- using one `Info` structure for both tree nodes and query results;
- writing one `merge(Info, Info)` function and calling it from both `push_up` and `query`;
- combining `update1` and `update2` into one update function that receives an operation type;
- storing interval length in the node so tag functions do not need both endpoints.

Keeping the operations separate, however, makes each state change explicit and is perfectly reasonable for an accepted implementation.

## Accepted code

> [!success]- My accepted code
> ```cpp
> #include<bits/stdc++.h>
> #define ls(p) (p)<<1
> #define rs(p) (p)<<1|1
> using namespace std;
> typedef long long ll;
> const int N=1e5+10;
> int n,m,a[N];
> struct node{
>     int num,tag1,tag2;
>     int maxn[2],ls,llen,rs,rlen,flag;
>     void init(int x){
>         num=x;
>         tag1=-1;tag2=0;flag=1;
>         maxn[x]=1;maxn[x^1]=0;
>         llen=rlen=1;ls=rs=x;
>     }
> }tree[N<<2];
> struct res{
>     int maxn[2],ls,llen,rs,rlen,flag;
>     void init(node x){
>         maxn[0]=x.maxn[0],maxn[1]=x.maxn[1];
>         ls=x.ls,rs=x.rs;
>         llen=x.llen,rlen=x.rlen,flag=x.flag;
>     }
> };
> res merge(res x,res y){
>     res ans;
>     for(int bit=0;bit<2;bit++){
>         ans.maxn[bit]=max(x.maxn[bit],y.maxn[bit]);
>         if(x.rs==bit&&y.ls==bit)
>             ans.maxn[bit]=max(ans.maxn[bit],x.rlen+y.llen);
>     }
>     int flag=0;
>     if(x.flag&&y.flag){
>         if(x.rs==y.ls) flag=1;
>         else flag=0;
>     }
>     else flag=0;
>     ans.flag=flag;
>     if(x.flag==1){
>         if(x.ls==y.ls) ans.ls=x.ls,ans.llen=x.llen+y.llen;
>         else ans.ls=x.ls,ans.llen=x.llen;
>     }
>     else ans.ls=x.ls,ans.llen=x.llen;
>     if(y.flag==1){
>         if(y.rs==x.rs) ans.rs=y.rs,ans.rlen=y.rlen+x.rlen;
>         else ans.rs=y.rs,ans.rlen=y.rlen;
>     }
>     else ans.rs=y.rs,ans.rlen=y.rlen;
>     return ans;
> }
> inline void push_up(int p){
>     tree[p].num=tree[ls(p)].num+tree[rs(p)].num;
>     for(int bit=0;bit<2;bit++){
>         tree[p].maxn[bit]=max(tree[ls(p)].maxn[bit],tree[rs(p)].maxn[bit]);
>         if(tree[ls(p)].rs==bit&&tree[rs(p)].ls==bit)
>             tree[p].maxn[bit]=max(tree[p].maxn[bit],tree[ls(p)].rlen+tree[rs(p)].llen);
>     }
>     int flag=0;
>     if(tree[ls(p)].flag&&tree[rs(p)].flag){
>         if(tree[ls(p)].rs==tree[rs(p)].ls) flag=1;
>         else flag=0;
>     }
>     else flag=0;
>     tree[p].flag=flag;
>     if(tree[ls(p)].flag==1){
>         if(tree[ls(p)].ls==tree[rs(p)].ls) tree[p].ls=tree[ls(p)].ls,tree[p].llen=tree[ls(p)].llen+tree[rs(p)].llen;
>         else tree[p].ls=tree[ls(p)].ls,tree[p].llen=tree[ls(p)].llen;
>     }
>     else tree[p].ls=tree[ls(p)].ls,tree[p].llen=tree[ls(p)].llen;
>     if(tree[rs(p)].flag==1){
>         if(tree[rs(p)].rs==tree[ls(p)].rs) tree[p].rs=tree[rs(p)].rs,tree[p].rlen=tree[rs(p)].rlen+tree[ls(p)].rlen;
>         else tree[p].rs=tree[rs(p)].rs,tree[p].rlen=tree[rs(p)].rlen;
>     }
>     else tree[p].rs=tree[rs(p)].rs,tree[p].rlen=tree[rs(p)].rlen;
> }
> inline void addtag1(int p,int pl,int pr,int num){
>     tree[p].tag2=0;tree[p].tag1=num;
>     tree[p].flag=1;
>     tree[p].maxn[num]=pr-pl+1;tree[p].maxn[num^1]=0;
>     tree[p].num=(pr-pl+1)*(num==1);
>     tree[p].ls=tree[p].rs=num;
>     tree[p].llen=tree[p].rlen=(pr-pl+1);
> }
> inline void addtag2(int p,int pl,int pr){
>     swap(tree[p].maxn[0],tree[p].maxn[1]);
>     if(tree[p].tag1!=-1){
>         tree[p].tag1^=1;
>         tree[p].ls^=1;tree[p].rs^=1;
>     }
>     else{
>         tree[p].tag2^=1;
>         tree[p].ls^=1;tree[p].rs^=1;
>     }
>     tree[p].num=(pr-pl+1)-tree[p].num;
> }
> inline void push_down(int p,int pl,int pr){
>     if(tree[p].tag1==-1&&tree[p].tag2==0) return;
>     if(tree[p].tag1!=-1){
>         int mid=(pl+pr)>>1;
>         addtag1(ls(p),pl,mid,tree[p].tag1);
>         addtag1(rs(p),mid+1,pr,tree[p].tag1);
>     }
>     else{
>         int mid=(pl+pr)>>1;
>         addtag2(ls(p),pl,mid);
>         addtag2(rs(p),mid+1,pr);
>     }
>     tree[p].tag1=-1;tree[p].tag2=0;
> }
> void build(int p,int pl,int pr){
>     if(pl==pr){
>         tree[p].init(a[pl]);
>         return;
>     }
>     int mid=(pl+pr)>>1;
>     build(ls(p),pl,mid);
>     build(rs(p),mid+1,pr);
>     push_up(p);
>     tree[p].tag1=-1;tree[p].tag2=0;
> }
> void update1(int p,int pl,int pr,int L,int R,int num){
>     if(L<=pl&&pr<=R){
>         addtag1(p,pl,pr,num);
>         return;
>     }
>     push_down(p,pl,pr);
>     int mid=(pl+pr)>>1;
>     if(mid>=L) update1(ls(p),pl,mid,L,R,num);
>     if(mid<R) update1(rs(p),mid+1,pr,L,R,num);
>     push_up(p);
> }
> void update2(int p,int pl,int pr,int L,int R){
>     if(L<=pl&&pr<=R){
>         addtag2(p,pl,pr);
>         return;
>     }
>     push_down(p,pl,pr);
>     int mid=(pl+pr)>>1;
>     if(mid>=L) update2(ls(p),pl,mid,L,R);
>     if(mid<R) update2(rs(p),mid+1,pr,L,R);
>     push_up(p);
> }
> ll query1(int p,int pl,int pr,int L,int R){
>     if(L<=pl&&pr<=R){
>         return tree[p].num;
>     }
>     push_down(p,pl,pr);
>     int mid=(pl+pr)>>1,ans=0;
>     if(L<=mid) ans+=query1(ls(p),pl,mid,L,R);
>     if(R>mid) ans+=query1(rs(p),mid+1,pr,L,R);
>     return ans;
> }
> res query2(int p,int pl,int pr,int L,int R){
>     res ans;
>     if(L<=pl&&pr<=R){
>         ans.init(tree[p]);
>         return ans;
>     }
>     push_down(p,pl,pr);
>     int mid=(pl+pr)>>1,mark=0;
>     if(L<=mid) mark=1,ans=query2(ls(p),pl,mid,L,R);
>     if(R>mid){
>         if(mark==1) ans=merge(ans,query2(rs(p),mid+1,pr,L,R));
>         else ans=query2(rs(p),mid+1,pr,L,R);
>     }
>     return ans;
> }
> int main(){
>     //freopen(".in","r",stdin);
>     //freopen(".out","r",stdout);
>     ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
>     cin>>n>>m;
>     for(int i=1;i<=n;i++) cin>>a[i];
>     build(1,1,n);
>     for(int i=1;i<=m;i++){
>         int opt,l,r;
>         cin>>opt>>l>>r;l++,r++;
>         if(opt<=1) update1(1,1,n,l,r,opt);
>         else if(opt==2) update2(1,1,n,l,r);
>         else if(opt==3) cout<<query1(1,1,n,l,r)<<"\n";
>         else if(opt==4) cout<<query2(1,1,n,l,r).maxn[1]<<"\n";
>     }
>     return 0;
> }
> ```

## Implementation details worth remembering

- The problem uses zero-based indices; `l++, r++` converts them to the tree's one-based indexing.
- Cover has priority over all earlier pending operations because it replaces the entire interval.
- Flipping a covered interval should toggle the cover value, not leave both tags active.
- A partial longest-run query must merge returned summaries from left to right.
- Tracking information for both bits makes inversion a constant-time swap.

## Related

- [[Segment Tree]] — the general structure and lazy-propagation pattern.
- [[luogu P1558]] — a simpler range-assignment tag with bitmask aggregation.
- [[luogu P1471]] — additive lazy tags and multi-field interval summaries.
- [[Data Structures]] — data-structure index.

