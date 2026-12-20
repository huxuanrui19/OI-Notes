---
aliases:
  - P14961 XOR and Increasing
  - XOR and Increasing
  - Luogu P14961
tags:
  - greedy
  - xor
  - bitwise
  - difference-array
  - exchange-argument
  - luogu
indexes:
  - "[[Greedy]]"
  - "[[General Techniques]]"
source: P14961
link: https://www.luogu.com.cn/problem/P14961
---

# P14961 XOR and Increasing

> [!abstract] Method summary
> Define the XOR-difference $d_i=a_{i-1}\oplus a_i$. One operation swaps two adjacent differences, so all differences may be permuted arbitrarily. Starting from $a_1$, repeatedly choose a currently legal difference whose highest set bit is as low as possible.

## Transform the operation into adjacent swaps

For $2\le i\le n$, define
$$
d_i=a_{i-1}\oplus a_i.
$$

Suppose an operation is performed on $a_i$:
$$
a_i'=a_{i-1}\oplus a_i\oplus a_{i+1}.
$$

Only $d_i$ and $d_{i+1}$ change. They become
$$
\begin{aligned}
d_i'
&=a_{i-1}\oplus a_i'\\
&=a_i\oplus a_{i+1}\\
&=d_{i+1},
\end{aligned}
$$

and
$$
\begin{aligned}
d_{i+1}'
&=a_i'\oplus a_{i+1}\\
&=a_{i-1}\oplus a_i\\
&=d_i.
\end{aligned}
$$

Therefore, the operation is exactly
$$
(d_i,d_{i+1})\longrightarrow(d_{i+1},d_i).
$$

Since adjacent swaps can produce any permutation, we may arrange $d_2,d_3,\ldots,d_n$ in any order. The endpoints $a_1$ and $a_n$ never change, so $a_1>a_n$ immediately implies `NO`.

## When is a difference legal?

Let the current value be $x$. After choosing difference $d$, the next value is
$$
x'=x\oplus d.
$$

We need $x'\ge x$. For $d\ne0$, let
$$
h=\operatorname{msb}(d)
$$
be the position of its highest set bit.

All bits above $h$ are unchanged by the XOR. At the first bit that can differ, bit $h$, the bit of $x$ is flipped. Hence
$$
x\oplus d>x
\iff \operatorname{bit}_h(x)=0.
$$

Thus a nonzero difference is currently legal exactly when the bit of $x$ at its highest-set-bit position is zero. A zero difference is always legal because $x\oplus0=x$, so zero differences can be ignored and inserted anywhere afterward.

## The greedy strategy

Group every nonzero difference according to its highest set bit. Let `bucket[h]` contain all differences $d$ with
$$
\operatorname{msb}(d)=h.
$$

Starting from $x=a_1$, repeatedly:

1. scan the nonempty buckets from low bit to high bit;
2. find the first $h$ for which bit $h$ of $x$ is zero;
3. take any $d$ from `bucket[h]`;
4. update $x\gets x\oplus d$;
5. if no bucket is legal while differences remain, answer `NO`.

The rule is therefore:

> [!important] Greedy choice
> Among the differences that are legal **now**, choose one whose highest set bit is as low as possible.

This does not mean sorting all differences by their highest bits once. A low group may currently be blocked and become legal only after a higher difference changes one of its bits.

## Why choose the lower highest bit first?

The essential property is the one-way influence between bit levels:

> A difference whose highest set bit is $h$ can change bits $0,1,\ldots,h$, but it cannot change any bit above $h$.

Consider two differences $p$ and $q$ with
$$
r=\operatorname{msb}(p)
<
s=\operatorname{msb}(q).
$$

Because $p$ has no set bits above $r$, in particular bit $s$ of $p$ is zero. Therefore, using $p$ cannot change bit $s$ of the current value. On the other hand, $q$ may contain any lower bits, including bit $r$, so using $q$ may change whether $p$ is legal.

This gives the asymmetry:

| Choice | Can it affect whether the other choice is legal? |
| --- | --- |
| use lower $p$ first | cannot affect the controlling bit $s$ of $q$ |
| use higher $q$ first | may change the controlling bit $r$ of $p$ |

### Exchange lemma

Suppose both $p$ and $q$ are legal at the current value $x$, and $r<s$.

Since $q$ is legal, bit $s$ of $x$ is zero. After using $p$, bit $s$ remains zero because bit $s$ of $p$ is zero. Therefore $q$ is still legal:
$$
x
\longrightarrow x\oplus p
\longrightarrow x\oplus p\oplus q.
$$

Also, XOR is commutative:
$$
x\oplus p\oplus q=x\oplus q\oplus p.
$$

So putting the lower difference first preserves the final state after both differences, while guaranteeing that the higher difference remains available. The reverse order has no such guarantee because $q$ may toggle bit $r$ and block $p$.

More generally, once a difference with highest bit $s$ is legal, any sequence of legal differences with highest bits below $s$ leaves bit $s$ unchanged. The higher difference can safely wait in reserve while the lower legal differences are processed.

This is the exchange argument behind the greedy rule: higher differences may disturb lower decisions, whereas lower differences cannot disturb higher decisions. Therefore, process the least disruptive legal level first.

### Example: higher first can fail

Let
$$
x=(000)_2,\qquad
p=(011)_2,\qquad
q=(110)_2.
$$

Here $\operatorname{msb}(p)=1$ and $\operatorname{msb}(q)=2$, and both are initially legal.

Using the lower difference first gives
$$
000\xrightarrow{\oplus011}011
\xrightarrow{\oplus110}101,
$$
or
$$
0\to3\to5.
$$

Using the higher difference first gives
$$
000\xrightarrow{\oplus110}110.
$$

Now bit $1$ is one, so $p$ is no longer legal:
$$
110\oplus011=101<110,
$$
which would produce $0\to6\to5$.

### Example: a blocked lower group must wait

Let
$$
x=(010)_2,\qquad
p=(011)_2,\qquad
q=(110)_2.
$$

Although $p$ has the lower highest bit, it is not currently legal because bit $1$ of $x$ is one. The only legal choice is $q$:
$$
010\xrightarrow{\oplus110}100.
$$

Now bit $1$ is zero, so $p$ becomes legal:
$$
100\xrightarrow{\oplus011}111.
$$

The constructed values are $2\to4\to7$. This is why the rule is “lowest **currently legal** group,” not a fixed global sort.

## Why any difference in the chosen bucket is sufficient

Suppose $h$ is the smallest currently legal nonempty bucket. Every difference in this bucket:

- flips bit $h$ from zero to one;
- leaves all bits above $h$ unchanged;
- differs from the others only in bits below $h$.

No nonempty lower bucket is currently legal; otherwise the greedy algorithm would have chosen it instead. Consequently, choosing an element from bucket $h$ cannot destroy an available lower choice. It may unlock some previously blocked lower buckets, which is harmless because the algorithm scans again from bit zero after every operation.

Thus the exact value selected inside the minimum legal bucket does not matter; using the last element of a vector is sufficient.

## Why failure means impossibility

Suppose some nonzero differences remain, but no bucket can be selected. For every remaining difference $d$, if $h=\operatorname{msb}(d)$, then bit $h$ of the current value is one. Therefore
$$
x\oplus d<x
$$
for every possible next difference.

Some remaining difference must be placed next, but every choice would make the sequence decrease. Hence no valid continuation exists, and the answer is `NO`.

## Full example

For
$$
a=\{0,7,6,5,4\},
$$
the differences are
$$
7,1,3,1.
$$

Starting from $x=0$:

| Current $x$ | Chosen $d$ | Highest bit | New $x$ |
| ---: | ---: | ---: | ---: |
| $0$ | $1$ | $0$ | $1$ |
| $1$ | $3$ | $1$ | $2$ |
| $2$ | $1$ | $0$ | $3$ |
| $3$ | $7$ | $2$ | $4$ |

The resulting sequence is
$$
0,1,2,3,4.
$$

## Correctness proof

> [!note] Lemma 1 — Operations arbitrarily permute the XOR-differences
> Performing an operation at position $i$ swaps $d_i$ and $d_{i+1}$ and changes no other difference. Since arbitrary permutations can be formed using adjacent swaps, every ordering of $d_2,\ldots,d_n$ is reachable.

> [!note] Lemma 2 — Legality is determined by the highest set bit
> For nonzero $d$ with $h=\operatorname{msb}(d)$, the first bit at which $x$ and $x\oplus d$ can differ is $h$. Hence $x\oplus d>x$ exactly when bit $h$ of $x$ is zero.

> [!note] Lemma 3 — A lower legal difference is safe before a higher legal difference
> Let $p$ and $q$ be legal, with $\operatorname{msb}(p)<\operatorname{msb}(q)$. Using $p$ cannot change the controlling bit of $q$, so $q$ remains legal. After both operations the state is the same in either order because XOR is commutative. Thus postponing the higher operation behind legal lower operations loses no solution.

> [!note] Lemma 4 — If the greedy algorithm gets stuck, no continuation exists
> When the algorithm gets stuck, the controlling bit of every remaining difference is one in the current value. By Lemma 2, every possible next choice decreases the value, so no legal next step exists.

> [!note] Theorem
> The algorithm prints `YES` exactly when the sequence can be made nondecreasing.

By Lemma 1, the problem is equivalent to finding a legal ordering of all XOR-differences. Lemmas 2 and 3 show that whenever multiple choices are legal, processing the lowest highest-bit group first is safe. Repeating this exchange produces the greedy ordering. If all differences are consumed, that ordering constructs a nondecreasing sequence. If the greedy algorithm stops early, Lemma 4 proves that no legal continuation exists. Therefore the algorithm is correct.

## Complexity

There are at most 64 bit positions for an unsigned 64-bit integer. Every nonzero difference is removed once, and each iteration scans at most 64 buckets.

```text
Time:  O(64n) = O(n log A)
Space: O(n)
```

For the given bound $\sum n\le5\times10^5$, this is easily fast enough.

## Debugging the submitted code

The greedy logic in the submitted code is correct. The WA is caused by the array bound:

```cpp
const int N=1e5+10;
ll n,a[N];
```

The problem allows
$$
\sum n\le5\times10^5,
$$
so one test case may itself have $n$ as large as $5\times10^5$.

`N` equals `100010`, which means the valid indices of `a` are `0` through `100009`. Because the code uses one-based indices `a[1]` through `a[n]`, it is safe only while
$$
n\le100009.
$$

When $n\ge100010$, this loop writes outside the array:

```cpp
for(int i=1;i<=n;i++) cin>>a[i];
```

An out-of-bounds write is undefined behavior. It may overwrite the nearby bucket vectors or other global data, so the program might print a wrong answer, crash, or appear to work depending on the test and compiler. That explains why only the largest data group fails.

The minimum direct repair is:

```cpp
const int N = 5e5 + 10;
```

A safer repair is to allocate `a` from the actual input size inside each test case:

```cpp
vector<unsigned long long> a(n + 1);
```

This also avoids relying on a manually copied maximum constraint.

### Additional robustness improvements

These are not the cause of this WA under the stated value bounds, but they make the implementation safer:

- make the buckets local to each test case, so they are cleared automatically;
- use `unsigned long long` for bit operations;
- use `1ULL` rather than signed `1LL` when testing a 64-bit bit position;
- use `int` for `n`, bucket indices, and the remaining-item count.

## Implementations

> [!bug]- My submitted code — WA because `a` is too small
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e5+10;
> ll n,a[N];
> vector<ll> v[64];
> int main(){
> 	//freopen(".in","r",stdin);
> 	//freopen(".out","w",stdout);
> 	ios::sync_with_stdio(false);
> 	cin.tie(NULL);cout.tie(NULL);
> 	int t;cin>>t;
> 	while(t--){
> 		cin>>n;
> 		for(int i=1;i<=n;i++) cin>>a[i];
> 		if(a[1]>a[n]){
> 			cout<<"NO\n";
> 			continue;
> 		}
> 		ll res=0;
> 		for(int i=2;i<=n;i++){
> 			ll d=a[i]^a[i-1];
> 			if(d==0) continue;
> 			int h=63-__builtin_clzll(d);
> 			v[h].push_back(d);
> 			res++;
> 		}
> 		ll num=a[1],flag=1;
> 		while(res){
> 			bool found=0;
> 			for(ll i=0;i<64;i++){
> 				if(!v[i].empty()&&(num&(1ll<<i))==0){
> 					num^=v[i].back();v[i].pop_back();
> 					res--;found=1;break;
> 				}
> 			}
> 			if(!found){
> 				flag=0;break;
> 			}
> 		}
> 		if(num!=a[n]) flag=0;
> 		if(flag==0) cout<<"NO\n";
> 		else cout<<"YES\n";
> 		for(int i=0;i<=63;i++) v[i].clear();
> 	}
> 	return 0;
> }
> ```

> [!success]- My updated code — array bound fixed
> The change from `N=1e5+10` to `N=5e5+10` fixes the out-of-bounds access. This version was also checked on a maximum-size $n=500000$ all-zero case and correctly printed `YES`.
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=5e5+10;
> ll n,a[N];
> vector<ll> v[64];
> int main(){
> 	//freopen(".in","r",stdin);
> 	//freopen(".out","w",stdout);
> 	ios::sync_with_stdio(false);
> 	cin.tie(NULL);cout.tie(NULL);
> 	int t;cin>>t;
> 	while(t--){
> 		cin>>n;
> 		for(int i=1;i<=n;i++) cin>>a[i];
> 		if(a[1]>a[n]){
> 			cout<<"NO\n";
> 			continue;
> 		}
> 		ll res=0;
> 		for(int i=2;i<=n;i++){
> 			ll d=a[i]^a[i-1];
> 			if(d==0) continue;
> 			int h=63-__builtin_clzll(d);
> 			v[h].push_back(d);
> 			res++;
> 		}
> 		ll num=a[1],flag=1;
> 		while(res){
> 			bool found=0;
> 			for(ll i=0;i<64;i++){
> 				if(!v[i].empty()&&(num&(1ll<<i))==0){
> 					num^=v[i].back();v[i].pop_back();
> 					res--;found=1;break;
> 				}
> 			}
> 			if(!found){
> 				flag=0;break;
> 			}
> 		}
> 		if(num!=a[n]) flag=0;
> 		if(flag==0) cout<<"NO\n";
> 		else cout<<"YES\n";
> 		for(int i=0;i<=63;i++) v[i].clear();
> 	}
> 	return 0;
> }
> ```

> [!success]- Reference code — per-test storage and unsigned bit operations
> ```cpp
> #include <bits/stdc++.h>
> using namespace std;
>
> using ull = unsigned long long;
>
> int main() {
>     ios::sync_with_stdio(false);
>     cin.tie(nullptr);
>
>     int T;
>     cin >> T;
>
>     while (T--) {
>         int n;
>         cin >> n;
>
>         vector<ull> a(n + 1);
>         for (int i = 1; i <= n; ++i) {
>             cin >> a[i];
>         }
>
>         // The endpoints cannot be changed.
>         if (a[1] > a[n]) {
>             cout << "NO\n";
>             continue;
>         }
>
>         vector<vector<ull>> bucket(64);
>         int remaining = 0;
>
>         for (int i = 2; i <= n; ++i) {
>             ull d = a[i - 1] ^ a[i];
>             if (d == 0) continue;
>
>             int h = 63 - __builtin_clzll(d);
>             bucket[h].push_back(d);
>             ++remaining;
>         }
>
>         ull cur = a[1];
>         bool possible = true;
>
>         while (remaining > 0) {
>             bool found = false;
>
>             for (int h = 0; h < 64; ++h) {
>                 if (!bucket[h].empty() && ((cur >> h) & 1ULL) == 0) {
>                     cur ^= bucket[h].back();
>                     bucket[h].pop_back();
>                     --remaining;
>                     found = true;
>                     break;
>                 }
>             }
>
>             if (!found) {
>                 possible = false;
>                 break;
>             }
>         }
>
>         // This follows automatically after using every difference,
>         // but it is a useful invariant check.
>         if (cur != a[n]) possible = false;
>
>         cout << (possible ? "YES\n" : "NO\n");
>     }
>
>     return 0;
> }
> ```

## Common mistakes

1. **Treating the operation as merely changing two differences.** It swaps them exactly, which means the differences can be arbitrarily permuted.
2. **Choosing the numerically smallest difference.** The greedy key is the position of the highest set bit, not the value of the difference.
3. **Sorting the buckets once.** A lower group may be blocked now and unlocked later, so legality must be checked again after every XOR.
4. **Forgetting zero differences.** They preserve the current value and can be ignored safely.
5. **Looking at the highest bit of `cur`.** For a difference with highest bit $h$, only bit $h$ of `cur` determines whether that difference is legal.

## References

- [Luogu P14961 problem](https://www.luogu.com.cn/problem/P14961)
- [Luogu solution: XOR and Increasing](https://www.luogu.com.cn/article/p78zvac6)
- [Luogu solution explaining the adjacent XOR swap](https://www.luogu.com.cn/article/k51egxqx)
