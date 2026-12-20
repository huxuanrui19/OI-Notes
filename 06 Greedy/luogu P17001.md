---
aliases:
  - Canvas Line
  - 晾画绳
  - Luogu P17001
  - P17001
tags:
  - greedy
  - exchange-argument
  - interval
  - construction
  - luogu
indexes:
  - "[[Greedy]]"
  - "[[General Techniques]]"
source: P17001
link: https://www.luogu.com.cn/problem/P17001
---

# P17001 [NWERC 2019] Canvas Line

> [!abstract] Problem summary
> There are non-overlapping canvases $[l_i,r_i]$ arranged from left to right; adjacent canvases may share an endpoint. Some pegs already exist. Add as few new pegs as possible so that every canvas contains **exactly two** pegs, or report `impossible`.

## Key observation

A peg strictly inside one canvas helps only that canvas. A peg at a shared endpoint
$$
r_i=l_{i+1}
$$
helps both adjacent canvases at the same time.

Therefore the order of priority is:

1. Count the existing pegs on every canvas. If any canvas already has more than two, the answer is impossible because pegs cannot be removed.
2. Add as many legal pegs as possible at shared endpoints.
3. Fill each remaining deficit with private positions belonging to only one canvas.

Let $c_i$ be the current number of pegs on canvas $i$ and
$$
d_i=2-c_i
$$
be its deficit. Initially, the total deficit is
$$
D=\sum_{i=1}^{n}d_i.
$$

- A private peg decreases $D$ by $1$ and costs one new peg.
- A shared peg decreases $D$ by $2$ and also costs only one new peg.

If $s$ shared pegs are used, the total number of new pegs is
$$
D-s.
$$
Thus minimizing the number of new pegs is exactly the same as maximizing the number of legal shared pegs.

## Greedy strategy

Scan shared endpoints from left to right. At $r_i=l_{i+1}$, add a peg if and only if:

- there is not already a peg at this position;
- canvas $i$ currently has fewer than two pegs;
- canvas $i+1$ currently has fewer than two pegs.

After this scan, fill every remaining deficit with positions that do not belong to a neighboring canvas. Because every canvas is at least $10$ cm wide, there are more than enough integer interior positions.

## Correctness proof

> [!note] Theorem
> The algorithm adds the minimum possible number of pegs and leaves exactly two pegs on every canvas.

### Lemma 1: the initial impossibility test is necessary and sufficient

If a canvas initially contains more than two pegs, no solution exists: we may add pegs but cannot remove an existing one.

Otherwise, every canvas has a deficit of zero, one, or two. After selecting the shared pegs, its remaining deficit can always be filled at private integer positions. The minimum width of $10$ guarantees such positions exist. Hence no other impossible case exists.

### Lemma 2: choosing the leftmost available shared endpoint is safe

Consider the leftmost shared endpoint that the greedy algorithm can currently use, between canvases $i$ and $i+1$. Take an optimal completion consistent with all earlier greedy choices.

- If the completion already uses this endpoint, it agrees with the greedy choice.
- Otherwise, canvas $i$ cannot benefit from any later shared endpoint: its only possible shared endpoints are on its left and right, and the left one has already been decided. If the completion does not use the next shared endpoint $(i+1,i+2)$ either, we can add $(i,i+1)$ and strictly improve it, contradicting optimality.
- If it uses $(i+1,i+2)$, replace that peg with $(i,i+1)$. Canvas $i+1$ still receives one shared peg, canvas $i$ gains one, and canvas $i+2$ merely has one more unit of deficit that can be filled privately later. The number of shared pegs does not decrease.

Thus some optimal solution contains the greedy choice. Applying the same exchange argument from left to right proves that the greedy scan maximizes the number of shared pegs.

### Lemma 3: maximizing shared pegs minimizes all new pegs

Starting with total deficit $D$, each selected shared peg saves exactly one peg compared with filling both deficits privately. A solution using $s$ shared pegs therefore needs exactly $D-s$ new pegs. By Lemma 2, the greedy algorithm maximizes $s$, so it minimizes $D-s$.

### Conclusion

The first phase selects the maximum possible number of shared pegs. The second phase fills every remaining deficit without touching another canvas. Consequently every canvas ends with exactly two pegs, and the number of added pegs is minimum.

## Why a natural one-pass greedy gets WA

The important mistake is to **fill a canvas immediately before considering shared endpoints**.

For example, consider two canvases
$$
[0,10],\quad [10,20]
$$
with no existing pegs. If the first canvas is immediately filled at positions $0$ and $1$, it becomes full and the shared position $10$ can no longer be used. Four new pegs are then required.

The optimum first places a peg at $10$, which serves both canvases, and then places one private peg on each canvas: only three pegs are required.

This is why the code must have two separate phases:

```text
all shared endpoints first -> private positions afterwards
```

Other common WA causes are:

- incrementing only one of `a[i]` and `a[i+1]` after inserting a shared peg;
- inserting a shared peg when either adjacent canvas already has two pegs;
- counting endpoints with an open interval instead of the closed interval $[l_i,r_i]$;
- forgetting that an existing peg on a shared endpoint already counts for both canvases.

> [!success] Diagnosis of the attached code
> The attached `P17001.cpp` already uses the correct two-phase greedy and passed randomized comparison against an exhaustive optimum. I did not find a wrong-answer bug under the official constraints. In particular, `x` may safely be used with binary search because the statement guarantees $x_1<x_2<\cdots<x_p$.

## Implementation details

The number of existing pegs in $[l_i,r_i]$ is found by:

```cpp
int lt=lower_bound(x+1,x+p+1,l[i])-x;
int rt=upper_bound(x+1,x+p+1,r[i])-x-1;
a[i]=rt-lt+1;
```

The candidate positions in the filling phase deliberately avoid a shared boundary. This ensures that a private fill for canvas $i$ cannot accidentally add a third peg to canvas $i-1$ or $i+1$.

The second private insertion does not execute `a[i]++`. This looks suspicious, but is harmless in this implementation: all shared decisions have already been completed, and `a[i]` is never used again after finishing canvas $i$. Adding the increment would still make the code easier to maintain.

## Complexity

For each canvas, two binary searches count its existing pegs, and membership tests also use binary search.

```text
Time:  O(n log p + p log p)  (including sorting the output)
Space: O(n + p)
```

## Accepted code

> [!code]- My solution
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e3+10;
> ll n,p,cnt,l[N],r[N],x[N<<1],a[N],ans[N];
> int main(){
> 	ios::sync_with_stdio(false);
> 	cin.tie(NULL);cout.tie(NULL);
> 	cin>>n;
> 	for(int i=1;i<=n;i++) cin>>l[i]>>r[i];
> 	cin>>p;
> 	for(int i=1;i<=p;i++) cin>>x[i];
> 	for(int i=1;i<=n;i++){
> 		int lt=lower_bound(x+1,x+p+1,l[i])-x;
> 		int rt=upper_bound(x+1,x+p+1,r[i])-x-1;
> 		if(rt-lt+1>2){
> 			cout<<"impossible";
> 			return 0;
> 		}
> 		a[i]=rt-lt+1;
> 	}
> 	for(int i=1;i<n;i++){
> 		bool flag=binary_search(x+1,x+p+1,r[i]);
> 		if(r[i]==l[i+1]&&a[i]<2&&a[i+1]<2&&(!flag)){
> 			ans[++cnt]=r[i];
> 			a[i]++;a[i+1]++;
> 		}
> 	}
> 	r[0]=-1;l[n+1]=1e18;
> 	for(int i=1;i<=n;i++){
> 		if(a[i]==2) continue;
> 		else{
> 			if(l[i]==r[i-1]){
> 				if(binary_search(x+1,x+p+1,l[i]+1)) ans[++cnt]=l[i]+2;
> 				else ans[++cnt]=l[i]+1;
> 			}
> 			else{
> 				if(binary_search(x+1,x+p+1,l[i])) ans[++cnt]=l[i]+1;
> 				else ans[++cnt]=l[i];
> 			}
> 			a[i]++;
> 			if(a[i]==2) continue;
> 			if(r[i]==l[i+1]){
> 				if(binary_search(x+1,x+p+1,r[i]-1)) ans[++cnt]=r[i]-2;
> 				else ans[++cnt]=r[i]-1;
> 			}
> 			else ans[++cnt]=r[i];
> 		}
> 	}
> 	sort(ans+1,ans+cnt+1);
> 	cout<<cnt<<"\n";
> 	for(int i=1;i<=cnt;i++) cout<<ans[i]<<" ";
> 	return 0;
> }
> ```

## Related

- [[Greedy]] — greedy proof patterns and strategy index.
