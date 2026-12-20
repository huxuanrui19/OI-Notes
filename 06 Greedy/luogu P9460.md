---
aliases:
  - Mode I
  - Luogu P9460
  - P9460
tags:
  - greedy
  - counting
  - sorting
  - binary-search
  - prefix-sum
  - luogu
indexes:
  - "[[Greedy]]"
  - "[[General Techniques]]"
source: P9460
link: https://www.luogu.com.cn/problem/P9460
---

# P9460 "Mode I"

> [!abstract] Problem summary
> Given a sequence of length $n$, perform $k$ operations. In each operation, one element can be changed into any integer. Find how many integers can become a mode of the resulting sequence. If infinitely many integers are possible, output `pigstd`.

## Core idea

The actual values are unimportant; only their occurrence counts matter.

Let the positive occurrence counts, sorted in descending order, be
$$c_1\ge c_2\ge\cdots\ge c_m>0.$$

We also append
$$c_{m+1}=0,$$
which represents any integer that does not occur in the original sequence.

Consider a candidate whose original occurrence count is $x$. In $k$ operations, its occurrence count can increase to at most
$$T=x+k.$$

Therefore, every other value whose occurrence count is greater than $T$ must be reduced. A value occurring $c_j$ times requires at least
$$c_j-T$$
modifications to bring its count down to $T$.

Hence the minimum number of mandatory modifications is
$$
E(x)=\sum_{c_j>T}(c_j-T).
$$

The candidate can become a mode if and only if
$$E(x)\le k.$$

### Why this condition is necessary

After $k$ operations, the candidate can occur no more than $x+k$ times. Thus every value initially occurring more than $x+k$ times must lose at least the excess part. If the total excess is greater than $k$, there are not enough operations.

### Why this condition is sufficient

First, change the mandatory excess elements into the candidate. This simultaneously decreases every oversized competitor and increases the candidate's count.

Use the remaining operations to change other elements into the candidate. If there are fewer than $k$ non-candidate elements, the whole sequence can already be made equal to the candidate, and any extra operations can be wasted without affecting the final possibility. Therefore, when $E(x)\le k$, the candidate can be made a mode.

## Prefix sums and binary search

Let
$$S_i=\sum_{j=1}^{i}c_j.$$

Because the occurrence counts are sorted in descending order, all counts greater than $T=x+k$ form a prefix. Suppose this prefix has length $t$. Then
$$
E(x)=S_t-tT.
$$

The code finds $t$ with

```cpp
int t=lower_bound(a+1,a+pos,num,greater<int>())-(a+1);
```

Here `num` is $T$. The search range only needs to contain the frequencies before `pos`, because every later frequency is at most $x$, and hence cannot be greater than $x+k$.

The predicate is therefore:

```cpp
ll tot=sum[t]-1LL*t*num;
return tot<=k;
```

## Detecting an infinite answer

The first zero after the positive occurrence counts represents an integer that is absent from the original sequence.

If a candidate with initial frequency $0$ can become a mode, then any of the infinitely many absent integers can do so. Thus:

```cpp
if(cal(cnt)) cout<<"pigstd";
```

Otherwise, only the values already present in the sequence can be answers, so the code checks positions $1$ through `cnt-1`.

## Correctness proof

> [!note] Theorem
> The algorithm outputs exactly the number of integers that can become a mode, or `pigstd` when this number is infinite.

For a candidate with original frequency $x$, let $T=x+k$. Its final frequency cannot exceed $T$. Therefore every frequency greater than $T$ must be reduced to at most $T$, requiring at least
$$E(x)=\sum_{c_j>T}(c_j-T)$$
operations. If $E(x)>k$, the candidate is impossible.

If $E(x)\le k$, perform these mandatory changes and change the removed elements into the candidate. The remaining operations can further increase the candidate or be wasted after every element has become equal to it. Hence the candidate can become a mode. Thus `cal(pos)` is true exactly for feasible candidates.

The appended zero count represents every absent integer. If it is feasible, infinitely many integers are feasible and the algorithm prints `pigstd`. Otherwise no absent integer is feasible, and counting the feasible positive counts gives exactly the finite answer. Therefore the algorithm is correct.

## Complexity

Counting frequencies costs $O(n)$. Sorting and checking every candidate with binary search cost $O(n\log n)$ in total.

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
> const int N=1e6+10;
> int n,k,cnt,a[N],sum[N];
> bool cal(int pos){
>     int num=a[pos]+k;
>     int t=lower_bound(a+1,a+pos,num,greater<int>())-(a+1);
>     ll tot=sum[t]-1LL*t*num;
>     return tot<=k;
> }
> int main(){
>     ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
>     cin>>n>>k;
>     for(int i=1,num;i<=n;i++){
>         cin>>num;
>         a[num]++;
>     }
>     sort(a+1,a+n+1,greater<int>());
>     for(cnt=1;cnt<=n+1;cnt++){
>         if(a[cnt]==0) break;
>     }
>     for(int i=1;i<=cnt;i++) sum[i]=sum[i-1]+a[i];
>     if(cal(cnt)){
>         cout<<"pigstd";
>         return 0;
>     }
>     int ans=0;
>     for(int i=1;i<cnt;i++){
>         if(cal(i))ans++;
>     }
>     cout<<ans;
>     return 0;
> }
> ```

## WA record

> [!failure]- My wrong code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e6+10;
> int n,k,cnt,a[N],at[N],sum[N];
> bool cal(int pos){
>     int num=a[pos]+k;
>     if(pos==1) return true;
>     int t=upper_bound(at+cnt+1-pos,at+cnt+1,num)-at-cnt-1+pos;
>     if(t>cnt) return true;
>     t=cnt+1-t;
>     ll tot=sum[t]-sum[0]-t*num;
>     if(tot<=k) return true;
>     return false;
> }
> int main(){
>     ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
>     cin>>n>>k;
>     for(int i=1,num;i<=n;i++){
>         cin>>num;
>         a[num]++;
>     }
>     sort(a+1,a+n+1,greater<int>());
>     for(cnt=1;cnt<=n+1;cnt++){
>         if(a[cnt]==0) break;
>     }
>     for(int i=1;i<=cnt;i++) sum[i]=sum[i-1]+a[i];
>     for(int i=1;i<=cnt;i++) at[i]=a[1+cnt-i];
>     ll ans=0;
>     for(int i=1;i<=cnt;i++){
>         if(cal(i))ans++;
>     }
>     if(ans==cnt) cout<<"pigstd";
>     else cout<<ans;
>     return 0;
> }
> ```

### Reason for WA

The array `at` is the reversed version of `a`, so it is sorted in ascending order. In `cal(pos)`, the searched range

```cpp
[at+cnt+1-pos, at+cnt+1)
```

has length `pos`.

After

```cpp
int t=upper_bound(...)-at-cnt-1+pos;
```

the value of `t` is the number of elements in this range that are less than or equal to `num`. Therefore, the number of elements greater than `num` should be

```cpp
pos-t
```

but the wrong code uses

```cpp
cnt+1-t
```

instead. Since `cnt` is the total number of frequency entries, not the length of the searched range, this produces the wrong prefix length. Consequently,

```cpp
sum[t]-t*num
```

no longer equals the required excess
$$\sum_{c_j>num}(c_j-num).$$

The check

```cpp
if(t>cnt) return true;
```

also cannot fix the problem: before the incorrect conversion, `t` lies between $0$ and `pos`, so it can never be greater than `cnt`.

### Counterexample

```text
Input:
3 1
1 1 1

Wrong output:
pigstd

Correct output:
1
```

The original value $1$ occurs three times. After one modification, a newly introduced integer can occur only once, while $1$ still occurs twice, so no absent integer can become a mode. Only $1$ is possible.

For the zero-frequency candidate, the correct excess is
$$3-(0+1)=2>k.$$

The wrong boundary conversion calculates the prefix length incorrectly and obtains an excess of only $1$, so it mistakenly decides that every absent integer is feasible and prints `pigstd`.

The accepted version avoids this fragile reverse-index conversion entirely by binary-searching the descending frequency array directly.
