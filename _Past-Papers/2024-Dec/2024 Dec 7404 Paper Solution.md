---
tags:
  - comp7404
  - past-paper
  - solution
---

# 2024 Dec 7404 Paper Solution

## Paper Metadata
- **Course:** COMP7404A — Computational Intelligence and Machine Learning
- **Institution:** HKU School of Computing and Data Science
- **Date:** 16 Dec 2024, 6:30 pm – 8:30 pm (2 hours)
- **Total marks:** 100
- **Questions:** 7 (T/F + A* Code + CSP MCQ + Q-Learning MDP + Q-Learning Theory + Perceptron/Adaline + KNN)

---

## Q1: True/False × 20 [20 pts, +1/−1, min 0]

| # | Statement | Answer | Confidence |
|---|-----------|:---:|:---:|
| Q1.1 | Greedy GSA search is guaranteed to terminate in finite graphs | **T** | High |
| Q1.2 | BFS TSA always explores nodes in increasing order of their path cost | **F** | High |
| Q1.3 | Recursive DFS can fail due to stack overflow in large graphs | **T** | High |
| Q1.4 | If h(n) is admissible but not consistent, A* TSA may revisit nodes | **T** | High |
| Q1.5 | A* always expands fewer nodes than BFS if admissible heuristic used | **F** | High |
| Q1.6 | DFS TSA can use recursion or explicit stack | **T** | High |
| Q1.7 | DFS GSA visits all nodes in finite connected graph | **T** | High |
| Q1.8 | Alpha-Beta reduces branching factor without affecting result | **T** | High |
| Q1.9 | Move ordering does not affect alpha-beta efficiency | **F** | High |
| Q1.10 | Worst case alpha-beta = same nodes as minimax | **T** | High |
| Q1.11 | Evaluation function estimates utility of non-terminal states | **T** | High |
| Q1.12 | Horizon effect = fails to see critical moves beyond search depth | **T** | High |
| Q1.13 | Policy π(s) maps states to actions | **T** | High |
| Q1.14 | Optimal policy for MDP is always unique | **F** | High |
| Q1.15 | Epsilon-greedy always selects highest Q-value action | **F** | High |
| Q1.16 | Q-learning is model-free | **T** | High |
| Q1.17 | Approximate Q-learning updates via Bellman equation | **F** | High |
| Q1.18 | γ can be > 1 to prioritize future rewards | **F** | High |
| Q1.19 | Q-learning converges if α decreases (never 0) + infinite exploration | **T** | High |
| Q1.20 | Pure exploitation guarantees optimal policy | **F** | High |

### Key Explanations

**Q1.2:** BFS 按 depth level 展开，不是按 path cost。UCS 才按 g(n) (路径代价) 排序。**Exam Trap:** 混淆 BFS (FIFO by depth) 与 UCS (priority by cost)。

**Q1.4:** A* TSA 没有 explored set，所以 even with consistent heuristic 也可能 revisit（通过不同路径到达同一 state）。但如果 heuristic 是 inconsistent，revisiting 更频繁，因为 later 发现更好的 g 值时需要 re-expand。**TRUE**。

**Q1.5:** h=0 (admissible) 时 A* = UCS，可能 expand 比 BFS 更多的节点（如果 graph 不是 tree 结构，BFS 在没有 explored set 下也可能 expand 很多）。

**Q1.7:** DFS GSA with explored set，在有限连通图中会 visit 所有 reachable 节点（每个正好一次）。**TRUE**。

**Q1.14:** 多个 action 可以有相同的 optimal Q-value → 多个 optimal policy。$V^*$ 可以唯一，但 $\pi^*$ 不一定唯一，因为多个 action 可以 tie for the same optimal value。**FALSE**。

**Q1.17:** In approximate Q-learning, feature **weights** (not Q-values) are updated using gradient descent on the Bellman error。不是直接 update Q-value table。**FALSE**。

**Q1.19:** Robbins-Monro 条件：Σα_t = ∞ (diverges, 更新永不停止), Σα_t² < ∞ (converges, 步长缩小), 所有 (s,a) 无限探索。**TRUE**。

**Knowledge Map Links:** 01-Search notes for Q1.1–1.12, 02-MDP for Q1.13–1.14, 03-RL for Q1.15–1.20
**Lecture Coverage:** Covered | **Confidence:** High

---

## Q2: A* Search [16 pts]

### Q2.1 [8 pts] — Complete the A* TSA Code

**Original Code:**
```python
from heapq import heappush, heappop

def aStarTsa(stateSpaceGraph, h, startState, goalState):
    frontier = []
    heappush(frontier, (h[startState], startState))
    print('Initial frontier:', list(frontier))
    while frontier:
        node = heappop(frontier)
        if (node[1].endswith(goalState)): return node
        print('Exploring:', node[1][-1], 'at cost', node[0])
        # YOUR CODE HERE
        print(list(frontier))
```

**Final Answer:**
```python
        current_state = node[1][-1]
        for cost, successor in stateSpaceGraph.get(current_state, []):
            g_so_far = node[0] - h[current_state]
            new_g = g_so_far + cost
            new_f = new_g + h[successor]
            heappush(frontier, (new_f, node[1] + successor))
```

**Detailed Solution:**
1. `node[1]` 是 path string（如 'SdeG'），`node[1][-1]` 取当前 state（最后一个字符）
2. `node[0]` 是 **f-value**，不是 g-value！需要从 f = g + h 逆推 g：`g_so_far = node[0] - h[current_state]`
3. 遍历每个 successor：`new_g = g_so_far + cost`，`new_f = new_g + h[successor]`
4. `heappush(frontier, (new_f, node[1] + successor))` 将新路径推入优先队列

**Exam Trap:** `node[0]` 是 f 值不是 g 值！忘记从 f 减去 h 推导 g 是典型错误。

**Knowledge Map:** [[A-Star Search]]
**Coverage:** Partially covered (P0: missing A* code example in vault) | **Confidence:** High

---

### Q2.2 [8 pts] — A* TSA Trace

```python
ex_graph = {
    'S': [(3,'a'), (2,'d'), (10,'G')],
    'a': [(5,'b')], 'd': [(1,'b'), (3,'e')],
    'G': [], 'b': [(4,'e'), (2,'c')],
    'e': [(3,'G')], 'c': [(4,'G')]
}
h = {'S':7, 'a':4, 'b':4, 'c':2, 'd':5, 'e':4, 'G':0}
```

**Final Answer:** Returned node = **(9, 'SdbcG')**

- **Printed explored states before return:** S, a, d, b, c
- **Including the returned goal selection:** S, a, d, b, c, G
- **Returned path:** S → d → b → c → G
- **Cost:** 9

**Detailed Solution:**

| Step | Pop | g (recovered) | Successors pushed | Frontier after |
|------|-----|---------------|-------------------|----------------|
| 1 | S(f=7) | g=7−7=0 | Sa(f=3+4=7), Sd(f=2+5=7), SG(f=10+0=10) | [(7,Sa),(7,Sd),(10,SG)] |
| 2 | Sa(f=7) | g=7−4=3 | Sab(f=8+4=12) | [(7,Sd),(10,SG),(12,Sab)] |
| 3 | Sd(f=7) | g=7−5=2 | Sdb(f=3+4=7), Sde(f=5+4=9) | [(7,Sdb),(9,Sde),(10,SG),(12,Sab)] |
| 4 | Sdb(f=7) | g=7−4=3 | Sdbe(f=7+4=11), Sdbc(f=5+2=7) | [(7,Sdbc),(9,Sde),(10,SG),(11,Sdbe),(12,Sab)] |
| 5 | Sdbc(f=7) | g=7−2=5 | SdbcG(f=9+0=9) | [(9,Sde),(9,SdbcG),(10,SG),(11,Sdbe),(12,Sab)] |
| 6 | SdbcG(f=9) | GOAL! return | — | — |

**Why this differs from stable insertion tie-breaking:** The code pushes tuples of the form `(f, path)`. Python `heapq` compares tuples lexicographically, so when two frontier entries have the same `f` value, the path string decides which one pops first. Here `(9, 'SdbcG')` pops before `(9, 'Sde')` because `'SdbcG' < 'Sde'`.

The previous path S→d→e→G with cost 8 would require a different tie-breaking rule or an explicit insertion counter. That is not what the given code implements.

注意：TSA 无 explored set，所有路径都算 independent tree nodes。Tie-breaking 影响展开顺序；本题按实际 Python `(f, path)` heap behavior 作答。

**Knowledge Map:** [[A-Star Search]], [[Search Trace BFS DFS UCS Greedy A-Star]]
**Coverage:** Covered | **Confidence:** High

---

## Q3: CSP Multiple Choice [16 pts]

### Q3.1 [4 pts] — CSP Formulation
**Answer: A, B, D**
- **A) Sudoku** ✓ — cells=variables, digits=domains, row/col/box constraints
- **B) Map coloring** ✓ — regions=variables, colors=domains, adjacent≠constraint
- **C) Shortest path** ✗ — search/optimization problem, not CSP
- **D) Scheduling** ✓ — tasks=variables, timeslots=domains, resource constraints
- **E) Sorting** ✗ — not naturally a CSP

### Q3.2 [4 pts] — CSP Properties
**Answer: A, B, D**
- **A)** CSP = variables + domains + constraints ✓ (定义)
- **B)** Backtracking is common ✓ (标准求解算法)
- **C)** Only binary constraints ✗ (n-ary constraints exist, e.g. alldiff)
- **D)** Constraint propagation reduces space ✓
- **E)** Must be numerical ✗ (categorical 变量也可以)

### Q3.3 [4 pts] — CSP Efficiency
**Answer: A, B, D**
- **A) Forward Checking** ✓ — 提前检测冲突
- **B) MRV** ✓ — reduce branching factor
- **C) Alpha-Beta** ✗ — adversarial search technique
- **D) Arc Consistency (AC-3)** ✓ — prune domains
- **E) Hill Climbing** ✗ — local search, not standard CSP technique

### Q3.4 [4 pts] — AC-3 Properties
**Answer: A, C, D**
- **A)** Detects inconsistencies early ✓
- **B)** Guarantees solution ✗ — AC-3 enforces local consistency, not global
- **C)** Enforces consistency between pairs (arcs) ✓
- **D)** Empty domain → no solution ✓
- **E)** Only unary constraints ✗ — works on binary constraints

**Knowledge Map:** [[CSP]], [[Backtracking Search]], [[Forward Checking]], [[MRV Degree Heuristic LCV]], [[Arc Consistency AC-3]], [[CSP Solving Pipeline]]
**Coverage:** Covered | **Confidence:** High

---

## Q4: Q-Learning MDP [12 pts]

MDP: S0,S1,S2 (non-terminal), S3 (terminal). A0,A1. γ=0.9, α=0.5, initial Q=1.0.

### Q4.1 [4 pts] — Episode 1: S0→A0→S1(+4) → S1→A0→S3(+8)

**Q(s,a) ← Q(s,a) + α[r + γ·max_{a'} Q(s',a') − Q(s,a)]**

**Step 1:** S0→A0→S1, r=+4
Q(S0,A0) = 1.0 + 0.5 × [4 + 0.9 × max(1.0,1.0) − 1.0]
= 1.0 + 0.5 × [4 + 0.9 − 1.0] = 1.0 + 0.5 × 3.9 = **2.95**

**Step 2:** S1→A0→S3, r=+8 (terminal, max Q=0)
Q(S1,A0) = 1.0 + 0.5 × [8 + 0 − 1.0] = 1.0 + 0.5 × 7.0 = **4.50**

Other Q-values unchanged at 1.0.

### Q4.2 [4 pts] — Episode 2: S0→A1→S2(+2) → S2→A1→S3(+7)

**Step 1:** S0→A1→S2, r=+2
Q(S0,A1) = 1.0 + 0.5 × [2 + 0.9 × max(Q(S2,A0)=1.0, Q(S2,A1)=1.0) − 1.0]
= 1.0 + 0.5 × [2 + 0.9 − 1.0] = 1.0 + 0.5 × 1.9 = **1.95**

**Step 2:** S2→A1→S3, r=+7 (terminal)
Q(S2,A1) = 1.0 + 0.5 × [7 + 0 − 1.0] = 1.0 + 0.5 × 6.0 = **4.00**

### Q4.3 [4 pts] — ε=0 Greedy Policy

ε=0 = pure exploitation: π(s) = argmax_a Q(s,a)

| State | Q(s,A0) | Q(s,A1) | Action |
|-------|---------|---------|:---:|
| S0 | 2.95 | 1.95 | **A0** |
| S1 | 4.50 | 1.00 | **A0** |
| S2 | 1.00 | 4.00 | **A1** |

**Final Answer: π(S0)=A0, π(S1)=A0, π(S2)=A1**

**Knowledge Map:** [[Q-Learning]], [[TD Q-Learning Update]], [[Approximate Q-Learning Calculation]], [[Q-Function]], [[Epsilon-Greedy]]
**Coverage:** Partially covered (P1: missing sequential multi-episode Q-learning example) | **Confidence:** High

---

## Q5: Q-Learning Theory [10 pts]

### Q5.1 [5 pts] — Exploration vs Exploitation

**Exploration（探索）:** Agent 尝试新的或未知的 action，收集关于 environment 的更多信息（rewards, transitions）。

**Exploitation（利用）:** Agent 选择当前 Q-value 最高的 action，最大化即时收益。

**为什么关键？**
- 纯 exploit → stuck in suboptimal policy（局部最优），永远发现不了更好的 action
- 纯 explore → 浪费时间，无法利用学到的知识完成任务
- **Exploration-exploitation tradeoff** 是 RL 的核心挑战——需要在获取新知（explore）和利用已知（exploit）之间取得平衡

**Common approaches:** ε-greedy, softmax, UCB, exploration function

### Q5.2 [5 pts] — Convergence Conditions

**条件：**
1. **Learning rate (α)**: Robbins-Monro 条件 — Σα_t = ∞ (diverge), Σα_t² < ∞ (converge)
2. **Infinite exploration**: 所有 (s,a) 被无限次访问（如 ε-greedy with ε > 0）
3. **Markov property**: 环境是 MDP

**两个潜在问题：**
1. **Deadly triad（致命三元组）**: off-policy learning + bootstrapping + function approximation 组合可能导致 divergence
2. **Insufficient exploration（探索不足）**: 如果 ε 太小或衰减太快，某些 (s,a) 从未被访问 → Q 值不收敛

**Knowledge Map:** [[Exploration vs Exploitation]], [[Epsilon-Greedy]], [[Q-Learning]]
**Coverage:** Covered | **Confidence:** High

---

## Q6: Perceptron / Adaline [14 pts]

### Q6.1.1 [3 pts] — Perceptron Weight Update

**Formula:** $w_j \leftarrow w_j + \eta \cdot (y - \hat{y}) \cdot x_j$, $b \leftarrow b + \eta \cdot (y - \hat{y})$

- **η**: learning rate, 控制更新步长
- **y**: true label（真实标签，如 +1/−1 或 1/0）
- **ŷ**: predicted label = sign(w·x + b)（阶跃函数输出）
- $x_j$: 第 j 个特征值

仅在 misclassification（y≠ŷ）时更新。正确分类时 (y−ŷ)=0，无更新。

### Q6.1.2 [4 pts] — Perceptron Calculation

x=[2,−1], w=[0.5,−0.5], b=0, y=1, η=0.1

**Step 1: Net input** z = 0.5×2 + (−0.5)×(−1) + 0 = 1.0 + 0.5 = **1.5**

**Step 2: Predict** ŷ = sign(1.5) = **1**

**Step 3: Check** y − ŷ = 1 − 1 = 0 → 分类正确，**不需要更新**。

**Final Answer: Prediction = 1 (correct). No update.**

### Q6.2.1 [3 pts] — Adaline vs Perceptron

| Property | Perceptron | Adaline |
|----------|-----------|---------|
| **Activation** | Step function (sign): discrete ±1 | Linear (identity): continuous z |
| **Error** | Classification error (misclassification count, non-differentiable) | SSE: J = Σ(y−z)² (differentiable) |
| **Update** | Only on misclassification: Δw=η(y−ŷ)x | Every sample: Δw=η(y−z)x (continuous) |
| **Convergence** | Converges only for linearly separable data | Converges even for non-separable (minimizes SSE, may not reach 0) |

### Q6.2.2 [4 pts] — Adaline Calculation

Same data: x=[2,−1], w=[0.5,−0.5], b=0, y=1, η=0.1

**Step 1: Net input** z = 0.5×2 + (−0.5)×(−1) + 0 = 1.0 + 0.5 = **1.5**

**Step 2: Error** e = y − z = 1 − 1.5 = **−0.5** (连续误差，不是 sign 误差)

**Step 3: Update**
- Δw₁ = 0.1 × (−0.5) × 2 = −0.10 → w₁ = 0.5 − 0.10 = **0.40**
- Δw₂ = 0.1 × (−0.5) × (−1) = +0.05 → w₂ = −0.5 + 0.05 = **−0.45**
- Δb = 0.1 × (−0.5) = −0.05 → b = 0 − 0.05 = **−0.05**

**Final: w = [0.40, −0.45], b = −0.05**

**Key difference from Perceptron:** Adaline 用连续误差 z（不经过 sign），每个样本都更新；Perceptron 只在误分类时更新。

**Knowledge Map:** [[Perceptron]], [[Perceptron Weight Update]], [[Perceptron Weight Update Exam Pattern]], [[Adaline]], [[Perceptron vs Adaline]]
**Coverage:** Covered | **Confidence:** High

---

## Q7: KNN [12 pts]

### Q7.1 [4 pts] — Euclidean Distances

P7(37, 75K=75). Euclidean: $d = \sqrt{(Age_{diff})^2 + (Income_{diff})^2}$

| Person | Age | Income | d² | Distance | Purchase |
|--------|-----|--------|-----|----------|----------|
| P1 | 25 | 55 | 144+400=544 | **23.32** | No |
| P2 | 30 | 60 | 49+225=274 | **16.55** | No |
| P3 | 35 | 70 | 4+25=29 | **5.39** | Yes |
| P4 | 40 | 80 | 9+25=34 | **5.83** | Yes |
| P5 | 45 | 90 | 64+225=289 | **17.00** | No |
| P6 | 50 | 90 | 169+225=394 | **19.85** | Yes |

### Q7.2 [4 pts] — K=3 Classification

3 nearest: **P3 (5.39, Yes)**, **P4 (5.83, Yes)**, **P2 (16.55, No)**

Majority: Yes (2) vs No (1) → **Purchase = Yes**

### Q7.3 [4 pts] — KNN Drawbacks

**1. Curse of Dimensionality（维度灾难）:**
高维空间中所有点距离趋于相同（distance concentration），KNN 的距离度量失去区分能力。
**策略:** Dimensionality reduction（PCA 降维）或 feature selection。

**2. Imbalanced Class（类别不平衡）:**
多数类在 majority voting 中主导结果，少数类几乎不会被预测。
**策略:** Distance-weighted voting（距离加权投票），较近邻居的投票权重更高。或 resampling（过采样/欠采样）。

**补充:** k 的选择、distance metric、以及是否使用 class-balanced evaluation metrics（如 macro-F1 / balanced accuracy）都会影响 imbalanced data 下的 KNN 表现。k 太大时多数类更容易压过少数类；合适的 metric / scaling 和 class-aware validation 可以减少这种偏差。

**Knowledge Map:** [[KNN]], [[KNN Concepts]], [[Minkowski Distance]], [[Curse of Dimensionality]]
**Coverage:** Partially covered (P1: imbalanced class handling for KNN) | **Confidence:** High

---

## Answer Summary Table

| Question | Answer | Marks | Confidence |
|----------|--------|:---:|:---:|
| Q1.1–1.20 | T,F,T,T,F,T,T,T,F,T,T,T,T,F,F,T,F,F,T,F | 20 | High |
| Q2.1 | A* code: g recovery + child expansion | 8 | High |
| Q2.2 | Returned node `(9, 'SdbcG')`; explored before return S,a,d,b,c; path S→d→b→c→G cost 9 | 8 | High |
| Q3.1 | A, B, D | 4 | High |
| Q3.2 | A, B, D | 4 | High |
| Q3.3 | A, B, D | 4 | High |
| Q3.4 | A, C, D | 4 | High |
| Q4.1 | Q(S0,A0)=2.95, Q(S1,A0)=4.50 | 4 | High |
| Q4.2 | Q(S0,A1)=1.95, Q(S2,A1)=4.00 | 4 | High |
| Q4.3 | S0→A0, S1→A0, S2→A1 | 4 | High |
| Q5.1 | Exploration vs exploitation + importance | 5 | High |
| Q5.2 | Convergence conditions + 2 issues | 5 | High |
| Q6.1.1 | w←w+η(y−ŷ)x (misclassification only) | 3 | High |
| Q6.1.2 | ŷ=1 (correct), no update | 4 | High |
| Q6.2.1 | Linear vs step, SSE vs misclassification, convergence | 3 | High |
| Q6.2.2 | z=1.5, e=−0.5, w=[0.40,−0.45], b=−0.05 | 4 | High |
| Q7.1 | P1=23.32, P2=16.55, P3=5.39, P4=5.83, P5=17.00, P6=19.85 | 4 | High |
| Q7.2 | Yes (P3,P4 vs P2) | 4 | High |
| Q7.3 | Curse of dimensionality + imbalance, with solutions | 4 | High |

**Total: 100 marks. All High confidence.**
