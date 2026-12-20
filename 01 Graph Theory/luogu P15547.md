---
aliases:
  - White Windmill
  - Luogu P15547
  - P15547
tags:
  - graph
  - bfs
  - bipartite-graph
  - cycle
  - luogu
indexes:
  - "[[Graph Theory]]"
source: P15547
link: https://www.luogu.com.cn/problem/P15547
---

# P15547 "White Windmill"

## Key Points Of The Problem

Two people move on an undirected graph. Every second, both of them must move along one edge to an adjacent vertex.

- Rita may "turn back" at most once. Turning back means using the same edge as in her previous move.
- Lyriena may never turn back.
- They want to move forever, and after some time, their two pieces must always stay on two adjacent vertices.

The graph may be disconnected and may contain multiple edges. It has no self-loops.

## Core Conclusion

Only the connected component containing `x` matters.

The answer is `Yes` if and only if:

1. `x` and `y` are in the same connected component;
2. this connected component contains at least one cycle;
3. if this connected component is bipartite, then `x` and `y` must be in different color classes.

In short:

```text
different components -> No
same component but it is a tree -> No
same component and it has an odd cycle -> Yes
same component, bipartite, and has a cycle -> Yes only when x and y are on different sides
```

## Why This Works

### 1. Why A Cycle Is Necessary

Lyriena is not allowed to turn back.

If she moves inside a tree, then because a tree has no cycle, any path without turning back must eventually reach a leaf. At a leaf, the only possible next move is to go back along the same edge, which is forbidden.

So infinite movement requires a cycle in the connected component.

The opposite direction is also useful: if the component has a cycle, Lyriena can first walk to the cycle, then keep moving around the cycle forever. Multiple edges also count: two different edges between the same pair of vertices form a cycle of length `2`.

### 2. Why Connectivity Is Necessary

Each piece always stays inside its initial connected component.

If `x` and `y` are not connected, the two pieces can never eventually stay on the two ends of one edge.

### 3. The Parity Restriction In Bipartite Graphs

In a bipartite graph, every move changes the side of the bipartition.

Because both people move at the same time, the relation

```text
whether x and y are on the same side
```

never changes.

But in a bipartite graph, every edge connects two vertices on different sides. Therefore, if `x` and `y` start on the same side, they can never become adjacent after the same number of moves.

If `x` and `y` start on different sides and the component has a cycle, they can eventually move so that one person is always one edge behind the other on a cycle.

### 4. Why Non-Bipartite Graphs Have No Such Restriction

A non-bipartite graph contains an odd cycle.

An odd cycle allows us to change the parity of a path length. Therefore the fixed same-side/different-side restriction from bipartite graphs disappears.

So if the component is non-bipartite, then being connected and having a cycle is enough.

## Algorithm

Run BFS from `x`, scanning only the connected component of `x`.

During the BFS:

1. color vertices to test whether the component is bipartite;
2. count the number of vertices in this component as `vertex_cnt`;
3. count the sum of degrees as `edge_sum`, so the number of edges is `edge_sum / 2`.

After BFS:

```cpp
if (col[y] == 0) return false;                 // y is not in x's component
if (edge_sum / 2 < vertex_cnt) return false;   // no cycle
if (bipartite && col[x] == col[y]) return false;
return true;
```

For a connected undirected graph:

```text
has a cycle <=> number of edges >= number of vertices
tree        <=> number of edges = number of vertices - 1
```

That is why `edge_sum / 2 >= vertex_cnt` means the component contains a cycle.

## Bugs In The Original Code

1. In `bfs()`, the code used `if (mark[u] == 1) continue;`.
   Since `u` was marked immediately after being popped from the queue, every neighbor was skipped. The BFS could not actually expand.

2. In `dfs2()`, the code returned immediately after checking the first uncolored neighbor.
   This means only one DFS branch was checked, so many edges were ignored when testing bipartiteness.

3. `deg` and `siz` were global variables but were not reset before each test case.
   This causes data from previous test cases to affect later test cases.

4. `mark` was not cleared in `cle()`.
   This also causes wrong BFS behavior across multiple test cases.

5. Recursive DFS is risky for `n <= 10^6`.
   A long chain can cause stack overflow. Iterative BFS is safer.

6. In the non-bipartite case, the answer should not depend on `dist(x, y) % 2`.
   Once there is an odd cycle, the parity restriction disappears.

## Complexity

For each test case, the algorithm scans only the connected component containing `x`.

```text
Time complexity: O(number of vertices + number of edges)
Memory complexity: O(number of vertices + number of edges)
```

The constraints are:

```text
sum n <= 10^6
sum m <= 2 * 10^6
```

So this approach fits the limits.

# code

> [!example]- P15547-1.cpp(recursive dfs)
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e6+10;
> int id,t,n,m,x,y;
> vector<int> g[N];
> int deg,siz,flag,col[N];
> void dfs2(int x,int c){
> 	siz++;
> 	deg+=g[x].size();
> 	col[x]=c;
> 	for(auto d:g[x]){
> 		if(col[d]==0) dfs2(d,-c);
> 		else if(col[d]==c) flag=0;
> 	}
> }
> void cle(){
> 	for(int i=1;i<=n;i++) g[i].clear();
> 	memset(col,0,sizeof(col));
>     deg=siz=0;
> }
> int main(){
> 	//freopen(".in","r",stdin);
> 	//freopen(".out","w",stdout);
> 	ios::sync_with_stdio(false);
> 	cin.tie(NULL);cout.tie(NULL);
> 	cin>>id>>t;
> 	while(t--){
> 		cin>>n>>m>>x>>y;
> 		for(int i=1;i<=m;i++){
> 			int u,v;cin>>u>>v;
> 			g[u].push_back(v);
> 			g[v].push_back(u);
> 		}
> 		flag=1;dfs2(x,1);deg/=2;
> 		if(col[y]==0) cout<<"No\n";
> 		else if(deg<siz) cout<<"No\n";
> 		else if(flag&&col[x]==col[y]) cout<<"No\n";
> 		else cout<<"Yes\n";
> 		cle();
> 	}
> 	return 0;
> }
> ```

> [!success]- P15547.cp(bfs avoid stack overflow)
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> 
> const int N=1e6+10;
> 
> int id,t,n,m,x,y;
> vector<int> g[N];
> int col[N];
> 
> bool solve(){
> 	queue<int> q;
> 	ll vertex_cnt=0,edge_sum=0;
> 	bool bipartite=true;
> 
> 	col[x]=1;
> 	q.push(x);
> 
> 	while(!q.empty()){
> 		int u=q.front();
> 		q.pop();
> 		vertex_cnt++;
> 		edge_sum+=g[u].size();
> 
> 		for(int v:g[u]){
> 			if(col[v]==0){
> 				col[v]=-col[u];
> 				q.push(v);
> 			}
> 			else if(col[v]==col[u]){
> 				bipartite=false;
> 			}
> 		}
> 	}
> 
> 	if(col[y]==0) return false;
> 	if(edge_sum/2<vertex_cnt) return false;
> 	if(bipartite&&col[x]==col[y]) return false;
> 	return true;
> }
> 
> void cle(){
> 	for(int i=1;i<=n;i++){
> 		g[i].clear();
> 		col[i]=0;
> 	}
> }
> 
> int main(){
> 	//freopen(".in","r",stdin);
> 	//freopen(".out","w",stdout);
> 	ios::sync_with_stdio(false);
> 	cin.tie(NULL);cout.tie(NULL);
> 
> 	cin>>id>>t;
> 	while(t--){
> 		cin>>n>>m>>x>>y;
> 		for(int i=1;i<=m;i++){
> 			int u,v;
> 			cin>>u>>v;
> 			g[u].push_back(v);
> 			g[v].push_back(u);
> 		}
> 
> 		cout<<(solve()?"Yes":"No")<<'\n';
> 		cle();
> 	}
> 	return 0;
> }
> ```
