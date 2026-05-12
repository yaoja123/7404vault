---
tags:
  - comp7404
  - past-paper
  - solution
---

# 2024 May 7404 Paper Solution

## Paper Metadata
- **Course:** COMP7404C — Computational Intelligence and Machine Learning
- **Institution:** The University of Hong Kong
- **Date:** 17 May 2024, 6:30 pm – 8:30 pm (2 hours)
- **Total marks:** 100
- **Question types:** True/False (40) + Search Trace (12) + CSP Algorithm (10) + MDP Q-Value (12) + TD(0) (12) + SVM/RF (14)

---

## Q1: True/False × 20 [40 pts, +2/−2 each]

### Q1.1 [2] — A* Heuristic Quality — Page 2
**Statement:** When using A* Search, a heuristic that is closer to the actual cost will generally result in fewer node expansions compared to a heuristic that underestimates the costs more significantly.

**Final Answer: TRUE**

**Detailed Solution:** 更接近真实成本的 heuristic（more informed）提供更好的 guidance，A* 展开更少的节点。underestimate 越多 = heuristic 越弱 = 展开越多 node。这是 A* heuristic dominance 的基本性质：h₁ dominates h₂ if h₂(n) ≤ h₁(n) ≤ h*(n) for all n，此时 h₁ expands no more nodes than h₂。

**Knowledge Map Links:** [[A-Star Search]], [[A-Star Optimality]], [[Heuristic]]
**Coverage:** Covered | **Confidence:** High

---

### Q1.2 [2] — Two Consistent Heuristics — Page 2
**Statement:** If two heuristics are consistent, A* Search will explore the same number of nodes regardless of which one is used.

**Final Answer: FALSE**

**Detailed Solution:** 即使是两个 consistent heuristics，informedness 不同也会导致展开节点数不同。更接近 true cost 的 consistent heuristic 展开更少节点。Consistency 只保证 optimality (GSA)，不影响效率（展开数量）。

**Exam Trap:** Consistency ≠ equal informedness。两个 admissible heuristic 也可以一个 dominate 另一个。

**Knowledge Map Links:** [[A-Star Search]], [[A-Star Optimality]], [[Heuristic]]
**Coverage:** Partially covered | **Confidence:** High

---

### Q1.3 [2] — A* Complexity — Page 2
**Statement:** The computational complexity of A* Search is consistently polynomial relative to the size of the graph.

**Final Answer: FALSE**

**Detailed Solution:** A* worst-case 是 exponential O(b^d)。只有在 heuristic 是 perfect（h = h*）时才 polynomial。一般情况 A* 不是 polynomial。Consistent heuristic + GSA 下 A* optimal 但不改变 worst-case exponential。

**Knowledge Map Links:** [[A-Star Search]], [[Search Algorithm Properties]]
**Coverage:** Covered | **Confidence:** High

---

### Q1.4 [2] — Consistency Definition — Page 2
**Statement:** If h(n) ≤ d(n,p) + h(p) for every node n and every successor p, then the heuristic is guaranteed to be consistent.

**Final Answer: TRUE**

**Detailed Solution:** 这正是 consistency（monotonicity）的定义：h(n) ≤ c(n,a,n') + h(n') for all n, n'。Consistency 是 admissibility 的 stronger version，guarantees A* GSA optimality。

**Knowledge Map Links:** [[Heuristic]]
**Coverage:** Covered | **Confidence:** High

---

### Q1.5 [2] — BFS Uses Priority Queue — Page 2
**Statement:** BFS is implemented using a priority queue to manage the frontier.

**Final Answer: FALSE**

**Detailed Solution:** BFS 使用 **FIFO queue**（先进先出队列），不是 priority queue。Priority queue 用于 UCS（按 g(n) 排序）和 A*（按 f(n)=g(n)+h(n) 排序）。

**Exam Trap:** BFS queue ≠ priority queue。BFS frontier 是 simple queue，先进先出。

**Knowledge Map Links:** [[BFS]]
**Coverage:** Covered | **Confidence:** High

---

### Q1.6 [2] — BFS Optimal Uniform Costs — Page 2
**Statement:** BFS is an optimal algorithm for searching in graphs with uniform edge costs.

**Final Answer: TRUE**

**Detailed Solution:** 当所有 edge costs 相等时，shallowest goal = minimum total cost path。BFS 按层展开，找到的第一个 goal cost 最小。课程中 BFS 标注为 Optimal when step costs equal。

**Knowledge Map Links:** [[BFS]], [[Search Algorithm Properties]]
**Coverage:** Covered | **Confidence:** High

---

### Q1.7 [2] — DFS Shortest Path — Page 2
**Statement:** DFS is guaranteed to find the shortest path in an unweighted graph.

**Final Answer: FALSE**

**Detailed Solution:** DFS 沿一条路径深入搜索，找到的 goal 不一定是 shallowest。即使 unweighted graph，DFS 可能找到很深的不最优路径。DFS is NOT optimal。

**Knowledge Map Links:** [[DFS]], [[Search Algorithm Properties]]
**Coverage:** Covered | **Confidence:** High

---

### Q1.8 [2] — DFS Low Memory — Page 2
**Statement:** DFS can be used effectively to solve puzzles with a large state space due to its low memory requirements compared to BFS.

**Final Answer: TRUE**

**Detailed Solution:** DFS space complexity = O(bm)，只存储当前路径上的节点。BFS space = O(b^d)，存储整个 frontier。Large state space 时 BFS 可能 memory explosion，DFS 更 practical。

**Knowledge Map Links:** [[DFS]], [[Search Algorithm Properties]]
**Coverage:** Covered | **Confidence:** High

---

### Q1.9 [2] — Local Search Memory — Page 2
**Statement:** Local search algorithms are generally more memory efficient than global search algorithms because they do not need to maintain a search tree or graph.

**Final Answer: TRUE**

**Detailed Solution:** Local search（hill climbing, simulated annealing）只 keep 一个或少数 current states，不需要 frontier / explored set。Global search（BFS, DFS, A*）需要 maintain search tree 或 explored set。

**Knowledge Map Links:** [[Local Search]]
**Coverage:** Covered | **Confidence:** High

---

### Q1.10 [2] — Minimax Winning Strategy — Page 2
**Statement:** Minimax ensures a winning strategy, regardless of the opponent's level of skill.

**Final Answer: FALSE**

**Detailed Solution:** Minimax 只保证 optimal play（假设对手也想 optimal）。如果 initial state 是 losing position，minimax 也会输。Minimax 不 guarantee "winning"，只 guarantee optimal play against optimal opponent。

**Knowledge Map Links:** [[Minimax]], [[Adversarial Search]]
**Coverage:** Covered | **Confidence:** High

---

### Q1.11 [2] — Adversarial Complexity — Page 2
**Statement:** The computational complexity of adversarial search algorithms does not depend on the depth of the search tree.

**Final Answer: FALSE**

**Detailed Solution:** Minimax = O(b^d)，Alpha-Beta = O(b^{d/2})（optimal ordering）。Complexity 强烈依赖 depth d。depth 越大，complexity exponential 增长。

**Knowledge Map Links:** [[Minimax]], [[Adversarial Search]]
**Coverage:** Covered | **Confidence:** High

---

### Q1.12 [2] — Expectimax for Uncertainty — Page 2
**Statement:** Expectimax search is designed to perform better than minimax in environments with uncertainty and randomness.

**Final Answer: TRUE**

**Detailed Solution:** Expectimax 在 stochastic environments（dice, card draws）中计算 expected value at chance nodes，优于 minimax（assumes worst-case opponent）。

**Knowledge Map Links:** [[Expectimax]], [[Minimax]]
**Coverage:** Covered | **Confidence:** High

---

### Q1.13 [2] — Expectimax Optimality — Page 2
**Statement:** Expectimax search guarantees that the resulting strategy will be optimal against any adversary.

**Final Answer: FALSE**

**Detailed Solution:** Expectimax 假设 chance events follow known probability distributions。它不是 optimal against adversarial opponent（那需要 minimax）。Expectimax optimality 依赖于正确的概率模型，不是 "any adversary"。

**Knowledge Map Links:** [[Expectimax]]
**Coverage:** Partially covered | **Confidence:** High

---

### Q1.14 [2] — Alpha-Beta Ordering — Page 2
**Statement:** The effectiveness of alpha-beta pruning depends on the order in which nodes are evaluated.

**Final Answer: TRUE**

**Detailed Solution:** Perfect ordering → O(b^{d/2})，最多 pruning。Worst ordering → O(b^d)，无 pruning。Node ordering 是 α-β 效率的关键。

**Knowledge Map Links:** [[Alpha-Beta Pruning]], [[Minimax Alpha-Beta Pruning]]
**Coverage:** Covered | **Confidence:** High

---

### Q1.15 [2] — Alpha-Beta Memory — Page 3
**Statement:** Alpha-beta pruning requires significantly more memory compared to the standard minimax algorithm.

**Final Answer: FALSE**

**Detailed Solution:** Alpha-beta 和 minimax 的 space complexity 相同 = O(bd)。Alpha-beta 只增加了 α 和 β 两个 threshold values（per recursive call），不显著增加内存。

**Knowledge Map Links:** [[Alpha-Beta Pruning]], [[Minimax Alpha-Beta Pruning]]
**Coverage:** Covered | **Confidence:** High

---

### Q1.16 [2] — Backtracking Global Search — Page 3
**Statement:** Backtracking search for CSPs is an example of a global search algorithm.

**Final Answer: TRUE**

**Detailed Solution:** Backtracking 系统地搜索整个 assignment space，maintain 搜索树，通过 backtrack 在 dead end 返回。不是 local search，是 global/systematic search。

**Knowledge Map Links:** [[Backtracking Search]], [[CSP]]
**Coverage:** Covered | **Confidence:** High

---

### Q1.17 [2] — Constraint Propagation Guarantees — Page 3
**Statement:** Constraint propagation techniques, such as arc consistency, guarantee a solution to the CSP if one exists.

**Final Answer: FALSE**

**Detailed Solution:** AC-3 只 enforce local consistency（删除 inconsistent domain values），不 guarantee 找到 global solution。Arc-consistent CSP 可能仍然无解（如 3-color a complete graph of 4 nodes）。还需要 search。

**Knowledge Map Links:** [[Arc Consistency AC-3]], [[CSP]], [[Forward Checking]]
**Coverage:** Partially covered | **Confidence:** High

---

### Q1.18 [2] — MRV Reduces Branching — Page 3
**Statement:** Applying the MRV heuristic can help reduce the branching factor in the search process of CSPs.

**Final Answer: TRUE**

**Detailed Solution:** MRV（Minimum Remaining Values）选择 legal values 最少的变量先赋值。减少 branching factor，因为 domain 小的变量分支少，且 early commitment 发现冲突更快。

**Knowledge Map Links:** [[MRV Degree Heuristic LCV]], [[CSP Solving Pipeline]]
**Coverage:** Covered | **Confidence:** High

---

### Q1.19 [2] — AC-3 Checks Pairs — Page 3
**Statement:** AC-3 checks and enforces consistency between every pair of variables that share a constraint.

**Final Answer: TRUE**

**Detailed Solution:** AC-3 maintains queue of directed arcs (X_i → X_j) for every pair sharing a constraint。For each arc，check if every value in X_i's domain has a supporting value in X_j's domain（revise function）。

**Knowledge Map Links:** [[Arc Consistency AC-3]]
**Coverage:** Covered | **Confidence:** High

---

### Q1.20 [2] — AC-3 Quadratic Complexity — Page 3
**Statement:** The AC-3 algorithm has a quadratic time complexity in terms of the number of variables.

**Final Answer: FALSE**

**Detailed Solution:** AC-3 time = O(e·d³)，其中 e 是 constraint 数量。对于 complete graph e = O(n²)，所以 total O(n²·d³)。不仅仅是 quadratic in n——domain size d 也影响（cubic in d）。严格来说 not "quadratic in terms of the number of variables"。

**Knowledge Map Links:** [[Arc Consistency AC-3]]
**Coverage:** Partially covered | **Confidence:** High

---

## Q2: Search Traces [12 pts] — Page 4

**Context:** Graph with states S(start), A, B, C, D, E(goal), F, G(goal). Page 4 graph was visually audited after rendering the original PDF.

**Edges (bidirectional):** S-A(1), S-B(2), S-F(4), A-C(1), A-D(1), B-C(1), B-F(2), C-D(1), C-E(3), D-E(2), F-G(1)
**Heuristics:** S:4, A:3, B:2, C:2, D:2, E:0, F:1, G:0
**Tie-breaking:** Alphabetical order. GSA = Graph Search (explored set), TSA = Tree Search (no visited set).

### Q2(i) BFS-GSA

**Final Answer:** Explored: S, A, B, F, C, D, G | Path: S→F→G

BFS-GSA uses a FIFO frontier and an explored set. Children are added alphabetically, so from S the frontier is A, B, F. The first goal reached at depth 2 is G via F.

**Explored:** S → A → B → F → C → D → G (goal found)
**Path:** S→F→G

| Step | Pop | Frontier (FIFO) |
|------|-----|-----------------|
| 1 | S | [A, B, F] |
| 2 | A | [B, F, C, D] |
| 3 | B | [F, C, D] |
| 4 | F | [C, D, G] |
| 5 | C | [D, G, E] |
| 6 | D | [G, E] |
| 7 | G | GOAL |

**Confidence:** High

### Q2(ii) DFS-GSA

**Final Answer:** Explored: S, F, G | Path: S→F→G

DFS-GSA uses a LIFO frontier and an explored set. After adding A, B, F alphabetically from S, F is on top and is popped first; from F, G is added and popped before returning to the other branches.

**Explored:** S → F → G (goal found)
**Path:** S→F→G

**Confidence:** High

### Q2(iii) UCS-TSA

**Final Answer:** Path: S→A→D→E (cost=4)

UCS-TSA uses cumulative path cost g(n). Because this is tree search, duplicate states and duplicate paths can appear in the frontier and explored sequence.

**Note:** Exact explored order depends on priority tie-breaking. Under stable insertion after alphabetical child generation:

**Explored:** S → A → B → C → D → S → C → A → B → D → A → C → A → F → F → S → E

| Step | Pop(g) | Frontier (priority by g) |
|------|--------|--------------------------|
| 1 | S(0) | A(1), B(2), F(4) |
| 2 | A(1) | B(2), C(2), D(2), S(2), F(4) |
| 3 | B(2) | C(2), D(2), S(2), C(3), F(4), F(4), S(4) |
| 4 | C(2) | D(2), S(2), C(3), A(3), B(3), D(3), F(4), F(4), S(4), E(5) |
| 5 | D(2) | S(2), C(3), A(3), B(3), D(3), A(3), C(3), F(4), F(4), S(4), E(4), E(5) |
| ... | ... | duplicate tree paths continue by g-cost |
| 17 | E(4) | GOAL |

Optimal cost = 4 via S→A→D→E.

**Confidence:** High

### Q2(iv) A*-TSA

**Final Answer:** Explored: S, A, B, C, D, E | Path: S→A→D→E (cost=4)

A*-TSA uses f(n)=g(n)+h(n). With the audited heuristic values, E through A-D has f=4 and is selected before the alternative goal G through F.

| Step | Pop(f) | f = g+h | Frontier |
|------|--------|---------|----------|
| 1 | S(4) | 0+4 | A(1+3=4), B(2+2=4), F(4+1=5) |
| 2 | A(4) | 1+3 | B(4), C(2+2=4), D(2+2=4), S(2+4=6), F(5) |
| 3 | B(4) | 2+2 | C(4), D(4), F(5), C(3+2=5), F(4+1=5), S(4+4=8), S(6) |
| 4 | C(4) | 2+2 | D(4), F(5), C_B(5), F_B(5), A(3+3=6), D(3+2=5), E(5+0=5), S(6), S_B(8) |
| 5 | D(4) | 2+2 | E(4+0=4), F(5), C_B(5), F_B(5), D_C(5), E_C(5), A_C(6), A_D(6), C_D(6), S_A(6), S_B(8) |
| 6 | E(4) | GOAL | |

**Confidence:** High

**Exam Trap:** GSA 不允许 revisit explored states（expanded 后 skip），TSA 允许 duplicate（每个路径都算独立的 tree node）。DFS-GSA with alphabetical child insertion pops the alphabetically last child first because the frontier is LIFO.

**Knowledge Map Links:** [[BFS]], [[DFS]], [[UCS]], [[A-Star Search]], [[Search Trace BFS DFS UCS Greedy A-Star]], [[Graph Search Algorithm]], [[Tree Search Algorithm]]
**Coverage:** Covered

---

## Q3: AC-3 Algorithm [10 pts] — Page 6

### Q3.1 [4] — Name the Algorithm

**Final Answer: AC-3 (Arc Consistency Algorithm #3)**

This is the standard AC-3 algorithm for enforcing arc consistency in binary CSPs.

### Q3.2 [6] — Output and Explanation

**Final Answer:**
```
{'A': [3], 'B': [1, 2, 3, 4, 5], 'C': [2]}
{'A': [3], 'B': [1, 4, 5], 'C': [2]}
```

**Trace:**
Initial domains: A=[3], B=[1,2,3,4,5], C=[2]. Constraint: x ≠ y (all-different).

Queue: (A,B), (A,C), (B,A), (B,C), (C,A), (C,B)

1. **(A,B):** A=[3], B=[1,2,3,4,5]. x=3: y=1,2,4,5 support (3≠y) ✓. No removal.
2. **(A,C):** A=[3], C=[2]. 3≠2 ✓. No removal.
3. **(B,A):** B=[1,2,3,4,5], A=[3]. x=3: no y with 3≠y → **remove 3**. Enqueue (C,B).
4. **(B,C):** B=[1,2,4,5], C=[2]. x=2: 2≠2 false → **remove 2**. Enqueue (A,B).
5. Remaining arcs processed with no further changes.

**Explanation:** Value 3 removed from B (conflict with A's only value 3). Value 2 removed from B (conflict with C's only value 2). Result: A and C cannot both differ from B if B holds 2 or 3, so those values are pruned. B's remaining domain [1,4,5] is arc-consistent.

**Knowledge Map Links:** [[Arc Consistency AC-3]], [[CSP]], [[CSP Solving Pipeline]]
**Coverage:** Partially covered (P1: missing worked AC-3 trace example in vault)

**Confidence:** High

---

## Q4: MDP Gridworld Q-Value [12 pts] — Page 7

**Original Question:**
3×3 grid: A(0,0), B(0,1), C(0,2 terminal+10) / D(1,0), E(1,1), F(1,2 terminal+5) / G(2,0), H(2,1), I(2,2 terminal−10)

Robot moves N/S/E/W. 80% intended, 10% left, 10% right. Wall bump → stay, reward −1. Other moves: −0.1. Terminal: C(+10), F(+5), I(−10). Initial V(non-terminal)=10, V(terminal)=0, γ=0.9.

Calculate Q(B, East) to 2 decimal places.

**Final Answer: Q(B, East) = 9.69**

**Detailed Solution:**
State B at (0,1). Move East:
- **80% intended (East):** B→C (terminal), r=+10. V(C)=0.
- **10% left of East (North):** B→wall→stay at B, r=−1. V(B)=10.
- **10% right of East (South):** B→E (non-terminal), r=−0.1. V(E)=10.

$Q(B, East) = \sum P(s'|B,East) \cdot [R(s') + \gamma V(s')]$

$= 0.8 \cdot [10 + 0.9 \cdot 0]$
$\quad + 0.1 \cdot [-1 + 0.9 \cdot 10]$
$\quad + 0.1 \cdot [-0.1 + 0.9 \cdot 10]$

$= 0.8 \cdot 10.0 + 0.1 \cdot 8.0 + 0.1 \cdot 8.9$

$= 8.00 + 0.80 + 0.89$

$= 9.69$

**Assumption:** Terminal rewards REPLACE the −0.1 move cost (not accumulate). Wall-bump reward −1 is used for "stay in place" transitions.

**Knowledge Map Links:** [[Q-Function]], [[MDP]], [[Transition Probability]], [[Bellman Equation]], [[Discount Factor]], [[MDP Transition Table Calculation]]
**Coverage:** Covered

**Confidence:** High

---

## Q5: TD(0) Value Estimation [12 pts] — Page 8

**Original Question:**
1D grid: states 0(S), 1, 2, 3(G). Move cost=−1. Terminal G reward=+10. Deterministic transitions. ε-greedy (ε=0.1). Initial V(0)=V(1)=V(2)=0, V(3)=10. γ=0.9, α=0.7. Episode: 0→1→2→3.

**TD(0) update: V(s) ← V(s) + α·[R + γ·V(s') − V(s)]**

**Final Answer: V(0)=−0.70, V(1)=−0.70, V(2)=12.60, V(3)=10.00**

**Detailed Solution:**

**Step 1: 0→1**
R = −1 (regular move). V(1) not yet updated = 0.
$V(0) ← 0 + 0.7 \cdot [-1 + 0.9 \cdot 0 - 0] = 0.7 \cdot (-1) = −0.70$

**Step 2: 1→2**
R = −1. V(2) not yet updated = 0.
$V(1) ← 0 + 0.7 \cdot [-1 + 0.9 \cdot 0 - 0] = −0.70$

**Step 3: 2→3**
This is reaching goal G. The question says "reaching the goal provides a terminal reward of 10" and "each move incurs −1". So total R = −1 + 10 = 9.
$V(2) ← 0 + 0.7 \cdot [9 + 0.9 \cdot 10 - 0] = 0.7 \cdot 18 = 12.60$

**Step 4:** Episode ends at terminal state 3. V(3) unchanged = 10.

**Final:** V(0)=−0.70, V(1)=−0.70, V(2)=12.60, V(3)=10.00

**Exam Trap:** Key detail is R = −1 + 10 = 9 at step 3. The move cost and terminal reward are combined in the transition to goal.

**Knowledge Map Links:** [[TD Learning]], [[Direct Evaluation]], [[Passive RL]], [[TD Q-Learning Update]], [[Direct Evaluation from Episodes]]
**Coverage:** Covered

**Confidence:** High

---

## Q6: SVM and Random Forest [14 pts] — Pages 10–11

### Q6.1.1 [3] — Algorithm Name

**Final Answer: Soft-Margin Support Vector Machine (SVM)**

The optimization $\arg\min_w \frac{1}{2}||w||^2 + C\sum_i \xi_i$ is the primal formulation of soft-margin SVM.

### Q6.1.2 [5] — What is ξ_i?

**Final Answer: ξ_i（slack variable / 松弛变量）**

ξ_i measures the degree of margin violation for sample i:
- **ξ_i = 0:** correctly classified, outside/on margin
- **0 < ξ_i < 1:** inside margin but correct side of decision boundary
- **ξ_i ≥ 1:** misclassified (wrong side of hyperplane)

**Figure:** Draw a decision boundary with margins (dashed lines). Show:
- Points on correct side outside margin → ξ=0
- Point between margin and boundary → 0<ξ<1 (distance from margin)
- Misclassified point on wrong side → ξ>1

Constraint: $y_i(w^T x_i + b) \geq 1 - \xi_i$, with ξ_i ≥ 0. C controls the total penalty Σξ_i.

### Q6.2 [3] — Random Forest Feature Importance

**Final Answer: D**

"By determining the total reduction of the criterion brought by each feature throughout the construction of the trees in the forest."

Random Forest computes feature importance as the total decrease in node impurity (Gini/entropy) weighted by sample proportion, summed across all splits using that feature, averaged over all trees. This is the **Gini importance** (mean decrease in impurity).

- A = Permutation importance (different technique, not default sklearn)
- B = Node counting only (ignores impurity reduction magnitude)
- C = Correlation (not how RF works)

### Q6.3 [3] — Random Forest Overfitting Prevention

**Final Answer: C (max_depth)**

max_depth limits tree depth → shallower trees → lower variance → less overfitting. This directly limits individual tree size.

- A (max_features): Controls feature subsampling (increases diversity, not tree size)
- B (n_estimators): More trees reduce variance but don't limit individual tree size
- D (bootstrap): Controls data sampling strategy, not tree size

**Knowledge Map Links:** [[SVM]], [[Slack Variable]], [[Hard Margin vs Soft Margin]], [[Random Forest]], [[Overfitting vs Underfitting]]
**Coverage:** Q6.1 Covered, Q6.2 Partially covered, Q6.3 Covered

**Confidence:** High

---

## Answer Summary

| Question | Answer | Marks | Confidence |
|----------|--------|:---:|:---:|
| Q1.1–1.20 | T, F, F, T, F, T, F, T, T, F, F, T, F, T, F, T, F, T, T, F | 40 | High |
| Q2(i) BFS-GSA | Explored: S,A,B,F,C,D,G; Path: S→F→G | 3 | High |
| Q2(ii) DFS-GSA | Explored: S,F,G; Path: S→F→G | 3 | High |
| Q2(iii) UCS-TSA | Path: S→A→D→E (cost=4); explored order tie-break dependent | 3 | High |
| Q2(iv) A*-TSA | Explored: S,A,B,C,D,E; Path: S→A→D→E (cost=4) | 3 | High |
| Q3.1 | AC-3 | 4 | High |
| Q3.2 | Final: A=[3], B=[1,4,5], C=[2] | 6 | High |
| Q4 | Q(B,East) = 9.69 | 12 | High |
| Q5 | V(0)=−0.70, V(1)=−0.70, V(2)=12.60 | 12 | High |
| Q6.1.1 | Soft-Margin SVM | 3 | High |
| Q6.1.2 | Slack variable ξ_i | 5 | High |
| Q6.2 | D | 3 | High |
| Q6.3 | C | 3 | High |

**Total: 100 marks. High: 100. Q2 graph visually audited from the rendered original PDF.**
