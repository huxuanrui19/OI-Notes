---
aliases:
  - Luogu P1090
  - Luogu P6033
  - P1090
  - P6033
  - 合并果子
  - 合并果子 加强版
tags:
  - greedy
  - huffman
  - min-heap
  - queue
  - counting-sort
  - luogu
indexes:
  - "[[Greedy]]"
  - "[[Data Structures]]"
source:
  - P1090
  - P6033
links:
  - https://www.luogu.com.cn/problem/P1090
  - https://www.luogu.com.cn/problem/P6033
---

# P1090 & P6033 — 合并果子

> [!abstract] One greedy strategy, two implementations
> Always merge the two smallest current piles. P1090 maintains them with a min-heap in $O(n\log n)$ time. P6033 uses counting sort and two ordered queues in $O(n+A)$ time, where $A$ is the largest initial pile size. The greedy proof is shared; the larger constraints require a faster way to select the smallest piles.

## Same problem, different constraints

There are $n$ piles with positive weights $a_i$. Merging any two piles of weights $x$ and $y$ costs $x+y$ and creates one pile of that weight. After exactly $n-1$ merges, one pile remains. Minimize the sum of all merge costs.

| Version | Maximum $n$ | Initial weights | Implementation in my code |
| --- | --- | --- | --- |
| [P1090](https://www.luogu.com.cn/problem/P1090) | $10^4$ | $1\le a_i\le2\times10^4$ | Min-heap |
| [P6033](https://www.luogu.com.cn/problem/P6033) | $10^7$ | $1\le a_i\le10^5$ | Counting sort + two ordered queues |

P1090 additionally guarantees that the answer is below $2^{31}$. P6033 requires larger integer types and emphasizes input efficiency. The statements differ only in their data constraints.

## The greedy choice

At every step:

1. Remove the two smallest **current** piles $x$ and $y$.
2. Add $x+y$ to the answer.
3. Put the new pile $x+y$ back among the available piles.

The new pile can be chosen again immediately. This is the optimal merge pattern, also known as Huffman merging.

For weights $1,2,9$, merge $1+2=3$, then $3+9=12$. The total is $3+12=15$.

Sorting once and always attaching the next original pile to the running sum is insufficient. For $1,2,3,4,5$, the running-sum method costs $3+6+10+15=34$, while choosing the two current minima costs $3+6+9+15=33$.

## Why merging the two smallest is optimal

### Express the cost as a binary tree

Represent each original pile as a leaf. Every merge creates a parent whose children are the two merged piles. The root represents the final pile.

The weight of an original pile is charged once for each merge above its leaf. If leaf $i$ has depth $d_i$, with the root at depth 0, the total cost is

$$
\boxed{\text{cost}=\sum_{i=1}^{n}a_i d_i.}
$$

Every merge plan gives such a full binary tree. Conversely, any such tree can be carried out by performing child merges before their parent merge, because we may merge any two current piles.

### Put the smallest weights at deepest sibling leaves

Suppose weights $p\le q$ occupy depths $d_p\le d_q$. Exchanging the weights changes the cost by

$$
\begin{aligned}
\Delta
&=p d_q+q d_p-(p d_p+q d_q)\\
&=(p-q)(d_q-d_p)\le0.
\end{aligned}
$$

Thus moving a smaller weight deeper and a larger weight shallower never increases the cost.

Take an optimal tree and choose a deepest leaf. Its sibling must also be a leaf: an internal sibling would have a descendant at a greater depth. Hence there is a pair of sibling leaves at maximum depth.

By exchanging leaf weights, we can place the two smallest weights $x,y$ at this pair without increasing the cost. If one is already at a chosen position, keep it there; otherwise move each into an unoccupied chosen position. Therefore **some optimal tree merges the two smallest piles together**. Other independent merges can be reordered, so this merge may be performed first.

### Contract the pair and use induction

Replace these sibling leaves by a single leaf of weight $x+y$. Their contribution changes from

$$
x(d+1)+y(d+1)
$$

to $(x+y)d$, so the original cost equals

$$
(x+y)+\text{cost of the contracted tree}.
$$

The contracted tree must be optimal for the reduced instance; otherwise replacing it with a better one would improve the original tree.

Consequently,

$$
\boxed{\operatorname{OPT}(S)=x+y+
\operatorname{OPT}\bigl((S\setminus\{x,y\})\cup\{x+y\}\bigr),}
$$

where removal is by occurrence in the multiset. Repeating the same argument proves the greedy algorithm. The base case is one pile, which requires no merges and costs 0.

## P1090: maintain the current piles with a min-heap

The heap contains exactly the currently available piles:

```cpp
priority_queue<int,vector<int>,greater<int> > q;
```

`greater<int>` makes `q.top()` the minimum. Each iteration removes it twice, records the sum as a merge cost, and reinserts that sum:

```cpp
ll u=q.top();q.pop();
ll v=q.top();q.pop();
ans+=(u+v);q.push(u+v);
```

There are $n-1$ iterations. Each heap operation takes $O(\log n)$, so the total time is $O(n\log n)$ and space is $O(n)$.

Your heap stores `int`, while `u`, `v`, and `ans` are `long long`. This is safe for P1090: every current pile is at most the total initial weight, bounded by $10^4\times2\times10^4=2\times10^8$. For P6033, an intermediate pile may reach $10^{12}$, so the heap type would also need to become `long long` if this implementation were reused.

## P6033: remove the logarithmic factor

The greedy choice stays the same. Two properties let us replace the heap:

- Initial weights have a small value range, so counting sort can order them in $O(n+A)$.
- Newly created pile weights are nondecreasing, so they can be maintained as a FIFO queue.

### Counting sort the original piles

Your array `b[w]` counts original piles of weight $w`. After collecting frequencies, rebuild `a` in sorted order:

```cpp
int cur=0;
for(int i=1;i<=n;i++){
    while(b[cur]==0) cur++;
    a[i]=cur;b[cur]--;
}
```

Although the loops are nested, `cur` only moves forward and never resets. Over the entire reconstruction, it advances at most $A$ times, while the outer loop writes exactly $n$ elements. Therefore this stage costs $O(n+A)$, not $O(nA)$.

The buckets describe only the **original** weights. Merged weights may exceed $A$ and belong in the second queue.

### Why the newly created weights are ordered

Suppose one merge removes the two smallest weights $x\le y$ and inserts $s=x+y$.

Every unchosen pile is at least $y$. Since weights are positive, the newly inserted pile $s$ is also at least $y$. Thus the two weights $u,v$ chosen for the next merge are both at least $y$, giving

$$
\boxed{u+v\ge2y\ge x+y=s.}
$$

So consecutive merge sums are nondecreasing. Appending each sum to the back of a queue preserves sorted order, and removing its front also preserves sorted order.

> [!important] What must be proved
> It is not enough to observe that $x+y$ exceeds its own inputs. We need to compare one merge sum with the **next** merge sum. The fact that $x,y$ were the two global minima gives the required bound on every remaining candidate.

### Select from the two fronts

Your code represents the two queues as:

| Queue | Contents | Smallest available value |
| --- | --- | --- |
| Sorted array | Unused original piles | `a[pos]`, if `pos <= n` |
| `deque<ll> q` | Unused merged piles | `q.front()`, if nonempty |

Both are nondecreasing, so the minimum of all current piles is the smaller available front. Extract the minimum twice, add the two values, and append the result to `q`.

Repeat the comparison after the first extraction: the two minima may come from the same queue. Ties may be taken from either queue; your strict `<` comparison chooses the merged queue on a tie.

The invariant is that the two queues together contain exactly the current piles, each queue is ordered, and `ans` is the cost of all completed merges. Every iteration therefore performs the same choice as a min-heap. The shared greedy proof establishes optimality.

### Bounds checks in the original code

Your condition is:

```cpp
q.empty() || (a[pos] < q.front() && pos <= n)
```

C++ evaluates `&&` from left to right, so it reads `a[pos]` before checking `pos <= n`. When the original queue is exhausted, `pos` is `n+1`; the extra capacity in your fixed array keeps this read inside allocated storage, and the later check prevents selecting that value. Thus it does not cause an incorrect result under the current constraints.

A clearer condition checks logical bounds first:

```cpp
pos <= n && (q.empty() || a[pos] < q.front())
```

Use it for both extractions if revising the implementation. During each of the $n-1$ merge iterations, at least two piles exist before the first extraction and at least one before the second, so if this condition is false, the merged queue must be nonempty. The original source files are preserved in this note.

## Example of the two queues

For original weights $1,2,3,4,5$:

| Merge | Extracted weights | Remaining original queue | Merged queue after insertion | Total cost |
| --- | --- | --- | --- | --- |
| 1 | $1,2$ | $3,4,5$ | $3$ | 3 |
| 2 | $3,3$ | $4,5$ | $6$ | 9 |
| 3 | $4,5$ | empty | $6,9$ | 18 |
| 4 | $6,9$ | empty | $15$ | 33 |

The generated sums are $3,6,9,15$, in nondecreasing order. The second merge combines a new pile with an original pile, while the last merge takes both piles from the merged queue.

## Complexity and integer sizes

| Implementation | Time | Space |
| --- | --- | --- |
| P1090: min-heap | $O(n\log n)$ | $O(n)$ |
| Sort + two queues | $O(n\log n)$ | $O(n)$ |
| P6033: counting sort + two queues | $O(n+A)$ | $O(n+A)$ |

In P6033, every original pile is extracted once; each of the $n-1$ new piles is inserted once and extracted at most once. Each extraction compares only two fronts, so the merging phase is $O(n)$.

The original `a[N]` uses about 76.3 MiB, plus the frequency array and the deque's storage. `long long` is necessary for merged weights and the accumulated answer. A feasible balanced merge tree has maximum depth $\lceil\log_2 n\rceil$, so the optimum is at most

$$
\left(\sum_i a_i\right)\lceil\log_2 n\rceil
\le10^{12}\times24=2.4\times10^{13},
$$

which fits comfortably in signed 64-bit arithmetic.

Both programs disable stream synchronization and untie `cin`, which helps with large input. For $n=1$, both correctly perform zero merges and output 0.

## Original implementations

The code blocks below reproduce the supplied files without changing them.

### P1090

> [!example]- Min-heap — original code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e4+10;
> ll n,ans,a[N];
> priority_queue<int,vector<int>,greater<int> >q; 
> int main(){
> 	//freopen(".in","r",stdin);
> 	//freopen(".out","w",stdout);
> 	ios::sync_with_stdio(false);
> 	cin.tie(NULL);cout.tie(NULL);
> 	cin>>n;
> 	for(int i=1;i<=n;i++) cin>>a[i];
> 	for(int i=1;i<=n;i++) q.push(a[i]);
> 	while(q.size()>1){
> 		ll u=q.top();q.pop();
> 		ll v=q.top();q.pop();
> 		ans+=(u+v);q.push(u+v);
> 	}
> 	cout<<ans;
> 	return 0;
> }
> ```

### P6033

> [!example]- Counting sort and two queues — original code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e7+10,M=1e5+10;
> ll n,a[N],b[M];
> int main(){
>     //freopen(".in","r",stdin);
>     //freopen(".out","r",stdout);
>     ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
>     cin>>n;
>     for(int i=1;i<=n;i++) cin>>a[i];
>     for(int i=1;i<=n;i++) b[a[i]]++;
>     int cur=0;
>     for(int i=1;i<=n;i++){
>         while(b[cur]==0) cur++;
>         a[i]=cur;b[cur]--;
>     }
>     int num=0,pos=1;ll ans=0;
>     deque<ll> q;
>     while(num<n-1){
>         ll cnt1=0,cnt2=0;
>         if(q.empty()||(a[pos]<q.front()&&pos<=n)) cnt1=a[pos++];
>         else cnt1=q.front(),q.pop_front();
>         if(q.empty()||(a[pos]<q.front()&&pos<=n)) cnt2=a[pos++];
>         else cnt2=q.front(),q.pop_front();
>         num++;ans+=cnt1+cnt2;
>         q.push_back(cnt1+cnt2);
>     }
>     cout<<ans;
>     return 0;
> }
> ```

## Validation

Both original programs compiled with warnings enabled and passed nine targeted cases and 60 random small cases checked by exhaustive enumeration of all possible pair choices. P6033 also passed 40 larger random cases against an independent min-heap implementation.

For a maximum-size P6033 case with $n=10^7$ and every weight equal to $10^5$, the output was $23322278400000$, matching the closed-form optimum for equal weights. For equal weight $w$ and $k=\lfloor\log_2 n\rfloor$, the formula is $w\bigl(n(k+2)-2^{k+1}\bigr)$: an optimal tree has leaf depths $k$ and $k+1$.

These are local checks, not online-judge submission results.

## Related

- [[Greedy#3. Greedy-choice property plus optimal substructure]] — the proof pattern used when contracting the two smallest leaves.
- [[Data Structures]] — min-heaps and queues as alternative implementations of the same greedy choice.
- [[luogu P2949]] — another min-heap greedy problem; there the heap removes a selected job on conflict, while here every merge is permanent.
