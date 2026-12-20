---
aliases:
  - KMP
  - Knuth-Morris-Pratt
  - Prefix Function
tags:
  - string
  - string-matching
  - kmp
  - prefix-function
  - luogu
indexes:
  - "[[String Algorithms]]"
source: P3375
link: https://www.luogu.com.cn/problem/P3375
---

# KMP (Knuth–Morris–Pratt)

> [!abstract] Core idea
> When a mismatch occurs, do not restart matching from the beginning of the pattern. The part already matched tells us which shorter prefix can still be useful. KMP preprocesses this information with the **prefix function** and matches in linear time.

## Problem model

Given a text `s1` of length $n$ and a pattern `s2` of length $m$:

- find every occurrence of `s2` in `s1`;
- occurrences may overlap;
- Luogu P3375 also asks for the prefix-function values of the pattern.

## Prefix function

For a string `s`, `nxt[i]` is the length of the longest **proper prefix** of `s[0...i]` that is also a suffix of `s[0...i]`.

A proper prefix cannot be the entire string.

> [!example] Example
> For `s = "ababaca"`, the prefix-function array is:
>
> ```text
> index:  0 1 2 3 4 5 6
> char:   a b a b a c a
> nxt:    0 0 1 2 3 0 1
> ```

### Building `nxt`

Suppose we are calculating `nxt[i]`. Start with the best border of the previous prefix:

```cpp
int j = nxt[i - 1];
```

If `s[i]` does not extend this border, repeatedly replace it with its next-shorter border:

```cpp
while (j > 0 && s[i] != s[j]) j = nxt[j - 1];
```

If the characters now match, the border grows by one:

```cpp
if (s[i] == s[j]) nxt[i] = j + 1;
else nxt[i] = 0;
```

The fallback chain is the essential idea: every possible candidate border is itself a border of the previous candidate.

## Matching the pattern

Let `i` be the current position in the text and `j` the number of pattern characters already matched.

- If `s1[i] == s2[j]`, extend the match.
- If they differ and `j > 0`, fall back to `nxt[j - 1]` without moving `i`.
- If they differ and `j == 0`, move to the next text character.
- When all $m$ pattern characters match, report the start position and fall back to `nxt[m - 1]` so overlapping matches are preserved.

For a match ending at zero-based text position `i`, its one-based starting position is:

```cpp
i - m + 2
```

> [!warning] Overlapping matches
> After finding a match, do not reset `j` to zero. Use `j = nxt[j - 1]`. For example, pattern `aaa` occurs twice in text `aaaa`, at positions 1 and 2.

## Why it is linear

Although there is a `while` loop inside the scan, `j` cannot decrease more times than it has previously increased. Across the entire algorithm, the total number of pointer movements is linear.

- building the prefix function: $O(m)$;
- matching: $O(n)$;
- total: $O(n+m)$;
- extra memory: $O(m)$.

## Luogu P3375 code

> [!code]- Accepted code — `P3375.cpp`
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e6+10;
> string s1,s2;
> int n,m,nxt[N];
> void get_next(string s){
>     int m=s.size();
>     nxt[0]=0;
>     for(int i=1;i<m;i++){
>         int j=nxt[i-1];
>         while(j>0&&s[j]!=s[i]) j=nxt[j-1];
>         if(s[i]==s[j]) nxt[i]=j+1;
>         else nxt[i]=0;
>     }
> }
> void kmp(){
>     for(int i=0,j=0;i<n;){
>         if(s1[i]==s2[j]){
>             if(j==m-1){
>                 cout<<(i-m+2)<<"\n";
>                 if(j==0) i++;
>                 else j=nxt[j-1];
>             }
>             else{
>                 i++;j++;
>             }
>         }
>         else{
>             if(j==0) i++;
>             else j=nxt[j-1];
>         }
>     }
> }
> int main(){
>     ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
>     cin>>s1>>s2;
>     n=s1.size();m=s2.size();
>     get_next(s2);
>     kmp();
>     for(int i=0;i<m;i++) cout<<nxt[i]<<" ";
>     return 0;
> }
> ```

## Common mistakes

- Confusing `nxt[i]` with an index: it stores a **length**.
- Falling back with `nxt[j]` instead of `nxt[j - 1]` when `j` is the matched length.
- Moving the text pointer during a fallback; the same text character still needs to be tested.
- Resetting `j = 0` after a full match and losing overlapping occurrences.
- Mixing zero-based internal indexes with P3375's one-based output positions.

## Applications

- [[luogu P12877]] — remove an unknown global offset with circular differences, double the cyclic sequence, then use KMP to find the smallest valid rotation.

## Anki Cards

```tsv
What does the KMP prefix function nxt[i] store?	The length of the longest proper prefix of s[0...i] that is also its suffix.
How does prefix-function construction fall back after a mismatch?	Repeatedly set j = nxt[j - 1] until the characters match or j becomes 0.
Why does KMP not move the text pointer during a fallback?	The current text character has not been matched yet and may match a shorter valid prefix of the pattern.
What should KMP do after finding a full match?	Report it, then set j = nxt[j - 1] so overlapping matches remain possible.
What is the time complexity of KMP matching including preprocessing?	O(n + m), where n is the text length and m is the pattern length.
For a match ending at zero-based position i, what is its one-based start position?	i - m + 2.
```
