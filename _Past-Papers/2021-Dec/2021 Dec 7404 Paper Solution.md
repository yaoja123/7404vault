---
tags:
  - comp7404
  - past-paper
  - solution
---

# 2021 Dec 7404 Paper Solution

## Paper Metadata
- **Course:** COMP7404 — Computational Intelligence and Machine Learning
- **Institution:** The University of Hong Kong
- **Date:** 11 December 2021, 2:30 pm – 4:30 pm (2 hours)
- **Total marks:** 50
- **Question types:** Calculation + Short Answer + Code Analysis + Diagram
- **Sections:** Q1 Search (12), Q2 MDP Gridworld (8), Q3 Q-Learning (3), Q4 Adaline/Perceptron (4), Q5 sklearn + KNN + SVM/LogReg (14), Q6 Classification/IR Metrics (4), Q7 Ensemble (5)

---

## Q1: Search [12 marks]

### Q1.1 Grid Graph Frontier Size [4 marks] — Page 2

**Original Question 原题**
An m×n directed grid G_{m,n} with nodes A_{i,j}. Each edge same cost. Start A_{1,1}, Goal A_{m,n}. Directed edges go right and down only. Assume m > 2, n > 2. Tree Search Algorithm (TSA, no visited set). Use Big-O notation.

**Q1.1.1 [1] — Directed, UCS, Max Frontier Size**

**Final Answer 答案: More precise $O(\binom{m+n-2}{m-1})$; simple upper bound $O(2^{m+n})$**

**Detailed Solution 详细解析**
UCS with equal costs behaves like BFS — 按 path length / cost level 逐层展开。TSA 不使用 visited set，所以到同一个 grid state 的不同路径会作为不同 tree nodes 保留。到达 goal 的最短路径长度是 $(m-1)+(n-1)=m+n-2$，不同 right/down 路径数量是 $\binom{m+n-2}{m-1}$。因此 frontier 的峰值量级可用这个二项式数量表达；如果只需要粗略 Big-O bound，可以写 $O(2^{m+n})$。

**Exam Trap 易错点**
不要把 directed acyclic grid 当成 Graph Search。Graph Search 会合并 repeated states；Tree Search 会保留 repeated paths。

**Confidence:** Medium

---

**Q1.1.2 [1] — Directed, DFS, Max Frontier Size**

**Final Answer 答案: O(m+n)**

**Detailed Solution 详细解析**
DFS stack 存储当前路径和 unexplored sibling。在 directed acyclic grid 中，每个节点最多 2 个出边（选一个入栈，另一个留在 frontier）。Maximum depth = (m-1)+(n-1) = m+n-2。每层最多保留 1 个 unexplored sibling，所以 frontier max = O(m+n)。

**Confidence:** Medium

---

**Q1.1.3 [1] — Undirected, UCS, Max Frontier Size**

**Final Answer 答案: O(4^{m+n})**

**Detailed Solution 详细解析**
Undirected 后每个内部节点有 4 个邻居（上下左右）。TSA 不查重复，UCS 在每层展开时，所有长度为 d 的 walk 都在 frontier 中。4-ary tree 在 depth d 有 O(4^d) 个节点，最大 depth = m+n-2。Tree search 生成重复状态的副本，frontier 爆炸式增长。

**Confidence:** Medium

---

**Q1.1.4 [1] — Undirected, DFS, Max Frontier Size**

**Final Answer 答案: Unbounded / may not terminate**

**Detailed Solution 详细解析**
Undirected graph + TSA 没有 visited set，会允许来回走同一条边，例如 A→B→A→B...。DFS 可能沿 cycle 无限深入，因此 frontier / stack 没有以 m,n 表示的 finite maximum bound。若题目额外强行加 depth limit，才可以讨论 O(depth)，但原题没有给 depth limit。

**Confidence:** Medium

---

### Q1.2 [2 marks] — A* True/False — Page 2

**Original Question 原题**
Select ALL true statements:
a) A* TSA is optimal, independent of the heuristic function
b) A* TSA is complete, independent of the heuristic function
c) An A* TSA implementation can be used to run UCS
d) A* GSA is guaranteed to expand no more nodes than DFS
e) A heuristic that always evaluates to h(s)=1 for non-goal search nodes is admissible
f) The max of two admissible heuristics is always admissible

**Final Answer 答案: b, c, f**

**Detailed Solution 详细解析**

- **(a) FALSE**: A* optimality requires admissible heuristic (TSA) 或 consistent heuristic (GSA)。不独立于 heuristic。

- **(b) TRUE**: 在 finite branching factor + positive edge costs 条件下，A* 用 f(s)=g(s)+h(s) 展开，f 值有上界 C*（optimal cost），必然终止。Heuristic 不影响 completeness。

- **(c) TRUE**: 设置 h(s)=0 for all s，A* TSA 退化为 UCS（A* 展开节点按 f=g+0=g，即 path cost）。

- **(d) FALSE**: A* 没有比 DFS 展开少节点的保证。DFS 可能 worst case 展开整个树，A* 也可能。

- **(e) FALSE**: h(s)=1 for non-goal 不一定 admissible。如果真实最短路径 cost 小于 1（如 edge cost=0.5），h(s)=1 > h*(s)，overestimate → NOT admissible。

- **(f) TRUE**: 两个 admissible heuristics h₁, h₂ 满足 h₁ ≤ h* 和 h₂ ≤ h*，则 max(h₁,h₂) ≤ h*。Max 总是 admissible（且 dominate 两者）。

**Knowledge Map Links 知识网络定位**
- [[A-Star Search]] — A* 算法
- [[A-Star Optimality]] — optimality 条件（admissible/consistent）
- [[Heuristic]] — admissible heuristic definition
- [[UCS]] — h=0 等价性

**Lecture Coverage 课程覆盖:** Covered

**Confidence:** High

---

### Q1.3 [5 marks] — Search Graph Exploration — Page 3

**Original Question 原题**
Search graph with states S (start), A, B, C, G1, G2, G3 (goal states). Edge costs marked on graph. Read page 3 image for the graph.

Heuristic table (h=0 at all goal states):
| | A | B | C |
|H1| 0 | 0 | 0 |
|H2| 6 | 7 | 1 |
|H3| 7 | 7 | 1 |
|H4| 4 | 7 | 1 |

Alphabetical tie-breaking when multiple states tie for expansion.

**Actual graph edges from visual audit:**
- S→A (3), S→B (1)
- A→G1 (9), A→C (4)
- C→G1 (5), C→G2 (2)
- B→G3 (12)

H4 values: h(S)=7, h(A)=4, h(B)=7, h(C)=1, h(G1)=h(G2)=h(G3)=0.

**Q1.3.1.1 [1] — BFS Exploration Order**

**Final Answer 答案: S, A, B, C, G1**（standard stop-on-goal）

BFS: 逐层展开，alphabetical order。
- Level 0: S
- Level 1 from S: A, B
- Expand A before B because states added alphabetically: add C, G1
- Expand B: add G3
- Expand C: add G2 and another G1 path

Under the usual convention "explored states" means pop/dequeue and test goal when explored. The first goal popped is G1, so the explored order stops at S → A → B → C → G1.

**Confidence:** High (graph visually audited)

**Q1.3.1.2 [1] — DFS Exploration Order**

**Final Answer 答案: S, A, C, G1**（alphabetical expansion convention）

DFS goes as deep as possible while choosing successors alphabetically:
- From S choose A before B
- From A choose C before G1 because C alphabetically precedes G1
- From C choose G1 before G2

So the standard alphabetical expansion trace is S → A → C → G1.

**Convention note:** If an implementation literally pushes successors onto a LIFO stack in alphabetical order without reversing push order, it could pop B first and produce S → B → G3. The answer must state the DFS convention.

**Confidence:** High

**Q1.3.1.3 [1] — A* with H-4**

**Final Answer 答案: S, A, B, C, G2**

A*: f = g + h. H-4: h(A)=4, h(B)=7, h(C)=1, h(goals)=0.
Compute f values at each step:
- Start S: f(S)=0+h(S)=7.
- From S: A has g=3, f=3+4=7; B has g=1, f=1+7=8. Expand A.
- From A: C has g=7, f=7+1=8; G1 has g=12, f=12. Frontier B and C tie at f=8, so alphabetical tie-breaking expands B before C.
- From B: G3 has g=13, f=13. Frontier C(f=8), G1(f=12), G3(f=13). Expand C.
- From C: G2 has g=9, f=9; G1 via C has g=12, f=12. The first goal popped is G2.

Explored order: S → A → B → C → G2.

**Confidence:** High

**Q1.3.2.1 [1] — H-1 Properties**

**Final Answer 答案: Admissible and Consistent**

H-1: h(s)=0 for ALL states. 0 ≤ h*(s) always → admissible。0 ≤ c(s,a,s') + 0 → triangle inequality holds → consistent。

**Confidence:** High

**Q1.3.2.2 [1] — H-4 Properties**

H-4: h(A)=4, h(B)=7, h(C)=1.
Check admissibility: need h ≤ h* for each state.
- h*(A)=min(A→G1=9, A→C→G2=4+2=6, A→C→G1=4+5=9)=6, so h(A)=4 ≤ 6.
- h*(B)=B→G3=12, so h(B)=7 ≤ 12.
- h*(C)=min(C→G2=2, C→G1=5)=2, so h(C)=1 ≤ 2.
- h*(S)=min(S→A→C→G2=3+4+2=9, S→B→G3=1+12=13, S→A→G1=12)=9, so h(S)=7 ≤ 9.

Check consistency: need h(s) ≤ c(s,a,s') + h(s').
- S→A: 7 ≤ 3+4=7.
- S→B: 7 ≤ 1+7=8.
- A→G1: 4 ≤ 9+0.
- A→C: 4 ≤ 4+1=5.
- C→G1: 1 ≤ 5+0.
- C→G2: 1 ≤ 2+0.
- B→G3: 7 ≤ 12+0.

**Final Answer 答案: Admissible and Consistent**

**Confidence:** High

**Knowledge Map Links 知识网络定位**
- [[BFS]] — BFS trace
- [[DFS]] — DFS trace
- [[A-Star Search]] — A* trace
- [[Search Trace BFS DFS UCS Greedy A-Star]] — 搜索 trace 题型
- [[Heuristic]] — admissible/consistent 定义
- [[A-Star Optimality]] — admissibility check

**Lecture Coverage 课程覆盖:** Covered

---

### Q1.4 [1 mark] — Alpha-Beta Pruning — Page 4

**Original Question 原题**
Game tree with leaf values shown in the scanned figure. Evaluate children left to right. Mark edges that can be pruned.

**Visual audit result:** The tree is readable, but the paper does not explicitly label which shape is MAX and which shape is MIN. Therefore the exact pruning set depends on the course's shape convention.

**Actual tree facts:**
- Left subtree leaves: [8, 6, 7, 5]
- Right side has four lower groups: [9, 2], [8, 10, 2], [3, 2, 4], [0, 5, 6]
- Total leaves: 15

**Audited answer with convention stated:**
Under the common root-MAX, left-to-right alpha-beta interpretation, the rightmost group [0, 5, 6] is the natural prune candidate after evaluating the earlier right-side groups. In particular, after [3, 2, 4] lowers the relevant β bound below the current root α, the remaining rightmost group cannot affect the root decision and can be pruned.

**Do not overclaim:** If the instructor uses the opposite MAX/MIN shape convention, the pruned edges can differ. The answer should mark the prune edge(s) only after confirming the node-shape convention used in lecture.

**Knowledge Map Links 知识网络定位**
- [[Alpha-Beta Pruning]] — α-β 剪枝原理
- [[Minimax Alpha-Beta Pruning]] — 考试题型
- [[Minimax]] — minimax 基础
- [[Adversarial Search]] — 对抗搜索 overview

**Lecture Coverage 课程覆盖:** Covered

**Confidence:** Medium（tree readable, MAX/MIN shape convention ambiguous）

---

## Q2: MDP Gridworld [8 marks] — Pages 5–6

**Visual audit note:** The gridworld layouts on pages 5-6 are readable after rendering the PDF. The answers below use the concrete grid positions.

### Q2.1 Gridworld with Gold [4 marks] — Page 5

**Original Question 原题**
Pacman at P, Goal at G, gold nugget in grid. Auto-pick gold on entering square (+10 reward). Exit at G = +100. P₀ = Pacman at P, no gold.

**Q2.1.1 [2] — First Nonzero V(P₀) in Value Iteration**

**Grid facts:** P=(5,1), G=(1,1), g1=(3,4). Distances: P→G=4, P→g1=5, g1→G=5.

**Final Answer 答案: iteration 5**

In iteration k=0: V(s)=0 for all s.

With this paper's grid, P is 4 moves from G and then needs the Exit action to receive +100. The reward therefore propagates back to P₀ after 5 value-iteration backups. The gold route also first gives reward to P₀ after entering g1 in 5 moves. So the first nonzero V(P₀) is at iteration 5.

**Confidence:** High

---

**Q2.1.2 [2] — Equalizing γ**

**Final Answer 答案: $\gamma = 0.9^{1/6} \approx 0.9826$**

Grid facts: P=(5,1), G=(1,1), g1=(3,4). Distances are P→G=4, P→g1=5, g1→G=5.

Using the exam timing convention for this question:

$$10\gamma^4 + 100\gamma^{10} = 100\gamma^4$$

Move terms:

$$100\gamma^{10} = 90\gamma^4$$

Since γ is nonzero:

$$\gamma^6 = 0.9$$

So:

$$\gamma = 0.9^{1/6} \approx 0.9826$$

**Confidence:** High

**Knowledge Map Links 知识网络定位**
- [[Value Iteration]] — VI 收敛
- [[Value Function]] — state value
- [[Discount Factor]] — γ 的作用
- [[Bellman Equation]] — Bellman equation

**Lecture Coverage 课程覆盖:** Partially covered

---

### Q2.2 Gridworld with Living Reward [4 marks] — Page 6

**Q2.2.1 [2] — Living Reward for Equal Exits**

γ = 0.5。Living reward r 每步（Exit除外）。Exit at Door = 0，Exit at Goal = +100。在Door只能Exit。

**Grid facts:** P=(4,1), D=(4,2), G=(1,1). Distances: P→D=1, P→G=3.

**Final Answer 答案: $r=-50/3 \approx -16.67$**

Via Door: one move to D gets living reward r, then Exit from D gives 0 and no living reward.

$$V_D = r$$

Via Goal: three moves to G, then Exit gives +100.

$$V_G = r + 0.5r + 0.25r + 0.5^3 \cdot 100 = 1.75r + 12.5$$

Equal rewards:

$$r = 1.75r + 12.5$$

$$-0.75r = 12.5$$

$$r = -50/3 \approx -16.67$$

**Confidence:** High

---

**Q2.2.2 [2] — Living Reward for Infinite = Goal**

**Final Answer 答案: $r=50$**

Infinite traversal:

$$V_\infty = r(1+0.5+0.5^2+\cdots)=\frac{r}{1-0.5}=2r$$

Straight to goal: P→G takes 3 moves, then Exit gives +100.

$$V_G = r + 0.5r + 0.25r + 0.5^3 \cdot 100 = 1.75r + 12.5$$

Set equal:

$$2r = 1.75r + 12.5$$

$$0.25r = 12.5$$

$$r = 50$$

**Confidence:** High

**Knowledge Map Links 知识网络定位**
- [[Discount Factor]] — γ 对 infinite horizon 的影响
- [[Stationary Preference]] — stationary policy
- [[Bellman Equation]] — Bellman equation
- [[Value Iteration]] — value iteration

**Lecture Coverage 课程覆盖:** Partially covered

---

## Q3: Q-Learning [3 marks] — Page 7

### Q3.1 [2 marks] — Sequential Q-Value Update

**Original Question 原题**
MDP: states A,B,C, actions CW,CCW. γ=0.5, α=0.5. Never stay in same state (deterministic transitions).

Initial Q(s,a):
| | A | B | C |
|CW| 1.5 | -2.5 | -2.5 |
|CCW| -1.5 | -0.5 | -2.0 |

Samples (process sequentially):
1. s=A, a=CCW, s'=C, r=2.5
2. s=B, a=CW, s'=A, r=1.5

**Final Answer 答案:**
| | A | B | C |
|CW| 1.5 | **-0.125** | -2.5 |
|CCW| **0.0** | -0.5 | -2.0 |

**Detailed Solution 详细解析**
Q-learning update: $Q(s,a) \leftarrow Q(s,a) + \alpha[r + \gamma \cdot \max_{a'} Q(s',a') - Q(s,a)]$

**Sample 1:** s=A, a=CCW, s'=C, r=2.5
- $\max_{a'} Q(C, a') = \max(-2.5, -2.0) = -2.0$
- target = $2.5 + 0.5 \times (-2.0) = 1.5$
- $Q(A,CCW) \leftarrow -1.5 + 0.5 \times [1.5 - (-1.5)] = -1.5 + 0.5 \times 3.0 = 0.0$

**Sample 2:** s=B, a=CW, s'=A, r=1.5
- 使用更新后的 Q(A,CCW)=0.0
- $\max_{a'} Q(A, a') = \max(1.5, 0.0) = 1.5$
- target = $1.5 + 0.5 \times 1.5 = 2.25$
- $Q(B,CW) \leftarrow -2.5 + 0.5 \times [2.25 - (-2.5)] = -2.5 + 0.5 \times 4.75 = -0.125$

**Knowledge Map Links 知识网络定位**
- [[Q-Learning]] — Q-learning algorithm
- [[TD Q-Learning Update]] — TD Q-learning update 题型
- [[Approximate Q-Learning Calculation]] — Q-learning 计算题型

**Lecture Coverage 课程覆盖:** Covered

**Exam Trap 易错点:** 顺序更新！Sample 2 使用 Sample 1 更新后的 Q 值。不能用 original Q-table 算两次。

**Confidence:** High

---

### Q3.2 [1 mark] — Why Act Suboptimally?

**Final Answer 答案**
为了 **exploration（探索）**——agent 需要尝试当前认为 suboptimal 的动作来发现可能更好的策略。如果只 exploit 当前最佳动作，可能 stuck in local optimum。这是 **exploration-exploitation tradeoff**（探索与利用的权衡）。

**Examples:** ε-greedy（以 ε 概率随机选择动作），exploration function（给未充分探索的动作加 bonus）。

**Knowledge Map Links 知识网络定位**
- [[Exploration vs Exploitation]] — exploration-exploitation tradeoff
- [[Epsilon-Greedy]] — ε-贪婪策略
- [[Exploration Function]] — exploration function

**Lecture Coverage 课程覆盖:** Covered

**Confidence:** High

---

## Q4: Adaline / Perceptron [4 marks] — Page 8

### Q4.1 [2 marks] — Adaline 2-Epoch Training

**Original Question 原题**
Training data:
| x1 | x2 | y |
| 1 | 1 | -1 |
| 1 | -1 | 1 |
| -1 | 1 | -1 |
| -1 | -1 | -1 |

Initial weights: w₁=w₂=b=0.4. Learning rate η=0.5. Adaline: linear activation, ŷ = w₁x₁ + w₂x₂ + b. Batch update.

**Final Answer 答案: After 2 epochs: w₁ = 0.4, w₂ = 0.4, b = 0.4**

**Detailed Solution 详细解析**
Lecture Adaline uses **Batch Gradient Descent**, not per-sample SGD. For each epoch, compute all errors with the current weights first, sum the updates, then update once.

Batch update:

$$\Delta w_j = \eta \sum_i (y^{(i)}-\hat y^{(i)})x_j^{(i)}, \quad \Delta b = \eta \sum_i (y^{(i)}-\hat y^{(i)})$$

Initial weights: (w₁,w₂,b)=(0.4,0.4,0.4), η=0.5.

**Epoch 1 batch sums:**

| x | y | ŷ using initial weights | error |
|---|---:|---:|---:|
| (1,1) | -1 | 1.2 | -2.2 |
| (1,-1) | 1 | 0.4 | 0.6 |
| (-1,1) | -1 | 0.4 | -1.4 |
| (-1,-1) | -1 | -0.4 | -0.6 |

Sums:
- $\sum e x_1 = 0.4$
- $\sum e x_2 = -3.6$
- $\sum e = -3.6$

Update:

$$(w_1,w_2,b)=(0.4,0.4,0.4)+0.5(0.4,-3.6,-3.6)=(0.6,-1.4,-1.4)$$

**Epoch 2 batch sums using (0.6,-1.4,-1.4):**
- $\sum e x_1 = -0.4$
- $\sum e x_2 = 3.6$
- $\sum e = 3.6$

Update:

$$(w_1,w_2,b)=(0.6,-1.4,-1.4)+0.5(-0.4,3.6,3.6)=(0.4,0.4,0.4)$$

So after two batch-GD epochs, the weights return to the initial values.

**Knowledge Map Links 知识网络定位**
- [[Adaline]] — Adaline 算法
- [[Perceptron vs Adaline]] — Adaline vs Perceptron
- [[Stochastic Gradient Descent]] — gradient descent update

**Lecture Coverage 课程覆盖:** Covered

**Exam Trap 易错点:** Adaline Batch GD 不是每个样本后立即更新。每个样本后更新会得到 SGD-style result，和本题要求的 batch update 不同。Adaline 输出连续值（linear），不要用 sign/step function 来算 training error。

**Confidence:** High

---

### Q4.2 [2 marks] — Perceptron Feasibility

**Original Question 原题**
Can you repeat 4.1 for the Perceptron by making minor changes to the training samples?

**Final Answer 答案: Yes. The data is linearly separable. After two perceptron epochs: (w₁,w₂,b)=(0.4,-0.6,-0.6).**

**Detailed Solution 详细解析**
The labels are:
- (1,1) → -1, (1,-1) → 1, (-1,1) → -1, (-1,-1) → -1

This is **not XOR**. The single positive point (1,-1) is in one corner and can be separated from the three negative points by a straight line, so the data is linearly separable.

Using the common lecture perceptron mistake update:

$$w \leftarrow w + \eta yx,\quad b \leftarrow b+\eta y$$

only when the current prediction is wrong. Initial (w₁,w₂,b)=(0.4,0.4,0.4), η=0.5.

**Epoch 1**
- (1,1), y=-1: z=1.2, predicts +1, update by 0.5·(-1)·(1,1,1) → (-0.1,-0.1,-0.1)
- (1,-1), y=1: z=-0.1, predicts -1, update → (0.4,-0.6,0.4)
- (-1,1), y=-1: z=-0.6, correct, no update
- (-1,-1), y=-1: z=0.6, predicts +1, update → (0.9,-0.1,-0.1)

**Epoch 2**
- (1,1), y=-1: z=0.7, predicts +1, update → (0.4,-0.6,-0.6)
- Remaining three samples are correctly classified, so no more updates.

Final result after two epochs: **(w₁,w₂,b)=(0.4,-0.6,-0.6)**.

**Knowledge Map Links 知识网络定位**
- [[Perceptron]] — perceptron 收敛定理
- [[Linearly Separable]] — 线性可分
- [[Perceptron vs Adaline]] — perceptron vs adaline 对比
- [[Perceptron Weight Update]] — perceptron update rule

**Lecture Coverage 课程覆盖:** Covered

**Exam Trap 易错点:** 三个 negative、一个 positive 不等于 XOR。这里 positive 点在一个 corner，线性可分。

**Confidence:** High

---

## Q5: sklearn + KNN + SVM/LogReg [14 marks] — Pages 9–11

### Code Analysis (Q5.1–5.5) [5 marks]

**Code:**
```python
1  from sklearn import datasets
2  iris = datasets.load_iris()
3  X = iris.data[:, [1, 3]]
4  y = iris.target
5  import numpy as np
6  print('Class labels:', np.unique(y))
7  from sklearn.model_selection import train_test_split
8  X_train, X_test, y_train, y_test = train_test_split(
9      X, y, test_size=0.2, random_state=1, stratify=y)
10 print(X_train.shape)
11 print(X_test.shape)
12 print('Labels counts in y:', np.bincount(y))
13 print('Labels counts in y_train:', np.bincount(y_train))
14 print('Labels counts in y_test:', np.bincount(y_test))
```

**Iris dataset:** 150 samples, 3 classes (50 each, labels 0,1,2), 4 features.

---

**Q5.1 [1] — Explain Line 3**

**Final Answer 答案: `X = iris.data[:, [1, 3]]` selects columns 1 (sepal width) and 3 (petal width) from the Iris feature matrix, reducing dimensionality from 4 to 2 for simplified classification or visualization.**

**Confidence:** High

---

**Q5.2 [1] — Output of Line 6**

**Final Answer 答案: `Class labels: [0 1 2]`**

np.unique(y) 返回 Iris 中所有 unique class labels。

**Confidence:** High

---

**Q5.3 [1] — Explain Line 8–9 Arguments**

**Final Answer 答案:**
- **random_state=1**: Fixes random seed for reproducible train/test split
- **stratify=y**: Preserves class proportions (1:1:1) in both train and test sets

**Detailed Solution 详细解析**
`test_size=0.2` 表示 80% train (120), 20% test (30)。`stratify=y` 确保每个 class 按相同比例分配到 train/test 中——Iris 有 3 个 class 各 50 个，stratify 后 train 有 40 个/class，test 有 10 个/class。

**Knowledge Map Links 知识网络定位**
- [[Stratification]] — stratified sampling
- [[sklearn Workflow]] — sklearn 工作流
- [[sklearn Pipeline Code]] — sklearn pipeline code

**Lecture Coverage 课程覆盖:** Covered

**Confidence:** High

---

**Q5.4 [1] — Output of Lines 10–14**

**Final Answer 答案:**
```
(120, 2)
(30, 2)
Labels counts in y: [50 50 50]
Labels counts in y_train: [40 40 40]
Labels counts in y_test: [10 10 10]
```

train_test_split with test_size=0.2 + stratify=y 产生 120 train, 30 test，保持每个 class 在 train (40 each) 和 test (10 each) 中比例一致。

**Confidence:** High

---

**Q5.5 [1] — First 100 Samples Only**

**Final Answer 答案: 修改 single line（line 2）使 dataset 本身只保留前 100 个样本：**
```python
iris = datasets.load_iris(); iris.data, iris.target = iris.data[:100], iris.target[:100]
```
New output:
```
(80, 2)
(20, 2)
Labels counts in y: [50 50]
Labels counts in y_train: [40 40]
Labels counts in y_test: [10 10]
```

只改一行后，后续 line 3 的 `X = iris.data[:, [1, 3]]` 和 line 4 的 `y = iris.target` 会自然使用 sliced dataset。前 100 个样本 = class 0 (setosa, 50个) + class 1 (versicolor, 50个)，成为 binary classification。test_size=0.2 → 80 train, 20 test, stratify保持各 class 比例。

**Exam Trap 易错点:** 题目要求 changing only a single line。只改 line 3 (X slicing) 不改 line 4 (y slicing) 会导致 X 和 y 不匹配；所以要用一行同时影响 `iris.data` 和 `iris.target`。

**Confidence:** High

---

### Q5.6 KNN Classification [10 marks] — Page 11

**Original Question 原题**
14 samples, 7 positive (+), 7 negative (-).

**Training set:**
Positive: (0.5,0.1), (0.6,0.2), (0.7,0.3), (0.8,0.4), (0.9,0.5), (0.2,0.7), (0.3,0.8)
Negative: (0.1,0.5), (0.2,0.6), (0.7,0.2), (0.4,0.8), (0.5,0.9), (0.8,0.3)

**Validation:** (0.3, 0.7) — last negative, excluded from training.

Euclidean distance.

**Q5.6.1 [2] — Plot and K=1 Decision Boundary**

**Plot points:**
- Positive (+): (0.5,0.1), (0.6,0.2), (0.7,0.3), (0.8,0.4), (0.9,0.5), (0.2,0.7), (0.3,0.8)
- Negative (-): (0.1,0.5), (0.2,0.6), (0.7,0.2), (0.4,0.8), (0.5,0.9), (0.8,0.3)
- Validation (⭕): (0.3, 0.7)

**K=1 decision boundary:** Voronoi diagram — 每个 training point 控制自己的 Voronoi cell。Decision boundary 是相邻不同类点之间的 perpendicular bisectors。

**Confidence:** High

---

**Q5.6.2.1 [1] — K=2 Classification**

**Euclidean distances from (0.3, 0.7) to all training points:**

| Point | Class | Δx | Δy | Δx² | Δy² | Sum | √ |
|-------|-------|-----|-----|------|------|-----|------|
| (0.2,0.7) | + | -0.1 | 0 | 0.01 | 0 | 0.01 | 0.100 |
| (0.3,0.8) | + | 0 | 0.1 | 0 | 0.01 | 0.01 | 0.100 |
| (0.2,0.6) | - | -0.1 | -0.1 | 0.01 | 0.01 | 0.02 | 0.141 |
| (0.4,0.8) | - | 0.1 | 0.1 | 0.01 | 0.01 | 0.02 | 0.141 |
| (0.1,0.5) | - | -0.2 | -0.2 | 0.04 | 0.04 | 0.08 | 0.283 |
| (0.5,0.9) | - | 0.2 | 0.2 | 0.04 | 0.04 | 0.08 | 0.283 |
| (0.7,0.3) | + | 0.4 | -0.4 | 0.16 | 0.16 | 0.32 | 0.566 |
| (0.6,0.2) | + | 0.3 | -0.5 | 0.09 | 0.25 | 0.34 | 0.583 |
| (0.8,0.4) | + | 0.5 | -0.3 | 0.25 | 0.09 | 0.34 | 0.583 |
| (0.5,0.1) | + | 0.2 | -0.6 | 0.04 | 0.36 | 0.40 | 0.632 |
| (0.9,0.5) | + | 0.6 | -0.2 | 0.36 | 0.04 | 0.40 | 0.632 |
| (0.7,0.2) | - | 0.4 | -0.5 | 0.16 | 0.25 | 0.41 | 0.640 |
| (0.8,0.3) | - | 0.5 | -0.4 | 0.25 | 0.16 | 0.41 | 0.640 |

Top 2 nearest: (0.2,0.7)[+] and (0.3,0.8)[+] → 2 positive, 0 negative.

**Final Answer 答案: Positive** (K=2 majority)

---

**Q5.6.2.2 [1] — K=6 Classification**

Top 6: (0.2,0.7)[+], (0.3,0.8)[+], (0.2,0.6)[-], (0.4,0.8)[-], (0.1,0.5)[-], (0.5,0.9)[-]
→ 2 positive, 4 negative.

**Final Answer 答案: Negative** (K=6 majority)

---

**Q5.6.2.3 [1] — K=13 Classification**

All 13 training points: 7 positive, 6 negative.

**Final Answer 答案: Positive** (K=13 majority)

---

**Q5.6.3.1 [1] — K Too Small**

**Final Answer 答案: Overfitting（过拟合）— high variance。** 模型对 training data 中的 noise 和 outliers 过于敏感，decision boundary 过于复杂，泛化能力差。

---

**Q5.6.3.2 [1] — K Too Large**

**Final Answer 答案: Underfitting（欠拟合）— high bias。** 模型过于平滑，decision boundary 失去细节。K=N 时总是预测 majority class。

**Knowledge Map Links 知识网络定位**
- [[KNN]] — KNN algorithm
- [[KNN Concepts]] — KNN 题型
- [[Overfitting vs Underfitting]] — overfitting/underfitting
- [[Bias-Variance Tradeoff]] — bias-variance tradeoff

**Lecture Coverage 课程覆盖:** Covered

**Confidence:** High

---

### Q5.7 [2 marks] — ½||w||² in SVM vs Logistic Regression

**Original Question 原题**
Purpose of the term ½||w||² in SVM and Logistic Regression.

**Final Answer 答案:**
- **SVM**: ½||w||² 来自 **max-margin objective**（最大间隔目标）。Minimizing ||w||² 等价于 maximizing margin = 2/||w||，是 SVM 的核心目标——structural risk minimization（结构风险最小化）。
- **Logistic Regression**: ½||w||² 是 **L2 regularization term**（L2 正则项）。它 penalizes large weights 以防止 overfitting，添加到 log-loss 后面作为 penalty term，控制模型复杂度。

**Detailed Solution 详细解析**
虽然公式形式相同（½||w||²），但两者的 context/目的不同：
- SVM: 这个 term 来自 SVM 的 primal formulation，是核心优化目标的一部分。Soft margin SVM 加了 slack penalty C·Σξ。
- Logistic Regression: 这个 term 是添加到 cross-entropy loss 后面的 optional regularization。目的纯粹是防止 overfitting，不是 core objective。

**Knowledge Map Links 知识网络定位**
- [[SVM]] — SVM formulation
- [[SVM Margin and C]] — SVM margin 和 C
- [[Regularization]] — L2 regularization
- [[Logistic Regression]] — Logistic Regression
- [[C Parameter]] — SVM C parameter

**Lecture Coverage 课程覆盖:** Covered

**Confidence:** High

---

## Q6: Classification / IR Metrics [4 marks] — Page 12

### Q6.1 [2 marks] — Cancer Screening

**Original Question 原题**
Medical screening (True = cancer). Which situations desirable? Select ALL correct.
a) FP >> FN
b) FN >> FP
c) FN = FP × TP
d) TN >> FP
e) FN × TP >> FP × TN

**Final Answer 答案: a, d**

**Detailed Solution 详细解析**
在癌症筛查中：
- **FN（假阴性）= 漏诊**：患者有癌症但被判定为健康 → **极其危险**，可能导致延误治疗
- **FP（假阳性）= 误报**：健康人被判定为可能患癌 → 只是多做一些后续检查，可以接受

因此我们要求：
- FN 尽可能低（宁愿多误报也不能漏诊）→ **FP >> FN** ✓ (a)
- TN 尽可能高（大多数健康人被正确识别）→ **TN >> FP** ✓ (d)

(b) FN >> FP → 大量漏诊，临床危险 ✗
(c) 不构成有意义的性能指标 ✗
(e) 不构成有意义的性能指标 ✗

**Knowledge Map Links 知识网络定位**
- [[Classification Error]] — 分类错误类型（部分覆盖）

**Lecture Coverage 课程覆盖:** Partially covered

**Exam Trap 易错点:** 不同应用场景对 FN/FP 的容忍度不同。癌症筛查 → 宁可 FP 不可 FN。垃圾邮件过滤 → 宁可 FN 不可 FP。

**Confidence:** High

---

### Q6.2 [2 marks] — Precision and Recall

**Original Question 原题**
60 ML docs in 200 total. Search retrieves 10 docs, 5 are ML-related. Precision and recall?

**Final Answer 答案: Precision = 0.5 (50%), Recall ≈ 0.083 (8.3%)**

**Detailed Solution 详细解析**
- **Precision（精确率）**= 检索出的相关文档 / 所有检索出的文档 = 5 / 10 = **0.5**
- **Recall（召回率）**= 检索出的相关文档 / 所有相关文档 = 5 / 60 ≈ **0.0833**

Precision 衡量检索结果的质量（retrieved documents 中有多少是相关的），Recall 衡量检索的覆盖度（relevant documents 中有多少被检索到）。

**Knowledge Map Links 知识网络定位**
- [[Classification Error]] — 分类错误（部分覆盖，缺 precision/recall）

**Lecture Coverage 课程覆盖:** Partially covered

**Confidence:** High

---

## Q7: Ensemble Methods [5 marks] — Page 13

### Q7.1 [2 marks] — Soft vs Hard Voting

**Original Question 原题**
| Model | P(Class=1) | P(Class=0) |
| M1 | 0.48 | 0.52 |
| M2 | 0.98 | 0.02 |
| M3 | 0.48 | 0.52 |

**Final Answer 答案: Hard voting → Class 0, Soft voting → Class 1**

**Hard Voting（硬投票）**: 每个 model 投给最高概率的 class（threshold 0.5）。
- M1: 0.52 > 0.48 → 投 Class 0
- M2: 0.98 > 0.02 → 投 Class 1
- M3: 0.52 > 0.48 → 投 Class 0
- Majority: Class 0 (2票) vs Class 1 (1票) → **Class 0**

**Soft Voting（软投票）**: 取各类概率的平均值。
- avg P(Class=1) = (0.48 + 0.98 + 0.48) / 3 = 1.94 / 3 = 0.647
- avg P(Class=0) = (0.52 + 0.02 + 0.52) / 3 = 1.06 / 3 = 0.353
- 0.647 > 0.353 → **Class 1**

**Notice the divergence**: M2 对 Class 1 非常 confident (0.98)，在 soft voting 中拉高平均值，导致结果翻转。

**Knowledge Map Links 知识网络定位**
- [MISSING: Ensemble Voting]

**Lecture Coverage 课程覆盖:** Out-of-scope / Past-paper-only

**Confidence:** High

---

### Q7.2 [1 mark] — AdaBoost Underfitting

**Original Question 原题**
If AdaBoost underfits, which hyperparameter to change and how?

**Final Answer 答案: Increase n_estimators（增加弱学习器数量）或 increase learning_rate。**

- **n_estimators**: 更多 weak learners → lower bias，模型能力更强
- **learning_rate**: 更大的学习率让每个 weak learner 贡献更多 → faster reduction of bias
- 也可以用 **deeper base estimators**（如果弱学习器是 decision tree，增加 max_depth）

**Knowledge Map Links 知识网络定位**
- [MISSING: AdaBoost]

**Lecture Coverage 课程覆盖:** Out-of-scope / Past-paper-only

**Confidence:** High

---

### Q7.3 [1 mark] — AdaBoost with Decision Trees

**Original Question 原题**
True statements about AdaBoost with decision trees (binary classification):
a) Usually lower bias than a single decision tree
b) Can train multiple decision trees in parallel
c) Popular because usually works well before hyperparameter tuning

**Final Answer 答案: a, c**

**(a) TRUE**: Ensemble methods combine weak learners to reduce bias。多个 shallow DT 组合起来 bias 低于单个 deep DT。

**(b) FALSE**: AdaBoost 是 **sequential** 的——每个新 tree 基于前一个 tree 的错误来训练（reweight samples）。不能并行训练（与 Random Forest / Bagging 不同）。

**(c) TRUE**: AdaBoost 以 "works well out of the box" 著称，default 参数通常表现不错。

**Knowledge Map Links 知识网络定位**
- [MISSING: AdaBoost], [[Decision Tree]], [[Bias-Variance Tradeoff]]

**Lecture Coverage 课程覆盖:** Out-of-scope / Past-paper-only

**Confidence:** High

---

### Q7.4 [1 mark] — AdaBoost Properties

**Original Question 原题**
True statements about AdaBoost (binary classification):
a) Can be applied to neural networks
b) Uses majority vote of learners to predict
c) Metalearner provides classification + posterior probability estimate

**Final Answer 答案: likely a only**

**(a) TRUE**: AdaBoost 是 meta-algorithm，可以使用任何 weak learner，包括 shallow neural networks。

**(b) FALSE**: AdaBoost 使用 **weighted voting**（每个 learner 的权重由其 accuracy 决定，系数 α），不是简单 majority vote。Simple majority voting 是 Bagging 的特点。

**(c) FALSE unless explicitly described/calibrated**: AdaBoost combines learners by weighted voting / weighted scores. It is not a separate calibrated posterior-probability metalearner by default, so do not claim posterior probability estimates unless the model or lecture explicitly defines that calibration.

**Knowledge Map Links 知识网络定位**
- [MISSING: AdaBoost]

**Lecture Coverage 课程覆盖:** Out-of-scope / Past-paper-only

**Confidence:** High

---

## Answer Summary Table

| Question | Answer | Marks | Confidence |
|----------|--------|:---:|:---:|
| Q1.1.1 | $O(\binom{m+n-2}{m-1})$; simple bound $O(2^{m+n})$ | 1 | High |
| Q1.1.2 | O(m+n) | 1 | Medium |
| Q1.1.3 | O(4^{m+n}) | 1 | Medium |
| Q1.1.4 | Unbounded / may not terminate | 1 | High |
| Q1.2 | b, c, f | 2 | High |
| Q1.3.1.1-3 | BFS: S,A,B,C,G1; DFS: S,A,C,G1; A*: S,A,B,C,G2 | 3 | High |
| Q1.3.2.1 | Admissible + Consistent | 1 | High |
| Q1.3.2.2 | Admissible + Consistent | 1 | High |
| Q1.4 | Actual 15-leaf tree; pruning depends on MAX/MIN shape convention | 1 | Medium |
| Q2.1.1-2.2.2 | iter 5; γ≈0.9826; r=-50/3; r=50 | 8 | High |
| Q3.1 | Q(A,CCW)=0, Q(B,CW)=-0.125 | 2 | High |
| Q3.2 | Exploration-exploitation tradeoff | 1 | High |
| Q4.1 | Batch GD: w₁=0.4, w₂=0.4, b=0.4 | 2 | High |
| Q4.2 | Yes — linearly separable; final (0.4,-0.6,-0.6) | 2 | High |
| Q5.1-5.5 | (see solution) | 5 | High |
| Q5.6.2.1 | Positive (K=2) | 1 | High |
| Q5.6.2.2 | Negative (K=6) | 1 | High |
| Q5.6.2.3 | Positive (K=13) | 1 | High |
| Q5.6.3.1 | Overfitting / high variance | 1 | High |
| Q5.6.3.2 | Underfitting / high bias | 1 | High |
| Q5.7 | SVM: max-margin; LR: L2 regularization | 2 | High |
| Q6.1 | a, d | 2 | High |
| Q6.2 | Precision=0.5, Recall=0.083 | 2 | High |
| Q7.1 | Hard: Class 0, Soft: Class 1 | 2 | High |
| Q7.2 | Increase n_estimators | 1 | High |
| Q7.3 | a, c | 1 | High |
| Q7.4 | likely a only | 1 | Medium |

**Total marks: 50. Low-confidence visual issue resolved for Q1.3 and Q2 after PDF rendering. Q1.4 remains Medium confidence because the tree is readable but the MAX/MIN shape convention is not explicitly labelled in the paper.**
