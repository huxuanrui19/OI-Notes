---
aliases:
  - Greedy Algorithm
  - Greedy Problems
  - 贪心
tags:
  - greedy
  - regret-greedy
  - bitwise-greedy
  - index
  - proof
---

# Greedy

> [!abstract] Core idea
> A greedy algorithm repeatedly keeps the locally best state. In an ordinary greedy algorithm, each choice is usually permanent. In **regret greedy**, choices are tentative: a later conflict may make us undo the worst earlier choice. In both cases, the difficult part is proving that an optimal solution can be transformed to agree with the maintained state.

## Problem index

| Problem | Greedy type | Greedy choice | Proof pattern | Extra technique |
| --- | --- | --- | --- | --- |
| [[luogu P1080]] | Ordinary greedy | Sort ministers by increasing left-hand × right-hand product | Adjacent exchange preserves later prefix products and does not increase the pair maximum | Large-integer multiplication, division, comparison |
| [[luogu P1090 and P6033\|P1090 / P6033]] | Ordinary greedy | Merge the two smallest current piles | Deepest-sibling exchange; contract and induct | Min-heap; counting sort + two ordered queues |
| [[luogu P17001]] | Ordinary greedy | Use a legal shared endpoint before private positions | Exchange argument; maximize savings | Binary search, interval construction |
| [[luogu P10798]] | Ordinary greedy | Balance two signs inside each independent absolute-value block | Convex balancing; local optimality | Counting, sparse table |
| [[luogu P11841]] | Forced reverse greedy | Reverse additions using the only legal subtraction direction | Forced choice; accelerated repetition | Euclidean algorithm, number theory |
| [[luogu P9460]] | Ordinary greedy | Reduce only frequencies exceeding the candidate's maximum possible count | Necessary-and-sufficient condition | Sorting, prefix sums, binary search |
| [[luogu P4053]] | **Regret greedy** | Accept by deadline; when infeasible, discard the longest job | First-rejection exchange; induction | Sorting, max-heap, scheduling |
| [[luogu P15699]] | **Regret greedy** | Convert $L_i$ to deadline $L_i+D_i$, then discard the largest $D_i$ on conflict | Reduction to P4053 | Modeling, sorting, max-heap |
| [[luogu P2949]] | **Regret greedy** | Accept unit-time jobs by deadline; on conflict discard the minimum profit | First-conflict exchange; induction | Sorting, min-heap, weighted scheduling |
| [[luogu P14361]] | **Regret greedy** | Start with everyone's best department; move the minimum-loss people out of an overflow | Exchange the regretted assignments | Three max-heaps, capacity repair |
| [[luogu P14635]] / [[luogu P14635 ordinary greedy]] | **Regret greedy / ordinary greedy** | Either return bundles for cheap singles, or enumerate every single prefix | Bundle decomposition; prefix exchange | Sorting, prefix sums, reversible bulk choice |
| [[01-Trie]] | Ordinary greedy | Prefer the opposite bit from high to low | Higher-bit dominance | Trie, bitwise operations |
| [[luogu P14961]] | Ordinary greedy | Choose the legal XOR-difference with the lowest highest set bit | One-way influence; exchange argument | XOR difference array, bit buckets |
| [[luogu P7962]] | Structural greedy + DP | Sort differences and insert each on the left or right of a single valley | Adjacent-swap coefficient is monotone | Variance identity, sum-state DP |

## How to recognize a greedy problem

Look for one or more of these signals:

- The problem asks for a minimum/maximum, and a choice has an obvious immediate benefit.
- Objects can be sorted into a useful order: finishing time, deadline, cost, position, or ratio.
- A local choice permanently removes part of the problem while leaving a smaller problem of the same form.
- Any optimal solution that disagrees with a preferred choice seems transformable without becoming worse.
- The objective can be rewritten as a fixed baseline minus a collection of independent savings.
- An operation becomes much simpler after a transformation, such as turning changes to the original array into swaps of a difference array.
- Choices affect the future in only one direction: a lower-level choice cannot disturb a higher-level one, but a higher-level choice may disturb a lower-level one.

P17001 is a good example of the baseline-minus-saving signal:
$$
\text{new pegs}=\text{total deficit}-\text{number of shared pegs}.
$$

## Regret greedy

> [!important] First examples
> [[luogu P4053]] and [[luogu P15699]] are the first pair of problems in this vault using **regret greedy** (also called **反悔贪心**). They share the same scheduling algorithm; P15699 first needs a modeling transformation.

Two later contest problems show that regret greedy is broader than scheduling:

- [[luogu P14361]] begins with the unconstrained maximum and regrets the assignments with the smallest satisfaction loss until department capacities are valid.
- [[luogu P14635]] begins with as many cheapest two-candy bundles as possible and regrets a bundle when replacing it with cheap single candies may improve the answer.

### What is different from ordinary greedy?

An ordinary greedy algorithm commits to its current choice because the choice itself is provably safe.

A regret-greedy algorithm instead follows this pattern:

1. Tentatively accept the current choice.
2. Detect whether the maintained solution has become infeasible or suboptimal.
3. If so, undo the worst selected choice—even if it was chosen earlier.
4. Keep an equally valuable but more flexible state for future decisions.

The word “regret” does not mean backtracking through many possibilities. Each correction has a precise rule and is usually maintained efficiently by a heap.

### Recognition signals

Consider regret greedy when:

- decisions arrive in a natural sorted order, such as deadlines or positions;
- accepting the current object first is convenient, but an early decision may later prove wasteful;
- selected objects may have the same value but different costs, or a choice may have a measurable regret loss;
- after a conflict, removing one selected object restores feasibility or unlocks the next potentially better state;
- among selected objects, one “worst” choice can be identified by a single key;
- replacing that worst choice preserves the current objective value while improving future flexibility.

For P4053 and P15699, every selected job is worth one point. When a deadline is missed, one job must be rejected. Removing the longest job loses the same one point as removing any other job, but frees the most time.

### Standard scheduling heap template

```cpp
sort(items.begin(), items.end(), by_deadline);
long long used = 0;
priority_queue<long long> selected;

for (auto [cost, deadline] : items) {
    used += cost;
    selected.push(cost);              // tentatively accept

    if (used > deadline) {
        used -= selected.top();       // regret the worst choice
        selected.pop();
    }
}
```

The max-heap answers the regret question: “Which selected item should be removed to leave the most room?” Other regret-greedy problems may use a min-heap or another data structure, depending on what “worst” means.

### Three regret mechanisms in this vault

| Problems | Initial greedy state | Conflict or opportunity | Regret operation |
| --- | --- | --- | --- |
| [[luogu P4053]], [[luogu P15699]] | Accept jobs in deadline order | Current prefix misses its deadline | Remove the longest accepted job |
| [[luogu P2949]] | Accept unit-time jobs in deadline order | Selected count exceeds the current deadline | Remove the least profitable accepted job |
| [[luogu P14361]] | Give everyone their favorite department | One department exceeds $n/2$ | Move the person with the smallest satisfaction loss |
| [[luogu P14635]] | Spend everything on cheapest two-candy bundles | A cheap single is unaffordable | Return one bundle and reuse its money |

### What must be proved?

A regret-greedy proof normally needs all of the following:

1. **Processing order:** explain why sorting in this order is sufficient.
2. **Conflict necessity:** prove that a violation forces at least one rejection.
3. **Safe regret:** prove that some optimal solution rejects the item removed by the algorithm.
4. **Continuation:** after the regret operation, the remaining instance has the same form, allowing induction.

The proof in [[luogu P4053#Correctness proof]] is the model example. It proves that the first popped job can belong to the rejected set of an optimal schedule, removes that job, and inducts on the minimum number of necessary rejections.

### Common mistakes

- Sorting by the wrong quantity. In P15699 the deadline is $L_i+D_i$, not $L_i$.
- Removing the newest item automatically instead of the worst selected item.
- Using the wrong heap direction.
- Removing an item without subtracting its cost from the maintained total.
- Explaining that the replacement “looks better” without proving that an optimum can make the same rejection.
- Assuming every accept-then-delete algorithm is correct; the removed choice must dominate the alternatives for all future steps.
- In P14361, popping the largest nonpositive $\Delta$ means taking the loss closest to zero—not the largest absolute loss.
- In P14635, forgetting to preserve the best answer seen: immediately after returning a bundle, the current candy count may temporarily decrease.
- In P2949, the heap direction is reversed from P4053: remove minimum profit, not maximum duration.

## Standard proof strategies

### 1. Exchange argument

Take an optimal solution. If it does not make the greedy choice, replace one of its choices with the greedy choice and prove that:

- the new solution remains feasible;
- its objective value does not become worse.

After the exchange, some optimal solution agrees with the greedy algorithm. Repeat this argument for later choices.

Typical use: interval scheduling, choosing shared resources, sorting jobs.

In [[luogu P14961]], let two currently legal XOR-differences $p$ and $q$ satisfy
$$
\operatorname{msb}(p)<\operatorname{msb}(q).
$$
Using $p$ cannot change the controlling highest bit of $q$, so $q$ remains legal. After both are used, the state is identical in either order because XOR is commutative. This exchanges a higher-first choice for the safer lower-first choice.

### 2. Staying-ahead argument

After every step, prove that the greedy partial solution is at least as good as the corresponding prefix of any other solution.

Typical use: earliest finishing time, refuelling, covering a line from left to right.

### 3. Greedy-choice property plus optimal substructure

Prove two facts:

1. At least one optimal solution contains the greedy choice.
2. After making that choice, the remaining task is a smaller instance of the same problem.

This often leads naturally to induction.

### 4. Lower bound matched by construction

First derive a lower bound that every solution must satisfy. Then construct a greedy solution that reaches the bound.

Typical lower bounds include:

- the number of uncovered objects;
- total demand divided by the maximum contribution of one action;
- mandatory cost forced by deadlines or capacity;
- total deficit minus the maximum possible saving.

### 5. Cut property

Show that the cheapest or best choice crossing a boundary is safe. This is the standard viewpoint behind minimum spanning tree algorithms.

### 6. Dominance

Show that one choice is never worse than another in every relevant future state. The dominated option can then be discarded.

Typical use: sorting by one endpoint, keeping only the furthest reach, choosing the highest significant bit first.

## Common greedy patterns

### Sort by finishing time

Choose the object that finishes earliest so that the remaining suffix has the most freedom.

### Sort by deadline or penalty

Process urgent jobs first, often maintaining selected jobs in a heap and removing the worst choice when capacity is exceeded. When earlier selections can be undone this is the [[Greedy#Regret greedy|regret-greedy pattern]].

### Furthest reachable point

Among choices currently available, take the one that extends coverage furthest. Do not commit before all currently reachable choices have been considered.

### Cheapest incremental cost

Repeatedly take the smallest valid marginal cost. This requires proof that marginal choices do not create a harmful dependency.

### Merge the two smallest piles

In [[luogu P1090 and P6033|P1090 / P6033]], every original weight contributes once per ancestor in a merge tree. An exchange argument places the two smallest weights at deepest sibling leaves; contracting them reduces the problem to a smaller instance. A min-heap implements this in $O(n\log n)$. Since generated merge sums are nondecreasing, counting sort and two ordered queues reduce the time to $O(n+A)$ for bounded initial weights.

### Maximize shared benefit first

Prefer an action that satisfies multiple demands simultaneously, then fill the remaining demands individually. Rewriting the objective as `baseline - saving` often exposes this structure.

### Process significant decisions first

When an earlier decision dominates all later ones, handle it first. Examples include bits from high to low and lexicographic construction from left to right.

### Choose the least disruptive legal level

Sometimes the correct bit order is low to high, rather than the more familiar high to low. The deciding question is not “which bit is more significant?” but:

> Which choice can change the future legality of the other choices?

In [[luogu P14961]], a difference whose highest set bit is $h$ can change bits $0$ through $h$, but cannot change any bit above $h$. Therefore:

- a lower difference cannot block a higher legal difference;
- a higher difference may toggle a lower controlling bit and block a lower difference;
- the safe choice is the legal difference with the lowest highest-set-bit position.

This is a **one-way influence** or **least disruptive choice** pattern. It can be recognized whenever choices are arranged in levels and an action at level $h$ affects only level $h$ and lower levels.

The word “legal” is essential. A lower bucket whose controlling bit is currently one cannot be used yet, so the algorithm does not globally sort all differences. It rescans the buckets after every choice and selects the lowest level that is legal at the current state.

### Transform operations into reorderable differences

Before designing a greedy rule, look for an invariant or a representation in which the allowed operation becomes simpler.

For [[luogu P14961]], define
$$
d_i=a_{i-1}\oplus a_i.
$$
Replacing
$$
a_i\gets a_{i-1}\oplus a_i\oplus a_{i+1}
$$
exactly swaps $d_i$ and $d_{i+1}$. Since adjacent swaps generate arbitrary permutations, the original operation problem becomes:

> Reorder the XOR-differences so that every XOR-prefix value is nondecreasing.

The greedy structure is difficult to see in the original array but clear after this transformation. This suggests a general design process:

1. identify the values changed by one operation;
2. try a difference, prefix, contribution, or invariant representation;
3. calculate the operation exactly in the new representation;
4. if it becomes a swap, insertion, deletion, or independent contribution, design the greedy rule there;
5. translate the constructed result back to the original problem.

For the full derivation, correctness proof, implementation, and WA record, see [[luogu P14961]].

### Pair extremes

After sorting, pair the smallest with the largest or compare the two extreme choices. This is common when only sums, differences, or capacity limits matter.

## Greedy design checklist

1. Define the state and the exact objective.
2. Find a baseline cost or an unavoidable lower bound.
3. State the greedy choice in one precise sentence.
4. Decide the processing order.
5. Identify what information must be maintained after each choice.
6. Prove feasibility: the greedy choice never breaks a constraint.
7. Prove optimality with exchange, staying ahead, induction, or a matched lower bound.
8. Check ties, endpoints, duplicates, and impossible cases.
9. Build a tiny counterexample against the most tempting alternative greedy.
10. If choices have levels, determine the direction of influence between levels before deciding whether to process high-to-low or low-to-high.

## Typical reasons greedy code is wrong

- The greedy rule is intuitive but has no exchange or dominance proof.
- Decisions are made in the wrong order.
- A choice has a hidden effect on neighboring or future objects.
- State is updated for only one of several affected objects.
- Ties are handled inconsistently.
- Closed and open endpoints are confused.
- The code proves feasibility but not optimality.
- The mathematical greedy is correct, but the implementation chooses a different candidate.
- The algorithm globally sorts candidates even though their legality changes after every operation.
- A correct bitwise greedy uses the familiar high-to-low order without checking whether influence actually runs in the opposite direction.

## Note template

```markdown
# Problem name

## Greedy choice

State the choice precisely.

## Why this choice is safe

Give an exchange, staying-ahead, induction, dominance, or lower-bound proof.

## Algorithm

List the processing order and maintained state.

## Correctness proof

Lemma 1: feasibility.
Lemma 2: greedy choice is safe.
Theorem: the whole algorithm is optimal.

## WA record

- Wrong idea/code:
- Counterexample:
- Root cause:
- Fix:

## Complexity

Time and space.
```

## 洛谷模板题复习

[[Luogu Template Problems|洛谷模板题：代码索引与题解]] — 48 道题、61 份源码，含 4 道个人指定模板与 48 篇完整题解。

| 题解 | 算法 |
| --- | --- |
| [[luogu P3366]] | Kruskal + 并查集 |
