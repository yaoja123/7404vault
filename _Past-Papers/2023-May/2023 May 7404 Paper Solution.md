---
tags:
  - comp7404
  - past-paper
  - solution
---

# 2023 May 7404 Paper Solution

## Paper Metadata
- **Course:** COMP7404B — Computational Intelligence and Machine Learning
- **Institution:** The University of Hong Kong
- **Date:** 12 May 2023, 6:30 pm – 8:30 pm (2 hours)
- **Total marks:** 100
- **Question types:** True/False (40%) + Written (60%)
- **Sections:** A (T/F 1×20), B (Q2 RL, Q3 Adaline, Q4 Decision Tree, Q5 KNN, Q6 Confusion Matrix, Q7 Sudoku CSP, Q8 Epsilon-Greedy Q-Learning)

---

## Q1: True/False × 20 [20 marks]

答对 +1，答错 -1。以下为 original 2023 May paper 的实际 Q1 题目。

### Q1.1 [1 mark] — DFS Optimality — Page 2

**Original Question 原题**
Depth-first search is guaranteed to find the optimal solution for any search problem.

**Final Answer 答案**
**FALSE**

**Detailed Solution 详细解析**
DFS（[[DFS]]）沿一条路径深入搜索，找到的第一个 goal 不一定是最低 cost 或 shortest path。除非有额外条件，否则 DFS 不保证 optimality。

**Knowledge Map Links 知识网络定位**
- [[DFS]] — DFS properties
- [[Search Algorithm Properties]] — complete/optimal comparison

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
DFS 可能找到一个很深但很贵的解；optimality 不是 DFS 的保证。

**Confidence:** High

---

### Q1.2 [1 mark] — A* Worst-Case Complexity — Page 2

**Original Question 原题**
The time complexity of A* search is O(b^d) in the worst case, where b is the branching factor and d is the depth of the goal node.

**Final Answer 答案**
**TRUE**

**Detailed Solution 详细解析**
A*（[[A-Star Search]]）即使用 heuristic，worst case 仍可能展开指数级数量的 nodes，复杂度可达 $O(b^d)$。好的 heuristic 改善实际表现，但不消除最坏情况 exponential growth。

**Knowledge Map Links 知识网络定位**
- [[A-Star Search]] — A* complexity
- [[Heuristic]] — heuristic quality

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
A* 常常比 BFS 快，但 worst-case 仍是 exponential。

**Confidence:** High

---

### Q1.3 [1 mark] — Greedy Best-First Search Heuristic Direction — Page 2

**Original Question 原题**
The greedy best-first search algorithm always chooses the node with the highest heuristic value.

**Final Answer 答案**
**FALSE**

**Detailed Solution 详细解析**
Greedy Best-First Search（[[Greedy Best-First Search]]）选择 estimated remaining cost $h(n)$ 最小的 node，而不是 highest heuristic value。课程里的 heuristic 通常表示到 goal 的估计距离/代价，越小越好。

**Knowledge Map Links 知识网络定位**
- [[Greedy Best-First Search]] — selects minimum h(n)
- [[Heuristic]] — h(n) as estimated cost

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
如果 h(n) 是 cost-to-go estimate，应该选 lowest h，不是 highest h。

**Confidence:** High

---

### Q1.4 [1 mark] — Greedy Best-First Search Time Complexity — Page 2

**Original Question 原题**
The time complexity of greedy best-first search is O(b^m) in the worst case, where b is the branching factor and m is the maximum depth of the search tree.

**Final Answer 答案**
**TRUE**

**Detailed Solution 详细解析**
Greedy Best-First Search 在最坏情况下可能被 misleading heuristic 引导到很深的分支，展开数量可达 $O(b^m)$。它不保证 optimal，也可能在 worst case 搜索很大一部分 tree。

**Knowledge Map Links 知识网络定位**
- [[Greedy Best-First Search]] — worst-case behavior
- [[Informed Search]] — informed search comparison

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
Greedy 名字不代表一定快；bad heuristic 时 worst-case 仍很差。

**Confidence:** High

---

### Q1.5 [1 mark] — Depth-Limited Search — Page 2

**Original Question 原题**
Depth-limited search is a variant of depth-first search that limits the depth of the search to avoid infinite loops.

**Final Answer 答案**
**TRUE**

**Detailed Solution 详细解析**
Depth-Limited Search（[[Depth Limit Search]]）是在 DFS 基础上加入 depth limit，超过限制就停止继续深入。这样可以避免 DFS 在 infinite-depth path 或 cycle-like search space 中无限向下走。

**Knowledge Map Links 知识网络定位**
- [[Depth Limit Search]] — DFS with depth cutoff
- [[DFS]] — DFS limitation

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
Depth limit 提高 termination control，但可能牺牲 completeness，如果 limit 小于 solution depth。

**Confidence:** High

---

### Q1.6 [1 mark] — UCS Is Informed Search — Page 2

**Original Question 原题**
Uniform-cost search is a type of informed search algorithm that uses a heuristic function to guide the search towards the goal node.

**Final Answer 答案**
**FALSE**

**Detailed Solution 详细解析**
UCS（[[UCS]]）是 uninformed search。它按 cumulative path cost $g(n)$ 展开 frontier，不使用 heuristic function $h(n)$。使用 heuristic 的是 informed search，例如 Greedy Best-First Search 和 A*。

**Knowledge Map Links 知识网络定位**
- [[UCS]] — priority by g(n)
- [[Uninformed Search]] — no heuristic
- [[Informed Search]] — uses h(n)

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
UCS 有 priority queue，但 priority 是 path cost，不是 heuristic。

**Confidence:** High

---

### Q1.7 [1 mark] — Backtracking Completeness for CSP — Page 2

**Original Question 原题**
The backtracking search algorithm is a complete algorithm for solving any CSP.

**Final Answer 答案**
**TRUE**

**Detailed Solution 详细解析**
在 finite-domain CSP 的课程语境中，Backtracking Search（[[Backtracking Search]]）会系统地枚举 possible assignments，并在冲突时回溯。因此只要有解，它最终会找到；无解时会穷尽搜索并失败返回。

**Knowledge Map Links 知识网络定位**
- [[Backtracking Search]] — systematic CSP search
- [[CSP]] — finite variables/domains

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
Complete 不等于 efficient。Backtracking complete 但可能 exponential。

**Confidence:** High

---

### Q1.8 [1 mark] — Arc Consistency Domain Reduction — Page 2

**Original Question 原题**
The arc consistency algorithm reduces the domain of a variable by removing values that violate its constraints with other variables.

**Final Answer 答案**
**TRUE**

**Detailed Solution 详细解析**
Arc Consistency / AC-3（[[Arc Consistency AC-3]]）会检查相邻变量之间的 constraints，移除没有 compatible neighbor value 支持的 domain values，从而缩小 domain 并提前发现 impossible assignments。

**Knowledge Map Links 知识网络定位**
- [[Arc Consistency AC-3]] — domain pruning
- [[CSP]] — variables, domains, constraints

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
AC-3 reduces domains，但不一定直接给出完整 solution。

**Confidence:** High

---

### Q1.9 [1 mark] — MRV vs Degree Heuristic — Page 2

**Original Question 原题**
The minimum remaining values (MRV) heuristic is used to select the variable that has the most constraints on the remaining variables in a CSP.

**Final Answer 答案**
**FALSE**

**Detailed Solution 详细解析**
MRV（[[MRV Degree Heuristic LCV]]）选择 legal values 最少的变量；“most constraints on remaining variables” 描述的是 Degree Heuristic，通常作为 MRV tie-breaker。

**Knowledge Map Links 知识网络定位**
- [[MRV Degree Heuristic LCV]] — MRV vs Degree

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
MRV = fewest legal values；Degree = most constraints on unassigned variables。

**Confidence:** High

---

### Q1.10 [1 mark] — Evaluation Function Should Consider Opponent — Page 2

**Original Question 原题**
The evaluation function in adversarial search algorithms should take into account the opponent's moves as well as the player's moves.

**Final Answer 答案**
**TRUE**

**Detailed Solution 详细解析**
Adversarial Search（[[Adversarial Search]]）中的 evaluation function（[[Evaluation Function]]）估计 game state 对 player 的好坏。好的 evaluation 不只看自己能做什么，也要考虑 opponent threats、blocking moves 和对手可能造成的 utility loss。

**Knowledge Map Links 知识网络定位**
- [[Evaluation Function]] — state evaluation
- [[Adversarial Search]] — opponent-aware search

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
只看己方优势会高估 position；对手下一步威胁也必须纳入评估。

**Confidence:** High

---

### Q1.11 [1 mark] — Alpha-Beta for Non-Zero-Sum Games — Page 2

**Original Question 原题**
The alpha-beta pruning algorithm can be used to solve non-zero-sum games.

**Final Answer 答案**
**FALSE**

**Detailed Solution 详细解析**
Alpha-Beta Pruning（[[Alpha-Beta Pruning]]）是 minimax 的 pruning 技术，依赖 zero-sum two-player setting 中 MAX/MIN utility 完全相反的结构。Non-zero-sum games 通常需要更一般的 game-theoretic solution concepts，而不是 standard minimax alpha-beta。

**Knowledge Map Links 知识网络定位**
- [[Alpha-Beta Pruning]] — pruning minimax
- [[Minimax]] — zero-sum assumption

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
Alpha-beta 不是通用博弈求解器；它是 minimax 的优化。

**Confidence:** High

---

### Q1.12 [1 mark] — Minimax Uses Heuristic Evaluation — Page 2

**Original Question 原题**
The minimax search algorithm uses a heuristic function to evaluate the quality of a move.

**Final Answer 答案**
**TRUE**

**Detailed Solution 详细解析**
在实际游戏中无法搜索到所有 terminal states，因此课程里的 depth-limited minimax 会在 cutoff depth 使用 evaluation function / heuristic function 来估计 move 或 state 的质量。Full minimax 在 terminal states 用 true utility；practical minimax 通常用 heuristic evaluation。

**Knowledge Map Links 知识网络定位**
- [[Minimax]] — minimax search
- [[Evaluation Function]] — heuristic evaluation at cutoff
- [[Horizon Effect]] — limitation of depth-limited evaluation

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
如果严格说 full minimax 用 terminal utility；但 course/practical minimax 常结合 heuristic evaluation function。

**Confidence:** High

---

### Q1.13 [1 mark] — Minimax Completeness — Page 2

**Original Question 原题**
Minimax search is a complete algorithm for finding the optimal move for a player in a two-player game.

**Final Answer 答案**
**TRUE**

**Detailed Solution 详细解析**
在 finite deterministic two-player game tree 中，full Minimax（[[Minimax]]）会系统搜索 game tree 到 terminal states，因此能找到 optimal move against an optimal opponent。实际大游戏中通常 depth-limited，但理论 full minimax 是 complete 的。

**Knowledge Map Links 知识网络定位**
- [[Minimax]] — optimal move in finite game tree
- [[Adversarial Search]] — game tree search

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
Complete 是理论搜索完整 game tree；现实中 depth limit 是 efficiency compromise。

**Confidence:** High

---

### Q1.14 [1 mark] — Q-Learning Convergence — Page 2

**Original Question 原题**
The Q-learning algorithm is guaranteed to converge to the optimal action-value function of an MDP.

**Final Answer 答案**
**TRUE**

**Detailed Solution 详细解析**
在 finite MDP、充分 exploration、合适 learning-rate schedule 等标准条件下，Q-Learning（[[Q-Learning]]）收敛到 optimal action-value function $Q^*(s,a)$。课程通常强调 Q-learning 是 off-policy 并可学习 optimal Q-values。

**Knowledge Map Links 知识网络定位**
- [[Q-Learning]] — convergence to Q*
- [[TD Q-Learning Update]] — update rule

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
“Guaranteed” 隐含 standard assumptions；如果 exploration 不足或 function approximation 不稳定，则不一定。

**Confidence:** High

---

### Q1.15 [1 mark] — Value Iteration Convergence — Page 2

**Original Question 原题**
The value iteration algorithm is guaranteed to converge to the optimal value function of an MDP.

**Final Answer 答案**
**TRUE**

**Detailed Solution 详细解析**
Value Iteration（[[Value Iteration]]）反复应用 Bellman optimality backup，在 finite discounted MDP 中会收敛到 $V^*$，再通过 policy extraction 得到 optimal policy。

**Knowledge Map Links 知识网络定位**
- [[Value Iteration]] — convergence to V*
- [[Bellman Equation]] — Bellman optimality backup

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
收敛的是 values；policy 需要从 converged values 中 extract。

**Confidence:** High

---

### Q1.16 [1 mark] — Policy Iteration Convergence — Page 3

**Original Question 原题**
The policy iteration algorithm is guaranteed to converge to the optimal policy of an MDP.

**Final Answer 答案**
**TRUE**

**Detailed Solution 详细解析**
Policy Iteration（[[Policy Iteration]]）交替做 policy evaluation 和 policy improvement。在 finite MDP 中，每次 improvement 不会变差，最终收敛到 optimal policy。

**Knowledge Map Links 知识网络定位**
- [[Policy Iteration]] — evaluation + improvement
- [[Policy Evaluation]] — evaluate current policy
- [[Policy Improvement]] — improve policy

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
Policy Iteration 不是只做一次 evaluation；必须 repeat until stable。

**Confidence:** High

---

### Q1.17 [1 mark] — Optimal Policy Uniqueness — Page 3

**Original Question 原题**
The optimal policy of an MDP is unique.

**Final Answer 答案**
**FALSE**

**Detailed Solution 详细解析**
MDP 中可能有多个 actions 在同一 state 上有相同 optimal Q-value，因此可以有多个 optimal policies。存在 deterministic optimal policy 不代表它唯一。

**Knowledge Map Links 知识网络定位**
- [[Policy]] — policy definition
- [[Q-Function]] — tie in Q-values
- [[Policy Extraction]] — argmax may tie

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
“there exists an optimal policy” 不等于 “the optimal policy is unique”。

**Confidence:** High

---

### Q1.18 [1 mark] — TD Learning Model-Based? — Page 3

**Original Question 原题**
The temporal difference (TD) learning algorithm is a model-based reinforcement learning algorithm that learns the value function of an MDP by bootstrapping.

**Final Answer 答案**
**FALSE**

**Detailed Solution 详细解析**
TD Learning（[[TD Learning]]）确实通过 bootstrapping 学 value estimates，但它是 model-free，不需要显式 transition model $T$ 或 reward model $R$。题目把 model-based 和 bootstrapping 绑在一起，因此为 false。

**Knowledge Map Links 知识网络定位**
- [[TD Learning]] — bootstrapping
- [[Model-Free Learning]] — no explicit model
- [[Model-Based Learning]] — learns/uses model

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
TD = bootstrapping；但 bootstrapping 不等于 model-based。

**Confidence:** High

---

### Q1.19 [1 mark] — Bellman Equation Updates Policy? — Page 3

**Original Question 原题**
In reinforcement learning, the Bellman equation is used to update the policy based on the expected future rewards.

**Final Answer 答案**
**FALSE**

**Detailed Solution 详细解析**
Bellman Equation（[[Bellman Equation]]）描述 value / Q-value 的递归关系，用于更新 value estimates 或 Q estimates。Policy 可以通过 argmax over values/Q-values 间接改进，但 Bellman equation 本身不是直接 update policy 的 rule。

**Knowledge Map Links 知识网络定位**
- [[Bellman Equation]] — value recursion
- [[Q-Learning]] — Bellman target for Q update
- [[Policy Extraction]] — derive policy from values

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
Bellman update values first；policy update/extraction 是后续步骤。

**Confidence:** High

---

### Q1.20 [1 mark] — RL Objective — Page 3

**Original Question 原题**
In reinforcement learning, the agent's goal is to minimize the expected cumulative reward over time.

**Final Answer 答案**
**FALSE**

**Detailed Solution 详细解析**
Reinforcement Learning（[[Reinforcement Learning]]）中 agent 的目标是 maximize expected cumulative reward / return，而不是 minimize。Cost-minimization problems 可以转成 reward maximization，但标准 RL objective 是最大化 return。

**Knowledge Map Links 知识网络定位**
- [[Reinforcement Learning]] — objective
- [[Utility]] — expected return / utility

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
Reward 要 maximize；如果题目说 minimize reward，通常是反的。

**Confidence:** High

---

## Q2: RL — Exploration-Exploitation (Tesla Self-Driving) [8 marks]

### Q2.1 [4 marks] — Exploration-Exploitation Tradeoff — Page 3–4

**Original Question 原题**
Tesla "Model Q" self-driving system uses RL. Reward: +1 success, −1 collision/violation. State: car position, speed, direction, nearby vehicle positions/velocities. Action: acceleration, braking, turning.

Discuss the exploration-exploitation tradeoff in the context of this problem, and describe at least two ways to address it. Max 4 sentences.

**Final Answer 答案**
The exploration-exploitation tradeoff in self-driving: the agent must balance between exploiting known safe driving behaviors (e.g., staying in lane at moderate speed) and exploring new actions that might discover better routes or handle novel situations. Two approaches:

1. **Epsilon-Greedy（ε-贪婪）**: With probability ε, choose a random action (exploration); with probability 1−ε, choose the action with the highest estimated Q-value (exploitation). ε typically decays over time (ε-decay) from high to low.

2. **Exploration Function（探索函数）**: Modify the Q-value with an exploration bonus: use Q(s,a) + k/(N(s,a)+1) where N(s,a) is the visit count, encouraging the agent to try less-visited state-action pairs. This is related to UCB (Upper Confidence Bound).

**Detailed Solution 详细解析**
在自动驾驶 RL 中，exploration-exploitation tradeoff 的挑战：
- **Exploitation（利用）**: 使用已学到的安全驾驶策略（已知路线、正常速度），快速到达目的地。
- **Exploration（探索）**: 尝试新动作（如不同路线、应对罕见情况），可能发现更优策略，但也可能触发碰撞。

如果只 exploit → never learn to handle rare situations（从未见过行人横穿）。如果只 explore → 车开得太危险（random steering → crash），永远学不会有效策略。

两种解决方法的详细说明：

**方法一：Epsilon-Greedy（ε-贪婪策略）**
- 以 ε 概率随机选 action（exploration），以 1−ε 选 Q 值最大的 action（exploitation）
- 通常 ε 初始较大（如 0.3−0.5），随训练逐步减小（decay）——前期多探索学环境，后期多利用学到的策略
- 实现简单，但 exploration 是 uniformly random，可能浪费探索在已知很差的 action 上

**方法二：Exploration Function / UCB**
- 在选择 action 时不仅看 Q 值，还加 exploration bonus：f(s,a) = Q(s,a) + k/√(N(s,a)+1)
- Visit count 越少的 state-action pair 被选中的概率越大
- 保留了 optimism under uncertainty 的思想，探索更有方向性

**Knowledge Map Links 知识网络定位**
- [[Exploration vs Exploitation]] — exploration-exploitation tradeoff 概念
- [[Epsilon-Greedy]] — ε-贪婪策略
- [[Exploration Function]] — exploration function 和 UCB

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
不只是列出方法名称，要结合 Tesla self-driving 的具体场景讨论 tradeoff。

**Confidence:** High

---

### Q2.2 [4 marks] — Collision Penalty Increase — Page 4

**Original Question 原题**
Suppose the collision cost is increased from −1 to −10. How would this affect the learning process and resulting policy? Are there any trade-offs between safety and efficiency? Max 4 sentences.

**Final Answer 答案**
Increasing the collision penalty from −1 to −10 makes the agent learn a more risk-averse (conservative) policy, prioritizing collision avoidance over speed/aggressiveness. The resulting policy will favor slower speeds, larger following distances, and earlier braking. This creates a **safety vs. efficiency Pareto tradeoff**: safer driving is slower (less efficient), while more efficient driving accepts higher collision risk. The agent shifts toward the safety end of this tradeoff frontier.

**Detailed Solution 详细解析**
碰撞cost从 −1 增加到 −10 的影响：

**对学习过程的影响**:
- Q 值的尺度变化：target = r + γ·max Q(s',a')，r 变大了 10 倍（负向）→ 和 collision 相关的 Q(s,a) 会大幅降低
- Agent 的 Q-learning update 会将碰撞相关状态的 Q 值拉低 → 几乎所有可能导致碰撞的 action 都会被避免
- Exploration 中的碰撞代价更高 → agent 可能在早期阶段就变得非常保守

**对策略的影响**:
- 学习到的 optimal policy 会更保守：速度更慢、跟车距离更远、提前刹车
- 可能变得过于谨慎（overly conservative），确保零碰撞但效率低下
- 这体现了 **safety–efficiency tradeoff**：安全驾驶需要放慢速度、增加安全距离，但与「快速到达目的地」（+1 奖励）矛盾

**Trade-off**:
这是一个 Pareto frontier 问题——设计者需要在 safety（安全性）和 efficiency（效率/速度）之间找到合适的 balance point。不同的 collision cost 值对应 frontier 上的不同点。

**Knowledge Map Links 知识网络定位**
- [[Exploration vs Exploitation]] — reward 设计对策略的影响
- [[Q-Learning]] — Q-learning update rule 中 reward 的作用

**Lecture Coverage 课程覆盖**
Partially covered

**Exam Trap 易错点**
要点是安全与效率的 **tradeoff / Pareto frontier**，不只是「agent 会更小心」那么简单。

**Confidence:** High

---

## Q3: Adaline Algorithm [12 marks]

### Q3.1 [4 marks] — Adaline Weight Update — Page 4–5

**Original Question 原题**
Explain how the Adaline algorithm updates the weights of the model during training, using an ML model to predict HK apartment price based on size and location.

**Final Answer 答案**
Adaline 使用 **gradient descent** 来最小化 **Mean Squared Error (MSE)** loss function，通过计算 weight 对 loss 的偏导数来更新。

Weight update rule: $w_j \leftarrow w_j - \eta \frac{\partial \text{MSE}}{\partial w_j} = w_j + \eta \cdot (y_i - \hat{y}_i) \cdot x_{ij}$

**Detailed Solution 详细解析**
Adaline 的权重更新过程（以在线 SGD 为例）：

**Step 1: Forward pass**
- 计算 net input: $z = \sum_j w_j x_j + b$
- 应用 linear activation: $\hat{y} = z$（恒等函数，输出是连续实数值）

**Step 2: Compute error**
- Error = $y_i - \hat{y}_i$（真实房价 − 预测房价）

**Step 3: Compute gradient**
- Loss function: $\text{MSE} = \frac{1}{2n}\sum_i (y_i - \hat{y}_i)^2$
- Gradient w.r.t. $w_j$: $\frac{\partial \text{MSE}}{\partial w_j} = -\frac{1}{n}\sum_i (y_i - \hat{y}_i) \cdot x_{ij}$

**Step 4: Weight update**
- $w_j \leftarrow w_j - \eta \cdot (-\text{error} \cdot x_j) = w_j + \eta \cdot (y_i - \hat{y}_i) \cdot x_{ij}$
- Bias 更新: $b \leftarrow b + \eta \cdot (y_i - \hat{y}_i)$

关键点：Adaline 使用**线性激活函数的导数**（=1），所以 gradient descent 可以直接优化连续 loss。

**Knowledge Map Links 知识网络定位**
- [[Adaline]] — Adaline 算法的 weight update 公式
- [[Perceptron vs Adaline]] — Adaline 与 Perceptron 在训练上的区别
- [[Stochastic Gradient Descent]] — SGD 的 gradient 计算

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
不要把 Adaline 的 weight update（基于 MSE + gradient descent）与 Perceptron 的 update（基于分类错误 + perceptron learning rule）搞混。

**Confidence:** High

---

### Q3.2 [4 marks] — Adaline vs Perceptron Activation — Page 5

**Original Question 原题**
Describe the activation function used in Adaline, and explain how it differs from the activation function used in the perceptron algorithm.

**Final Answer 答案**
Adaline 使用 **linear activation function（线性激活函数）** φ(z) = z（恒等函数），输出是连续值。Perceptron 使用 **step function（阶跃函数 / 符号函数）** φ(z) = sign(z)，输出是离散的二元值（+1 或 −1）。

关键区别：
- Adaline 的 linear activation 是**可微的**（导数为 1），可以使用 gradient descent 优化连续 loss function（MSE）
- Perceptron 的 step function **不可微**（在 z=0 处不可微，其他地方导数为 0），无法使用 gradient descent，而是用 perceptron learning rule 基于分类错误直接更新

**Detailed Solution 详细解析**

| 属性 | Adaline | Perceptron |
|------|---------|------------|
| 激活函数 | Linear: φ(z) = z | Step: φ(z) = sign(z) |
| 输出类型 | 连续实数值 | 离散二值 (+1/−1) |
| 可微性 | 可微，导数为 1 | 不可微（z=0除外） |
| 训练算法 | Gradient Descent | Perceptron Learning Rule |
| Loss Function | MSE（连续，凸） | 0-1 Loss / Misclassification |
| 权重更新 | $w_j + \eta(y_i-\hat{y}_i)x_{ij}$ | $w_j + \eta(y_i-\hat{y}_i^{sign})x_{ij}$ |

**核心差异**: 激活函数的连续/离散性质决定了训练算法的选择。Adaline 的可微激活函数使 gradient-based 优化成为可能，这是它与 perceptron 最根本的差别。

**Knowledge Map Links 知识网络定位**
- [[Adaline]] — Adaline 的激活函数和训练
- [[Perceptron vs Adaline]] — 两种算法在激活函数上的专门对比
- [[Perceptron]] — Perceptron 的 step function

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
两者都用 linear combination z = Σ w_j x_j + b，区别在 activation function。不要回答「Adaline 没有 activation」——它有，且是 identity / linear。

**Confidence:** High

---

### Q3.3 [4 marks] — Non-Normalized Data — Page 5

**Original Question 原题**
Input data is not normalized. Explain how this could affect the learning process, and describe at least one technique to address this issue.

**Final Answer 答案**
Unnormalized 数据中不同特征的尺度差异大（如 size 范围 100–1000，location 编码 1–10），会导致 gradient descent 的 loss surface 呈椭圆形（elongated），gradient 在尺度大的特征方向上步长很小，需要很多 iterations 才能收敛，甚至出现 zigzag 震荡。

解决方案：**Standardization（Z-score 归一化）**: $x'_{ij} = \frac{x_{ij} - \mu_j}{\sigma_j}$，使每个特征均值为 0，标准差为 1。

**Detailed Solution 详细解析**
**不归一化的影响:**

1. **梯度不均**: 大尺度特征的 gradient 更大 → 权重更新步长更大，小尺度特征几乎不变。
2. **Loss surface 变形**: MSE contour 变成狭长椭圆 → gradient descent 沿着 steepest direction 来回 zigzag，收敛极慢。
3. **震荡/不收敛**: 在狭长的 loss surface 中，GD 可能来回跨越最优解，需要大量 iterations 或更小的 learning rate。

**技术方案 — Standardization（Z-score normalization）:**
- 对每个特征 j 计算训练集的均值 μ_j 和标准差 σ_j
- 变换: $x'_{ij} = (x_{ij} - \mu_j) / \sigma_j$
- 变换后每个特征 ~ N(0,1)（均值为 0，方差为 1）
- 测试时用训练集算出的 μ_j 和 σ_j（不能从测试集算）

**替代方案 — Min-Max Scaling:**
- $x'_{ij} = (x_{ij} - x_{j,\min}) / (x_{j,\max} - x_{j,\min})$，缩放到 [0,1]

**Knowledge Map Links 知识网络定位**
- [[Feature Scaling]] — 特征缩放的动机和影响
- [[Standardization]] — 标准化方法

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
Standardization 的 μ 和 σ 必须从 training set 计算，testing 时 reuse 同样的值。不要从 test set 重新计算。

**Confidence:** High

---

## Q4: Decision Tree — Gini Impurity & Information Gain [8 marks]

### Q4.1 [4 marks] — Root Gini Impurity — Page 6

**Original Question 原题**
Dataset: 1000 customers. 380 made purchase, 620 did not. Compute Gini impurity for root node (3 decimal places).

Formula: $\text{Gini}(t) = 1 - \sum_i [p(i|t)]^2$

**Final Answer 答案**
**Gini(root) = 0.471**

**Detailed Solution 详细解析**
**Step 1**: 计算 root node 的各类概率。
- $p(\text{purchase}) = 380 / 1000 = 0.38$
- $p(\text{no purchase}) = 620 / 1000 = 0.62$

**Step 2**: 代入 Gini 公式。
$\text{Gini(root)} = 1 - (0.38)^2 - (0.62)^2$
$= 1 - 0.1444 - 0.3844$
$= 1 - 0.5288$
$= 0.4712$

**Round to 3 decimal places**: **0.471**

**Check**: Gini impurity 范围是 [0, 0.5]（binary 分类）。0.471 接近最高值 0.5，说明 root node 非常 impure（两类接近各半时 Gini 最高为 0.5）。

**Knowledge Map Links 知识网络定位**
- [[Gini Impurity]] — Gini impurity 公式和含义
- [[Decision Tree Gini IG Calculation]] — Gini/IG 计算题型模板

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
- 注意 $p(i|t)$ 是**比例**不是绝对数。直接算 380² + 620² 会得到巨大错误值。
- Gini 越小越纯（0 = pure），越大越不纯（0.5 = max 不纯）。

**Confidence:** High

---

### Q4.2 [4 marks] — Information Gain — Page 6

**Original Question 原题**
Compute the information gain using gender as the split criterion. Round to 3 decimal places.

Gender split:
- Female: 300 purchase, 20 no purchase, 320 total
- Male: 80 purchase, 600 no purchase, 680 total

Formula: $\text{IG}(D_p, f) = I(D_p) - \frac{N_{\text{left}}}{N_p} I(D_{\text{left}}) - \frac{N_{\text{right}}}{N_p} I(D_{\text{right}})$

**Final Answer 答案**
**IG(gender) = 0.293**

**Detailed Solution 详细解析**
**Step 1: Root impurity（来自 Q4.1）**
Gini(root) = 0.4712

**Step 2: Gini for Female node（左子节点）**
- $p(\text{purchase|female}) = 300/320 = 0.9375$
- $p(\text{no|female}) = 20/320 = 0.0625$
- $\text{Gini(female)} = 1 - (0.9375)^2 - (0.0625)^2$
  $= 1 - 0.878906 - 0.003906$
  $= 0.1172$

**Step 3: Gini for Male node（右子节点）**
- $p(\text{purchase|male}) = 80/680 \approx 0.117647$
- $p(\text{no|male}) = 600/680 \approx 0.882353$
- $\text{Gini(male)} = 1 - (0.117647)^2 - (0.882353)^2$
  $= 1 - 0.013841 - 0.778547$
  $= 0.2076$

**Step 4: Weighted child impurity**
$\text{Weighted} = \frac{320}{1000} \times 0.1172 + \frac{680}{1000} \times 0.2076$
$= 0.32 \times 0.1172 + 0.68 \times 0.2076$
$= 0.03750 + 0.14117$
$= 0.17867$

**Step 5: Information Gain**
$\text{IG} = 0.4712 - 0.17867 = 0.29253$

**Round to 3 decimal places**: **0.293**

**Knowledge Map Links 知识网络定位**
- [[Information Gain]] — IG 的公式和含义
- [[Decision Tree Gini IG Calculation]] — 考试题型模板

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
- **别忘了加权！** 子节点 Gini 必须乘以样本比例 $N_{\text{child}}/N_p$。直接加会严重低估 impurity reduction。
- **Female 节点几乎是 pure 的**（0.1172，非常低），说明 gender 是一个很好的 split feature。

**Confidence:** High

---

## Q5: K-Nearest Neighbors [8 marks]

### Q5.1 [4 marks] — Euclidean Distance Calculation — Pages 7–8

**Original Question 原题**
Training data:

| Patient | Age | Gender | Blood Measure | Family History | Condition |
|---------|-----|--------|---------------|----------------|-----------|
| 1 | 20 | 1 | 14 | 1 | 1 |
| 2 | 25 | 0 | 15 | 0 | 1 |
| 3 | 30 | 0 | 8 | 1 | 0 |
| 4 | 15 | 1 | 12 | 0 | 0 |
| 5 | 15 | 1 | 14 | 1 | 1 |

New patient: age=18, gender=1, blood=13, family=1

Compute Euclidean distance to each training data point. Round to 3 decimal places.

**Final Answer 答案**
- d(New, P1) = **2.236**
- d(New, P2) = **7.416**
- d(New, P3) = **13.038**
- d(New, P4) = **3.317**
- d(New, P5) = **3.162**

**Detailed Solution 详细解析**
Euclidean distance: $d(p, q) = \sqrt{\sum_{i} (p_i - q_i)^2}$

New patient = (18, 1, 13, 1)

**Patient 1** (20, 1, 14, 1):
$d_1 = \sqrt{(20-18)^2 + (1-1)^2 + (14-13)^2 + (1-1)^2}$
$= \sqrt{4 + 0 + 1 + 0} = \sqrt{5} = 2.236$

**Patient 2** (25, 0, 15, 0):
$d_2 = \sqrt{(25-18)^2 + (0-1)^2 + (15-13)^2 + (0-1)^2}$
$= \sqrt{49 + 1 + 4 + 1} = \sqrt{55} = 7.416$

**Patient 3** (30, 0, 8, 1):
$d_3 = \sqrt{(30-18)^2 + (0-1)^2 + (8-13)^2 + (1-1)^2}$
$= \sqrt{144 + 1 + 25 + 0} = \sqrt{170} = 13.038$

**Patient 4** (15, 1, 12, 0):
$d_4 = \sqrt{(15-18)^2 + (1-1)^2 + (12-13)^2 + (0-1)^2}$
$= \sqrt{9 + 0 + 1 + 1} = \sqrt{11} = 3.317$

**Patient 5** (15, 1, 14, 1):
$d_5 = \sqrt{(15-18)^2 + (1-1)^2 + (14-13)^2 + (1-1)^2}$
$= \sqrt{9 + 0 + 1 + 0} = \sqrt{10} = 3.162$

**Knowledge Map Links 知识网络定位**
- [[KNN]] — KNN 算法原理
- [[Minkowski Distance]] — Euclidean distance 是 Minkowski (p=2) 的特例
- [[KNN Concepts]] — KNN 题型模板

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
- **不要忘记平方根！** 直接算 sum of squared differences 忘了 sqrt 是常见错误。
- P5 比 P4 更近；不要把 visual table 中的 Family History / Condition 列抄错。

**Confidence:** High

---

### Q5.2 [2 marks] — K=3 Prediction — Page 7

**Original Question 原题**
With K=3, determine the class prediction (majority voting).

**Final Answer 答案**
**Class = 1** (has condition)

**Detailed Solution 详细解析**
**Step 1**: 排序（离新 patient 最近的在前）

| 排名 | Patient | Distance | Condition |
|------|---------|----------|-----------|
| 1 | P1 | 2.236 | 1 |
| 2 | P5 | 3.162 | 1 |
| 3 | P4 | 3.317 | 0 |
| 4 | P2 | 7.416 | 1 |
| 5 | P3 | 13.038 | 0 |

**Step 2**: 取前 K=3 个最近邻 — P1, P5, P4

**Step 3**: Majority voting
- Class 1（有病）: P1, P5 → 2 票
- Class 0（没病）: P4 → 1 票

**Class 1** wins 2:1.

**Knowledge Map Links 知识网络定位**
- [[KNN]] — KNN majority voting
- [[KNN Concepts]] — K 值选择对 prediction 的影响

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
K=3 的结果不一定等于 K=5 的结果。不同的 K 可能给出不同的预测。

**Confidence:** High

---

### Q5.3 [2 marks] — K=5 Prediction — Page 7

**Original Question 原题**
With K=5, determine the class prediction.

**Final Answer 答案**
**Class = 1** (has condition)

**Detailed Solution 详细解析**
**Step 1**: K=5 包含所有 5 个 patient。

**Step 2**: Majority voting
- Class 1（有病）: P1, P2, P5 → 3 票
- Class 0（没病）: P3, P4 → 2 票

**Class 1** wins 3:2.

**Knowledge Map Links 知识网络定位**
- [[KNN]] — KNN majority voting
- [[KNN Concepts]] — K 值选择

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
K=5 的结果在此例中与 K=3 相同（都是 Class 1），但这是因为 Class 1 在整 dataset 中占多数（3/5）。实际场景中不同 K 可能得出不同结果。

**Confidence:** High

---

## Q6: Confusion Matrix [8 marks]

### Q6.1 [4 marks] — Define TP/FP/TN/FN — Page 8

**Original Question 原题**
Define true positive, false positive, true negative, false negative in the context of predicting customer purchase (binary classification).

**Final Answer 答案**

| 术语 | 定义 | In this context |
|------|------|----------------|
| **TP** (True Positive) 真正例 | Model predicted purchase AND customer actually purchased | 正确预测了购买客户 |
| **FP** (False Positive) 假正例 | Model predicted purchase BUT customer did NOT purchase (Type I Error) | 错误预测非购买客户会购买 |
| **TN** (True Negative) 真负例 | Model predicted NO purchase AND customer did NOT purchase | 正确预测了非购买客户 |
| **FN** (False Negative) 假负例 | Model predicted NO purchase BUT customer actually purchased (Type II Error) | 错误预测购买客户不会购买 |

**Detailed Solution 详细解析**
Confusion matrix 结构（2×2）：

| | Predicted P | Predicted N |
|---|---|---|
| **Actual P** | TP | FN |
| **Actual N** | FP | TN |

在商业场景中：
- FP（假正例）= 预测客户会购买但实际没有 → 浪费营销资源
- FN（假负例）= 预测客户不会购买但实际会 → 错失销售机会

选择哪个 error type 更重要取决于业务需求（cost of FP vs cost of FN）。

**Knowledge Map Links 知识网络定位**
- [[Classification Error]] — 分类错误的类型和定义
- [[Logistic Regression Concepts]] — logistic regression 用于 binary classification 的场景

**Lecture Coverage 课程覆盖**
Partially covered

**Exam Trap 易错点**
- TP 和 FP 的区别在于 T/F 表示**预测是否正确**，P/N 表示**预测的类别**。
- Type I Error = FP, Type II Error = FN。

**Confidence:** High

---

### Q6.2 [4 marks] — Calculate TPR/FPR/TNR/FNR — Page 8

**Original Question 原题**
Model on test set (200 customers):
- Predicted purchase: 30
- Predicted no purchase: 170
- Actual purchase: 35
- Actual no purchase: 165

Calculate: TPR, FPR, TNR, FNR.

**Final Answer 答案**
Given only marginal totals, the joint counts are underdetermined. Let TP = x (0 ≤ x ≤ 30). Then:

| Metric | Formula | Expression |
|--------|---------|------------|
| **TPR (Recall)** | TP / (TP + FN) | $x / 35$ |
| **FPR** | FP / (FP + TN) | $(30-x) / 165$ |
| **TNR (Specificity)** | TN / (FP + TN) | $(135+x) / 165$ |
| **FNR** | FN / (TP + FN) | $(35-x) / 35$ |

**Detailed Solution 详细解析**
从 marginal totals 建立方程（TP = x）:
- TP + FP = 30 → FP = 30 − x
- TP + FN = 35 → FN = 35 − x
- FP + TN = 165 → TN = 165 − (30 − x) = 135 + x
- FN + TN = 170 → (35 − x) + (135 + x) = 170 ✓（验证）

**约束**: x ∈ [0, 30]（所有四项非负）

系统有 4 个未知数、3 个独立方程 → underdetermined（欠定）。无法唯一确定 confusion matrix。

**大多数合理假设 (x = 30)**——假设所有预测的 purchase 都是正确的：
- TP = 30, FP = 0, FN = 5, TN = 165
- TPR = 30/35 = **0.857**
- FPR = 0/165 = **0.000**
- TNR = 165/165 = **1.000**
- FNR = 5/35 = **0.143**

如果原题提供了 joint counts（试卷上可能有 2×2 表格），则直接代入公式：
- TPR = TP/(TP+FN)（在所有 actual positive 中正确预测的比例）
- FPR = FP/(FP+TN)（在所有 actual negative 中错误预测为正的比例）
- TNR = TN/(FP+TN)（在所有 actual negative 中正确预测为负的比例）
- FNR = FN/(TP+FN)（在所有 actual positive 中错误预测为负的比例）

**Knowledge Map Links 知识网络定位**
- [[Classification Error]] — 分类错误的度量指标

**Lecture Coverage 课程覆盖**
Partially covered

**Exam Trap 易错点**
从 marginal totals 无法唯一确定 confusion matrix 的值——这是本题的关键洞察。如果没有 joint counts，必须认识到系统是欠定的。考试时应看原题是否有完整的 2×2 contingency table。

**Confidence:** High (the original paper provides only marginal totals, so the confusion matrix is genuinely underdetermined)

---

## Q7: Sudoku Solver [16 marks]

### Q7.1 [4 marks] — Name the Algorithm — Page 9

**Original Question 原题**
Name the algorithm that the Sudoku solver code implements.

**Final Answer 答案**
**Backtracking Search（回溯搜索）** — 用于解决 CSP (Constraint Satisfaction Problem) 的标准算法。

**Detailed Solution 详细解析**
代码实现的是 backtracking search，这是 CSP 的基本求解算法：
1. 用 `find_empty(board)` 选一个空变量
2. 按顺序尝试值 1–9（domain values）
3. 用 `is_valid()` 检查约束（row, column, 3×3 subgrid）
4. 递归调用 `solve()` 进入下一个 empty cell
5. 如果 dead end（无有效值可选），backtrack（撤销上次赋值）
6. 当所有 cell 填满时返回 True

这是一种 depth-first search，系统地搜索所有可能的赋值组合。

**Knowledge Map Links 知识网络定位**
- [[Backtracking Search]] — backtracking 算法的核心机制
- [[CSP]] — constraint satisfaction problem 概念

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
不要只说「DFS」—— DFS 不包含 constraint checking 和 backtracking 语义。Sudoku solver 是 CSP backtracking search，不是 plain DFS。

**Confidence:** High

---

### Q7.2 [4 marks] — Faster Algorithm — Page 9

**Original Question 原题**
Name an algorithm introduced in class which would make the algorithm run faster.

**Final Answer 答案**
**Forward Checking（前向检查）** 或 **Arc Consistency (AC-3)**。

其他可接受的答案：**MRV heuristic**（最小剩余值启发式）。

**Detailed Solution 详细解析**
**Forward Checking（前向检查）**：
每 assignment 一个 cell 后，立即从同一 row/column/3×3 subgrid 中未赋值 cell 的 domain 中移除 incompatible 的值。如果有任何 cell 的 domain 变为空，立即 backtrack，检测 dead end 更早 → 大幅减少搜索空间。

**AC-3（弧一致性算法）**：
在每个 assignment 之前维持 arc consistency，通过遍历所有变量对（arcs），移除不满足 constraint 的 domain value。AC-3 比 forward checking 传播得更远（更强的约束传播）。

**MRV（Minimum Remaining Values）**：
选剩余合法值最少的 cell 先赋值（most constrained variable），减少 branching factor。配合 LCV（Least Constraining Value）进一步 prune。

**Knowledge Map Links 知识网络定位**
- [[Forward Checking]] — forward checking 的约束传播机制
- [[Arc Consistency AC-3]] — AC-3 弧一致性算法
- [[MRV Degree Heuristic LCV]] — 变量/值选择启发式
- [[CSP Solving Pipeline]] — CSP 求解流程（包括加速技巧）

**Lecture Coverage 课程覆盖**
Covered

**Exam Trap 易错点**
Forward checking 和 AC-3 都是 constraint propagation 技术，但 AC-3 传播更远、更强大。不要说「用 A*」—— Sudoku 是 CSP 不是 pathfinding。

**Confidence:** High

---

### Q7.3 [1 mark] — Define Completeness — Page 9

**Original Question 原题**
What is completeness in the context of search algorithms?

**Final Answer 答案**
**Completeness（完备性）**：如果一个算法在有解时保证能找到解，则该算法是 complete 的。如果无解，complete 算法会正确终止并报告失败（e.g., return False）。

**Detailed Solution 详细解析**
Completeness 是 search algorithm 的核心属性之一：
- **Complete**: 有解 → 一定找到；无解 → 一定报告失败
- **Incomplete**: 有解但不保证找到（可能 stuck in local optimum 或 infinite loop）

与相关属性的区别：
- **Optimality（最优性）**: 找到的是否是最优解（minimum cost）
- **Soundness（正确性）**: 返回的每一个解是否都是正确解

例子：
- BFS → Complete (finite graph)
- DFS → Not complete on infinite graphs (may go infinite)
- Greedy Best-First → Not complete (may stuck in loops without visited tracking)

**Knowledge Map Links 知识网络定位**
- [[Search Problem]] — 搜索问题的基本定义和算法属性
- [[CSP]] — CSP 求解算法的 completeness

**Lecture Coverage 课程覆盖**
Partially covered

**Exam Trap 易错点**
Complete 不等于 optimal。BFS 是 complete + optimal (uniform cost)，DFS 是 complete (finite) 但不 optimal。

**Confidence:** High

---

### Q7.4 [7 marks] — Is the Code Complete? — Page 9

**Original Question 原题**
Is the given code complete? If not, explain how to make it complete (high-level). If yes, explain why.

**Final Answer 答案**
**Yes, the code IS complete.** The backtracking algorithm performs a systematic exhaustive depth-first search of the entire state space, which guarantees finding a solution if one exists, and correctly returns False if no solution exists.

**Detailed Solution 详细解析**
代码是 complete 的理由：

1. **系统性搜索**: `solve()` 对每个 empty cell 按顺序尝试 1–9，systematically explore 所有可能的 assignment 组合。不会跳过任何可能性。

2. **有限 branching factor**: 每个 empty cell 最多 9 个可能值（finite domain）。

3. **有限深度**: 最大 recursion depth = empty cell 数量（最多 81），finite。

4. **Backtracking on failure**: 当递归返回 False（某 cell 无有效值可选），undo 上次赋值并尝试下一个值（line 中体现的 backtrack 机制）。这保证不会 missed 任何解。

5. **终止条件明确**:
   - 整板填满 + 所有 constraint 满足 → return True（找到解）
   - 穷尽所有组合都失败 → return False（无解）

6. **Completeness 的保证**: 算法执行的是对整个 solution space 的 exhaustive search，必然在有解时找到解。这就是 completeness 的定义。

**为什么 naive backtracking 可以很慢但仍是 complete 的**: 速度慢（O(9^n)）但不影响 completeness。满足 complete 只需要 guarantee to find solution，不要求效率。使用 Q7.2 提到的 constraint propagation 技术是在保持 completeness 的同时提升效率。

**Knowledge Map Links 知识网络定位**
- [[Backtracking Search]] — backtracking 算法的 completeness proof
- [[CSP Solving Pipeline]] — CSP 求解和加速

**Lecture Coverage 课程覆盖**
Partially covered

**Exam Trap 易错点**
- 不要混淆 completeness 和 efficiency。Backtracking 是 complete 但可能非常慢（worst-case exponential）。添加 heuristic 只改变 ordering/效率，不影响 completeness。
- 只有 cut off search（如 depth-limited）或随机搜索才会 lose completeness。

**Confidence:** High

---

## Q8: Epsilon-Greedy Q-Learning (Tic-Tac-Toe) [20 marks]

### Q8 — Code Completion — Pages 10, Appendix 2

**Original Question 原题**
Complete the epsilon-greedy Q-Learning implementation for tic-tac-toe by replacing:
```python
pass   #Replace this with your code
```
with the correct epsilon-greedy action selection logic.

**Final Answer 答案**
```python
available_actions = self.get_available_actions(state)
q_values = self.q_table[state_bytes]
available_q_values = q_values[available_actions]
max_q = np.max(available_q_values)
best_actions = [a for a in available_actions if q_values[a] == max_q]
return np.random.choice(best_actions)
```

**Detailed Solution 详细解析**
Appendix 2 的 `get_action()` 已经在前面的 branch 中处理了 exploration：

```python
if explore and np.random.uniform() < self.epsilon:
    return np.random.choice(self.get_available_actions(state))
else:
    pass  # Replace this with your code
```

所以 `pass` 位置只需要实现 **greedy exploitation**：在当前 state 的 available actions 中选 Q-value 最大的 action。

**逐行解释**:

1. `available_actions = self.get_available_actions(state)`
   - 只考虑当前 tic-tac-toe board 上合法的 empty cells。

2. `q_values = self.q_table[state_bytes]`
   - Appendix 2 的 implementation 用 `state_bytes` 作为 Q-table key，所以必须读 `self.q_table[state_bytes]`，不是 generic `Q.get((state,a),0)`。

3. `available_q_values = q_values[available_actions]`
   - 从该 state 的所有 action Q-values 中，筛出 available actions 对应的 Q-values。

4. `max_q = np.max(available_q_values)`
   - 找到 available actions 中最高的 Q-value。

5. `best_actions = [a for a in available_actions if q_values[a] == max_q]`
   - 收集所有并列最优 actions。

6. `return np.random.choice(best_actions)`
   - 如果有多个 best actions，随机 tie-breaking，避免总是偏向 index 最小的 action。

**为什么 epsilon-greedy 有效？**
- 在 MDP / 有限探索假设下，Q-learning + epsilon-greedy 保证收敛到 optimal Q*
- Epsilon 控制 exploration rate：初始 ε 通常较大（如 0.3），随时间衰减

**Knowledge Map Links 知识网络定位**
- [[Epsilon-Greedy]] — epsilon-greedy 策略
- [[Q-Learning]] — Q-learning algorithm
- [[TD Q-Learning Update]] — TD Q-learning 更新题型
- [[Exploration vs Exploitation]] — 探索利用权衡

**Lecture Coverage 课程覆盖**
Partially covered

**Exam Trap 易错点**
1. **Use Appendix API**: 本题不是 generic dict-Q implementation；必须使用 `self.get_available_actions(state)` 和 `self.q_table[state_bytes]`。
2. **Tie-breaking**: 只用 `np.argmax` 在 tie 时偏袒第一个 → 必须用 `np.random.choice(best_actions)` 随机打破平局。
3. **Valid actions only**: 只能从合法动作（棋盘上的空位）中选择 → 不能从 all possible actions 选。
4. **Exploration branch already exists**: `pass` 位于 `else` branch 中，所以这里只写 greedy selection，不要重复写 epsilon test。

**Confidence:** High

---

## Answer Summary Table

| Question | Answer | Type | Marks | Confidence |
|----------|--------|------|-------|------------|
| Q1.1 | FALSE | T/F | 1 | High |
| Q1.2 | TRUE | T/F | 1 | High |
| Q1.3 | FALSE | T/F | 1 | High |
| Q1.4 | TRUE | T/F | 1 | High |
| Q1.5 | TRUE | T/F | 1 | High |
| Q1.6 | FALSE | T/F | 1 | High |
| Q1.7 | TRUE | T/F | 1 | High |
| Q1.8 | TRUE | T/F | 1 | High |
| Q1.9 | FALSE | T/F | 1 | High |
| Q1.10 | TRUE | T/F | 1 | High |
| Q1.11 | FALSE | T/F | 1 | High |
| Q1.12 | TRUE | T/F | 1 | High |
| Q1.13 | TRUE | T/F | 1 | High |
| Q1.14 | TRUE | T/F | 1 | High |
| Q1.15 | TRUE | T/F | 1 | High |
| Q1.16 | TRUE | T/F | 1 | High |
| Q1.17 | FALSE | T/F | 1 | High |
| Q1.18 | FALSE | T/F | 1 | High |
| Q1.19 | FALSE | T/F | 1 | High |
| Q1.20 | FALSE | T/F | 1 | High |
| Q2.1 | Epsilon-greedy + UCB/Exploration Function | Written | 4 | High |
| Q2.2 | Safety–efficiency Pareto tradeoff | Written | 4 | High |
| Q3.1 | Gradient descent on MSE | Written | 4 | High |
| Q3.2 | Linear vs Step activation | Written | 4 | High |
| Q3.3 | Standardization (Z-score) | Written | 4 | High |
| Q4.1 | Gini = 0.471 | Calc | 4 | High |
| Q4.2 | IG = 0.293 | Calc | 4 | High |
| Q5.1 | d = 2.236, 7.416, 13.038, 3.317, 3.162 | Calc | 4 | High |
| Q5.2 | Class 1 | Calc | 2 | High |
| Q5.3 | Class 1 | Calc | 2 | High |
| Q6.1 | TP/FP/TN/FN definitions | Written | 4 | High |
| Q6.2 | Underdetermined; see solution | Calc | 4 | High |
| Q7.1 | Backtracking Search | Written | 4 | High |
| Q7.2 | Forward Checking / AC-3 / MRV | Written | 4 | High |
| Q7.3 | Completeness = guarantee to find solution | Written | 1 | High |
| Q7.4 | Yes, complete (exhaustive search) | Written | 7 | High |
| Q8 | Epsilon-greedy code provided | Code | 20 | High |

**Total marks: 100. High confidence: 37/37.**
