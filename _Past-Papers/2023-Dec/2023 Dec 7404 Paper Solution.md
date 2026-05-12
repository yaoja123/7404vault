---
tags:
  - comp7404
  - past-paper
  - solution
---

# 2023 Dec 7404 Paper Solution

## Paper Metadata 试卷信息

| 字段 | 内容 |
|------|------|
| Course | COMP7404 Computational Intelligence and Machine Learning (Subclass B) |
| Date | 2023-12-18, 6:30 pm - 8:30 pm |
| Duration | 2 hours |
| Total marks | 100 |
| Format | Closed book |
| Marking | Q1: +2/−2; Long-form: partial credit |

---

## Question 1: True/False [40 pts, 每题 2 分]

答对 +2，答错 −2。无需解释。

### Q1.1 — A* optimally efficient

**Original Question 原题**：A* Search is optimally efficient, meaning no other algorithm can find the optimal solution with fewer expansions. (p.2)

**Final Answer 答案**：**T**

**Detailed Solution 详细解析**：
A*（[[A-Star Search]]）在使用 **consistent heuristic** 时是 optimally efficient——在给定 heuristic 下，没有任何 optimal algorithm 能 expand 更少的 nodes。这是 A* 的核心理论性质之一。

**Exam Trap 易错点**："optimally efficient" 以 consistent heuristic 为前提

**Confidence**：High

---

### Q1.2 — Heuristic must always be admissible AND consistent

**Original Question 原题**：The heuristic function used in A* Search must always be admissible and consistent. (p.2)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
TSA-A* 只需要 **admissible** 就能 optimal。GSA-A* 需要 **consistent**（或通过 reopen nodes 处理 inconsistent）。不是"always"必须两者兼具。而且 Greedy Best-First Search 也可以用非 admissible heuristic（只是不 optimal）。

**Exam Trap 易错点**：Admissibility 足以保证 TSA-A* 的 optimality

**Confidence**：High

---

### Q1.3 — A* time complexity is polynomial

**Original Question 原题**：The time complexity of A* Search is polynomial in the size of the graph. (p.2)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
A* 的时间复杂度在最坏情况下是 **exponential**（$O(b^d)$），与 BFS 相同。只有在 heuristic 完美（$h(n) = h^*(n)$ for all n）时才是 linear/polynomial。一般情况是 exponential。

**Exam Trap 易错点**：A* 在实践中常比 BFS 快，但 worst-case 仍是 exponential

**Confidence**：High

---

### Q1.4 — BFS uses more memory than DFS

**Original Question 原题**：BFS uses more memory than DFS because it needs to store all child nodes at the current level. (p.2)

**Final Answer 答案**：**T**

**Detailed Solution 详细解析**：
BFS（[[BFS]]）必须存储整个 frontier（一整层），空间复杂度 $O(b^d)$。DFS（[[DFS]]）只存储当前路径，$O(bm)$。BFS 的内存消耗远大于 DFS。

**Exam Trap 易错点**：BFS memory explosion 是其主要弱点

**Confidence**：High

---

### Q1.5 — A* as special case of Greedy Best-First Search

**Original Question 原题**：A* search can be considered as a special case of Greedy Best-First-Search. (p.2)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
A* 使用 $f(n) = g(n) + h(n)$——结合了 backward cost 和 forward cost。Greedy Best-First（[[Greedy Best-First Search]]）只用 $h(n)$。更准确的说法是 Greedy 是 A* 在 $g(n)=0$ 时的特例，或者 A* 是 Greedy + UCS 的组合。

**Exam Trap 易错点**：A* = UCS + Greedy，不是 Greedy 的特例

**Confidence**：High

---

### Q1.6 — DFS infinite loop without visited marks (acyclic graph)

**Original Question 原题**：In a graph without cycles, DFS can get stuck in an infinite loop if it doesn't mark nodes as visited. (p.2)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
在 **acyclic graph**（无环图）中，DFS 不可能 infinite loop——因为没有 cycle。DFS 不需要 visited marking 也自然会终止（所有路径有限长）。但在有 cycles 的图中确实可能 infinite loop。

**Exam Trap 易错点**：Graph "without cycles" 是关键限定——无环图不会有循环

**Confidence**：High

---

### Q1.7 — DFS maintains a queue

**Original Question 原题**：DFS maintains a queue data structure for storing nodes to be visited. (p.2)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
DFS（[[DFS]]）使用 **stack**（LIFO），不是 queue（FIFO）。BFS 才用 queue。这是一个基础但极易混淆的知识点。

**Exam Trap 易错点**：BFS=queue, DFS=stack——不要记反

**Confidence**：High

---

### Q1.8 — Degree heuristic definition

**Original Question 原题**：In CSPs, the degree heuristic selects the variable with the most constraints on remaining variables. (p.2)

**Final Answer 答案**：**T**

**Detailed Solution 详细解析**：
Degree Heuristic（[[MRV Degree Heuristic LCV]]）选择与其他**未赋值**变量之间约束最多的变量。当 MRV 出现平局时使用。如描述所示，选 constraint 最多的。

**Exam Trap 易错点**：Degree Heuristic 是 variable ordering（不是 value ordering），用于 MRV tiebreaker

**Confidence**：High

---

### Q1.9 — MRV selects with most legal values

**Original Question 原题**：MRV heuristic selects the variable with the most "legal" values left in its domain. (p.2)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
MRV = Minimum Remaining Values。选合法值 **最少**（minimum）的变量，不是 most。最常见陷阱。

**Exam Trap 易错点**：Minimum = 最少，不是最多——名字已经告诉你答案了

**Confidence**：High

---

### Q1.10 — Alpha-Beta can change Minimax result

**Original Question 原题**：Alpha-Beta pruning can change the result obtained by the Minimax algorithm. (p.3)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
Alpha-Beta（[[Alpha-Beta Pruning]]）从不改变 root 的 minimax value——只剪掉不影响最终结果的分支。Root value 与 full Minimax 严格一致。

**Exam Trap 易错点**：中间节点值可能不准，但 root value 不变

**Confidence**：High

---

### Q1.11 — Adversarial search = game tree

**Original Question 原题**：In adversarial search, the search space is typically represented as a game tree. (p.3)

**Final Answer 答案**：**T**

**Detailed Solution 详细解析**：
Adversarial search（[[Adversarial Search]]）用 game tree 表示：nodes = game states，alternating levels = 不同玩家（MAX/MIN），edges = moves。

**Confidence**：High

---

### Q1.12 — Expectimax for chance/randomness

**Original Question 原题**：The Expectimax algorithm can be used in games that involve elements of chance or randomness. (p.3)

**Final Answer 答案**：**T**

**Detailed Solution 详细解析**：
Expectimax（[[Expectimax]]）正是为含有随机性（dice、cards、random events）的游戏设计的——用 CHANCE nodes 替代或加入 MIN nodes，计算 expected value 而非 min。

**Confidence**：High

---

### Q1.13 — MDP transition probabilities depend on all previous states

**Original Question 原题**：In an MDP, the transition probabilities are dependent on all previous states. (p.3)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
MDP 具有 **Markov property**：$P(s_{t+1} \mid s_t, a_t)$ 只依赖当前 state 和 action，**不**依赖历史。这是 MDP 定义的 fundamental assumption。

**Exam Trap 易错点**：Markov property = "未来只依赖现在，不依赖过去"

**Confidence**：High

---

### Q1.14 — Bellman equation computes optimal value function

**Original Question 原题**：The Bellman equation is used to compute the optimal value function in an MDP. (p.3)

**Final Answer 答案**：**T**

**Detailed Solution 详细解析**：
Bellman optimality equation（[[Bellman Equation]]）递归定义了 $V^*(s)$：$V^*(s) = \max_a \sum_{s'} T(s,a,s')[R + \gamma V^*(s')]$。这是 Value Iteration 和 Policy Iteration 的理论基础。

**Confidence**：High

---

### Q1.15 — Value iteration requires multiple passes

**Original Question 原题**：The value iteration algorithm requires multiple passes over the state space until convergence. (p.3)

**Final Answer 答案**：**T**

**Detailed Solution 详细解析**：
Value Iteration（[[Value Iteration]]）是对所有 states 反复应用 Bellman update，$V_{k+1}(s) = \max_a \sum_{s'} T(s,a,s')[R + \gamma V_k(s')]$，直到 $V$ 收敛。每次 iteration 遍历整个 state space。

**Confidence**：High

---

### Q1.16 — Q-value definition

**Original Question 原题**：The Q-value of a state-action pair represents the expected return from starting in a given state, taking a specific action, and then following a particular policy. (p.2-3)

**Final Answer 答案**：**T**

**Detailed Solution 详细解析**：
这是 $Q^\pi(s,a)$ 的定义——在 state $s$ 执行 action $a$，然后遵循 policy $\pi$ 的 expected return。$Q^*(s,a)$ 则是遵循 optimal policy 的 expected return。

**Exam Trap 易错点**：注意区分 $Q^\pi$（特定 policy）和 $Q^*$（optimal policy）

**Confidence**：High

---

### Q1.17 — RL is supervised learning

**Original Question 原题**：Reinforcement Learning is a type of supervised learning. (p.3)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
RL（[[Reinforcement Learning]]）是不同于 supervised learning 的第三种范式。SL 需要 labeled data（给定正确输出），RL 通过 reward signal 学习，没有"正确答案"——必须通过 trial-and-error 探索。

**Exam Trap 易错点**：SL = labeled data；RL = reward signal from interaction——本质不同

**Confidence**：High

---

### Q1.18 — Off-policy can learn from different policy

**Original Question 原题**：In RL, off-policy methods can learn from experiences collected using a different policy. (p.3)

**Final Answer 答案**：**T**

**Detailed Solution 详细解析**：
Off-policy learning 的 defining feature 正是 behavior policy 和 target policy 可以不同。Q-Learning（[[Q-Learning]]）是经典例子：behavior = ε-greedy, target = greedy。

**Confidence**：High

---

### Q1.19 — Training performance = good indicator for unseen data

**Original Question 原题**：A model's performance on the training set is a good indicator of its performance on unseen data. (p.3)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
Training performance 不是 generalization 的好指标——高 training accuracy 可能意味着 **overfitting**（[[Overfitting vs Underfitting]]）。必须用 **test set** 或 **cross-validation** 来评估 generalization。

**Exam Trap 易错点**：Training error 低 + test error 高 = overfitting——这是 ML 101

**Confidence**：High

---

### Q1.20 — Confusion matrix for F1 Score

**Original Question 原题**：A confusion matrix can be used to calculate the F1 Score. (p.3)

**Final Answer 答案**：**T**

**Detailed Solution 详细解析**：
Confusion matrix 给出 TP, FP, FN, TN。由此可以计算 Precision = TP/(TP+FP), Recall = TP/(TP+FN), F1 = 2·P·R/(P+R)。F1 Score 直接来自 confusion matrix 的值。

**Confidence**：High

---

## Question 2: Search Problem [10 pts] — Graph with Heuristic

**Original Question 原题**：给定一个 graph（image on p.4），S 是 start state，G/H/I 是 goal states。Q2.1: 判断 heuristic 是否 (a) admissible, (b) consistent。Q2.2: BFS-GSA, DFS-GSA, UCS-TSA, A*-GSA 的 explored order 和 solution path（children alphabetical order）。(p.4-5)

**Graph assumptions 图信息假设**：
- Start state：S
- Goal states：G, H, I
- Edges treated as undirected because no arrows are shown
- Children pushed to frontier alphabetically

**Final Answer 答案**：
- Q2.1：Heuristic is **admissible: Yes**；**consistent: Yes**。
- Q2.2：
  - BFS-GSA explored order：S, A, B, C, D, I；solution path：S-I
  - DFS-GSA explored order：S, I；solution path：S-I
  - UCS-TSA explored order：S, A, B, D, C, B, A, I；solution path：S-I
  - A*-GSA explored order：S, A, B, D, I；solution path：S-I

### Detailed Solution 详细解析

**Q2.1 Heuristic check**：
- Admissible（可采纳）检查 $h(n) \le h^*(n)$。每个 node 的 heuristic 都不超过到最近 goal 的真实最短距离，所以 admissible。
- Consistent（一致）检查每条 edge 是否满足 $h(n) \le c(n,n') + h(n')$。图中所有相邻节点都满足 triangle inequality，所以 consistent。

**Q2.2 Search traces**：

| Algorithm | Explored order | Solution path | Explanation |
|-----------|----------------|---------------|-------------|
| BFS-GSA | S, A, B, C, D, I | S-I | BFS-GSA uses FIFO frontier and explored set，按 depth 展开；alphabetical children 先入队 A, B, C, D, I。 |
| DFS-GSA | S, I | S-I | DFS-GSA uses LIFO frontier；children pushed alphabetically 时，I 最后 push、最先 pop，因此直接到 goal I。 |
| UCS-TSA | S, A, B, D, C, B, A, I | S-I | UCS-TSA uses cumulative path cost $g(n)$；tree search 没有 explored set，所以可能 revisit states。 |
| A*-GSA | S, A, B, D, I | S-I | A*-GSA uses $f(n)=g(n)+h(n)$；heuristic admissible and consistent，因此 graph search 不需要 reopen。 |

### Knowledge Map Links 知识定位

- [[BFS]]、[[DFS]]、[[UCS]]、[[A-Star Search]]
- [[Heuristic]] — admissibility / consistency
- [[Graph Search Algorithm]] vs [[Tree Search Algorithm]]
- [[Search Trace BFS DFS UCS Greedy A-Star]]

### Exam Trap 易错点

- UCS-TSA（不是 GSA）意味着可能重复 expand 同一 state。
- Alphabetical push order + LIFO 会让 DFS 先 pop 字母序最后的 child。
- 多 goal search 中，算法一旦 pop/expand 到第一个 goal 就停止。

**Confidence**：High（graph visually audited from original PDF）

---

## Question 3: DFS Code [8 pts]

### Q3.1 (4 pts) — Algorithm identification

**Original Question 原题**：Name the algorithm this code implements. (p.6)

```python
class Graph:
    def __init__(self):
        self.graph = {}
    def add_edge(self, u, v):
        if u not in self.graph: self.graph[u] = []
        self.graph[u].append(v)
    def r(self, start_node):
        v = set()
        self._r(start_node, v)
    def _r(self, node, v):
        if node not in v:
            print(node, end=' ')
            v.add(node)
            if node in self.graph:
                for n in self.graph[node]:
                    self._r(n, v)
```

**Final Answer 答案**：**DFS（Depth-First Search）— recursive implementation**

**Detailed Solution 详细解析**：
- `_r()` 是 recursive function——对每个 node，先 visit（print + add to visited set），然后递归 visit 所有 neighbors
- `v` = visited set（记录已访问节点，防止重复）
- 这是 recursive DFS 的标准实现。使用 recursion call stack 作为隐式 LIFO。
- 不需要显式 stack——recursion 本身提供了 stack。

### Q3.2 (4 pts) — Graph trace

**Original Question 原题**：Given edges (0→1, 0→2, 1→2, 2→0, 2→4, 2→3, 2→1, 3→3, 4→3), start=2, draw graph and write output. What does output represent? (p.6)

**Final Answer 答案**：

**Graph**：
```
    0 ──→ 1 ──→ 2
    ↑      │     │
    └──────┘     │
         ↑        ↓
         4 ──→ 3 ←── 2
              ↻ (3→3 self-loop)
```
Edges: 0→1, 0→2, 1→2, 2→0, 2→1, 2→3, 2→4, 3→3, 4→3

按 add_edge 顺序：
- graph[2] = [0, 4, 3, 1]（按添加顺序）
- DFS(2): visit 2 → recurse 0 → visit 0 → recurse 1 → visit 1 → recurse 2 (已访问,skip) → back to 0 → recurse 2 (已访问) → back to 2 → recurse 4 → visit 4 → recurse 3 → visit 3 → recurse 3 (已访问) → done → back → recurse 3 (已访问) → recurse 1 (已访问)

**Output**：**`2 0 1 4 3`**

Trace：Start 2 → visit 2 → recurse 0 → visit 0 → recurse 1 → visit 1 → recurse 2 已访问，skip → back to 0 → recurse 2 已访问，skip → back to 2 → recurse 4 → visit 4 → recurse 3 → visit 3 → self-loop 3 已访问，skip → remaining 3 and 1 also already visited/handled.

**输出含义**：The output represents the **DFS traversal order** of the graph starting from node 2. 这是一个graph 的 DFS 遍历结果，showing the order in which nodes are first discovered/visited.

### Knowledge Map Links 知识定位

- [[DFS]] — DFS 的递归实现
- [[Graph Search Algorithm]] — visited set 的用法

### Exam Trap 易错点

- 递归 DFS 用 call stack 而非显式 stack
- `v` set 防止重复访问——这是 GSA 版本
- Python dict 的 insertion order 影响 neighbor 的访问顺序

**Confidence**：High

---

## Question 4: Q-learning Calculation [8 pts]

### Q4.1 (2 pts) — Episode 1

**Original Question 原题**：MDP with S={S0,S1,S2} (S2 terminal), A={A0,A1}, γ=0.9, all Q=0 initially。Episode 1: S0—A0→S1(+5)—A0→S2(+10)。Calculate updated Q-values。(p.7)

**Final Answer 答案**：

Q-learning update: $Q(s,a) \leftarrow Q(s,a) + \alpha[r + \gamma \max_{a'} Q(s',a') - Q(s,a)]$

Note: The original paper does not explicitly specify the learning rate α. In this solution, we assume α = 0.5 as requested. Under this assumption, the following numeric Q-values are obtained.

Given:
- $\gamma = 0.9$
- $\alpha = 0.5$（assumed for this solution）
- initial Q-values are 0
- terminal Q-values remain 0

**Step 1**: (S0, A0) → S1, r=+5
TD target = $5 + 0.9 \times \max(0, 0) = 5 + 0 = 5$
$Q(S0,A0) = 0 + 0.5 \times (5 - 0) = \mathbf{2.5}$

**Step 2**: (S1, A0) → S2, r=+10
S2 terminal, max Q(S2,·)=0
TD target = $10 + 0.9 \times 0 = 10$
$Q(S1,A0) = 0 + 0.5 \times (10 - 0) = \mathbf{5}$

**Result**:
| Q(s,a) | Value |
|--------|-------|
| Q(S0,A0) | 2.5 |
| Q(S0,A1) | 0 |
| Q(S1,A0) | 5 |
| Q(S1,A1) | 0 |
| Q(S2,any) | 0 |

### Q4.2 (3 pts) — Episode 2

**Original Question 原题**：Episode 2: S0—A1→S1(+3)—A1→S2(+1). Use Q-values from 4.1. (p.7)

**Final Answer 答案**：

Using α=0.5 and Q-values from 4.1:

**Step 1**: (S0, A1) → S1, r=+3
TD target = $3 + 0.9 \times \max(Q(S1,A0), Q(S1,A1)) = 3 + 0.9 \times \max(5, 0) = 3 + 4.5 = 7.5$
$Q(S0,A1) = 0 + 0.5 \times (7.5 - 0) = \mathbf{3.75}$

**Step 2**: (S1, A1) → S2, r=+1
TD target = $1 + 0.9 \times 0 = 1$
$Q(S1,A1) = 0 + 0.5 \times (1 - 0) = \mathbf{0.5}$

**Result**:
| Q(s,a) | Value |
|--------|-------|
| Q(S0,A0) | 2.5 |
| Q(S0,A1) | **3.75** |
| Q(S1,A0) | 5 |
| Q(S1,A1) | **0.5** |

### Q4.3 (3 pts) — Greedy action selection (ε=0)

**Final Answer 答案**：

ε=0 意味着纯 greedy（不探索），选每个 state 中 Q-value 最高的 action：

| State | argmax | Action |
|-------|--------|--------|
| S0 | Q(S0,A1)=3.75 > Q(S0,A0)=2.5 | **A1** |
| S1 | Q(S1,A0)=5 > Q(S1,A1)=0.5 | **A0** |
| S2 | Terminal, N/A | — |

**Optional note**：If α were not assumed, the symbolic result would depend on α. This solution uses α = 0.5 by assumption.

### Knowledge Map Links 知识定位

- [[Q-Learning]] — Q-learning update rule
- [[TD Q-Learning Update]] — step-by-step 题型
- [[Epsilon-Greedy]] — ε=0 = pure exploitation

### Exam Trap 易错点

- max 在 **next state** 的所有 action 上，不是当前 state
- Terminal state Q=0 始终不变
- 原 paper 没有给出 learning rate α；本 solution 按 requested assumption 使用 α=0.5

**Confidence**：High under the explicit α=0.5 assumption

---

## Question 5: Perceptron + Adaline [10 pts]

### Q5.1 (5 pts) — Perceptron key assumption

**Original Question 原题**：Perceptron algorithm makes a key assumption about the data before training. What is this assumption and what happens when violated? (p.8)

**Final Answer 答案**：

**Assumption**: Data must be **linearly separable**（数据必须线性可分）。Perceptron 假设存在一个 hyperplane 能完美分开两个 class。

**When violated**: Perceptron **will not converge**——weights 会持续震荡，永远找不到一个 solution。因为每次 update 是针对误分类点的，如果数据不可分，总会有误分类点，算法就会无限循环。

**Practical workaround**: 设置 max_epochs 或 early stopping，接受一定数量的 misclassifications。

### Q5.2 (5 pts) — Adaline early stopping for overfitting

**Original Question 原题**：Your Adaline model seems to be overfitting when allowed to train until completion. Can early stopping be a potential solution? Explain. (p.8)

**Final Answer 答案**：

**Yes, early stopping can help.**

**Reasoning**:
- Adaline（[[Adaline]]）使用 gradient descent 最小化 SSE。训练越久，training error 越低——但可能 overfit 训练数据。
- Early stopping（提前停止）在 validation error 开始上升时停止训练——此时模型有较好的 generalization 且未开始 memorizing noise。
- 这是 regularization 的一种 implicit form：限制 optimization 的步数，防止模型过度适应训练数据的 idiosyncrasy。
- 本质上是 bias-variance tradeoff：more training iterations = lower bias, higher variance。Early stopping 找到一个中间点。

**Other potential solutions** (for completeness): L2 regularization, reducing model complexity, adding more data.

### Knowledge Map Links 知识定位

- [[Perceptron]]、[[Linearly Separable]]、[[Perceptron Weight Update]]
- [[Adaline]]、[[Batch Gradient Descent]]
- [[Overfitting vs Underfitting]]、[[Bias-Variance Tradeoff]]

**Confidence**：High

---

## Question 6: sklearn SVM Code [12 pts]

### Q6.1 (2 pts) — Model identification

**Original Question 原题**：What model does this code implement? (p.9)
```python
clf = svm.SVC(kernel='linear', C=1.0, random_state=42)
clf.fit(X_train, y_train)
```

**Final Answer 答案**：**Linear SVM（线性支持向量机）with sklearn's SVC**

使用 `kernel='linear'` 指定 linear kernel，`C=1.0` 是 regularization 参数。

### Q6.2 (2 pts) — StandardScaler purpose

**Original Question 原题**：Explain the purpose of StandardScaler in this code and why it's important. (p.9)

**Final Answer 答案**：

StandardScaler（[[Standardization]]）对 features 做 $x' = (x-\mu)/\sigma$ 变换。

**对 SVM 的重要性**：SVM 使用 margin-based optimization，目标是最大化 $\frac{2}{\lVert w \rVert}$。如果 features 的 scale 差异大（如 x1: 0-1, x2: 0-10000），优化会偏向 large-scale features，导致 suboptimal boundary。Scaling 使所有 features 在 comparable scale 上贡献，cost surface 更 spherical，convergence 更快。

### Q6.3 (4 pts) — GridSearchCV code

**Original Question 原题**：Modify code to perform hyperparameter tuning using GridSearchCV on C. Explain purpose of C. (p.10)

**Final Answer 答案**：

```python
from sklearn.model_selection import GridSearchCV

param_grid = {'C': [0.001, 0.01, 0.1, 1, 10, 100]}
grid_search = GridSearchCV(
    svm.SVC(kernel='linear', random_state=42),
    param_grid,
    cv=5,
    scoring='accuracy'
)
grid_search.fit(X_train, y_train)

print("Best C:", grid_search.best_params_)
print("Best CV accuracy:", grid_search.best_score_)
y_pred = grid_search.predict(X_test)
print("Test accuracy:", accuracy_score(y_test, y_pred))
```

**C 的含义**：C 是 slack variable 的 penalty weight（在 soft-margin SVM 中）。$C$ 小 → margin 宽 → 偏向 underfitting。$C$ 大 → margin 窄 → 偏向 overfitting。需要通过 tuning 找到最佳平衡点。

### Q6.4 (4 pts) — Outlier handling

**Original Question 原题**：The model is sensitive to outliers. Explain why, suggest and implement a robust method. (p.10)

**Final Answer 答案**：

**Why SVM is sensitive to outliers**：SVM 的 decision boundary 由 support vectors 决定——outliers 如果落在 margin 附近或错误一侧，会对 boundary 产生 disproportionate 影响（尤其是 hard-margin 或 large-C soft-margin SVM）。

**Robust method — RobustScaler**：

```python
from sklearn.preprocessing import RobustScaler

# Replace StandardScaler with RobustScaler
scaler = RobustScaler()  # uses median and IQR, not mean/std
X_train = scaler.fit_transform(X_train)
X_test = scaler.transform(X_test)
```

RobustScaler 使用 **median** 和 **IQR**（interquartile range）而非 mean 和 standard deviation。因为 median 和 IQR 受 outliers 影响较小，scaled 后的数据不会被 outliers 扭曲。

**Alternative method — outlier removal**：
```python
# Remove samples beyond 3 IQR from median
Q1 = X_train.quantile(0.25); Q3 = X_train.quantile(0.75)
IQR = Q3 - Q1
mask = ~((X_train < (Q1 - 1.5*IQR)) | (X_train > (Q3 + 1.5*IQR))).any(axis=1)
X_train, y_train = X_train[mask], y_train[mask]
```

### Knowledge Map Links 知识定位

- [[SVM]]、[[Support Vector]]、[[C Parameter]]、[[Margin]]
- [[Standardization]]、[[Feature Scaling]]
- [[sklearn Workflow]]、[[sklearn Pipeline Code]]

**Confidence**：High

---

## Question 7: Random Forest + Ensemble [12 pts]

### Q7.1 (4 pts) — Four RF hyperparameters

**Original Question 原题**：Provide an example of four hyperparameters in a Random Forest you would consider tuning. (p.11)

**Final Answer 答案**：

| Hyperparameter | Meaning | Effect |
|---------------|---------|--------|
| `n_estimators` | 树的数量 | 越多越稳定，但有 diminishing returns |
| `max_depth` | 每棵树的最大深度 | 深 tree = overfit，浅 tree = underfit |
| `max_features` | 每个 split 随机选多少个 features | 少 → trees decorrelated（低 variance）；多 → trees 更准（低 bias） |
| `min_samples_split` | split 一个 node 所需的最少样本数 | 高 → 防止 overfitting（regularization effect） |

### Q7.2 (4 pts) — Grid search vs Random search

**Original Question 原题**：Discuss grid search and random search for hyperparameter tuning. Advantages and disadvantages. (p.11)

**Final Answer 答案**：

| | Grid Search | Random Search |
|---|---|---|
| 方法 | 遍历所有参数组合 | 随机采样参数组合 |
| 优点 | 系统、可复现、找到 grid 内的最优 | 更 efficient——不浪费 iterations 在无关参数上；可以搜索更大范围的连续值 |
| 缺点 | Curse of dimensionality——参数一多，combinatorial explosion | 可能 miss grid 中某点的最优值 |
| 实践建议 | 参数少时用 | 参数多时用；或先用 random search coarse 搜索，再用 grid search fine-tune |

关键 insight：Random search 更 efficient 因为不是所有 hyperparameters 同等重要——important parameters 在 random search 中得到更多 different values 的探索。

### Q7.3 (4 pts) — Cross-validation + hyperparameter tuning for ensemble

**Original Question 原题**：Explain how cross-validation and hyperparameter tuning can be used together for a better bias-variance trade-off with an ensemble model (LR + SVM + RF) on imbalanced data. (p.11)

**Final Answer 答案**：

**流程**：

1. **Stratified K-Fold**：用 `StratifiedKFold` 保持每个 fold 的 class proportion——这对 imbalanced data 至关重要
2. **Nested CV**（outer + inner）：
   - **Inner loop**：对每个模型（LR/SVM/RF）做 hyperparameter tuning（GridSearchCV），used only 来选最佳参数
   - **Outer loop**：评估 tuned models 的 generalization performance
3. **Bias-Variance Tradeoff**：
   - Cross-validation 提供了 unbiased estimate of generalization error（判断是否 over/underfitting）
   - Hyperparameter tuning 调整模型复杂度（如 RF 的 max_depth，SVM 的 C）来 find optimal bias-variance balance
   - Ensemble 通过 combining diverse models（LR/SVM/RF 各有不同的 inductive bias）降低 overall variance
4. **Imbalanced data 的处理**：
   - 使用 `class_weight='balanced'` 或 `scoring='f1'`（而非 accuracy）
   - Stratified sampling 确保每个 fold 有代表性的 minority class 样本

### Knowledge Map Links 知识定位

- [[Random Forest]]、[[Decision Tree]]
- [[Bias-Variance Tradeoff]]、[[Overfitting vs Underfitting]]
- [[Regularization]]、[[C Parameter]]
- [[sklearn Workflow]]、[[Stratification]]
- [[Logistic Regression]]、[[SVM]]

**Confidence**：High
