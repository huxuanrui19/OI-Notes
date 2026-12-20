---
aliases:
  - "[JSOI2007] Building Repair"
  - "[JSOI2007] 建筑抢修"
  - Luogu P4053
  - P4053
tags:
  - greedy
  - regret-greedy
  - scheduling
  - priority-queue
  - luogu
indexes:
  - "[[Greedy]]"
source: P4053
link: https://www.luogu.com.cn/problem/P4053
proof: https://www.luogu.com.cn/article/4h7z8emw
---

# P4053 [JSOI2007] 建筑抢修

> [!abstract] Problem summary
> There is one repair worker. Building $i$ takes $t_i$ seconds to repair and must be completed by time $d_i$. Choose and order as many buildings as possible so that every chosen building meets its deadline.

This is the same scheduling problem as [[luogu P15699]], but here the processing time and deadline are given directly.

## Scheduling model

Treat every building as a job:

| Building quantity | Scheduling quantity |
| --- | --- |
| repair time $t_i$ | processing time $p_i$ |
| destruction time $d_i$ | deadline $d_i$ |
| repaired before destruction | job completed by its deadline |

For any fixed chosen set, it is enough to schedule the jobs in nondecreasing deadline order. If two adjacent jobs appear in the opposite order, swapping them does not increase the earlier completion requirement. Repeating this exchange produces earliest-deadline-first order without destroying feasibility.

## Core idea: regret greedy

Sort all buildings by deadline. Scan them from left to right while maintaining:

- `sum`: the total repair time of the currently chosen buildings;
- a max-heap containing their repair times.

Tentatively choose every building. If the new total exceeds the current deadline, discard the chosen building with the largest repair time.

The heap is the **regret mechanism**: an early choice is not permanent. When the current prefix becomes impossible, replacing its longest job loses only one building while freeing the greatest possible amount of time for later buildings.

```text
sort by deadline
for each building (time, deadline):
    choose it
    if total_time > deadline:
        discard the longest chosen repair
answer = number of repairs left in the heap
```

Only one deletion is needed after an insertion. Before the insertion the chosen set was feasible. The deleted maximum is at least as long as the newly inserted job, so the new total is no greater than the old feasible total.

## Correctness proof

The proof below follows the particularly clean argument in the [article you recommended](https://www.luogu.com.cn/article/4h7z8emw): first prove that the job popped at the **first** conflict may be rejected by an optimal schedule, then induct on the minimum number of rejected jobs.

> [!note] Lemma 1 — Earliest-deadline-first is sufficient
> If a chosen set can be completed on time in some order, it can also be completed on time in nondecreasing deadline order.

Consider an adjacent inversion: job $x$ is before job $y$, but $d_x>d_y$. Let their starting time be $S$. Before the swap, feasibility gives
$$
S+p_x+p_y\le d_y<d_x.
$$
After putting $y$ first, it finishes no later than $S+p_x+p_y\le d_y$, and $x$ finishes at the unchanged time $S+p_x+p_y<d_x$. Thus the swap is safe. Removing all inversions proves the lemma.

> [!note] Lemma 2 — A failed deadline forces a rejection
> If the deadline-sorted order cannot finish job $k$, then at least one of the first $k$ jobs must be rejected by every schedule.

Because $k$ is the first failure,
$$
\sum_{i=1}^{k}p_i>d_k.
$$
Suppose some schedule could finish all first $k$ jobs, and let $j$ be the last of these jobs that it finishes. Its completion time would be at least
$$
\sum_{i=1}^{k}p_i>d_k\ge d_j,
$$
which contradicts the deadline of $j$. Therefore at least one of these jobs is unavoidably rejected.

> [!note] Lemma 3 — The first popped job can be rejected optimally
> Let $k$ be the first job that misses its deadline during the scan, and let $m$ be the longest job among the first $k$ jobs. There exists an optimal schedule that rejects $m$.

Take any optimal schedule with accepted set $S$ and rejected set $R$. If $m\in R$, the claim already holds. Otherwise, Lemma 2 guarantees that this schedule rejects some job $r$ among the first $k$ jobs.

Construct
$$
S'=(S\setminus\{m\})\cup\{r\}.
$$
The two sets have the same size. By Lemma 1, arrange $S'$ by deadline. Since $m$ is a longest job among the first $k$,
$$
p_r\le p_m.
$$
For every $j<k$, the jobs of $S'$ among the first $j$ jobs form a subset of the first $j$ deadline-sorted jobs. Because $k$ was the first failure, their total time is at most $d_j$. At $k$ itself,
$$
\sum_{i\in[1,k]\setminus\{m\}}p_i
\le \sum_{i=1}^{k-1}p_i
\le d_{k-1}\le d_k.
$$
Thus the prefix through $k$ is feasible. After $k$, replacing $m$ by job $r$, whose duration is no greater, means every subsequent job in $S'$ starts no later than its counterpart in $S$. Hence $S'$ is feasible and has the same size as the original optimum. It is another optimal schedule, and it rejects $m$.

> [!note] Theorem
> The algorithm repairs the maximum possible number of buildings.

Let $\operatorname{REJ}(I)$ be the minimum number of jobs that must be rejected in an instance $I$. Induct on $\operatorname{REJ}(I)$.

If $\operatorname{REJ}(I)=0$, Lemma 1 shows that deadline order completes every job, so the algorithm rejects none.

Otherwise, let $m$ be the first job popped by the algorithm and define
$$
I^-=I\setminus\{m\}.
$$
By Lemma 3, some optimal schedule for $I$ rejects $m$, so
$$
\operatorname{REJ}(I^-)=\operatorname{REJ}(I)-1.
$$
After popping $m$, the algorithm's remaining work is exactly the same as running it on $I^-$. By the induction hypothesis it rejects the minimum possible number of jobs from $I^-$. Including $m$, it therefore rejects exactly $\operatorname{REJ}(I)$ jobs from $I$, so the number it repairs is maximum.

## Complexity

Sorting costs $O(n\log n)$. Every building is inserted into the heap once and removed at most once.

```text
Time:  O(n log n)
Space: O(n)
```

## Accepted code

> [!success]- My accepted code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1.5e5+10;
> struct node{
>     ll t1,t2;
>     bool operator <(const node &x) const{
>         if(t2!=x.t2) return t2<x.t2;
>         else return t1<x.t1;
>     }
> }a[N];
> ll n,ans,sum;
> priority_queue<int,vector<int>,less<int> > q;
> int main(){
>     //freopen(".in","r",stdin);
>     //freopen(".out","w",stdout);
>     ios::sync_with_stdio(false);
>     cin.tie(NULL);cout.tie(NULL);
>     cin>>n;
>     for(int i=1;i<=n;i++) cin>>a[i].t1>>a[i].t2;
>     sort(a+1,a+n+1);
>     for(int i=1;i<=n;i++){
>         sum+=a[i].t1;q.push(a[i].t1);ans++;
>         if(sum>a[i].t2){
>             --ans;sum-=q.top();q.pop();
>         }
>     }
>     cout<<ans;
>     return 0;
> }
> ```

## Related

- [[luogu P15699]] — the same scheduling theorem hidden behind balloon altitude constraints.
- [[Greedy]] — exchange arguments and regret-greedy patterns.
- [Recommended correctness proof](https://www.luogu.com.cn/article/4h7z8emw)
