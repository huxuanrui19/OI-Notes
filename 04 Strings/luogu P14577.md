---
aliases:
  - Luogu P14577
  - P14577
tags:
  - string
  - bitmask
  - sparse-table
  - range-query
  - luogu
indexes:
  - "[[String Algorithms]]"
  - "[[Data Structures]]"
source: P14577
link: https://www.luogu.com.cn/problem/P14577
---

# Luogu P14577

## Core idea

For one character, its occurrences inside a query interval `[l, r]` are matched like this:

```text
1st with 2nd, 3rd with 4th, 5th with 6th, ...
```

Every matched pair creates one deleted interval. All intervals are created from the original string and are deleted at the same time.

So for each character:

- If it appears an even number of times in `[l, r]`, all its positions are matched.
- If it appears an odd number of times in `[l, r]`, only its last occurrence may survive.

Therefore, no matter how long `[l, r]` is, there are at most `26` possible surviving positions.

## Preprocessing

### Prefix parity mask

`now[i]` stores which characters appear odd times in prefix `[1, i]`.

```cpp
now[i] = now[i - 1] ^ (1 << (s[i] - 'a'));
```

Then:

```cpp
now[l - 1] ^ now[r]
```

gives the set of characters that appear odd times in `[l, r]`.

These characters are the only ones that may have a survivor.

### Last occurrence array

`pre[c][i]` stores the last position of character `c` in prefix `[1, i]`.

If character `c` appears odd times in `[l, r]`, then its only candidate survivor is:

```cpp
p = pre[c][r];
```

Because the unmatched occurrence must be the last occurrence of `c` in this interval.

### Sparse table

`sta[i][j]` stores a bitmask of all characters appearing in:

```text
[i, i + 2^j - 1]
```

The sparse table supports:

```cpp
query(l, r)
```

which returns all characters appearing in `s[l...r]`.

It is used to quickly know which characters appear after a candidate position.

## Judging whether a candidate survives

Suppose `p` is a candidate survivor.

It will be deleted if some character `x` creates a deleted interval covering `p`.

For character `x` to cover `p`, two things must be true:

```text
1. x appears odd times in [l, p - 1]
2. x appears at least once in [p + 1, r]
```

Why?

If `x` appears odd times before `p`, then there is an unmatched `x` before `p`. If another `x` appears after `p`, these two `x` positions will be paired, and their deleted interval covers `p`.

In code:

```cpp
now[p - 1] ^ now[l - 1]
```

means the characters that appear odd times in `[l, p - 1]`.

And:

```cpp
query(p + 1, r)
```

means the characters that appear at least once in `[p + 1, r]`.

So:

```cpp
(now[p - 1] ^ now[l - 1]) & query(p + 1, r)
```

is nonzero if some character covers `p`.

Therefore `p` survives only if:

```cpp
!((now[p - 1] ^ now[l - 1]) & query(p + 1, r))
```

If `p` survives, add its current value:

```cpp
ans += a[p];
```

## Query process

For each query `[l, r]`:

```cpp
int g = now[l - 1] ^ now[r];
```

`g` contains all characters that appear odd times in `[l, r]`.

Then enumerate all set bits in `g`.

For each character `c`:

```cpp
int p = pre[c][r];
```

This gives the only possible survivor position for `c`.

Then check whether `p` is covered by another deleted interval. If it is not covered, add `a[p]` to the answer.

## Complexity

Preprocessing:

```text
O(26n + n log n)
```

Each modify operation:

```text
O(1)
```

because only `a[i]` changes, and the string does not change.

Each query operation:

```text
O(26)
```

because there are at most `26` candidate positions, and each candidate uses one sparse table query.

## Summary

The most important observation is:

```text
Only characters with odd count in [l, r] can have a survivor,
and each of them has only one possible survivor: its last occurrence.
```

The sparse table is used to judge whether this candidate is covered by some other character's deleted interval.

## Code

> [!code]- Accepted Code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> template <typename T>
> void read(T &x){
>     x=0;int f=1;char ch=getchar();
>     while(!isdigit(ch)){
>         if(ch=='-') f*=-1;
>         ch=getchar(); 
>     }
>     while(isdigit(ch)){
>         x=(x<<3)+(x<<1)+(ch&15);
>         ch=getchar();
>     }
>     x*=f;
> }
> typedef long long ll;
> const int N=5e5+10,M=30;
> int n,q,a[N],pre[30][N],sta[N][M],LOG2[N],now[N];
> char s[N];
> void init(){
>     LOG2[0]=-1;
>     for(int i=1;i<N;i++) LOG2[i]=LOG2[i>>1]+1;
>     for(int i=1;i<=n;i++){
>         for(int j=0;j<=25;j++) pre[j][i]=pre[j][i-1];
>         pre[s[i]-'a'][i]=i;
>     }
>     for(int i=1;i<=n;i++) now[i]=now[i-1]^(sta[i][0]=(1<<(s[i]-'a')));
>     for(int j=1;j<=19;j++){
>         for(int i=1;i+(1<<j)-1<=n;i++) sta[i][j]=sta[i][j-1]|sta[i+(1<<(j-1))][j-1];
>     }
> }
> ll query(ll l,ll r){
>     if(l>r) return 0;
>     int k=LOG2[r-l+1];
>     return sta[l][k]|sta[r-(1<<k)+1][k];
> }
> int main(){
>     read(n);scanf("%s",s+1);
>     for(int i=1;i<=n;i++) read(a[i]);
>     read(q);init();
>     for(int i=1;i<=q;i++){
>         int op,l,r;
>         read(op);read(l);read(r);
>         if(op==1) a[l]=r;
>         else{
>             ll ans=0;
>             int g=now[l-1]^now[r];
>             for(int x=g;x;x&=(x-1)){
>                 int c=__builtin_ctz(x),p=pre[c][r];
>                 if(p==0||p<l) continue;
>                 if(!((now[p-1]^now[l-1])&query(p+1,r))) ans+=a[p];
>             }
>             printf("%lld\n",ans);
>         }
>     }
>     return 0;
> }
> ```

## Anki Cards

The following cards can be imported into Anki as tab-separated cards.

```tsv
What is the key observation in Luogu P14577?	In any query interval [l, r], each character has at most one possible survivor: its last occurrence, and only when its count is odd.
Why can each character have at most one survivor?	Because its occurrences are paired as 1st-2nd, 3rd-4th, etc. If the count is odd, only the last occurrence is unpaired by its own character.
What does now[i] store?	now[i] stores a bitmask of characters that appear odd times in prefix [1, i].
How do we get the odd-count characters in [l, r]?	Use now[l - 1] ^ now[r].
What does pre[c][i] store?	pre[c][i] stores the last occurrence position of character c in prefix [1, i].
If character c appears odd times in [l, r], what is its candidate survivor?	Its candidate survivor is pre[c][r], the last occurrence of c inside [l, r].
What does the sparse table store in this solution?	It stores bitmasks of characters appearing in ranges, so range OR queries can be answered in O(1).
What does query(p + 1, r) represent?	It represents the set of characters that appear at least once after position p inside the query interval.
When is a candidate position p deleted?	p is deleted if some character appears odd times in [l, p - 1] and also appears in [p + 1, r].
What does (now[p - 1] ^ now[l - 1]) mean?	It means the set of characters appearing odd times in [l, p - 1].
What condition tells us that p is covered by a deleted interval?	((now[p - 1] ^ now[l - 1]) & query(p + 1, r)) is nonzero.
When does candidate p survive?	p survives when ((now[p - 1] ^ now[l - 1]) & query(p + 1, r)) equals 0.
Why is value update O(1)?	Because the string never changes; only a position's value changes, so we only update a[p].
What is the query complexity?	O(26), since there are at most 26 candidate survivor positions.
What is the role of sparse table in this problem?	It quickly checks which characters appear after a candidate position, helping decide whether the candidate is covered.
```
