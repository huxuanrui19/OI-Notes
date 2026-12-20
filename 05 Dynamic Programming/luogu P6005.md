---
aliases:
  - "[USACO20JAN] Time is Mooney G"
  - Luogu P6005
  - P6005
tags:
  - dynamic-programming
  - graph
  - layered-graph
  - usaco
  - luogu
indexes:
  - "[[Dynamic Programming]]"
  - "[[Graph Theory]]"
source: P6005
link: https://www.luogu.com.cn/problem/P6005
---

# P6005 [USACO20JAN] Time is Mooney G

> [!abstract] Method summary
> Add the number of days to the DP state. For each day and city, maximize the revenue before deducting the travel cost. Then consider only states ending at city 1 and subtract $cT^2$. Since daily revenue is at most 1000 and $c\ge1$, checking up to 1000 days is sufficient.

## Problem summary

In a directed graph, start at city 1 and eventually return to city 1. Each edge takes one day, and every arrival at city $v$ earns $a_v$, including repeated visits. A trip lasting $T$ days costs $cT^2$. Maximize revenue minus cost; staying home gives 0.

The constraints are $n\le1000$, $m\le2000$, $0\le a_v\le1000$, $a_1=0$, and $1\le c\le1000$. Here $a_v$ is the code's name for the statement's city reward. Sources: [Luogu statement](https://www.luogu.com.cn/problem/P6005), [original USACO statement](https://usaco.org/index.php?page=viewproblem2&cpid=993).

## Why time belongs in the state

Keeping only the maximum revenue at each city is insufficient: two walks can reach the same city on different days, and their final travel costs will differ. Cycles may be profitable, so we cannot restrict the walk to visiting each city once.

However, two walks reaching the **same city after the same number of days** have identical future choices. Their costs will also be identical if we append the same continuation. Therefore only the larger accumulated revenue needs to be retained.

Define

$$
dp[t][v]=\text{maximum revenue from a walk starting at 1 and ending at }v\text{ after exactly }t\text{ days}.
$$

The value does **not** yet deduct the travel cost.

## Why 1000 days are enough

A $T$-day trip makes exactly $T$ arrivals, each earning at most 1000. Its profit is therefore at most

$$
1000T-cT^2\le1000T-T^2=T(1000-T).
$$

For $T\ge1000$, this bound is nonpositive. Staying home already earns 0, so none of these trips can improve the answer. It is sufficient to consider $0\le T\le1000$; including day 1000 is harmless.

The code uses `N = 1e3 + 10` and calculates days 1 through 1009. This includes every potentially useful day, and the extra days cannot improve the answer.

> [!important] This bound comes from rewards and cost, not the number of cities
> A useful walk may repeat a cycle many times. There is no reason to stop after $n$ days. More generally, if $A=\max_v a_v$, profit is at most $T(A-cT)$, so a bound of $\lfloor A/c\rfloor$ days also suffices.

## Initialization and transition

Before moving, we are at city 1 with no revenue:

$$
dp[0][1]=0.
$$

All other states are initially unreachable. Since every reachable revenue is nonnegative, the code can use $-1$ as the unreachable marker:

```cpp
memset(dp,-1,sizeof(dp));
dp[0][1]=0;
```

For an original directed edge $u\to v$, a walk ending at $u$ after $t-1$ days can move to $v$ and earn $a_v$:

$$
\boxed{dp[t][v]=\max_{u\to v,\ dp[t-1][u]\ne-1}\bigl(dp[t-1][u]+a_v\bigr).}
$$

If no reachable predecessor exists, the state remains $-1$.

Your code stores **incoming edges**:

```cpp
g[v].push_back(u);
```

Thus `g[j]` lists the cities `d` with an original edge `d -> j`. This is a convenient way to gather transitions; the walk still follows the original road direction.

```cpp
for(auto d:g[j]){
    if(dp[i-1][d]==-1) continue;
    dp[i][j]=max(dp[i][j],dp[i-1][d]+a[j]);
}
```

The unreachable check is essential. Without it, adding a positive reward to $-1$ could invent a walk that does not exist.

Even though the original graph has cycles, every transition goes from time $t-1$ to time $t$. The states form a layered DAG, so calculating days in increasing order resolves all dependencies.

## Recovering the answer

A valid trip must end at city 1. For a fixed duration $t$, all such trips pay the same cost $ct^2$, so maximizing their revenue also maximizes their profit:

$$
\boxed{\text{answer}=\max\left(0,\max_{t:\ dp[t][1]\ne-1}\{dp[t][1]-ct^2\}\right).}
$$

The code initializes `ans = 0`, accounting for staying home. It does not explicitly skip unreachable states in this final loop, but that is safe: their candidate value is $-1-ct^2<0$ and cannot beat 0.

The cost is deducted once for the entire trip. Subtracting $ct^2$ at every DP transition would charge it repeatedly.

## Sample walkthrough

The sample has the cycle $1\to2\to3\to1$, rewards $(0,10,20)$, and $c=1$. Each complete cycle earns 30 and takes 3 days.

| Days $t$ | Revenue $dp[t][1]$ | Cost $t^2$ | Profit |
| --- | --- | --- | --- |
| 0 | 0 | 0 | 0 |
| 3 | 30 | 9 | 21 |
| 6 | 60 | 36 | 24 |
| 9 | 90 | 81 | 9 |
| 12 | 120 | 144 | -24 |

After $k$ cycles, profit is $30k-9k^2$, maximized over nonnegative integers at $k=2$. The answer is 24.

## Correctness proof

We prove the state definition by induction on $t$.

At $t=0$, the only possible walk stays at city 1 and earns 0, matching the initialization.

Assume all states for day $t-1$ are correct. Any $t$-day walk ending at $v$ has a final edge $u\to v$. Removing that edge leaves a reachable $(t-1)$-day walk ending at $u$, whose revenue is at most $dp[t-1][u]$. Its total revenue is therefore at most $dp[t-1][u]+a_v$, one of the candidates in the recurrence.

Conversely, each candidate extends a reachable walk by a valid edge, so its revenue is attainable. Taking the maximum gives exactly the optimal revenue for $(t,v)$, completing the induction.

Finally, considering only city-1 states enforces the required return, and subtracting $ct^2$ gives the best profit for each duration. The time bound excludes no trip that could beat staying home. Therefore the maximum computed by the algorithm is the optimal answer.

## Complexity

Let $L$ be the number of simulated days. On each day, the code visits $n$ cities and scans a total of $m$ incoming edges:

$$
\text{Time: }O(L(n+m)),\qquad
\text{Space: }O(Ln+n+m).
$$

Here $L=1009$, and the fixed DP table contains $1010^2$ `long long` values, approximately 7.8 MiB. Only the previous time layer is needed, so rolling arrays could reduce DP memory to $O(n)$; the current full table is already small enough. With rolling arrays, reset the new layer to $-1$ before each day.

## My code

The original implementation is preserved below. It compiled without warnings and passed the official sample, five targeted cases, and 80 random small graphs checked against exhaustive walk enumeration. These are local checks, not an online-judge submission result.

> [!example]- Original implementation
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e3+10;
> vector<int> g[N];
> ll n,m,a[N],dp[N][N];
> ll c;
> int main(){
>     //freopen(".in","r",stdin);
>     //freopen(".out","r",stdout);
>     ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
>     cin>>n>>m>>c;
>     for(int i=1;i<=n;i++) cin>>a[i];
>     for(int i=1;i<=m;i++){
>         int u,v;
>         cin>>u>>v;
>         g[v].push_back(u);
>     }
>     memset(dp,-1,sizeof(dp));
>     dp[0][1]=0;
>     for(int i=1;i<N;i++){
>         for(int j=1;j<=n;j++){
>             for(auto d:g[j]){
>                 if(dp[i-1][d]==-1) continue;
>                 dp[i][j]=max(dp[i][j],dp[i-1][d]+a[j]);
>             }
>         }
>     }
>     ll ans=0;
>     for(ll i=0;i<N;i++){
>         ans=max(ans,dp[i][1]-c*i*i);
>     }
>     cout<<ans;
>     return 0;
> }
> ```

## Related

- [[Dynamic Programming]] — state design, unreachable states, and transitions by the final decision.
- [[Graph Theory]] — adding a time dimension turns walks in a cyclic graph into paths in a layered DAG.
- [[luogu P7962]] — another example of choosing a state dimension to preserve information needed by the objective.
