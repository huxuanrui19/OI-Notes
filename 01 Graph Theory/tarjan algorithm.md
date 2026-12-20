---
aliases:
  - Tarjan Algorithm
  - Tarjan's Algorithm
tags:
  - graph
  - connectivity
  - tarjan
  - strongly-connected-components
  - biconnected-components
  - articulation-points
  - bridges
indexes:
  - "[[Graph Theory]]"
  - "[[Data Structures]]"
---

# Tarjan's Algorithm

Tarjan's algorithm refers here to the family of algorithms used to analyze graph connectivity.

> [!warning]
> Always distinguish between directed and undirected edges when applying a Tarjan algorithm. The definitions and update rules are different.

## Contents

1. [Basic definitions](#1.%20Basic%20definitions)
2. [Strongly connected components](#2.%20Strongly%20connected%20components%20%28SCC%29)
3. [Articulation points and bridges](#3.%20Articulation%20points%20and%20bridges)
4. [Vertex- and edge-biconnected components](#4.%20Vertex-%20and%20edge-biconnected%20components)
5. [Component contraction](#5.%20Component%20contraction)
6. [Applications and example problems](#6.%20Applications%20and%20example%20problems)

## 1. Basic definitions

Connectivity problems ask what can reach what, which vertices or edges are essential, and how the graph splits when those essential objects are removed.

### Walks, paths, and cycles

| Term | Definition |
| --- | --- |
| **Walk** | A sequence of adjacent vertices; vertices and edges may repeat. |
| **Trail** | A walk that does not repeat an edge. |
| **Path** | A walk that does not repeat a vertex. |
| **Cycle** | A closed path whose first and last vertices are the same. |
| **Reachable** | Vertex $v$ is reachable from $u$ if a path from $u$ to $v$ exists. |

In an undirected graph, reachability is symmetric: if $u$ can reach $v$, then $v$ can reach $u$. In a directed graph, this is not necessarily true.

### Connected graphs and connected components

An **undirected graph is connected** if every pair of vertices can reach each other.

A **connected component** is a maximal connected set of vertices. “Maximal” means that no additional vertex can be added while keeping the induced set connected.

For a graph with $c$ connected components:

- $c=1$ means the graph is connected;
- adding an edge can decrease $c$ by at most one;
- deleting an edge can increase $c$ by at most one;
- deleting a vertex can increase $c$ by more than one.

> [!note] Connected versus complete
> A connected graph only requires a path between every pair. A **complete graph** requires a direct edge between every pair. These are very different conditions.

### Strong connectivity in directed graphs

Two vertices $u$ and $v$ in a directed graph are **strongly connected** if $u$ can reach $v$ and $v$ can reach $u$.

A **strongly connected component (SCC)** is a maximal set of pairwise strongly connected vertices. SCCs are the directed-graph counterpart of ordinary connected components, but mutual reachability must follow edge directions.

If edge directions are ignored and the resulting undirected graph is connected, the directed graph is only **weakly connected**; this does not imply strong connectivity.

### Key vertices and edges

Let $c(G)$ denote the number of connected components of an undirected graph $G$.

| Structure | Definition |
| --- | --- |
| **Articulation point / cut vertex** | A vertex $u$ for which deleting $u$ and all incident edges makes $c(G-u)>c(G)$. |
| **Bridge / cut edge** | An edge $e$ for which deleting it makes $c(G-e)>c(G)$. |

Equivalently, an undirected edge $(u,v)$ is a bridge if and only if, after deleting that edge, $u$ and $v$ can no longer reach each other.

> [!example]
> Every edge in a tree is a bridge. Every non-leaf vertex of a tree is an articulation point, except that a two-vertex tree has no articulation point: deleting either vertex leaves only one connected component rather than increasing the component count.

### Vertex- and edge-biconnectivity

An undirected connected graph is:

- **2-edge-connected** if deleting any one edge leaves it connected;
- **2-vertex-connected** if it has at least three vertices and deleting any one vertex leaves it connected.

These conditions have useful equivalent path descriptions:

- 2-edge-connected: every pair of vertices has two edge-disjoint paths between them;
- 2-vertex-connected: every pair of vertices has two internally vertex-disjoint paths between them.

An **edge-biconnected component (eDCC)** is a maximal subgraph containing no bridge internally. Removing every bridge separates an undirected graph into its eDCCs.

A **vertex-biconnected component (vDCC)** is a maximal subgraph with no articulation point internally. Unlike connected components and eDCCs, different vDCCs may share articulation vertices.

This gives the connectivity map:

```text
directed graph
    └─ mutual reachability → strongly connected components (SCC)

undirected graph
    ├─ delete an edge   → bridges and edge-biconnected components
    └─ delete a vertex → articulation points and vertex-biconnected components
```

### DFS-tree terminology

Run depth-first search on an undirected graph. The traversed edges form a **DFS forest**; each connected component contributes one DFS tree.

| Term | Meaning |
| --- | --- |
| `dfn[u]` | The order in which vertex $u$ is first visited. |
| DFS-tree edge | An edge used to visit an unvisited child. |
| Back edge | A non-tree edge from a vertex or its subtree to an ancestor. |
| `low[u]` | The smallest `dfn` reachable from the DFS subtree of $u$ using tree edges and at most one back edge. |

For an undirected DFS-tree edge $u-v$ where $u$ is the parent:

- `low[v] > dfn[u]` means the subtree of $v$ cannot return to $u$ or any ancestor without edge $u-v$, so $u-v$ is a bridge;
- `low[v] >= dfn[u]` means the subtree of $v$ cannot reach a strict ancestor of $u$ without passing through $u$, which is the non-root articulation-point criterion.

The strict and non-strict inequalities are different because a back edge from $v$'s subtree directly to $u$ saves the edge from being a bridge, but it does not save connectivity after vertex $u$ itself is deleted.

> [!warning] `low` depends on the problem
> SCC Tarjan uses the smallest active-stack `dfn` reachable in a directed graph. Bridge/articulation Tarjan uses ancestor reachability in an undirected DFS tree. The arrays have the same names, but the permitted updates and their meanings are not identical.

## 2. Strongly connected components (SCC)

### Definition

In a **directed graph**, two vertices $u$ and $v$ are strongly connected if:

- there is a directed path from $u$ to $v$; and
- there is a directed path from $v$ to $u$.

A **strongly connected component**, or **SCC**, is a maximal set of vertices in which every pair of vertices is strongly connected.

> [!example]
> If the graph contains the edges $1\to2$, $2\to3$, and $3\to1$, then vertices $1,2,3$ form one SCC. If there is also an edge $3\to4$ but no path from $4$ back to this cycle, vertex $4$ belongs to a different SCC.

### Values maintained by Tarjan's algorithm

Tarjan's algorithm performs one depth-first search and maintains:

| Name | Meaning |
| --- | --- |
| `dfn[u]` | The DFS visit time of vertex $u$ |
| `low[u]` | The smallest `dfn` reachable from $u$ without leaving the current DFS stack |
| `stk` | Vertices that have been visited but not yet assigned to an SCC |
| `instk[u]` | Whether $u$ is currently in `stk` |
| `scc[u]` / `sccno[u]` | The SCC ID assigned to $u$ |

When visiting $u$, initialize:

```cpp
dfn[u] = low[u] = ++tot;
stk[++top] = u;
instk[u] = 1;
```

Then inspect every directed edge $u\to v$:

```cpp
if (!dfn[v]) {
    tarjan(v);
    low[u] = min(low[u], low[v]);
}
else if (instk[v]) {
    low[u] = min(low[u], dfn[v]);
}
```

There are two cases:

1. If $v$ has not been visited, recursively visit it and use `low[v]` to update `low[u]`.
2. If $v$ is still in the stack, the edge returns to an active vertex, so use `dfn[v]` to update `low[u]`.

> [!warning]
> Only edges leading to vertices still in the stack may update `low[u]` in the second case. A vertex that has already been removed belongs to a completed SCC and must not affect the current component.

### Finding the root of an SCC

If

```cpp
dfn[u] == low[u]
```

then $u$ is the first visited vertex of one SCC. Pop vertices from the stack until $u$ is removed. Every popped vertex belongs to this SCC.

```cpp
if (dfn[u] == low[u]) {
    ++cnt;
    int x;
    do {
        x = stk[top--];
        instk[x] = 0;
        scc[x] = cnt;
    } while (x != u);
}
```

Each vertex enters and leaves the stack once, and every edge is inspected once.

- Time complexity: $O(n+m)$
- Space complexity: $O(n+m)$

### Example: listing every SCC (`B3609.cpp`)

This implementation solves [Luogu B3609](https://www.luogu.com.cn/problem/B3609). It stores the vertices of component `cnt` in `sccno[cnt]`, sorts the vertices inside each component, and then sorts the components by their smallest vertex.

> [!success]- SCC template
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e4+10;
> int n,m;vector<int> g[N];
> 
> int tot,dfn[N],low[N];
> int top,stk[N],instk[N];
> int cnt,siz[N],scc[N];
> vector<int> sccno[N]; 
> void tarjan(int u){
> 	dfn[u]=low[u]=++tot;
> 	stk[++top]=u;instk[u]=1;
> 	
> 	for(auto d:g[u]){
> 		if(!dfn[d]){
> 			tarjan(d);
> 			low[u]=min(low[u],low[d]);
> 		}
> 		else if(instk[d]) low[u]=min(low[u],dfn[d]);
> 	}
> 	
> 	if(low[u]==dfn[u]){
> 		++cnt;int y;
> 		do{
> 			y=stk[top--];instk[y]=0;
> 			scc[y]=cnt;siz[cnt]++;
> 			sccno[cnt].push_back(y);
> 		}while(u!=y);
> 	}
> }
> 
> bool cmp(vector<int> a,vector<int> b){
> 	return (*a.begin())<(*(b.begin()));
> }
> int main(){
> 	ios::sync_with_stdio(false);
> 	cin.tie(NULL);cout.tie(NULL);
> 	cin>>n>>m;
> 	for(int i=1,u,v;i<=m;i++){
> 		cin>>u>>v;
> 		g[u].push_back(v); 
> 	}
> 	for(int i=1;i<=n;i++){
> 		if(!dfn[i]) tarjan(i);
> 	}
> 	
> 	for(int i=1;i<=cnt;i++) sort(sccno[i].begin(),sccno[i].end());
> 	sort(sccno+1,sccno+cnt+1,cmp);
> 	cout<<cnt<<"\n";
> 	for(int i=1;i<=cnt;i++){
> 		for(auto d:sccno[i]) cout<<d<<" ";
> 		cout<<"\n";
> 	}
> 	return 0;
> }
> ```

### SCC condensation

After finding all SCCs, treat each entire SCC as one new vertex. This transformation is called **SCC condensation** or **component contraction**.

For every original edge $u\to v$:

- if `sccno[u] == sccno[v]`, it is an internal edge and disappears after contraction;
- otherwise, add an edge
  $$sccno[u]\to sccno[v]$$
  to the condensed graph.

```cpp
for (int u = 1; u <= n; u++) {
    for (int v : g[u]) {
        if (sccno[u] == sccno[v]) continue;
        gt[sccno[u]].push_back(sccno[v]);
    }
}
```

The result is always a **directed acyclic graph (DAG)**.

> [!important] Why the condensed graph has no cycle
> Suppose the condensed graph contained a cycle $C_1\to C_2\to\dots\to C_k\to C_1$. Every component on this cycle could reach every other component. Their vertices would therefore be mutually reachable, so they should all belong to one SCC. This contradicts the assumption that $C_1,\dots,C_k$ are different SCCs.

The transformation can be summarized as:

```text
original directed graph
        ↓ Tarjan
SCC ID for every vertex
        ↓ contract each SCC
condensed DAG
        ↓
topological sorting / DAG dynamic programming
```

### Aggregating vertex information

When each original vertex $u$ has a weight $a[u]$, the weight of a condensed vertex is usually the sum of all weights in that SCC:

```cpp
for (int u = 1; u <= n; u++) {
    scc_a[sccno[u]] += a[u];
}
```

Other problems may require the minimum, maximum, count, or another aggregate instead. The important point is that all original vertices inside one SCC are now represented by a single vertex.

### Duplicate edges

Different original edges may create parallel edges between the same pair of SCCs. There are two valid approaches:

- Keep all duplicate edges. When calculating indegrees, count and later remove every copy consistently.
- Sort and deduplicate every adjacency list in the condensed graph.

The `P3387.cpp` implementation keeps duplicates. Its topological sort remains correct because each duplicate contributes once to the indegree and also decrements it once.

### Topological DP on the condensed DAG

For `P3387`, let `scc_a[u]` be the total weight of SCC $u$, and let `dp[u]` be the maximum path weight of any path ending at $u$.

Initialize every source component:

```cpp
if (deg[u] == 0) {
    q.push(u);
    dp[u] = scc_a[u];
}
```

For every DAG edge $u\to v$, transfer the answer:

```cpp
dp[v] = max(dp[v], dp[u] + scc_a[v]);
```

Kahn's topological sort guarantees that all predecessors of $v$ are processed before $v$ leaves the queue. The final answer is the maximum `dp` value among all condensed vertices.

The full process still takes $O(n+m)$ time:

1. Tarjan SCC decomposition: $O(n+m)$
2. Building the condensed graph: $O(n+m)$
3. Topological sorting and DP: $O(n+m)$

### Example: SCC condensation and maximum path sum (`P3387.cpp`)

This implementation solves [Luogu P3387](https://www.luogu.com.cn/problem/P3387).

> [!success]- Condensation and DAG DP
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e4+10;
> ll n,m,a[N];
> vector<int> g[N];
> int tot,dfn[N],low[N];
> int top,stk[N],instk[N];
> int siz,scc_siz[N],sccno[N];
> void tarjan(int u){
>     dfn[u]=low[u]=++tot;
>     stk[++top]=u;instk[u]=1;
>     
>     for(auto v:g[u]){
>         if(!dfn[v]){
>             tarjan(v);
>             low[u]=min(low[v],low[u]);
>         }
>         else if(instk[v]) low[u]=min(low[u],dfn[v]);
>     }
> 
>     if(dfn[u]==low[u]){
>         siz++;ll x=0;
>         do{
>             x=stk[top--];instk[x]=0;
>             scc_siz[siz]++;sccno[x]=siz;
>         }while(x!=u);
>     }
> }
> vector<int> gt[N];
> ll scc_a[N];
> void build(){
>     for(int i=1;i<=n;i++){
>         for(auto d:g[i]){
>             if(sccno[i]==sccno[d]) continue;
>             gt[sccno[i]].push_back(sccno[d]);
>         }
>     }
>     for(int i=1;i<=n;i++) scc_a[sccno[i]]+=a[i];
> }
> ll dp[N],deg[N];
> queue<int> q;
> void topo(){
>     for(int i=1;i<=siz;i++){
>         for(auto d:gt[i]) deg[d]++;
>     }
>     for(int i=1;i<=siz;i++){
>         if(deg[i]==0) q.push(i),dp[i]=scc_a[i];
>     }
>     while(!q.empty()){
>         ll u=q.front();q.pop();
>         for(auto d:gt[u]){
>             dp[d]=max(dp[d],dp[u]+scc_a[d]);
>             deg[d]--;
>             if(!deg[d]) q.push(d);
>         }
>     }
> }
> int main(){
>     ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
>     cin>>n>>m;
>     for(int i=1;i<=n;i++) cin>>a[i];
>     for(int i=1,u,v;i<=m;i++){
>         cin>>u>>v;
>         g[u].push_back(v);
>     }
>     for(int i=1;i<=n;i++){
>         if(!dfn[i]) tarjan(i);
>     }
>     build();
>     topo();
>     ll ans=0;
>     for(int i=1;i<=siz;i++) ans=max(ans,dp[i]);
>     cout<<ans;
>     return 0;
> }
> ```

## 3. Articulation points and bridges

### Articulation points

In an **undirected graph**, a vertex $u$ is an articulation point (or cut vertex) if deleting $u$ and all edges incident to it increases the number of connected components.

Tarjan's algorithm finds all articulation points with one DFS. For every vertex $u$, maintain:

| Name | Meaning |
| --- | --- |
| `dfn[u]` | The time at which $u$ is first visited by DFS |
| `low[u]` | The smallest `dfn` reachable from the DFS subtree of $u$ using tree edges and at most one back edge |

When entering $u$, initialize:

```cpp
dfn[u] = low[u] = ++tot;
```

For every undirected edge $u-v$:

```cpp
if (!dfn[v]) {
    tarjan(v, root);
    low[u] = min(low[u], low[v]);
}
else {
    low[u] = min(low[u], dfn[v]);
}
```

If $v$ is unvisited, $u-v$ becomes a DFS-tree edge. After finishing the subtree of $v$, use `low[v]` to update `low[u]`. If $v$ has already been visited, use the back edge to update `low[u]` with `dfn[v]`.

> [!note]
> This concise articulation-point implementation does not explicitly skip the reverse copy of the parent edge. That copy can only make a child's `low` equal to its parent's `dfn`, which does not change the `low[v] >= dfn[u]` test. However, a bridge template must identify edges and skip only the reverse copy of the DFS-tree edge; do not reuse this update unchanged for bridges.

#### Articulation-point criterion

Suppose $v$ is a DFS child of $u$. If
$$
low[v]\ge dfn[u],
$$
then the subtree rooted at $v$ cannot reach any strict ancestor of $u$ without passing through $u$.

There are two cases:

1. **Non-root vertex:** if $u$ has at least one child $v$ satisfying `low[v] >= dfn[u]`, then $u$ is an articulation point.
2. **DFS root:** the root has no ancestor, so the condition above cannot be used directly. A root is an articulation point if and only if it has at least two DFS children.

The code counts children satisfying `low[v] >= dfn[u]`. For a DFS root, every DFS child satisfies this inequality, so `ch > 1` is exactly the root criterion.

> [!warning]
> The graph may be disconnected. Start a new DFS from every vertex whose `dfn` is still zero, and treat that vertex as the root of its own DFS tree.

Each vertex is visited once and every undirected edge is examined from both endpoints.

- Time complexity: $O(n+m)$
- Space complexity: $O(n+m)$

### Example: listing all articulation points (`P3388.cpp`)

This implementation solves [Luogu P3388](https://www.luogu.com.cn/problem/P3388). `iscut[u]` records whether vertex $u$ is an articulation point.

> [!success]- Articulation-point template
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=2e4+10;
> int n,m;
> vector<int> g[N];
> int tot,dfn[N],low[N];
> int iscut[N];
> void tarjan(int u,int root){
>     low[u]=dfn[u]=++tot;
>     ll ch=0;
>     for(auto v:g[u]){
>         if(!dfn[v]){
>             tarjan(v,root);
>             low[u]=min(low[v],low[u]);
>             if(low[v]>=dfn[u]){
>                 ch++;
>                 if(ch>1||u!=root) iscut[u]=1;
>             }
>         }
>         else low[u]=min(dfn[v],low[u]);
>     }
> }
> int main(){
>     ios::sync_with_stdio(0);
>     cin.tie(0);cout.tie(0);
>     cin>>n>>m;
>     for(int i=1,u,v;i<=m;i++){
>         cin>>u>>v;
>         g[u].push_back(v);
>         g[v].push_back(u);
>     }
>     for(int i=1;i<=n;i++){
>         if(!dfn[i]) tarjan(i,i);
>     }
>     ll sum=0;
>     for(int i=1;i<=n;i++) sum+=iscut[i];
>     cout<<sum<<"\n";
>     for(int i=1;i<=n;i++){
>         if(iscut[i]) cout<<i<<" ";
>     }
>     return 0;
> }
> ```

### Bridges

In an undirected graph, an edge is a **bridge** if deleting it increases the number of connected components. In [Luogu P1656](https://www.luogu.com.cn/problem/P1656), these are called **key roads**: destroying one makes at least two cities unable to reach each other.

Suppose $u-v$ is a DFS-tree edge and $u$ is the parent of $v$. After finishing the DFS subtree of $v$, compare `low[v]` with `dfn[u]`.

#### Bridge criterion

$$
(u,v)\text{ is a bridge}
\iff
low[v]>dfn[u].
$$

If `low[v] > dfn[u]`, no vertex in $v$'s subtree has a back edge to $u$ or to any ancestor of $u$. Therefore the only connection from that entire subtree to the earlier part of the DFS tree is edge $(u,v)$. Deleting it disconnects the graph.

If `low[v] <= dfn[u]`, the subtree can return to $u$ or an ancestor through another edge. That alternative route remains after deleting $(u,v)$, so the edge is not a bridge.

> [!important] Why bridge uses `>` but articulation point uses `>=`
> If `low[v] == dfn[u]`, there is another edge from $v$'s subtree back to $u$. This protects the tree edge $(u,v)$, so it is not a bridge. However, deleting vertex $u$ also deletes that back edge's endpoint, so equality still satisfies the articulation-point test.

#### Skip the reverse edge, not the parent vertex

Store every undirected edge as two consecutive directed edges:

```cpp
addedge(u, v);  // ID k
addedge(v, u);  // ID k ^ 1
```

When DFS enters a child through directed edge `inEdge`, the exact reverse copy is `inEdge ^ 1`. Skip only that edge:

```cpp
else if (edgeId != (inEdge ^ 1)) {
    low[u] = min(low[u], dfn[v]);
}
```

Skipping every edge whose endpoint equals the parent is unsafe when parallel edges are allowed: the second parallel edge is a genuine alternative route, so neither copy should be reported as a bridge. Edge IDs distinguish the DFS-tree edge from other edges to the same parent.

P1656 guarantees no parallel edges, but the edge-ID form is still the better reusable template.

#### Luogu P1656 — 炸铁路

The graph is initially connected. We must print every bridge. For each answer edge, put the smaller endpoint first, then sort all pairs lexicographically.

The constraints are $n\le150$ and $m\le5000$, so both the linear Tarjan solution and the quadratic-in-$m$ DSU alternative below are fast enough. The Tarjan method is the reusable solution for large graphs.

> [!success]- My P1656 bridge template
> ```cpp
> #include<bits/stdc++.h>
> #define pii pair<int,int>
> using namespace std;
> typedef long long ll;
> const int N=1e5+10,M=3e5;
> struct edge{
> 	int a,b; 
> };
> int n,m;
> vector<edge> e;
> vector<int> g[N];
> inline void addedge(int a,int b){
> 	e.push_back({a,b});
> 	g[a].push_back(e.size()-1);
> }
> int tot,dfn[N],low[N];
> int bri[M];
> priority_queue<pii,vector<pii>,greater<pii> > q;
> void tarjan(int u,int inedg){
> 	dfn[u]=low[u]=++tot;
> 	for(auto d:g[u]){
> 		int v=e[d].b;
> 		if(!dfn[v]){
> 			tarjan(v,d);
> 			low[u]=min(low[u],low[v]);
> 			if(low[v]>dfn[u]){
> 				q.push({min(u,v),max(u,v)});
> 			}
> 		}
> 		else if(d!=(inedg^1)) low[u]=min(low[u],dfn[v]);
> 	}
> }
> int main(){
> 	//freopen(".in","r",stdin);
> 	//freopen(".out","w",stdout);
> 	ios::sync_with_stdio(false);
> 	cin.tie(NULL);cout.tie(NULL);
> 	cin>>n>>m;
> 	for(int i=1;i<=m;i++){
> 		int a,b;cin>>a>>b;
> 		addedge(a,b);addedge(b,a);
> 	}
> 	for(int i=1;i<=n;i++){
> 		if(!dfn[i]) tarjan(i,-1);
> 	}
> 	while(!q.empty()){
> 		cout<<q.top().first<<" "<<q.top().second<<"\n";
> 		q.pop();
> 	}
> 	return 0;
> }
> ```

This implementation correctly uses consecutive directed-edge IDs and passed differential testing against brute force. Two cleanup notes:

- `bri[M]` is unused and may be removed.
- Since real edge IDs begin at zero, `-1` is a clearer sentinel for a DFS root:

```cpp
if (!dfn[i]) tarjan(i, -1);
```

The existing root argument `0` does not change the P1656 answers, but `-1` makes it explicit that a DFS root has no incoming edge.

#### Complexity

Every vertex is visited once and each directed copy of every undirected edge is inspected once.

```text
Time:  O(n + m)
Space: O(n + m)
```

### Small-data alternative: remove each edge and rebuild DSU

For each candidate edge $(u,v)$:

1. create a fresh DSU;
2. merge every edge except the candidate;
3. if $u$ and $v$ are now in different DSU components, the removed edge is a bridge.

Checking only the endpoints is sufficient. If $u$ and $v$ are still connected after deleting their direct edge, that alternative $u\leadsto v$ path reconnects everything that previously used the edge. If they are disconnected, the removed edge was their only connection and is therefore a bridge.

> [!example]- Small-data DSU solution for P1656
> ```cpp
> #include <bits/stdc++.h>
> using namespace std;
>
> struct DSU {
>     vector<int> parent, sz;
>
>     explicit DSU(int n) : parent(n + 1), sz(n + 1, 1) {
>         iota(parent.begin(), parent.end(), 0);
>     }
>
>     int find(int x) {
>         if (parent[x] == x) return x;
>         return parent[x] = find(parent[x]);
>     }
>
>     void unite(int a, int b) {
>         a = find(a);
>         b = find(b);
>         if (a == b) return;
>
>         if (sz[a] < sz[b]) swap(a, b);
>         parent[b] = a;
>         sz[a] += sz[b];
>     }
> };
>
> int main() {
>     ios::sync_with_stdio(false);
>     cin.tie(nullptr);
>
>     int n, m;
>     cin >> n >> m;
>
>     vector<pair<int, int>> edges(m);
>     for (int i = 0; i < m; ++i) {
>         cin >> edges[i].first >> edges[i].second;
>     }
>
>     vector<pair<int, int>> answer;
>
>     for (int banned = 0; banned < m; ++banned) {
>         DSU dsu(n);
>
>         for (int i = 0; i < m; ++i) {
>             if (i == banned) continue;
>             dsu.unite(edges[i].first, edges[i].second);
>         }
>
>         int u = edges[banned].first;
>         int v = edges[banned].second;
>         if (dsu.find(u) != dsu.find(v)) {
>             answer.push_back({min(u, v), max(u, v)});
>         }
>     }
>
>     sort(answer.begin(), answer.end());
>     for (const auto &edge : answer) {
>         cout << edge.first << ' ' << edge.second << '\n';
>     }
>
>     return 0;
> }
> ```

> [!warning] The precise complexity is not $O(n^2)$
> There are $m$ candidate edges, and each candidate rebuild scans the other $m-1$ edges. With DSU, the exact bound is
> $$
> O\bigl(mn+m^2\alpha(n)+m\log m\bigr),
> $$
> which simplifies to $O(m^2\alpha(n))$ for P1656's connected graph. It is “quadratic brute force” in the number of edges, not necessarily in the number of vertices. With $m\le5000$, this is roughly $25$ million union attempts and is acceptable for the small constraints.

## 4. Vertex- and edge-biconnected components

## 5. Component contraction

## 6. Applications and example problems

### P8186 — Redistributing Gifts

[[luogu P8186]] is a modeling example where SCCs describe feasible exchanges. Draw $i\to j$ when cow $i$ accepts gift $j$ instead of her original gift. A valid one-to-one redistribution is a permutation, so its chosen edges form disjoint cycles. For an acceptable edge $i\to j$, cow $i$ can receive gift $j$ exactly when a path returns from $j$ to $i$, equivalently when the endpoints lie in the same SCC.

For each cow, scan her preferences and take the first gift in her SCC; her own gift guarantees that the scan stops before any unacceptable gift. The note uses Boolean Floyd to compute mutual reachability and explains the alternative SCC solution. Read its discovery steps to practice recognizing the cycle structure before choosing an algorithm.
