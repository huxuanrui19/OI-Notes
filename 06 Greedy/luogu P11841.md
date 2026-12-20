---
aliases:
  - "[USACO25FEB] Transforming Pairs S"
  - Luogu P11841
  - P11841
tags:
  - greedy
  - number-theory
  - euclidean-algorithm
  - usaco
  - luogu
indexes:
  - "[[Greedy]]"
  - "[[Mathematics]]"
source: P11841
link: https://www.luogu.com.cn/problem/P11841
---

# P11841 [USACO25FEB] Transforming Pairs S

> [!abstract] Problem summary
> Starting from $(a,b)$, one operation changes it to either $(a+b,b)$ or $(a,a+b)$. Find the minimum number of operations needed to reach $(c,d)$, or output $-1$ if this is impossible.

## Core idea: reverse the operations

Forward operations only increase numbers, and their order appears difficult to choose. Starting from the target makes the last operation almost forced:

- if the last operation increased the first number, the previous state was $(c-d,d)$;
- if it increased the second number, the previous state was $(c,d-c)$.

We may only perform a reverse operation if neither coordinate falls below the required starting value. Therefore:

- subtract $d$ from $c$ while $c-d\ge a$;
- subtract $c$ from $d$ while $d-c\ge b$;
- if neither subtraction is legal and the current pair is not $(a,b)$, the target is unreachable.

This is a bounded version of the subtractive Euclidean algorithm.

## Accelerating repeated subtractions

Suppose $c-d\ge a$. As long as $d$ is unchanged, we can repeatedly subtract $d$ from $c$. The largest legal number of subtractions is
$$
q=\left\lfloor\frac{c-a}{d}\right\rfloor.
$$

Thus we perform all $q$ reverse operations at once:
$$
c\gets c-qd,\qquad \text{ans}\gets\text{ans}+q.
$$

The case for decreasing $d$ is symmetric. This quotient jump is the same acceleration used by the ordinary Euclidean algorithm and is necessary because the values can be as large as $10^{18}$.

## Why the reverse choice is forced

At any state different from $(a,b)$, both reverse moves cannot be legal simultaneously. If they were, then
$$
c-d\ge a>0
$$
and
$$
d-c\ge b>0,
$$
which is impossible.

Consequently, whenever a predecessor exists, its type is uniquely determined. Taking all consecutive reverse operations of that type cannot skip another choice: the other coordinate stays fixed until the current coordinate can no longer be reduced.

## Correctness proof

> [!note] Lemma 1
> If $c-d\ge a$, every valid construction of $(c,d)$ ends with an operation on the first coordinate, and reversing it gives $(c-d,d)$.

The inequality $c>d$. Hence the last operation cannot have increased the second coordinate, because that would make the second coordinate larger than the first. The first coordinate must have been increased, and reversing that operation is legal because $c-d\ge a$.

The symmetric claim holds when $d-c\ge b$.

> [!note] Lemma 2
> A quotient jump performs exactly the forced consecutive reverse operations and never crosses below the starting pair.

For $q=\lfloor(c-a)/d\rfloor$, we have $c-qd\ge a$, while $c-(q+1)d<a$. Thus exactly $q$ consecutive subtractions are legal.

> [!note] Theorem
> The algorithm outputs the minimum number of operations, or $-1$ exactly when the target is unreachable.

By Lemma 1, every reverse step taken by the algorithm is forced for any valid construction. Lemma 2 shows that batching preserves precisely those steps. If the algorithm reaches $(a,b)$, reversing the recorded steps gives a valid construction, and because every step was forced, its length is minimal. If neither reverse move is legal before reaching $(a,b)$, no valid predecessor exists, so reaching the target is impossible.

## Complexity

The quotient jumps behave like Euclidean-algorithm divisions.

```text
Time:  O(log(max(c,d))) per test case
Space: O(1)
```

## Code

> [!success]- Accepted code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e5+10;
> ll T,a,b,c,d;
> ll solve(){
> 	ll ans=0;
> 	while(a!=c||b!=d){
> 		ll cnt=0;
> 		if((c-a)>=d){
> 			cnt+=(c-a)/d;
> 			c-=cnt*d;
> 			ans+=cnt;
> 		}
> 		else if((d-b)>=c){
> 			cnt+=(d-b)/c;
> 			d-=cnt*c;
> 			ans+=cnt;
> 		}
> 		else return -1;
> 	}
> 	return ans;
> }
> int main() {
> 	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
> 	//freopen(".in","r",stdin);
> 	//freopen(".out","w",stdout);
> 	cin>>T;
> 	while(T--){
> 		cin>>a>>b>>c>>d;
> 		cout<<solve()<<"\n";
> 	}
> 	return 0;
> }
> ```
