---
aliases:
  - 最长异或路径
  - Luogu P4551
  - P4551
tags:
  - graph
  - tree
  - bitwise-xor
  - binary-trie
  - luogu
indexes:
  - "[[Graph Theory]]"
  - "[[Data Structures]]"
source: P4551
link: https://www.luogu.com.cn/problem/P4551
---

# P4551 最长异或路径

> [!abstract] Problem summary
> Given an edge-weighted tree, find the maximum XOR sum of the unique path between any two vertices.

## Turn a tree path into two root paths

Root the tree at vertex $1$ and define
$$
d_u=\bigoplus_{e\in\operatorname{path}(1,u)}w_e.
$$

For any two vertices $u,v$, the edges from the root to their lowest common ancestor occur in both $d_u$ and $d_v$, so they cancel under XOR. Hence
$$
\operatorname{xorPath}(u,v)=d_u\oplus d_v.
$$

After one DFS computes every $d_u$, the tree problem becomes: among all pairs of numbers in $d_1,\dots,d_n$, find the maximum XOR value.

## Binary trie

Insert every $d_u$ into a binary trie from bit $30$ down to bit $0$. To maximize $x\oplus y$, process the bits from high to low:

- if the current bit of $x$ is $b$, first try to move to a trie child with bit $1-b$;
- if that child exists, this answer bit becomes $1$;
- otherwise, move to the child with bit $b$.

Choosing an opposite bit greedily is optimal because a higher answer bit is more valuable than all lower bits combined.

## Correctness proof

> [!note] Lemma 1
> The XOR value of the path between $u$ and $v$ equals $d_u\oplus d_v$.

The shared root-to-LCA edges appear twice and cancel, while every edge belonging only to the $u$-$v$ path appears once.

> [!note] Lemma 2
> `query(x)` returns the maximum value of $x\oplus y$ over all values $y$ stored in the trie.

At each bit, the query chooses the opposite bit whenever possible. This makes the most significant not-yet-fixed answer bit equal to $1$. Any alternative would make that bit $0$, and no choices on lower bits could compensate for the loss. Applying this argument from high to low proves the greedy query is optimal.

> [!note] Theorem
> The algorithm outputs the maximum XOR path value in the tree.

By Lemma 1, every path value is the XOR of two stored root distances. By Lemma 2, querying every $d_u$ finds its best partner. Taking the maximum over all queries therefore examines the optimum pair.

## Complexity

There are $31$ relevant bits because every edge weight is less than $2^{31}$.

```text
Time:  O(31n) = O(n)
Space: O(31n) = O(n)
```

## Code

> [!success]- Accepted code
> ```cpp
> #include<bits/stdc++.h>
> #define pii pair<int,ll>
> using namespace std;
> typedef long long ll;
> const int N=1e5+10;
> int n,tot,dis[N],tree[N*35][2];
> vector<pii> g[N];
> void insert(int num){
> 	int p=0;
> 	for(int i=30;i>=0;i--){
> 		int cnt=(num>>i)&1;
> 		if(tree[p][cnt]==0) tree[p][cnt]=++tot;
> 		p=tree[p][cnt];
> 	}
> 	return;
> }
> int query(int num){
> 	int p=0,ans=0; 
> 	for(int i=30;i>=0;i--){
> 		int cnt=(num>>i)&1;
> 		if(tree[p][1^cnt]){
> 			ans|=(1<<i);
> 			p=tree[p][1^cnt];
> 		}
> 		else p=tree[p][cnt];
> 	}
> 	return ans;
> }
> void dfs(int u,int fa,int val){
> 	dis[u]=dis[fa]^val;
> 	for(auto d:g[u]){
> 		if(d.first==fa) continue;
> 		dfs(d.first,u,d.second);
> 	}
> }
> int main(){
> 	//freopen(".in","r",stdin);
> 	//freopen(".out","w",stdout);
> 	ios::sync_with_stdio(false);
> 	cin.tie(NULL);cout.tie(NULL);
> 	cin>>n;
> 	for(int i=1,u,v,w;i<n;i++){
> 		cin>>u>>v>>w;
> 		g[u].push_back({v,w});
> 		g[v].push_back({u,w});
> 	}
> 	dfs(1,0,0);int ans=0;
> 	for(int i=1;i<=n;i++) insert(dis[i]);
> 	for(int i=1;i<=n;i++) ans=max(ans,query(dis[i]));
> 	cout<<ans;
> 	return 0;
> }
> ```
