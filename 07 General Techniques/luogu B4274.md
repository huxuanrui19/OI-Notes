---
aliases:
  - Number Game
  - Luogu B4274
  - B4274
tags:
  - simulation
  - frequency-counting
  - two-pointers
  - luogu
indexes:
  - "[[General Techniques]]"
source: B4274
link: https://www.luogu.com.cn/problem/B4274
---

# B4274 "Number Game"

> [!abstract] Problem summary
> Given $n$ positive integers, repeatedly change one minimum value into the second-smallest value on odd-numbered operations, and one maximum value into the second-largest value on even-numbered operations. Stop as soon as fewer than three distinct values remain. Find the total number of operations and the final minimum and maximum.

## Key idea

### Why direct simulation is too slow

Changing one element at a time may require $O(n)$ operations, and repeatedly locating the extrema can make the total complexity approach $O(n^2)$. This is too slow for $n\le10^6$.

### Process equal values in batches

The positions of the numbers do not matter; only the frequency of each distinct value matters.

1. Count the occurrences of every value.
2. Store the values that occur in increasing order as `{value, count}` records.
3. Let pointers $l$ and $r$ refer to the current minimum and maximum values.

Suppose the minimum occurs $a$ times and the maximum occurs $b$ times. Because the two operation types alternate, process
$$t=\min(a,b)$$
rounds at once:

- Move $t$ copies of the minimum to the second-smallest value.
- Move $t$ copies of the maximum to the second-largest value.

Each batch represents either $2t$ or $2t-1$ operations. The two pointers move at most once per distinct value, so the scan is linear in the number of distinct values.

### Why the `ans += t - 1` correction is needed

Operations must alternate and may continue only while at least three distinct values remain.

If the minimum is exhausted first ($a\le b$):

- During the first $t-1$ rounds, both a minimum operation and a maximum operation occur.
- The $t$-th minimum operation removes that distinct value completely.
- If fewer than three distinct values now remain, the game stops immediately, before the corresponding maximum operation.

Thus the batch contains
$$t+(t-1)=2t-1$$
operations. The code first adds $t$ for the minimum operations, then adds `t - 1` and stops when this case occurs.

If the maximum is exhausted first, all $2t$ operations have already occurred, so no correction is required.

## Complexity

- Time: $O(n+m)$, where $m$ is the number of distinct values
- Space: $O(10^6)$ for the frequency and record arrays

## Code

> [!success]- Accepted code
> ```cpp
> #include<bits/stdc++.h>
> using namespace std;
> typedef long long ll;
> const int N=1e6+10;
> ll len,cnt[N];
> struct node{
> 	int idx,num;
> }arr[N]; 
> int main()
> {
> 	ios::sync_with_stdio(false);
> 	cin.tie(NULL);
> 	cout.tie(NULL);
> 	ll n;
> 	cin>>n;
> 	for(int i=1;i<=n;i++){
> 		int tmp;
> 		cin>>tmp;
> 		cnt[tmp]++;
> 	}
> 	for(int i=1;i<N;i++){
> 		if(cnt[i]>=1){
> 			arr[++len].idx=i;
> 			arr[len].num=cnt[i];
> 		}
> 	}
> 	ll l=1,r=len,ans=0;
> 	while(r-l>=2){
> 		ll t=min(arr[l].num,arr[r].num);
> 		arr[l].num-=t;
> 		arr[l+1].num+=t;
> 		ans+=t;
> 		if(!arr[l].num){
> 			l++;
> 			if(r-l<2){
> 				ans+=t-1;
> 				break; 
> 			}
> 		}
> 		arr[r].num-=t;
> 		arr[r-1].num+=t;
> 		ans+=t; 
> 		if(!arr[r].num){
> 			r--;
> 			if(r-l<2){
> 				break; 
> 			}
> 		}
> 	}
> 	cout<<ans<<" "<<arr[l].idx<<" "<<arr[r].idx; 
> 	return 0;
> }
> ```
