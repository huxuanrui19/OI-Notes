---
aliases:
  - Design
  - Luogu P12274
  - P12274
tags:
  - graph
  - connectivity
  - disjoint-set-union
  - luogu
indexes:
  - "[[Graph Theory]]"
  - "[[Data Structures]]"
source: P12274
link: https://www.luogu.com.cn/problem/P12274
---

# P12274 "Design"

> [!abstract] Topics
> Graph connectivity and disjoint-set union (DSU).

## Problem summary

Maintain an undirected graph on $n$ vertices while processing $m$ operations:

1. Add an edge between two vertices.
2. Undo the most recent edge-addition operation that has not yet been undone.
3. Ask whether two vertices are connected.

The key difficulty is supporting undo operations efficiently.

## Key idea: rollback DSU

A normal DSU can merge two connected components and answer connectivity queries efficiently. To support undo, save every change made by a merge on a stack.

For each successful merge, the code records:

- the roots of the two components;
- their ranks before the merge;
- which root became the child and which remained the parent.

Then an undo operation restores both roots and both old ranks from the top record.

> [!warning] Do not use path compression
> Path compression may change the parent pointers of many vertices during a single `find`, making those changes difficult to roll back. This implementation therefore uses union by rank only. The height of every DSU tree remains $O(\log n)$.

## Handling redundant merges

If an edge is added between two vertices that are already connected, the DSU itself does not change. However, this operation must still occupy one position in the undo history.

The code pushes the sentinel record

```cpp
{-1,-1,-1,-1}
```

for such a merge. When this record is undone, it is simply removed from the stack. This ensures that every type-1 operation corresponds to exactly one stack entry.

## Operations

### Merge

Let $x_{rt}$ and $y_{rt}$ be the roots of the two vertices.

- If they are equal, push a sentinel record.
- Otherwise, attach the root with smaller rank below the root with larger rank.
- If the ranks are equal, choose one root as the parent and increase its rank by one.
- Save the old ranks and the parent-child choice before changing the DSU.

### Undo

Pop the most recent record.

- If it is a sentinel, no structural change is required.
- Otherwise, make both saved roots roots again and restore their saved ranks.

### Connectivity query

Two vertices are connected exactly when their roots are equal:

```cpp
find(x)==find(y)
```

## Correctness

> [!note] Invariant
> After every operation, the DSU represents exactly the connected components formed by all edge additions that have not been undone, and the stack contains one record for each such undoable addition.

Initially, every vertex is its own component and the stack is empty, so the invariant holds.

For a merge of different components, union by rank combines exactly those two components, while the pushed record contains all information needed to restore the previous state. For a redundant merge, connectivity does not change and the sentinel preserves the one-record-per-addition correspondence. Thus the invariant is preserved after every type-1 operation.

During an undo, a sentinel leaves the unchanged DSU untouched. A normal record restores the two roots and their ranks to exactly the values they had before the corresponding merge. Therefore, the most recent addition is reversed and the invariant remains true.

Consequently, a type-3 query prints `Yes` exactly when its two vertices are connected by the currently active edges.

## Complexity

Because union by rank keeps every tree height at $O(\log n)$ and path compression is not used:

```text
Merge: O(log n)
Undo:  O(1)
Query: O(log n)
Space: O(n + m)
```

## Code

> [!success]- Accepted code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=3e5+10;
> int n,m,fa[N],rk[N];
> struct op{
> 	int xrk,yrk,xroot,yroot;
> };
> stack<op> st;
> void init(){
> 	for(int i=1;i<=n;i++) fa[i]=i,rk[i]=1;
> }
> int find(int x){return (x==fa[x])?x:find(fa[x]);};
> void merge(int x,int y){
> 	if(find(x)==find(y)) st.push((op){-1,-1,-1,-1});
> 	else{
> 		int xrt=find(x),yrt=find(y);
> 		if(rk[xrt]<rk[yrt]){
> 			fa[xrt]=yrt;
> 			st.push((op){rk[xrt],rk[yrt],xrt,yrt});
> 		}
> 		else{
> 			fa[yrt]=xrt;
> 			st.push((op){rk[yrt],rk[xrt],yrt,xrt});
> 			if(rk[xrt]==rk[yrt]) rk[xrt]++;
> 		}
> 	}
> }
> void undo(){
> 	if(st.empty()) return;
> 	if(st.top().xrk==-1){
> 		st.pop();return;
> 	}
> 	op t=st.top();st.pop();
> 	int xrt=t.xroot,yrt=t.yroot,xrk=t.xrk,yrk=t.yrk;
> 	fa[xrt]=xrt;fa[yrt]=yrt;
> 	rk[xrt]=xrk;rk[yrt]=yrk;
> 	return;
> }
> int main(){
> 	//freopen(".in","r",stdin);
> 	//freopen(".out","w",stdout);
> 	ios::sync_with_stdio(false);
> 	cin.tie(NULL);cout.tie(NULL);
> 	cin>>n>>m;init();
> 	while(m--){
> 		int op,x,y;cin>>op;
> 		if(op==1){
> 			cin>>x>>y;
> 			merge(x,y);
> 		}
> 		else if(op==2) undo();
> 		else{
> 			cin>>x>>y;
> 			cout<<((find(x)==find(y))?"Yes":"No")<<"\n";
> 		}
> 	}
> 	return 0;
> }
> ```
