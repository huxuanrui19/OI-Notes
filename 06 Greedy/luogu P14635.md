---
aliases:
  - "[NOIP 2025] Candy Store"
  - "[NOIP 2025] 糖果店"
  - Luogu P14635
  - P14635
tags:
  - greedy
  - regret-greedy
  - sorting
  - decomposition
  - noip
  - luogu
indexes:
  - "[[Greedy]]"
source: P14635
link: https://www.luogu.com.cn/problem/P14635
---

# P14635 [NOIP 2025] 糖果店

> [!abstract] Problem summary
> Candy type $i$ costs $x_i,y_i,x_i,y_i,\ldots$ for successive purchases. Every type has unlimited stock. Given $m$ money, maximize the number of candies bought.

The clean algebraic method enumerates how many types are bought an odd number of times. This note instead implements the requested **regret greedy**: initially spend everything on the cheapest two-candy bundle, then undo bundles when cheap single candies can improve the answer.

## Decompose every purchase count

If type $i$ is bought $k_i$ times, write
$$
k_i=2q_i+r_i,
\qquad q_i\ge0,\quad r_i\in\{0,1\}.
$$

Its cost is
$$
q_i(x_i+y_i)+r_ix_i.
$$

Therefore every plan consists of:

- **two-candy bundles:** cost $x_i+y_i$, value $2$, unlimited for each type;
- **single candies:** cost $x_i$, value $1$, at most one for each type.

Let
$$
C=\min_i(x_i+y_i).
$$
Every bundle in an optimal plan can use the type attaining $C$. Replacing a more expensive bundle by this cheapest bundle keeps the candy count and never increases cost. Thus only one unlimited bundle price matters.

The remaining single prices are $x_1,\ldots,x_n$. Sort them in nondecreasing order. If exactly $s$ singles are bought, choosing the cheapest $s$ is optimal.

## Regret-greedy view

Initially spend as much money as possible on cheapest bundles:
$$
q=\left\lfloor\frac{m}{C}\right\rfloor,
\qquad \text{left}=m-qC.
$$
This gives $2q$ candies.

Now scan the sorted single prices $x$:

- If `left >= x`, buy the single directly.
- Otherwise, regret one earlier bundle: decrease $q$ by one and return $C$ money.
- Buy the single and continue.
- Record the largest candy count seen, because immediately after a regret the current count may temporarily decrease.

The regret is useful only when
$$
2x<C.
$$
If $2x\ge C$, two current-or-later singles cost at least one bundle. Replacing a bundle can no longer increase the number of candies, so the scan may stop.

## Maintained invariant

After buying a prefix of the sorted singles:

- `pairs` is the maximum number of $C$-cost bundles affordable with that prefix;
- `left` is the remaining money and satisfies $0\le\text{left}<C$;
- `singles + 2 * pairs` is the best count for this exact single prefix.

When `left < x` and $2x<C$, returning one bundle is enough because $C>x$. After paying $x$, the new remainder is still below $C$, since the old remainder was smaller than $x$.

## Correctness proof

> [!note] Lemma 1 — Only the cheapest bundle type is needed
> Some optimal solution buys every two-candy bundle at price $C$.

Replace every bundle of price $x_i+y_i>C$ by a bundle of the type attaining $C$. The number of candies is unchanged and the total cost does not increase.

> [!note] Lemma 2 — Chosen singles form a sorted prefix
> If an optimal solution buys $s$ singles, it may be assumed to buy the $s$ smallest $x_i$ values.

If it buys a single of price $x_j$ but skips a cheaper $x_i$, exchange them. This preserves the number of candies and cannot increase cost. Repeating the exchange produces a prefix.

For a prefix with sum $P_s$, the best possible count is therefore
$$
f(s)=s+2\left\lfloor\frac{m-P_s}{C}\right\rfloor.
$$

> [!note] Lemma 3 — Every performed regret is safe
> When the next single costs $x$, the remaining money is insufficient, and $2x<C$, returning one bundle is the only way to reach a potentially better prefix and never skips a better solution.

All later singles cost at least $x$. Without returning a bundle, the next prefix is unaffordable. Returning more than one bundle immediately is unnecessary: one returned bundle gives $C>x$, enough to buy the next single. Further regrets will occur later if needed, so every relevant prefix is examined in order.

> [!note] Lemma 4 — The stopping condition is safe
> If the next unaffordable single satisfies $2x\ge C$, no later prefix can improve the best recorded answer.

All remaining singles cost at least $x$. Replacing one bundle loses two candies and releases $C$ money. Because two remaining singles cost at least $2x\ge C$, this replacement cannot gain more candies than it loses. Replacing additional bundles has the same problem. Hence no later prefix can improve the answer.

> [!note] Theorem
> The regret-greedy algorithm returns the maximum number of candies purchasable with $m$ money.

By Lemmas 1 and 2, every optimum is represented by some prefix of sorted singles plus cheapest bundles. The maintained invariant evaluates each prefix reached by safe regrets. Lemma 3 proves that no potentially improving prefix is skipped, and Lemma 4 proves that stopping discards only non-improving prefixes. Taking the maximum recorded count therefore yields the global optimum.

## Complexity

```text
Time:  O(n log n)
Space: O(n)
```

`m` is as large as $10^{18}$, so all costs, money, and the answer must use `long long`.

## Regret-greedy code

> [!success]- Regret-greedy implementation
> ```cpp
> #include <bits/stdc++.h>
> using namespace std;
> using ll = long long;
>
> int main() {
>     ios::sync_with_stdio(false);
>     cin.tie(nullptr);
>
>     int n;
>     ll m;
>     cin >> n >> m;
>
>     vector<ll> single(n);
>     ll bundle = LLONG_MAX;
>
>     for (int i = 0; i < n; ++i) {
>         ll x, y;
>         cin >> x >> y;
>         single[i] = x;
>         bundle = min(bundle, x + y);
>     }
>
>     sort(single.begin(), single.end());
>
>     ll pairs = m / bundle;
>     ll left = m % bundle;
>     ll singles = 0;
>     ll answer = 2 * pairs;
>
>     for (ll x : single) {
>         if (left < x) {
>             if (pairs == 0 || 2 * x >= bundle) break;
>
>             // Regret one two-candy bundle and return its money.
>             --pairs;
>             left += bundle;
>         }
>
>         if (left < x) break;
>
>         left -= x;
>         ++singles;
>         answer = max(answer, singles + 2 * pairs);
>     }
>
>     cout << answer << '\n';
>     return 0;
> }
> ```

## Alternative method

The ordinary greedy method is recorded separately in [[luogu P14635 ordinary greedy]]. It enumerates the number $s$ of sorted single candies and evaluates
$$
s+2\left\lfloor\frac{m-P_s}{C}\right\rfloor
$$
for every affordable prefix. Both methods use the same bundle decomposition; they differ only in how they traverse the possible prefixes.

## Related

- [[luogu P14635 ordinary greedy]] — your prefix-enumeration implementation.
- [[luogu P14361]] — regret minimum-loss assignments after an unconstrained optimum.
- [[Greedy#Regret greedy]] — comparison of the different regret mechanisms.
