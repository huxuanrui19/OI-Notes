---
aliases:
  - Minimal String Representation
  - Minimal Representation
  - Lexicographically Minimal Rotation
  - Minimum Cyclic Shift
tags:
  - string
  - minimal-representation
  - cyclic-shift
  - two-pointers
  - luogu
indexes:
  - "[[String Algorithms]]"
source:
  - P1368
  - P13270
links:
  - https://www.luogu.com.cn/problem/P1368
  - https://www.luogu.com.cn/problem/P13270
---

# Minimal String Representation

> [!abstract] Core idea
> Among all cyclic rotations of a sequence, find the lexicographically smallest one. Compare two candidate starting positions at a time; at their first different element, discard an entire block of impossible candidates. This gives an $O(n)$ algorithm.

Despite the name, the algorithm works for any sequence whose elements can be compared, including strings and integer arrays.

## Cyclic rotations

For a sequence:

```text
a0 a1 a2 ... a(n-1)
```

the rotation starting at position `p` is:

```text
ap a(p+1) ... a(n-1) a0 ... a(p-1)
```

The goal is to find the starting position of the lexicographically smallest rotation.

Conceptually duplicate the sequence so every rotation becomes a length-$n$ contiguous segment:

```text
a + a
```

## Two-candidate algorithm

Use:

- `i`: first candidate start;
- `j`: second candidate start;
- `k`: length of their common prefix.

Initially:

```cpp
i = 1, j = 2, k = 0;
```

Compare `a[i + k]` and `a[j + k]` until they differ or $n$ elements have matched.

### Discarding candidates

If:

```cpp
a[i + k] > a[j + k]
```

then the rotation at `i` is larger. More strongly, every start from `i` through `i + k` can be discarded, so:

```cpp
i = i + k + 1;
```

Similarly, if:

```cpp
a[i + k] < a[j + k]
```

discard starts `j...j+k`:

```cpp
j = j + k + 1;
```

If both pointers become equal, advance one of them because a candidate must not be compared with itself:

```cpp
if (i == j) j++;
```

Then reset `k = 0` and compare the remaining candidates.

The answer is:

```cpp
min(i, j)
```

## Why the whole block can be skipped

Assume the rotations at `i` and `j` agree for `k` elements, then:

```text
a[i + k] > a[j + k]
```

For any start `i + t`, where $0 \le t \le k$, its comparison against the corresponding start `j + t` follows the same equal region and eventually reaches the same losing inequality. Therefore none of `i, i+1, ..., i+k` can be the minimum.

Each discarded position is never reconsidered. That is why the total work is linear rather than quadratic.

## Complexity

- time: $O(n)$;
- extra memory: $O(n)$ in these implementations because the sequence is duplicated;
- the method itself uses only $O(1)$ pointer state besides the duplicated sequence.

## P1368: integer sequence

P1368 asks for the lexicographically smallest cyclic rotation of an integer sequence.

> [!code]- Accepted code — `P1368.cpp`
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> const int N=3e5+10;
> int n,a[N<<1];
> int get_min(int a[]){
>     for(int i=1;i<=n;i++) a[i+n]=a[i];
>     int i=1,j=2,k=0;
>     while(i<=n&&j<=n){
>         while(k<n&&a[i+k]==a[j+k]) k++;
>         if(a[i+k]>a[j+k]) i=i+k+1;
>         else j=j+k+1;
>         if(i==j) j++;
>         k=0;
>     }
>     return min(i,j);
> }
> int main(){
>     ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
>     cin>>n;
>     for(int i=1;i<=n;i++) cin>>a[i];
>     int sta=get_min(a);
>     for(int i=1,j;i<=n;i++){
>         j=(sta+i-1)>n?(sta+i-1-n):(sta+i-1);
>         cout<<a[j]<<" ";
>     }
>     return 0;
> }
> ```

## P13270: string

P13270 applies the same algorithm to characters. The returned start is one-based, while `std::string` access in `main()` is zero-based, so output uses `s[j - 1]`.

> [!code]- Accepted code — `P13270.cpp`
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> const int N=1e5+10;
> int n;string s;
> int get_min(string s){
>     s.resize(2*n);
>     s=" "+s;
>     for(int i=1;i<=n;i++) s[i+n]=s[i];
>     int i=1,j=2,k=0;
>     while(i<=n&&j<=n){
>         while(k<n&&s[i+k]==s[j+k]) k++;
>         if(s[i+k]>s[j+k]) i=i+k+1;
>         else j=j+k+1;
>         if(i==j) j++;
>         k=0;
>     }
>     return min(i,j);
> }
> int main(){
>     ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
>     cin>>n>>s;
>     int sta=get_min(s);
>     for(int i=1,j;i<=n;i++){
>         j=(sta+i-1)>n?(sta+i-1-n):(sta+i-1);
>         cout<<s[j-1];
>     }
>     return 0;
> }
> ```

## Implementation details

- Compare at most `n` elements for one pair of rotations; `k < n` prevents an endless scan when all rotations are equal.
- Allocate enough space for two copies of the sequence, plus any one-based-indexing padding.
- After changing a candidate, always reset `k = 0`.
- If `i == j`, advance one pointer.
- Be consistent about whether the returned start is zero-based or one-based.
- When all $n$ compared elements are equal, either candidate represents an equally minimal rotation; the code eliminates `j` and ultimately returns the smaller surviving index.

## Anki Cards

```tsv
What does minimal string representation find?	The lexicographically smallest cyclic rotation of a string or comparable sequence.
Why is the sequence duplicated in minimal representation?	So every cyclic rotation becomes a contiguous length-n segment.
What do i, j, and k represent?	i and j are candidate starting positions, and k is the length of their current common prefix.
If a[i+k] > a[j+k], which candidates can be discarded?	All starts from i through i+k, so set i = i+k+1.
Why must one pointer move when i == j?	A candidate cannot be meaningfully compared with itself.
What prevents an infinite comparison when the sequence is periodic or all equal?	The condition k < n limits comparison to one full rotation.
What is the time complexity of minimal string representation?	O(n), because discarded candidate positions are never reconsidered.
```
