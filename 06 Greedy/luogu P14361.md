---
aliases:
  - "[CSP-S 2025] Club Recruitment"
  - "[CSP-S 2025] 社团招新"
  - Luogu P14361
  - P14361
tags:
  - greedy
  - regret-greedy
  - priority-queue
  - exchange-argument
  - csp-s
  - luogu
indexes:
  - "[[Greedy]]"
source: P14361
link: https://www.luogu.com.cn/problem/P14361
---

# P14361 [CSP-S 2025] 社团招新

> [!abstract] Problem summary
> Assign each of $n$ people to one of three departments. Person $i$ contributes satisfaction $a_{i,j}$ when assigned to department $j$. No department may contain more than $n/2$ people. Maximize total satisfaction.

This is a regret-greedy problem, but unlike [[luogu P4053]], the conflict is not a missed deadline. We first take the unconstrained best assignment, then regret the cheapest assignments until the capacity constraint is satisfied.

## Start from the unconstrained optimum

Ignore department capacities temporarily. Assign every person to a department with maximum satisfaction:
$$
d_i=\arg\max_{j\in\{1,2,3\}}a_{i,j}.
$$
This gives the largest possible total if there were no capacity restriction:
$$
\text{base}=\sum_{i=1}^{n}a_{i,d_i}.
$$

If all three department sizes are at most $n/2$, this assignment is already optimal.

## Regret cost

Suppose person $i$ was initially assigned to department $d_i$. If this assignment must be undone, the best alternative is the better of the other two departments.

Define the change in satisfaction as
$$
\Delta_i=\max_{j\ne d_i}a_{i,j}-a_{i,d_i}\le 0.
$$

Equivalently, the nonnegative loss is
$$
\operatorname{loss}_i=-\Delta_i
=a_{i,d_i}-\max_{j\ne d_i}a_{i,j}.
$$

For each department, store the $\Delta_i$ values of the people who initially chose it in a max-heap. The heap top is closest to zero, so it is the assignment that costs the least satisfaction to regret.

## Why only one department can overflow

Let the capacity be $h=n/2$. Two departments cannot both contain more than $h$ people, because their combined size would then exceed $n$.

Therefore, at most one department needs repair. If department $d$ initially contains $c_d>h$ people, exactly
$$
r=c_d-h
$$
of its assignments must be changed.

Moving these $r$ people cannot overflow a destination department. Before the moves, all other departments together contain
$$
n-c_d=h-r
$$
people. Even if all $r$ moved people enter the same department, its final size is at most $(h-r)+r=h$.

## Algorithm

For every person:

1. choose a department with maximum satisfaction;
2. add that maximum to the answer;
3. calculate the best change $\Delta_i$ if this choice is regretted;
4. push $\Delta_i$ into the heap of the chosen department.

For each department whose heap contains more than $n/2$ people, repeatedly pop its largest $\Delta$ and add it to the answer.

Because $\Delta\le0$, this subtracts the smallest possible loss each time.

## Correctness proof

> [!note] Lemma 1 — An optimal repair moves exactly the excess number
> If one department exceeds capacity by $r$, some optimal solution changes exactly $r$ of its initial assignments.

At least $r$ people must leave to satisfy the capacity. Moving more than $r$ is unnecessary. Every move changes a person from a maximum-satisfaction department to a no-better alternative, so its contribution cannot increase. Hence an optimal solution never needs more than $r$ moves.

> [!note] Lemma 2 — Each moved person should take their best alternative
> Once person $i$ is chosen to leave their original department, assigning them to the better of the other two departments is optimal.

The destination capacities cannot be violated by these moves, as shown above. Thus there is no benefit in choosing the worse alternative, and the optimal contribution change for person $i$ is exactly $\Delta_i$.

> [!note] Lemma 3 — Regretting the largest $\Delta$ values is optimal
> Among the people initially assigned to the overflowing department, an optimal solution moves the $r$ people with the largest $\Delta_i$ values.

Suppose a solution moves person $x$ but keeps person $y$, where $\Delta_x<\Delta_y$. Swap their roles: keep $x$ and move $y$. The department sizes are unchanged, while the satisfaction changes from $\Delta_x$ to the larger value $\Delta_y$. The new solution is no worse. Repeating this exchange leaves exactly the $r$ largest $\Delta$ values selected.

> [!note] Theorem
> The algorithm outputs the maximum possible total satisfaction.

The initial assignment is the unconstrained maximum. By Lemma 1, only the exact excess number of assignments must be regretted. Lemma 2 gives the best destination for every moved person, and Lemma 3 proves that the heap selects the minimum-loss set of people to move. The resulting assignment is feasible and loses as little satisfaction as possible from the unconstrained maximum, so it is globally optimal.

## Complexity

Every person is inserted into one heap and removed at most once.

```text
Time:  O(n log n)
Space: O(n)
```

The maximum answer is $10^5\cdot2\times10^4=2\times10^9$, which fits in signed `int`, although `long long` is also a safe choice.

## Accepted code

> [!success]- My accepted code
> ```cpp
> #include<bits/stdc++.h>
> #define pii pair<int,int>
> using namespace std;
> typedef long long ll;
> const int N=1e5+10;
> ll a[N][3];
> int main(){
>     //freopen(".in","r",stdin);
>     //freopen(".out","w",stdout);
>     ios::sync_with_stdio(false);
>     cin.tie(NULL);
>     cout.tie(NULL);
>     int t;
>     cin>>t;
>     while(t--){
>         int n;
>         cin>>n;
>         for(int i=1;i<=n;i++){
>             for(int j=0;j<=2;j++){
>                 cin>>a[i][j];
>             }
>         }
>         priority_queue<int,vector<int>,less<int> > u;
>         priority_queue<int,vector<int>,less<int> > v;
>         priority_queue<int,vector<int>,less<int> > w;
>         int ans=0;
>         for(int i=1;i<=n;i++){
>             int maxn=-1,idx=-1;
>             for(int j=0;j<=2;j++){
>                 if(a[i][j]>maxn){
>                     maxn=a[i][j];
>                     idx=j;
>                 }
>             }
>             if(idx==0) u.push(max(a[i][1]-maxn,a[i][2]-maxn));
>             if(idx==1) v.push(max(a[i][0]-maxn,a[i][2]-maxn));
>             if(idx==2) w.push(max(a[i][1]-maxn,a[i][0]-maxn));
>             ans+=maxn;
>         }
>         while(u.size()>(n/2)){
>             int x=u.top();
>             ans+=x;
>             u.pop();
>         }
>         while(v.size()>(n/2)){
>             int x=v.top();
>             ans+=x;
>             v.pop();
>         }
>         while(w.size()>(n/2)){
>             int x=w.top();
>             ans+=x;
>             w.pop();
>         }
>         while(!u.empty()) u.pop();
>         while(!v.empty()) v.pop();
>         while(!w.empty()) w.pop();
>         cout<<ans<<"\n";
>     }
>     return 0;
> }
> ```

## Related

- [[luogu P14635]] — regret a bulk purchase to make room for better individual choices.
- [[Greedy#Regret greedy]] — the general accept-first, repair-later pattern.
