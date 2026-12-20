---
aliases:
  - 航空管制
  - Air Traffic Control
  - Luogu P1954
  - P1954
tags:
  - graph
  - topological-sort
  - greedy
  - exchange-argument
  - luogu
indexes:
  - "[[Graph Theory]]"
  - "[[Greedy]]"
source: P1954
link: https://www.luogu.com.cn/problem/P1954
---

# P1954 [NOI2010] 航空管制 · Air Traffic Control

## English solution

Flight $i$ must take off by position $k_i$. Each pair $(a,b)$ says that $a$ must take off before $b$. Find one feasible takeoff order, then find each flight’s earliest position over all feasible orders. Each minimum is computed independently. [Problem statement](https://www.luogu.com.cn/problem/P1954)

### Why reverse the edges?

Suppose we fill the last slot first. If $a$ must precede $b$, then $a$ cannot occupy that slot while $b$ is still waiting. Once we place $b$, this particular restriction on $a$ disappears. Store the edge $b\to a$ so that removing $b$ decrements the indegree of $a$. In the reverse graph, a flight’s indegree counts exactly how many of its **immediate successors are still waiting**.

Fill positions $t=n,n-1,\ldots,1$. A flight $x$ becomes eligible when both conditions hold: its reverse indegree is zero and $k_x\ge t$. Both conditions stay true until $x$ is placed. Group flights by deadline and keep a queue of eligible flights. At the start of slot $t$, scan the flights with deadline $t$ and enqueue those with zero indegree. After placing a flight, whenever a predecessor’s indegree reaches zero, enqueue it immediately if its deadline is at least $t$. Otherwise its deadline bucket will handle it later. These two checks insert each flight exactly once in a full run, whichever condition becomes true last.

### Why is the greedy choice safe?

Take a feasible schedule agreeing with the suffix already fixed. Move $x$ to position $t$ and shift all flights it passes one slot earlier. The only flight that moves later is $x$, and we checked $k_x\ge t$. No crossed flight is required to follow $x$, since all its immediate successors are already in the fixed suffix. The other flights keep their relative order. This gives a feasible schedule with the newly chosen suffix, so the same argument applies at the next slot.

### How early can one flight go?

Fix a target $p$. Run the same algorithm with fresh indegrees, keeping $p$ out of the queue even when its indegree reaches zero. Leave its edges in the graph. While another eligible flight exists, put it in the current slot. When the queue is empty, return $t$.

To see why this gives the minimum, start with a schedule in which $p$ is as early as possible. Each exchange moves a different flight to the right. Flight $p$ either stays put or shifts left by one, so the exchange preserves optimality. Thus some optimal schedule agrees with every suffix we construct. At the stopping slot, every other remaining flight fails the indegree or deadline test, so that optimal schedule must put $p$ at $t$.

**Example.** Let $A$ precede $B$, with deadlines $k_A=2$, $k_B=3$, and $k_C=3$. To find the earliest position of $C$, withhold it. Place $B$ at position 3, which releases $A$ for position 2. The queue is now empty, so $C$ can go first. If we change only $k_B$ to 2, at position 3 the queue is empty because $B$ only becomes eligible at position 2. We stop immediately. $A$ and $B$ need both early slots, so $C$ must be third.

**Complexity.** A run takes $O(n+m)$ time. Each flight enters its deadline bucket once, and placing a flight scans its outgoing edges once. The $n+1$ runs take $O(n(n+m))$ total time and $O(n+m)$ space. The published $O(nm)$ bound follows when $m=\Omega(n)$. For sparse inputs, copying the $n$ indegrees for each target already costs $\Theta(n^2)$ overall. [Luogu queue solution](https://www.luogu.com.cn/article/jjf5g0zn)

## 中文题解

每架飞机 $i$ 的起飞序号不能超过 $k_i$，每个限制 $(a,b)$ 要求 $a$ 先于 $b$ 起飞。第一问构造任意一个合法序列。第二问单独求每架飞机在所有合法序列中的最早位置。

### 为什么可以反向建图？

从最后一个位置开始想。若 $a$ 必须先于 $b$ 起飞，只要 $b$ 还没安排，就不能把 $a$ 放在当前最后一位。把 $b$ 放好后，$a$ 才少了一项限制。因此建反边 $b\to a$。每次删去 $b$，沿反边将 $a$ 的入度减一。于是反图中的入度恰好表示**还有多少个直接后继尚未安排**。

从 $t=n$ 到 $1$ 倒着填。飞机 $x$ 可以排在第 $t$ 位，需要同时满足反图入度为零和 $k_x\ge t$。随着 $t$ 减小，这两个条件一旦成立就会一直成立，直到 $x$ 被取走。因此用普通队列保存已经满足两个条件的飞机即可。

先按期限分桶。开始填第 $t$ 位时，扫描期限等于 $t$ 的桶，把其中入度已为零的飞机入队。取出一架飞机后，沿反边更新入度。若某架飞机的入度刚变为零，且期限至少为 $t$，就立即入队；若期限小于 $t$，等扫到它所在的桶时再入队。哪个条件后满足，就由哪一步负责入队，每架飞机至多入队一次。

### 为什么可以任选一架已入队的飞机？

取一个与已填后缀一致的合法序列，把选中的 $x$ 移到第 $t$ 位，中间被跨过的飞机各提前一位。只有 $x$ 推迟了，而 $k_x\ge t$；其他飞机提前后仍满足期限。由于 $x$ 的直接后继都在已填后缀中，这次移动不会越过任何必须排在 $x$ 后面的飞机。其余飞机之间的相对顺序也保持不变，因此新序列仍然合法。题目保证初始有解，每次选择又都保留一个合法解，第一问就可以一直填到底。

### 怎样求一架飞机的最早位置？

固定目标飞机 $p$，重新复制初始入度，再做一次倒序拓扑排序。这一轮始终不让 $p$ 入队，同时保留它连出的反边。只要有其他飞机能填第 $t$ 位，就继续填。第一次遇到队列为空时，答案就是 $t$。

考虑一个使 $p$ 尽量靠前的最优序列。每次按上面的交换方法把另一架飞机移到当前末尾，$p$ 只可能留在原位或前移，所以交换后依然最优。于是我们填出的后缀始终能对应到某个最优序列。停止时，其他剩余飞机都无法填第 $t$ 位，这个最优序列便只能把 $p$ 放在这里。

**例子。** 设 $A$ 必须先于 $B$，三架飞机 $A,B,C$ 的期限分别为 $2,3,3$。求 $C$ 的最早位置时，先把 $B$ 放在第 3 位，随后 $A$ 入度归零，可以放在第 2 位，剩下的第 1 位就是 $C$ 的。如果把 $B$ 的期限改为 2，填第 3 位时 $B$ 的期限还没被扫到，队列为空。此时应立即停止，因为 $A,B$ 必须占满前两位，$C$ 最早也只能排第 3 位。

**复杂度。** 每轮扫描 $n$ 个点和至多 $m$ 条边，耗时 $O(n+m)$。共运行 $n+1$ 轮，总时间为 $O(n(n+m))$，空间为 $O(n+m)$。当 $m=\Omega(n)$ 时，总时间可以写成题解里的 $O(nm)$。若边很少，每轮复制入度数组的 $O(n)$ 开销也需要计入。

## Code · C++17

```cpp
#include <iostream>
#include <queue>
#include <algorithm>
#include <vector>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n, m;
    cin >> n >> m;
    vector<int> deadline(n + 1), initialDegree(n + 1), order(n + 1);
    vector<vector<int>> predecessors(n + 1);
    vector<vector<int>> byDeadline(n + 1);
    for (int i = 1; i <= n; ++i) {
        cin >> deadline[i];
        byDeadline[min(n, deadline[i])].push_back(i);
    }
    for (int i = 0; i < m; ++i) {
        int a, b;
        cin >> a >> b;
        predecessors[b].push_back(a);
        ++initialDegree[a];
    }

    // target == 0 constructs the order. Otherwise keep target out of the queue.
    auto schedule = [&](int target) {
        auto degree = initialDegree;
        queue<int> ready;
        for (int pos = n; pos >= 1; --pos) {
            for (int i : byDeadline[pos]) {
                if (degree[i] == 0 && i != target) ready.push(i);
            }
            if (ready.empty()) return pos;
            int flight = ready.front();
            ready.pop();
            if (target == 0) order[pos] = flight;

            for (int earlier : predecessors[flight]) {
                --degree[earlier];
                if (degree[earlier] == 0 && deadline[earlier] >= pos && earlier != target) {
                    ready.push(earlier);
                }
            }
        }
        return 0;
    };

    schedule(0);
    for (int i = 1; i <= n; ++i) cout << order[i] << (i == n ? '\n' : ' ');
    for (int i = 1; i <= n; ++i) cout << schedule(i) << (i == n ? '\n' : ' ');
}
```

## Related

[[Graph Theory]] · [[Greedy]]
