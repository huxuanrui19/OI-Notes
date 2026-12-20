---
aliases:
  - P14635 Ordinary Greedy
  - P14635 Prefix Enumeration
  - 糖果店普通贪心
tags:
  - greedy
  - ordinary-greedy
  - sorting
  - prefix-sum
  - enumeration
  - decomposition
  - noip
  - luogu
indexes:
  - "[[Greedy]]"
source: P14635
link: https://www.luogu.com.cn/problem/P14635
---

# P14635 糖果店 — Ordinary Greedy

> [!abstract] Method summary
> Decompose every purchase plan into unlimited two-candy bundles and at most one single candy from each type. Use only the cheapest bundle type, sort the single prices, and enumerate how many cheapest singles to buy.

This note records the ordinary greedy solution and your code. For the accept-then-undo approach, see [[luogu P14635|P14635 — Regret Greedy]].

## Bundle decomposition

If candy type $i$ is bought $k_i$ times, write
$$
k_i=2q_i+r_i,
\qquad q_i\ge0,\quad r_i\in\{0,1\}.
$$

Its cost becomes
$$
q_i(x_i+y_i)+r_ix_i.
$$

Thus every plan is composed of two independent choices:

| Choice | Cost | Candies | Limit |
| --- | ---: | ---: | --- |
| one pair of type $i$ | $x_i+y_i$ | $2$ | unlimited |
| one extra single of type $i$ | $x_i$ | $1$ | at most once |

## Greedy choice 1: use only the cheapest pair

Let
$$
C=\min_i(x_i+y_i).
$$

If a plan uses a pair costing more than $C$, replace it with a pair costing $C$. The number of candies stays unchanged and the cost does not increase. Therefore every pair may be bought from one type attaining $C$.

The code sorts the structures by `tot = x + y`, so

```cpp
c[1].tot
```

is exactly $C$. Finding the minimum directly would also be sufficient.

## Greedy choice 2: the selected singles form a prefix

Sort all first-purchase prices:
$$
b_1\le b_2\le\cdots\le b_n,
$$
where the $b_i$ values are the original $x_i$ values.

If exactly $s$ singles are bought, the minimum possible single cost is achieved by choosing the first $s$:
$$
P_s=\sum_{i=1}^{s}b_i.
$$

After paying $P_s$, all remaining money should buy cheapest pairs. The total candy count is
$$
f(s)=s+2\left\lfloor\frac{m-P_s}{C}\right\rfloor,
\qquad P_s\le m.
$$

So it is enough to enumerate $s=0,1,\ldots,n$ and take the maximum $f(s)$.

## Algorithm

1. Store every single price $x_i$.
2. Find the minimum pair price $C=\min(x_i+y_i)$.
3. Sort the single prices and turn them into prefix sums $P_i$.
4. Initialize the answer with the case $s=0$:
   $$
   2\left\lfloor\frac{m}{C}\right\rfloor.
   $$
5. For every affordable prefix $P_i\le m$, update the answer with
   $$
   i+2\left\lfloor\frac{m-P_i}{C}\right\rfloor.
   $$

## Correctness proof

> [!note] Lemma 1
> Some optimal solution buys all pairs at the minimum pair price $C$.

Replace every more expensive pair with a $C$-cost pair. This preserves the candy count and does not increase the total cost.

> [!note] Lemma 2
> For a fixed number $s$ of single candies, choosing the $s$ smallest $x_i$ values is optimal.

If a chosen single is more expensive than an unchosen single, exchange them. The number of candies is unchanged and the cost does not increase. Repeating this exchange gives the sorted prefix with cost $P_s$.

> [!note] Lemma 3
> For a fixed single prefix of size $s$, the formula $f(s)$ gives the maximum possible candy count.

The prefix necessarily costs $P_s$. By Lemma 1, every additional two candies cost at least $C$, and $\lfloor(m-P_s)/C\rfloor$ such pairs are affordable. Hence $f(s)$ is both an upper bound and achievable.

> [!note] Theorem
> The algorithm outputs the maximum number of candies.

Every purchase plan has some number $s\in[0,n]$ of single candies. Lemmas 1–3 show that an optimal plan with this $s$ is represented exactly by $f(s)$. The algorithm checks every affordable value of $s$, including $s=0$, and returns their maximum. Therefore it returns the global optimum.

## Complexity

```text
Time:  O(n log n)
Space: O(n)
```

All costs and prefix sums require `long long` because $m$ may reach $10^{18}$.

## Accepted code

> [!success]- My ordinary-greedy code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e5+10;
> ll n,m,lis[N];
> struct node{
>     ll x,y,tot;
>     bool operator <(const node &tmp)const{
>         return tot<tmp.tot;
>     }
> }c[N];
> int main(){
>     //freopen("candy.in","r",stdin);
>     //freopen("candy.out","w",stdout);
>     ios::sync_with_stdio(false);
>     cin.tie(NULL);
>     cout.tie(NULL);
>     cin>>n>>m;
>     for(int i=1;i<=n;i++){
>         cin>>c[i].x>>c[i].y;
>         c[i].tot=c[i].x+c[i].y;
>         lis[i]=c[i].x;
>     }
>     sort(c+1,c+n+1);
>     sort(lis+1,lis+n+1);
>     for(int i=1;i<=n;i++) lis[i]=lis[i-1]+lis[i];
>     ll ans=m/c[1].tot*2;
>     for(int i=1;i<=n;i++){
>         if(m>=lis[i]) ans=max(ans,i+(m-lis[i])/c[1].tot*2);
>     }
>     cout<<ans;
>     return 0;
> }
> ```

## Comparison with regret greedy

| Ordinary greedy | Regret greedy |
| --- | --- |
| Enumerates every possible number of singles | Starts with the maximum number of pairs |
| Computes the best remaining pair count directly | Returns a pair when cheap singles need its money |
| Uses prefix sums | Maintains remaining money and the best count seen |
| Shorter proof and implementation | Makes the “undo an earlier choice” idea explicit |

Both methods rely on exactly the same structural reduction: one cheapest unlimited pair bundle plus sorted, limited single purchases.

## Related

- [[luogu P14635|P14635 — Regret Greedy]]
- [[Greedy#Regret greedy]]
