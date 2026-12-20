---
aliases:
  - "[2018 KAIST RUN Spring] Touch The Sky"
  - Touch The Sky
  - Luogu P15699
  - P15699
tags:
  - greedy
  - regret-greedy
  - scheduling
  - priority-queue
  - modeling
  - luogu
indexes:
  - "[[Greedy]]"
source: P15699
link: https://www.luogu.com.cn/problem/P15699
proof: https://www.luogu.com.cn/article/4h7z8emw
---

# P15699 [2018 KAIST RUN Spring] Touch The Sky

> [!abstract] Problem summary
> Balloon $i$ may be inflated only when the house's current altitude is at most $L_i$. It then raises the house by exactly $D_i$ before bursting. Find the maximum number of balloons that can burst.

The story is different from [[luogu P4053]], but after one modeling step they are the same scheduling problem.

## The key transformation

Suppose the total altitude before balloon $i$ is used is $S$. Its original restriction is
$$
S\le L_i.
$$

After this balloon finishes, the altitude is $S+D_i$. Adding $D_i$ to both sides gives
$$
S+D_i\le L_i+D_i.
$$

Now interpret:

| Balloon quantity | Scheduling quantity |
| --- | --- |
| altitude increase $D_i$ | processing time $p_i=D_i$ |
| latest starting altitude $L_i$ | latest starting time |
| $L_i+D_i$ | completion deadline $d_i$ |

Therefore balloon $i$ is usable exactly when its corresponding job finishes by deadline
$$
d_i=L_i+D_i.
$$

The problem has become: schedule the maximum number of jobs on one machine, where job $i$ takes $D_i$ time and has deadline $L_i+D_i$.

## Algorithm

1. Sort balloons by $L_i+D_i$.
2. Tentatively select the current balloon and add $D_i$ to the total altitude.
3. If the total exceeds the current $L_i+D_i$, remove the selected balloon with the largest $D$.
4. The final heap size is the maximum number of balloons.

The maximum heap is important. When one balloon must be abandoned, abandoning the largest altitude increase preserves the selected count and makes the remaining total altitude as small as possible.

## Correctness proof

The full first-rejection exchange proof appears in [[luogu P4053#Correctness proof]] and comes from the [article you recommended](https://www.luogu.com.cn/article/4h7z8emw). For this problem, the only extra obligation is to prove that the balloon model is exactly the same scheduling model.

> [!note] Lemma 1 — The transformation preserves feasibility
> A balloon can start at altitude $S$ if and only if its corresponding job can finish by deadline $L_i+D_i$.

This follows directly from
$$
S\le L_i
\iff S+D_i\le L_i+D_i.
$$
Thus a feasible balloon order is exactly a feasible job schedule with processing times $D_i$ and deadlines $L_i+D_i$.

> [!note] Lemma 2 — The scheduling greedy is optimal
> After sorting by $L_i+D_i$, popping the maximum $D_i$ at the first conflict is compatible with an optimal solution.

This is exactly Lemma 3 in [[luogu P4053#Correctness proof]] under the substitution
$$
p_i=D_i,\qquad d_i=L_i+D_i.
$$
The proof then inducts on the minimum number of rejected balloons.

> [!note] Theorem
> The algorithm returns the maximum possible number of burst balloons.

By Lemma 1, feasible balloon sequences correspond one-to-one with feasible job schedules and preserve the number selected. Lemma 2 proves that the heap algorithm finds a maximum-cardinality job schedule. Therefore its heap size is also the maximum possible number of burst balloons.

## Why sorting by `L + D` matters

Sorting only by $L$ confuses a start limit with a completion deadline. After the transformation, earliest-deadline-first order requires sorting by
$$
L_i+D_i,
$$
which is exactly what `operator<` in the code does.

## Complexity

```text
Time:  O(n log n)
Space: O(n)
```

The sums may reach about $2.5\times10^{14}$ and $L_i$ may be as large as $10^{15}$, so `long long` is required for `L`, `D`, `L + D`, and the running sum.

## Accepted code

> [!success]- My accepted code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=2.5e5+10;
> struct node{
>     ll l,d;
>     bool operator <(const node &x) const{
>         if(l+d!=x.d+x.l) return l+d<x.d+x.l;
>         else return l<x.l;
>     }
> }cnt[N];
> int n;
> int main(){
>     //freopen(".in","r",stdin);
>     //freopen(".out","w",stdout);
>     ios::sync_with_stdio(false);
>     cin.tie(NULL);cout.tie(NULL);
>     cin>>n;
>     for(int i=1;i<=n;i++){
>         cin>>cnt[i].l>>cnt[i].d;
>     }
>     sort(cnt+1,cnt+n+1);
>     ll sum=0;priority_queue<ll,vector<ll>,less<ll> > q;
>     for(int i=1;i<=n;i++){
>         q.push(cnt[i].d);sum+=cnt[i].d;
>         if(sum<=cnt[i].d+cnt[i].l) continue;
>         else{
>             sum-=q.top();q.pop();
>         }
>     }
>     cout<<q.size();
>     return 0;
> }
> ```

## Related

- [[luogu P4053]] — the direct repair-job version of the same scheduling problem.
- [[Greedy]] — exchange arguments and regret-greedy patterns.
- [Recommended correctness proof](https://www.luogu.com.cn/article/4h7z8emw)
