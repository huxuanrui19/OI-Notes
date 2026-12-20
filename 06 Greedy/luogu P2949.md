---
aliases:
  - "[USACO09OPEN] Work Scheduling G"
  - Work Scheduling G
  - Luogu P2949
  - P2949
tags:
  - greedy
  - regret-greedy
  - scheduling
  - priority-queue
  - exchange-argument
  - usaco
  - luogu
indexes:
  - "[[Greedy]]"
source: P2949
link: https://www.luogu.com.cn/problem/P2949
---

# P2949 [USACO09OPEN] Work Scheduling G

> [!abstract] Problem summary
> Job $i$ takes exactly one time unit, must be completed by deadline $d_i$, and earns profit $p_i$. Only one job can be completed per time unit. Choose a feasible set of jobs with maximum total profit.

This is a regret-greedy scheduling problem closely related to [[luogu P4053]].

| Problem | Job duration | Job value | Conflict regret |
| --- | --- | --- | --- |
| [[luogu P4053]] | different | all equal to $1$ | remove the longest job |
| P2949 | all equal to $1$ | different | remove the least profitable job |

## Why deadline order?

Sort jobs by nondecreasing deadline. Because every job takes one unit, a selected set is feasible exactly when for every processed deadline $d$, at most $d$ selected jobs have deadlines at most $d$.

Equivalently, after sorting the selected jobs by deadline, the job placed in position $t$ must satisfy
$$
t\le d.
$$

## Core idea: accept first, regret on conflict

Scan jobs in deadline order and tentatively accept every job:

- add its profit to the answer;
- push its profit into a min-heap;
- if the selected count exceeds the current deadline, remove the smallest profit.

When a conflict occurs, at least one selected job must be abandoned. All jobs occupy the same one unit of time, so removing any one restores the same amount of capacity. We therefore regret the job with minimum profit.

```text
sort jobs by deadline
for every (deadline, profit):
    accept the job
    if selected_count > deadline:
        reject the minimum-profit selected job
answer = sum of profits remaining in the heap
```

## Maintained state

- `sum` is the number of currently selected jobs.
- `ans` is their total profit.
- `q` is a min-heap of selected profits.

The code uses

```cpp
priority_queue<int, vector<int>, greater<int>> q;
```

so `q.top()` is the least profitable selected job—the one to regret.

## Correctness proof

The proof follows the same first-conflict structure as [[luogu P4053#Correctness proof]].

> [!note] Lemma 1 — A conflict forces a rejection
> If the scan first violates the deadline at job $k$, at least one of the first $k$ jobs must be rejected by every feasible schedule.

At the conflict there are more than $d_k$ candidate jobs, and all of them have deadlines at most $d_k$. Only $d_k$ unit-time jobs can finish by time $d_k$, so keeping all candidates is impossible.

> [!note] Lemma 2 — Rejecting the minimum-profit candidate is safe
> Let $m$ be a minimum-profit job among the candidates at the first conflict. Some optimal schedule rejects $m$.

Take an optimal schedule. If it already rejects $m$, the claim holds. Otherwise, Lemma 1 says it rejects another candidate $r$ from the conflicting prefix.

Exchange their roles: reject $m$ and accept $r$. Since $m$ has minimum profit,
$$
p_r\ge p_m,
$$
so the total profit does not decrease.

The new accepted prefix is feasible. Before job $k$, the algorithm had no conflict. At $k$, deleting one candidate leaves at most $d_k$ unit-time jobs. Jobs after this prefix are not delayed because one unit-time job was replaced by another. Thus the exchanged schedule is feasible and still optimal, while rejecting $m$.

> [!note] Theorem
> The algorithm outputs the maximum obtainable profit.

Induct on the number of jobs in the instance. If the scan never encounters a conflict, all jobs can be completed; because every profit is positive, accepting all of them is optimal.

Otherwise, let $m$ be the first job popped by the algorithm and remove it to form the smaller instance $I^-=I\setminus\{m\}$. Lemma 2 shows that some optimal schedule for $I$ rejects $m$, so
$$
\operatorname{OPT}(I)=\operatorname{OPT}(I^-).
$$
After popping $m$, the algorithm's remaining execution is exactly the same as running on $I^-$. By the induction hypothesis it obtains $\operatorname{OPT}(I^-)$, which equals $\operatorname{OPT}(I)$. Therefore the final selected set has maximum total profit.

## Complexity

Every job enters the heap once and leaves at most once.

```text
Time:  O(n log n)
Space: O(n)
```

The total profit may exceed 32-bit range, so `ans` must be `long long`.

## Accepted code

> [!success]- My accepted code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e5+10;
> struct node{
>     ll d,p;
>     bool operator <(const node &x) const{
>         return d<x.d;
>     }
> }a[N];
> ll n,ans=0,sum=0;
> priority_queue<int,vector<int>,greater<int> > q;
> int main(){
>     //freopen(".in","r",stdin);
>     //freopen(".out","w",stdout);
>     ios::sync_with_stdio(false);
>     cin.tie(NULL);cout.tie(NULL);
>     cin>>n;
>     for(int i=1;i<=n;i++) cin>>a[i].d>>a[i].p;
>     sort(a+1,a+n+1);
>     for(int i=1;i<=n;i++){
>         sum++;q.push(a[i].p);ans+=a[i].p;
>         if(sum>a[i].d){
>             ans-=q.top();sum--;q.pop();
>         }
>     }
>     cout<<ans;
>     return 0;
> }
> ```

## Common mistakes

- Using a max-heap. The regret target is the **minimum** profit.
- Sorting by profit instead of deadline.
- Comparing the current loop index with the deadline instead of the number of selected jobs.
- Storing the total answer in `int`.
- Removing the new job automatically; an earlier selected job may have smaller profit.

## Related

- [[luogu P4053]] — equal values but different durations; remove the longest job.
- [[luogu P15699]] — P4053 hidden inside a balloon model.
- [[Greedy#Regret greedy]] — the general accept-first, repair-later pattern.
