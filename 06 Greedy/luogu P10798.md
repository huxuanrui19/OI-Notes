---
aliases:
  - 「CZOI-R1」消除威胁
  - Luogu P10798
  - P10798
tags:
  - greedy
  - counting
  - sparse-table
  - range-maximum-query
  - luogu
indexes:
  - "[[Greedy]]"
  - "[[Data Structures]]"
source: P10798
link: https://www.luogu.com.cn/problem/P10798
---

# P10798 「CZOI-R1」消除威胁

> [!abstract] Problem summary
> An interval $[l,r]$ is a threat when $l<r$, $A_l=A_r$, and every $i\in[l,r]$ satisfies $|A_i|\le |A_l|$. We may independently replace any $A_i$ with $-A_i$. Find the minimum possible number of threat intervals.

## Separate the problem by absolute value

Changing a sign never changes an absolute value. Fix some $x\ge0$ and consider only positions satisfying $|A_i|=x$.

Two such positions can be the endpoints of a threat exactly when:

1. they receive the same final sign;
2. no element of absolute value greater than $x$ lies between them.

Therefore, positions of absolute value $x$ are split into independent blocks by elements with absolute value greater than $x$. If one block contains $k$ occurrences of $x$, every pair of occurrences assigned the same sign forms a threat.

## Optimal signs inside one block

For $x>0$, suppose $u$ occurrences are made positive and $k-u$ are made negative. The number of threats contributed by this block is
$$
\binom u2+\binom{k-u}2.
$$

This convex expression is minimized when the two groups are as balanced as possible:
$$
u=\left\lfloor\frac k2\right\rfloor
\quad\text{or}\quad
u=\left\lceil\frac k2\right\rceil.
$$

Thus the minimum contribution is
$$
\binom{\lfloor k/2\rfloor}{2}
+\binom{\lceil k/2\rceil}{2}.
$$

For $x=0$, changing the sign has no effect because $-0=0$. All $k$ occurrences remain equal, so the contribution is simply
$$
\binom k2.
$$

## Finding the blocks

The code builds a sparse table over $|A_i|$, allowing a range maximum query in $O(1)$.

For every absolute value $x$, the hash map stores:

- how many occurrences are in its current block;
- the position of the first occurrence of that block.

When the next occurrence appears at position $i$, query the maximum absolute value from the stored start position through $i$:

- if the maximum is at most $x$, no separator exists and this occurrence joins the block;
- if the maximum is greater than $x$, finish the old block and start a new one at $i$.

After the scan, add the contribution of every unfinished block.

## Correctness proof

> [!note] Lemma 1
> Two occurrences with absolute value $x$ can form a threat after sign changes if and only if they are in the same block and receive the same sign.

Being in the same block means that no intervening absolute value exceeds $x$, which is exactly the interval-maximum requirement. Equal signs make the two endpoint values equal. Both conditions are necessary and sufficient.

> [!note] Lemma 2
> For a nonzero block of size $k$, splitting the signs as evenly as possible minimizes its number of threats.

If the two group sizes differ by at least two, moving one element from the larger group to the smaller changes the count by
$$
\binom{u-1}{2}+\binom{v+1}{2}
-\binom u2-\binom v2
=v-u+1<0.
$$
Hence an unbalanced split cannot be optimal. A split whose sizes differ by at most one is therefore optimal.

> [!note] Theorem
> The algorithm returns the minimum possible number of threats.

By Lemma 1, threats occur only between equal-absolute-value positions in the same block. Choices in different blocks do not interact. Lemma 2 gives the minimum for every nonzero block, while zero has only one possible sign. Summing these independent minima gives the global minimum.

## Complexity

Building the sparse table takes $O(n\log n)$ time. Every later range query is $O(1)$.

```text
Time:  O(n log n)
Space: O(n log n)
```

## Code

> [!success]- Accepted code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=5e5+10,M=25;
> int n,a[N],LOG2[N],st[N][M];
> void build(){
> 	LOG2[0]=-1;for(int i=1;i<=n;i++) LOG2[i]=LOG2[i>>1]+1;
> 	for(int i=1;i<=n;i++) st[i][0]=abs(a[i]);
> 	for(int j=1;j<M;j++){
> 		for(int i=1;i+(1<<j)-1<=n;i++){
> 			st[i][j]=max(st[i][j-1],st[i+(1<<(j-1))][j-1]);
> 		}
> 	}
> 	return;
> }
> inline int query(int l,int r){
> 	int p=LOG2[r-l+1];
> 	return max(st[l][p],st[r-(1<<p)+1][p]);
> }
> inline ll cal(ll x){
> 	return x*(x-1)/2;
> }
> unordered_map<int,pair<int,int> > mp;
> int main(){
> 	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
> 	cin>>n;
> 	for(int i=1;i<=n;i++) cin>>a[i];
> 	build();ll ans=0;
> 	for(int i=1;i<=n;i++){
> 		if(!mp.count(abs(a[i]))){
> 			mp[abs(a[i])].first=1;
> 			mp[abs(a[i])].second=i;
> 		}
> 		else{
> 			ll mi=query(mp[abs(a[i])].second,i);
> 			if(mi>abs(a[i])){
> 				if(a[i]==0) ans+=cal(mp[abs(a[i])].first);
> 				else ans+=cal(mp[abs(a[i])].first/2)+cal(mp[abs(a[i])].first-mp[abs(a[i])].first/2);
> 				mp[abs(a[i])].first=1;mp[abs(a[i])].second=i;
> 			}
> 			else mp[abs(a[i])].first++;
> 		}
> 	}
> 	for(auto d:mp){
> 		auto dd=d.second;
> 		if(dd.first<=1) continue;
> 		if(a[dd.second]==0) ans+=cal(dd.first);
> 		else ans+=cal(dd.first/2)+cal(dd.first-dd.first/2);
> 	}
> 	cout<<ans;
> 	return 0;
> }
> ```
