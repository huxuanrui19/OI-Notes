---
aliases:
  - "[USACO22FEB] Redistributing Gifts S"
  - Luogu P8186
  - P8186
tags:
  - graph
  - modeling
  - floyd-warshall
  - transitive-closure
  - strongly-connected-components
  - permutation-cycles
  - usaco
  - luogu
indexes:
  - "[[Graph Theory]]"
source: P8186
link: https://www.luogu.com.cn/problem/P8186
---

# P8186 [USACO22FEB] Redistributing Gifts S

> [!important] Review priority
> I did not work out this problem before reading a solution. The main point to reconstruct is the modeling step: **a one-to-one redistribution is a permutation, permutations split into cycles, and an acceptable exchange can happen exactly when its edge can be completed into a cycle.** Floyd is the tool used after this observation.

## Problem summary

There are $n$ cows and $n$ gifts, both numbered $1\ldots n$. Initially cow $i$ owns gift $i$. Every cow lists all gifts from most to least preferred. A redistribution must give each cow one distinct gift that she likes at least as much as her original gift.

For each cow independently, find the most preferred gift she can receive in some valid redistribution. Here $1\le n\le500$. Sources: [Luogu](https://www.luogu.com.cn/problem/P8186?lang=zh-CN), [original USACO statement](https://usaco.org/index.php?cpid=1206&page=viewproblem2).

## How to discover the graph

### 1. Start with a single proposed choice

Instead of trying to construct the best entire assignment immediately, fix a cow $i$ and a gift $j$:

> Can some valid redistribution give gift $j$ to cow $i$?

This separates the problem into a feasibility condition and a preference scan. Once feasibility is easy to check, choose the first feasible gift in each wishlist.

### 2. Discard gifts worse than the original

Cow $i$ will never accept a gift ranked after gift $i$. Only the prefix of her wishlist ending at her own gift matters for feasibility.

Let

$$
\operatorname{rank}_i(j)=\text{position of gift }j\text{ in cow }i\text{'s wishlist}.
$$

Smaller rank means a better gift. Gift $j$ is acceptable to cow $i$ exactly when

$$
\operatorname{rank}_i(j)\le\operatorname{rank}_i(i).
$$

### 3. Identify the dependency created by taking a gift

If cow $i$ receives gift $j$, cow $j$ cannot keep it. Cow $j$ must receive another acceptable gift, whose original owner must also be accommodated, and so on.

This suggests a directed edge

$$
\boxed{i\to j\quad\Longleftrightarrow\quad\text{cow }i\text{ accepts gift }j.}
$$

A vertex represents both a cow and her original gift. An arrow points from the **recipient** to the **original owner of the desired gift**. Actual gift movement is in the opposite direction.

Conceptually include $i\to i$ for keeping one's own gift. Your code handles that case separately and stores only edges between different cows.

### 4. Use the one-to-one condition

In a complete redistribution, choose one outgoing edge for each cow: the gift she receives. Every gift is used once, so exactly one chosen edge also enters each vertex.

A finite directed graph with exactly one incoming and one outgoing chosen edge per vertex is a disjoint union of directed cycles. These are precisely the cycles of the assignment permutation.

This gives the crucial simplification: a proposed exchange needs to belong to **one valid cycle**. Everyone outside that cycle can simply keep their original gifts. We do not need to find improvements for all other cows.

## Feasibility means closing an acceptable edge into a cycle

For $i\ne j$, suppose cow $i$ accepts gift $j$, so the original graph contains $i\to j$. Then

$$
\boxed{
\text{cow }i\text{ can receive gift }j
\iff j\text{ can reach }i.
}
$$

### Necessity

If a valid redistribution gives $j$ to $i$, its permutation contains the chosen edge $i\to j$. This edge lies on one of the permutation's cycles. Following the rest of that cycle gives a directed path from $j$ back to $i$.

### Sufficiency

If a directed path from $j$ to $i$ exists, choose a simple one, with no repeated vertices. Adding the original edge $i\to j$ creates a simple cycle.

For every vertex on the cycle, give that cow the gift originally owned by the next vertex. Each choice follows an acceptable edge; each cycle gift is used exactly once. Give every cow outside the cycle her original gift. This is a valid complete redistribution containing the desired choice.

> [!important] Two separate requirements
> We need both **direct acceptability** of gift $j$ to cow $i$ and a **return path** from $j$ to $i$. A path from $i$ to $j$ alone does not mean that cow $i$ likes gift $j$.

## A three-cow cycle explains why pairwise swaps are insufficient

Consider these wishlists:

| Cow | Wishlist, best first | Better-than-original edge |
| --- | --- | --- |
| 1 | $2,1,3$ | $1\to2$ |
| 2 | $3,2,1$ | $2\to3$ |
| 3 | $1,3,2$ | $3\to1$ |

```mermaid
flowchart LR
    A["Cow 1 wants gift 2"] --> B["Cow 2 wants gift 3"]
    B --> C["Cow 3 wants gift 1"]
    C --> A
```

No pair can directly swap and both improve. Nevertheless, rotating the three gifts gives $(2,3,1)$, improving every cow. For cow 1 to get gift 2, the return path is $2\to3\to1$; it need not be a single edge.

Now remove $3\to1$ by making cow 3 prefer her own gift first. The remaining chain $1\to2\to3$ cannot be closed. No redistribution can let cow 1 receive gift 2 without making someone worse off, so everyone keeps their own gift.

The first example also shows why reachability is not direct acceptability: cow 1 reaches vertex 3, but ranks gift 3 below her original gift and must never receive it.

## Floyd computes all return paths

Before Floyd, `g[i][j]` records a direct acceptable edge. After Floyd, it records whether $i$ can reach $j$ by a nonempty directed path.

The Boolean Floyd recurrence is

$$
g[i][j]\gets g[i][j]\lor\bigl(g[i][k]\land g[k][j]\bigr).
$$

The state interpretation is: after processing intermediate vertices $1\ldots k$, `g[i][j]` records paths whose internal vertices all belong to that set. A path either already avoids $k$, or can be split into $i\leadsto k$ and $k\leadsto j$.

Your implementation is:

```cpp
for(int k=1;k<=n;k++){
    for(int j=1;j<=n;j++){
        for(int i=1;i<=n;i++)
            g[i][j]|=(g[i][k]&&g[k][j]);
    }
}
```

Keeping `k` outermost is essential to this recurrence. The inner `i` and `j` loops can be interchanged, so your `k, j, i` order is correct.

This is **transitive closure**, not a shortest-distance calculation: logical OR combines possible routes, and logical AND joins two reachable segments. We need neither edge weights nor distances.

Your initial diagonal is zero because self-edges are skipped. That is fine: the answer starts with each cow's own gift, so staying put does not rely on `g[i][i]`. Cycles may later make some diagonal entries true.

## Map the code to the model

### Preference list versus inverse rank

```cpp
cin>>a[i][j];
b[i][a[i][j]]=j;
```

- `a[i][j]` is the gift at preference position `j` for cow `i`.
- `b[i][gift]` is that gift's preference position for cow `i`.

The inverse array `b` makes comparisons between gift preferences constant-time.

### Build only acceptable directed edges

```cpp
if(i==j) continue;
if(b[i][i]>=b[i][j]) g[i][j]=1;
```

The inequality says gift `j` appears no later than cow `i`'s own gift. With distinct gift labels in a permutation and `i != j`, this actually means strictly better.

### Why the final mutual-reachability check works

After Floyd, your code starts with

```cpp
ll maxn=b[i][i],idx=i;
```

Here `maxn` is the **smallest rank found so far**, despite its name. Keeping gift `i` is always feasible.

It then checks:

```cpp
if(g[i][j]&&g[j][i]){
    if(maxn>b[i][j]) maxn=b[i][j],idx=j;
}
```

Mutual reachability says $i$ and $j$ lie in the same strongly connected component. It does not by itself say that gift `j` is acceptable. Your rank comparison supplies the missing restriction implicitly: `maxn` starts at `b[i][i]` and only decreases, so a worse-than-original gift can never replace `idx`.

Whenever an update occurs, gift `j` is directly acceptable, giving the original edge $i\to j$, and `g[j][i]` supplies the return path. Conversely, every better feasible gift has that edge and return path, so it passes the mutual-reachability test and is considered. Therefore the final `idx` is exactly the best feasible gift.

An equivalent implementation could scan the acceptable prefix of `a[i]` in preference order and take the first gift `j` with `g[j][i]`, treating `j == i` as always feasible. Your existing version is already correct.

## The answers are independent, not one assignment

The task asks which gift **each individual cow could receive in some valid assignment**. The witnessing assignment may differ between cows.

For example:

```text
3
2 1 3
1 3 2
2 3 1
```

The correct outputs are

```text
2
1
2
```

Cow 1 can get gift 2 by swapping with cow 2. Cow 3 can get gift 2 by swapping with cow 2 instead. These are different valid redistributions; cows 1 and 3 cannot both receive gift 2 at once.

Thus duplicate gift numbers in the output are allowed. Trying to make every printed answer simultaneously attainable adds a condition the problem does not require.

## The SCC connection

For a directly acceptable edge $i\to j$, the return-path condition holds exactly when $i$ and $j$ belong to the same strongly connected component. Therefore an alternative algorithm is:

1. Build the same acceptable-edge graph.
2. Compute SCC labels with Tarjan or Kosaraju.
3. For each cow, choose the first gift in her wishlist whose vertex has the same SCC label.

Her own gift is in the same component, so the scan always stops by that position and never selects a worse gift. SCCs can be computed in $O(n+m)$; including the $n^2$ input and preference scans gives $O(n^2)$ overall here.

This is another way to compute the same feasibility relation. The submitted code uses Floyd, whose $O(n^3)$ time is suitable for $n\le500$ and makes reachability explicit. See [[tarjan algorithm#2. Strongly connected components (SCC)]] for the SCC method.

## Correctness and complexity

The graph contains exactly the permitted changes between different cows. The cycle argument proves that an acceptable gift is feasible exactly when there is a return path. Floyd correctly computes those paths. The final scan starts from a feasible original gift, considers every better feasible gift, and retains the one with the smallest preference rank. Hence each output is optimal for that cow.

Reading ranks and building edges take $O(n^2)$, Floyd takes $O(n^3)$, and the answer scan takes $O(n^2)$:

$$
\boxed{\text{Time: }O(n^3),\qquad\text{Space: }O(n^2).}
$$

At $n=500$, Floyd performs $125{,}000{,}000$ inner updates. The three fixed `510 × 510` integer matrices use approximately 3 MiB in total.

## What to reconstruct when reviewing

Hide the implementation and answer these questions in order:

1. For a proposed gift, what makes it unacceptable before considering other cows?
2. Why can cow and original-gift labels share one graph vertex?
3. Why does one incoming and one outgoing chosen edge per vertex imply cycles?
4. Why does one cycle suffice even when many other cows cannot improve?
5. Given an acceptable edge $i\to j$, which direction must the return path follow?
6. Why is direct acceptability different from reachability or SCC membership alone?
7. Why may two cows have the same gift in the printed answers?
8. What does Floyd's outer loop mean?

The reusable pattern is:

$$
\text{known feasible one-to-one assignment}
\longrightarrow\text{allowed reassignment edges}
\longrightarrow\text{permutation cycles}
\longrightarrow\text{return paths / SCCs}.
$$

The known feasible assignment matters: after making one cycle change, everyone else can keep their original object. In other allocation problems, verify that such a fallback exists before using the same argument.

## My Floyd implementation

The supplied implementation is preserved below.

> [!example]- Original code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=5e2+10;
> int n,a[N][N],b[N][N],g[N][N];
> int main(){
>     //freopen(".in","r",stdin);
>     //freopen(".out","w",stdout);
>     ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
>     cin>>n;
>     for(int i=1;i<=n;i++){
>         for(int j=1;j<=n;j++){
>             cin>>a[i][j];
>             b[i][a[i][j]]=j;
>         }
>     }
>     for(int i=1;i<=n;i++){
>         for(int j=1;j<=n;j++){
>             if(i==j) continue;
>             if(b[i][i]>=b[i][j]) g[i][j]=1;
>         }
>     }
>     for(int k=1;k<=n;k++){
>         for(int j=1;j<=n;j++){
>             for(int i=1;i<=n;i++) g[i][j]|=(g[i][k]&&g[k][j]);
>         }
>     }
>     for(int i=1;i<=n;i++){
>         ll maxn=b[i][i],idx=i;
>         for(int j=1;j<=n;j++){
>             if(i==j) continue;
>             else if(g[i][j]&&g[j][i]){
>                 if(maxn>b[i][j]) maxn=b[i][j],idx=j;
>             }
>         }
>         cout<<idx<<"\n";
>     }
>     return 0;
> }
> ```

## Validation

The original source compiled with warnings enabled and passed the official sample, four targeted examples, and 100 random cases with at most seven cows checked by enumerating every complete gift assignment. It also passed three $n=500$ cases: a dense acceptable graph, a one-way chain, and a directed cycle. These are local checks, not an online-judge acceptance result.

## Related

- [[Graph Theory]] — modeling directed relationships and deciding which reachability information is needed.
- [[tarjan algorithm#2. Strongly connected components (SCC)]] — mutual reachability and the alternative SCC implementation.
- [[luogu P6005]] — another graph modeling problem: there, a time dimension makes cyclic walks suitable for DP; here, cycles are exactly what makes exchanges feasible.
