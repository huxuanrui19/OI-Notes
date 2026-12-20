---
aliases:
  - Luogu P12877
  - P12877
  - 心意
tags:
  - string
  - kmp
  - difference-array
  - cyclic-sequence
  - luogu
indexes:
  - "[[String Algorithms]]"
  - "[[General Techniques]]"
source: P12877
link: https://www.luogu.com.cn/problem/P12877
---

# Luogu P12877 — 心意

## Problem

We may rotate sequence $a$ to the left by $k$ positions. After the rotation, we want there to be one constant $x$ such that:

$$
a_{i+k}+x=b_i
$$

for every position $i$, with indexes interpreted cyclically.

If several rotations work, output the smallest $k$. If none works, output `-1`.

The constraints allow $n$ up to $5\times 10^5$, so checking every rotation separately is too slow.

## Core transformation: circular differences

The unknown constant $x$ makes direct matching difficult. Take adjacent differences instead:

$$
(a_{i+1}+x)-(a_i+x)=a_{i+1}-a_i.
$$

The added constant disappears.

Define the **circular difference sequence** of $a$:

$$
s_i=
\begin{cases}
a_{i+1}-a_i,&0\le i<n-1,\\
a_0-a_{n-1},&i=n-1.
\end{cases}
$$

Define `t` from $b$ in the same way.

If $a$ is rotated left by $k$, its circular difference sequence is also rotated left by $k$. Therefore, rotation $k$ works exactly when:

```text
t = s[k], s[k+1], ..., s[n-1], s[0], ..., s[k-1]
```

The original problem is now a cyclic sequence-matching problem.

## Why equal differences are sufficient

Equal circular differences are clearly necessary, because adding a constant changes no difference.

They are also sufficient. Suppose the rotated $a$ and $b$ have identical differences. Choose:

$$
x=b_0-a_k.
$$

The first elements now agree. Because every following adjacent difference also agrees, all remaining elements agree by induction. Thus the same $x$ works at every position.

So no additional check of the original values is required.

## Break the cycle and use KMP

Duplicate `s` conceptually:

```text
s + s
```

Every cyclic rotation of `s` is now a contiguous length-$n$ segment. Search for pattern `t` in the doubled sequence using [[KMP]].

If KMP finds a match beginning at position `k`, then `k` is exactly the required left-rotation amount. Because KMP scans from left to right and returns the first match, the answer is automatically the smallest valid $k$.

Only starts `0...n-1` represent distinct rotations. A match beginning at `n` is the same rotation as `0`.

> [!example] Rotation mapping
> If `s = [p, q, r, u]`, then:
>
> ```text
> s + s = [p, q, r, u, p, q, r, u]
> ```
>
> The length-4 segment beginning at index 2 is `[r, u, p, q]`, which is the circular difference sequence after rotating $a$ left by 2.

## Special case $n=1$

There is only one possible rotation, $k=0$. Any one-element sequence can be changed into any other one-element sequence by choosing:

$$
x=b_0-a_0.
$$

Therefore the answer is always `0`.

## Complexity

- construct both difference sequences: $O(n)$;
- build the KMP prefix function: $O(n)$;
- match in the doubled sequence: $O(n)$;
- total time: $O(n)$;
- memory: $O(n)$.

## Code

> [!code]- Accepted code — `P12877.cpp`
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=5e5+10;
> ll n,a[N],b[N],s[N<<1],t[N],nxt[N];
> int main(){
>     ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
>     cin>>n;
>     for(int i=0;i<n;i++) cin>>a[i];
>     for(int i=0;i<n;i++) cin>>b[i];
>     if(n==1){
>         cout<<0;
>         return 0;
>     }
>     for(int i=0;i<n-1;i++) s[i]=a[i+1]-a[i];
>     s[n-1]=a[0]-a[n-1];
>     for(int i=0;i<n-1;i++) t[i]=b[i+1]-b[i];
>     t[n-1]=b[0]-b[n-1];
>     nxt[0]=0;
>     for(int i=1;i<n;i++){
>         int j=nxt[i-1];
>         while(j&&t[i]!=t[j]) j=nxt[j-1];
>         if(t[i]==t[j]) nxt[i]=j+1;
>         else nxt[i]=0;
>     }
>     for(int i=0;i<n-1;i++) s[i+n]=s[i];
>     for(int i=0,j=0;i<=2*n-1;){
>         if(s[i]==t[j]){
>             i++;j++;
>             if(j==n){
>                 cout<<(i-n);
>                 return 0;
>             }
>         }
>         else{
>             if(j==0) i++;
>             else j=nxt[j-1];
>         }
>     }
>     cout<<"-1";
>     return 0;
> }
> ```

> [!note] Search boundary
> A valid match starting in `0...n-1` ends no later than index `2n-2`, so copying `s[0...n-2]` after the first copy is sufficient. For a reusable template, make the boundary explicit by scanning while `i < 2*n-1`, or duplicate all $n$ values and reject match starts at least $n$.

## Common mistakes

- Taking ordinary differences but forgetting the last circular difference `a[0] - a[n-1]`.
- Comparing `a` and `b` directly; the unknown constant $x$ prevents direct equality matching.
- Using an unsigned type for differences, which may be negative.
- Returning the match's ending position instead of its start `i - n`.
- Allowing a match start greater than or equal to $n$, even though it is not a new rotation.
- Forgetting that $n=1$ always has answer `0`.

## Related

- [[KMP]] — prefix-function construction and linear pattern matching.
- [[Minimal String Representation]] — another linear algorithm on cyclic rotations, but it finds the lexicographically smallest rotation rather than a specified matching rotation.

## Anki Cards

```tsv
What transformation removes the unknown added constant in P12877?	Replace each sequence with its circular adjacent-difference sequence.
Why does adding x not change adjacent differences?	Because (a[i+1]+x)-(a[i]+x) = a[i+1]-a[i].
How does rotating a affect its circular difference sequence?	Rotating a left by k also rotates its circular difference sequence left by k.
Why is the difference sequence doubled?	Every cyclic rotation then appears as a contiguous length-n segment.
What is the KMP pattern and text in P12877?	The pattern is b's circular difference sequence; the text is two copies of a's circular difference sequence.
Why does the first KMP match give the requested answer?	Its start is the rotation amount k, and left-to-right matching finds the smallest valid k.
Why are equal circular differences sufficient, not only necessary?	Choose x to align the first elements; identical following differences force every later element to align too.
What is the answer when n=1?	0, because the only elements can always be aligned by an appropriate constant x.
What is the total complexity of the P12877 solution?	O(n) time and O(n) memory.
```
