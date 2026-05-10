---
tags:
  - comp7404
  - past-paper
  - solution
---

# 2025 May Paper Solution

## Paper Metadata 试卷信息

| 字段 | 内容 |
|------|------|
| Course | COMP7404D Computational Intelligence and Machine Learning |
| Date | 2025-05-12, 6:30 pm - 8:30 pm |
| Duration | 2 hours |
| Total marks | 100 |
| Format | Closed book, answer on question paper |
| Questions | 20 T/F + 15 MCQ + BFS code + Q-learning bug + MDP calc + KNN calc |

---

## Question 1: True/False [20 pts, 每题 1 分]

答对 +1，答错 −1，不答 0。本大题最低 0 分。无需解释。

### Q1.1 — DFS space complexity vs BFS

**Original Question 原题**：DFS 的空间复杂度通常低于 BFS。(p.2)

**Final Answer 答案**：**T**

**Detailed Solution 详细解析**：
DFS（[[DFS]]）的空间复杂度为 $O(bm)$（tree version），而 BFS（[[BFS]]）的空间复杂度为 $O(b^d)$。因为 $m$ 是最大路径长度，$d$ 是最浅解的深度。但更重要的是：BFS 必须同时存储整个 frontier（一整层），而 DFS 只需要存储当前路径上的节点。所以 DFS 的空间效率通常远高于 BFS。

**Knowledge Map Links 知识定位**：
- [[DFS]] — space $O(bm)$
- [[BFS]] — space $O(b^d)$
- [[Uninformed Search]] — BFS vs DFS 对比表

**Lecture Coverage 覆盖度**：Covered

**Exam Trap 易错点**：GSA-DFS 的 explored set 增加内存，但通常仍比 BFS 省

**Confidence**：High

---

### Q1.2 — Local search 是否维护 frontier

**Original Question 原题**：Local search algorithms, like hill climbing, maintain a frontier of nodes to explore multiple paths simultaneously. (p.2)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
Local Search（[[Local Search]]）的 defining feature 恰恰是**不维护 frontier**。它只维护 current state，然后迭代地移动到 neighbor states。这是它和 systematic search（BFS/DFS/A*）的核心区别之一。Hill climbing 只跟踪当前状态，不并行探索多条路径。

**Knowledge Map Links 知识定位**：[[Local Search]] — 没有 frontier，small memory

**Lecture Coverage 覆盖度**：Covered

**Exam Trap 易错点**：Local search 的优势是 low memory，原因就是没有 frontier

**Confidence**：High

---

### Q1.3 — CSP 是否用 complete state assignments 搜索

**Original Question 原题**：CSPs are typically solved using search algorithms that explore complete state assignments. (p.2)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
CSP（[[CSP]]）使用的是 **partial assignments**（部分赋值），不是 complete state assignments。Backtracking search 每次给一个变量赋一个值（partial），然后递归——如果冲突就 backtrack。这正是 CSP 搜索的优势所在：可以在 partial assignment 阶段就检测冲突并剪枝。

**Knowledge Map Links 知识定位**：[[CSP]] — partial assignment 是合法 state；[[Backtracking Search]] — 逐变量赋值

**Lecture Coverage 覆盖度**：Covered

**Exam Trap 易错点**：CSP 的 state 是 partial（partial assignment），这是 factored representation 的特点

**Confidence**：High

---

### Q1.4 — LCV 的定义

**Original Question 原题**：LCV heuristic suggests choosing the value that rules out the **most** options for neighboring variables. (p.2)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
LCV（Least Constraining Value）选择的是排除邻居 domain 中选项**最少**的值，不是最多。直觉：选最温和的值，为后续变量留下最大的灵活性。这正是"Least"（最少约束）的含义。

**Knowledge Map Links 知识定位**：[[MRV Degree Heuristic LCV]] — LCV = 最少约束值

**Lecture Coverage 覆盖度**：Covered

**Exam Trap 易错点**：LCV 是 value ordering（不是 variable ordering），关注的是对邻居的约束程度

**Confidence**：High

---

### Q1.5 — Minimax 假设对手 optimal

**Original Question 原题**：Minimax algorithm assumes that the opponent (MIN player) will always play optimally to minimize the MAX player's score. (p.2)

**Final Answer 答案**：**T**

**Detailed Solution 详细解析**：
Minimax（[[Minimax]]）的核心假设就是对手（MIN）会做对其自身最优的选择——即在每个 MIN node 选择最小化 MAX 的 utility。如果对手不是最优的（犯错误），minimax 仍然是 optimal against optimal opponent，但对 suboptimal opponent 可能过于保守。

**Knowledge Map Links 知识定位**：[[Minimax]] — MIN node 选 minimum，假设对手 optimal

**Lecture Coverage 覆盖度**：Covered

**Exam Trap 易错点**：Minimax 对 suboptimal opponent 不一定是 optimal strategy

**Confidence**：High

---

### Q1.6 — Alpha-beta 是否改变 root value

**Original Question 原题**：Alpha-beta pruning can sometimes change the final minimax value computed at the root compared to a full Minimax search. (p.2)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
Alpha-Beta Pruning（[[Alpha-Beta Pruning]]）**从不**改变 root 的 minimax value。它只剪掉那些不可能影响最终决策的分支。最坏情况下（move ordering 完全相反），alpha-beta 等价于 full minimax——不做任何剪枝。中间 node 的值可能不准确，但 root value 与 full minimax 严格一致。

**Knowledge Map Links 知识定位**：[[Alpha-Beta Pruning]] — root minimax value unchanged

**Lecture Coverage 覆盖度**：Covered

**Exam Trap 易错点**：Intermediate nodes 的值可能在剪枝后不准，但 root value 不变

**Confidence**：High

---

### Q1.7 — Transition function T(s,a,s') 是否指定 reward

**Original Question 原题**：In an MDP, the transition function T(s,a,s') specifies the reward obtained when moving from state s to s' via action a. (p.2)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
Transition function $T(s,a,s')$ 定义的是 transition probability $P(s' \mid s,a)$，**不是** reward。Reward 由 reward function $R(s,a,s')$ 单独指定。T 和 R 是 MDP 的两个独立 components。

**Knowledge Map Links 知识定位**：[[Transition Probability]] — T = probability；[[MDP]] — T 和 R 是分开的

**Lecture Coverage 覆盖度**：Covered

**Exam Trap 易错点**：T(s,a,s') 是概率分布，R(s,a,s') 是 reward——不要混淆

**Confidence**：High

---

### Q1.8 — Optimal policy 是否 always deterministic

**Original Question 原题**：The optimal policy π*(s) for an MDP is always deterministic, meaning it specifies a single best action for each state. (p.2)

**Final Answer 答案**：**T**

**Detailed Solution 详细解析**：
对于任何 finite MDP，存在一个 deterministic optimal policy。通过 Bellman equation：$\pi^*(s) = \arg\max_a Q^*(s,a)$。如果多个 action 有相同的 optimal Q-value，任意选一个就行（都是 optimal）。因此总存在一个 deterministic optimal policy。

**Knowledge Map Links 知识定位**：[[Policy]] — π*(s) 指定单个 action；[[MDP]] — optimal policy 的性质

**Lecture Coverage 覆盖度**：Covered

**Exam Trap 易错点**：Stochastic policy 在某些情况下也有用（exploration），但 optimal 总可以是 deterministic

**Confidence**：High

---

### Q1.9 — Policy Iteration 的定义

**Original Question 原题**：Policy Iteration alternates between evaluating the current policy and improving it until convergence. (p.2)

**Final Answer 答案**：**T**

**Detailed Solution 详细解析**：
Policy Iteration（[[Policy Iteration]]）正是这样工作的：Step 1 — Policy Evaluation（计算 $V^\pi$）；Step 2 — Policy Improvement（使用 $V^\pi$ 对每个 state 做 argmax 来改进 $\pi$）。重复直到 policy 不再改变。

**Knowledge Map Links 知识定位**：[[Policy Iteration]]、[[Policy Evaluation]]、[[Policy Improvement]]

**Lecture Coverage 覆盖度**：Covered

**Exam Trap 易错点**：Policy evaluation 是计算 $V^\pi$（没有 max），不是计算 $V^*$

**Confidence**：High

---

### Q1.10 — 求解 MDP 是否需要与环境交互

**Original Question 原题**：Solving an MDP (finding the optimal policy) requires the agent to interact with the environment to discover the transition and reward functions. (p.2)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
MDP 求解（如 Value Iteration、Policy Iteration）是 **offline planning**——T 和 R 是已知的，agent 不需要与环境交互就能算出 optimal policy。**RL** 才需要与环境交互来发现 T 和 R。MDP planning 可以在纸上完成。

**Knowledge Map Links 知识定位**：[[MDP]] — offline planning；[[Reinforcement Learning]] — online learning

**Lecture Coverage 覆盖度**：Covered

**Exam Trap 易错点**：MDP = known model（T,R 已知）；RL = unknown model（需要交互学习）

**Confidence**：High

---

### Q1.11 — TD learning 是否只在 episode 结束时更新

**Original Question 原题**：Temporal Difference (TD) learning updates value estimates only at the end of a complete episode. (p.2)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
TD Learning（[[TD Learning]]）的核心特点就是**每一步**都更新，不需要等 episode 结束。这正是它和 Direct Evaluation 的区别——Direct Evaluation 需要等 episode 结束，TD 每步都用 $r + \gamma V(s')$ 做 update。

**Knowledge Map Links 知识定位**：[[TD Learning]] — 每一步都更新；[[Direct Evaluation]] — 等 episode 结束

**Lecture Coverage 覆盖度**：Covered

**Exam Trap 易错点**：TD = 每步更新（bootstrapping）；Monte Carlo = 等 episode 结束

**Confidence**：High

---

### Q1.12 — Function approximation 在 Q-learning 中允许泛化但可能不收敛到 exact Q*

**Original Question 原题**：Using function approximation (like linear features) in Q-learning allows generalization across states but may prevent convergence to the exact optimal Q-values. (p.2)

**Final Answer 答案**：**T**

**Detailed Solution 详细解析**：
Approximate Q-Learning（[[Approximate Q-Learning]]）用 features 加 weights 来表示 Q-values，能在相似 state 间泛化。但 linear function approximation 下的 Q-learning 可能不收敛到精确的 $Q^*$——可能震荡或收敛到近似解。这是 function approximation 的代价：泛化能力换取精度。

**Knowledge Map Links 知识定位**：[[Approximate Q-Learning]] — 泛化但不 guarantee exact convergence

**Lecture Coverage 覆盖度**：Covered

**Exam Trap 易错点**：Function approximation trades precision for generalization——这是一个 fundamental tradeoff

**Confidence**：High

---

### Q1.13 — Perceptron 使用 linear activation function

**Original Question 原题**：The Perceptron algorithm uses a linear activation function to make its final classification prediction. (p.2)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
Perceptron（[[Perceptron]]）使用 **step/threshold** activation function（$\text{sign}(z)$ 或 Heaviside step），不是 linear。Adaline 才使用 linear activation（$\phi(z)=z$）。Perceptron 的输出是二值的（+1 或 -1），而 linear activation 的输出是连续的。

**Knowledge Map Links 知识定位**：[[Perceptron]] — threshold activation；[[Adaline]] — linear activation；[[Perceptron vs Adaline]]

**Lecture Coverage 覆盖度**：Covered

**Exam Trap 易错点**：Perceptron = step function（不可微），Adaline = linear（可微）——不要混淆

**Confidence**：High

---

### Q1.14 — L2 regularization 防止 underfitting

**Original Question 原题**：In Logistic Regression, L2 regularization helps prevent underfitting. (p.2)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
L2 Regularization（[[Regularization]]）是防止 **overfitting**，不是 underfitting。它通过 penalize large weights、简化模型来降低 variance。Underfitting 是模型太简单（bias 太高）——regularization 会使模型更简单，因此可能**加重** underfitting，而不是预防它。

**Knowledge Map Links 知识定位**：[[Regularization]] — 解决 overfitting；[[Overfitting vs Underfitting]]

**Lecture Coverage 覆盖度**：Covered

**Exam Trap 易错点**：Regularization 防止 overfitting（高 variance），不是 underfitting（高 bias）

**Confidence**：High

---

### Q1.15 — Batch GD 使用整个训练集计算梯度

**Original Question 原题**：Batch Gradient Descent updates weights using the gradient computed over the entire training set. (p.2)

**Final Answer 答案**：**T**

**Detailed Solution 详细解析**：
Batch Gradient Descent（[[Batch Gradient Descent]]）的定义就是使用**全部** training samples 来计算梯度，然后做一次 weight update。如 Adaline 的更新：$\Delta w_j = \eta \sum_i (y^{(i)} - \phi(z^{(i)}))x_j^{(i)}$，是对所有 $i$ 求和。

**Knowledge Map Links 知识定位**：[[Batch Gradient Descent]] — 全数据集更新

**Lecture Coverage 覆盖度**：Covered

**Exam Trap 易错点**：Batch = all data；SGD = 1 sample；Mini-batch = subset——必须区分清楚

**Confidence**：High

---

### Q1.16 — Random Forest 的 variance 低于单棵 DT

**Original Question 原题**：Random Forests typically have lower variance than individual decision trees trained on the same data. (p.3)

**Final Answer 答案**：**T**

**Detailed Solution 详细解析**：
Random Forest（[[Random Forest]]）的核心目的就是通过 ensemble 多棵 decorrelated trees 来降低 variance。单棵 DT 容易 overfit（high variance）。多棵树取平均（或投票）能减少 variance，同时不会显著增加 bias。

**Knowledge Map Links 知识定位**：[[Random Forest]] — 降低 variance；[[Bias-Variance Tradeoff]]

**Lecture Coverage 覆盖度**：Covered

**Exam Trap 易错点**：RF 降低 variance（通过 ensemble），不是降低 bias

**Confidence**：High

---

### Q1.17 — KNN 是否有显式的训练阶段

**Original Question 原题**：The K-Nearest Neighbors (KNN) algorithm involves an explicit training phase to learn model parameters. (p.3)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
KNN（[[KNN]]）是 **lazy learner**——没有显式训练阶段。它只是把训练数据存起来，所有计算都在预测阶段完成（计算距离、排序、投票）。所以 KNN 的"训练"是 O(1)，但推理是 O(训练数据大小)。

**Knowledge Map Links 知识定位**：[[KNN]] — lazy learning, no training phase

**Lecture Coverage 覆盖度**：Covered

**Exam Trap 易错点**：Lazy learning = 训练快（存储数据）、推理慢（需要 scan 全部训练数据）

**Confidence**：High

---

### Q1.18 — Chinese Room Argument 的结论

**Original Question 原题**：The Chinese Room Argument suggests that manipulating symbols according to rules is sufficient for genuine understanding. (p.3)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
Chinese Room（[[Chinese Room]]）的结论恰好相反：Searle 论证的是符号操作（syntax/symbol manipulation）**不足以**产生真正的理解（semantics/genuine understanding）。屋里的人按照规则书操作中文符号，外表看起来像理解中文，但内在完全不理解——这就是 syntax ≠ semantics 的核心主张。

**Knowledge Map Links 知识定位**：[[Chinese Room]] — syntax ≠ semantics；[[Syntax vs Semantics]]

**Lecture Coverage 覆盖度**：Covered

**Exam Trap 易错点**：Chinese Room 反对 "符号操作 = 理解"——不要记反

**Confidence**：High

---

### Q1.19 — RLHF 的定义

**Original Question 原题**：Reinforcement Learning from Human Feedback (RLHF) uses human preferences to fine-tune language models towards desired behaviors like helpfulness and harmlessness. (p.3)

**Final Answer 答案**：**T**

**Detailed Solution 详细解析**：
RLHF（Reinforcement Learning from Human Feedback）正是用 human preferences 作为 reward signal 来 fine-tune LLMs。人类标注员对多个模型输出排序，训练一个 reward model，然后用 RL（如 PPO）优化模型使其输出更符合人类偏好（helpful、harmless、honest）。

**Knowledge Map Links 知识定位**：[[Reinforcement Learning]] — RL 的应用场景；[[LLM Understanding]] — LLM 相关讨论

**Lecture Coverage 覆盖度**：Partially covered（vault 没有专属 RLHF note，但在 RL 和 LLM notes 中有相关讨论）

**Exam Trap 易错点**：RLHF 不在 course core 中，是 current events / LLM 相关的延伸

**Confidence**：High

---

### Q1.20 — AGI 的定义

**Original Question 原题**：Artificial General Intelligence (AGI) refers to AI systems designed for a single, specific task. (p.3)

**Final Answer 答案**：**F**

**Detailed Solution 详细解析**：
AGI（Artificial General Intelligence，通用人工智能）正好相反——指的是一种能执行**任何** human intelligence task 的 AI（general-purpose），不是 single specific task。针对特定任务的 AI 是 [[Weak AI]]（narrow AI）。

**Knowledge Map Links 知识定位**：[[Weak AI]] — narrow/specific task；[[Strong AI]] — general intelligence 的哲学讨论

**Lecture Coverage 覆盖度**：Covered

**Exam Trap 易错点**：AGI = general（通用），Narrow AI = specific（特定任务）

**Confidence**：High

---

## Question 2: MCQ [30 pts, 每题 2 分]

### Q2.1 — State space 的定义

**Original Question 原题**：In the context of search problems, what does the "state space" represent? (p.4)
a) The sequence of actions taken
b) The set of all states reachable from the initial state
c) The path cost from start to goal
d) The data structure used to store nodes

**Final Answer 答案**：**b**

**Detailed Solution 详细解析**：
State space（状态空间）是 search problem definition 的一部分——指从 initial state 可达的所有 states 的集合。它是问题本身的表示，不是搜索过程中使用的数据结构（那是 frontier/explored set）。

**Knowledge Map Links 知识定位**：[[Search Problem]]、[[State Space Graph vs Search Tree]]

**Confidence**：High

---

### Q2.2 — TSA vs GSA 的主要区别

**Original Question 原题**：Primary difference between Tree Search Algorithm (TSA) and Graph Search Algorithm (GSA)? (p.4)
a) TSA uses stack, GSA uses queue
b) GSA keeps track of explored states, TSA does not
c) TSA always finds optimal, GSA does not
d) GSA only works for graphs, TSA only for trees

**Final Answer 答案**：**b**

**Detailed Solution 详细解析**：
GSA（[[Graph Search Algorithm]]）使用 explored set 记录已展开的 states，避免重复访问。TSA（[[Tree Search Algorithm]]）没有 explored set，可能无限循环。a) 错——stack/queue 是 BFS vs DFS 的区别；c) 错——optimality 取决于算法和启发式，不取决于 TSA vs GSA。

**Knowledge Map Links 知识定位**：[[Graph Search Algorithm]] vs [[Tree Search Algorithm]]

**Confidence**：High

---

### Q2.3 — Admissible heuristic 的性质

**Original Question 原题**：An admissible heuristic h(n) used in A* search must satisfy which property? (p.4)
a) h(n) > h*(n)
b) h(n) = h*(n)
c) 0 ≤ h(n) ≤ h*(n)
d) h(n) must be Manhattan distance

**Final Answer 答案**：**c**

**Detailed Solution 详细解析**：
Admissible heuristic 的定义：$0 \le h(n) \le h^*(n)$——永不高估到最近 goal 的真实 cost。b) 太严格（不一定要精确等于），d) 不对（任何 distance metric 都可以是 admissible，不限于 Manhattan）。

**Knowledge Map Links 知识定位**：[[Heuristic]] — admissibility 的定义

**Confidence**：High

---

### Q2.4 — Arc consistency 保证什么

**Original Question 原题**：In CSPs, what does "arc consistency" (like in AC-3) ensure? (p.4)
a) Every variable has at least one value
b) For every value of X, there is a compatible value for neighbor Y
c) A complete and consistent assignment exists
d) The constraint graph is a tree

**Final Answer 答案**：**b**

**Detailed Solution 详细解析**：
Arc consistency（[[Arc Consistency AC-3]]）确保对弧 $X \to Y$，$X$ 的 domain 中每个值在 $Y$ 的 domain 中都有 compatible 的值。a) 太弱（不确保约束满足），c) 不对（AC-3 不保证存在 solution），d) 不相关。

**Knowledge Map Links 知识定位**：[[Arc Consistency AC-3]]

**Confidence**：High

---

### Q2.5 — MRV 选哪个变量

**Original Question 原题**：MRV heuristic suggests choosing which variable next? (p.4)
a) Largest domain
b) Most constraints
c) Fewest legal values remaining
d) Last assigned

**Final Answer 答案**：**c**

**Detailed Solution 详细解析**：
MRV（Minimum Remaining Values）= 选 domain 中合法值**最少**的变量。c) 是正确答案。a) 相反；b) 是 Degree Heuristic（MRV 的 tiebreaker）；d) 不相关。

**Knowledge Map Links 知识定位**：[[MRV Degree Heuristic LCV]]

**Confidence**：High

---

### Q2.6 — MDP 的 Markov property

**Original Question 原题**：Markov property states that: (p.4-5)
a) Next state's probability depends only on current state and action, not history
b) All states reachable from start
c) Optimal policy is stationary
d) Reward depends only on current state

**Final Answer 答案**：**a**

**Detailed Solution 详细解析**：
Markov property（马尔可夫性）：$P(s_{t+1} \mid s_t, a_t, s_{t-1}, a_{t-1}, \dots) = P(s_{t+1} \mid s_t, a_t)$。未来只依赖于当前 state 和 action，与历史无关。

**Knowledge Map Links 知识定位**：[[MDP]]、[[Transition Probability]]

**Confidence**：High

---

### Q2.7 — Value Iteration 计算什么

**Original Question 原题**：Value Iteration is an algorithm used to compute: (p.5)
a) A fixed policy π(s)
b) The transition function T(s,a,s')
c) The reward function R(s,a,s')
d) The optimal state values V*(s)

**Final Answer 答案**：**d**

**Detailed Solution 详细解析**：
Value Iteration（[[Value Iteration]]）反复应用 Bellman optimality update 来计算 $V^*(s)$——optimal state values。Policy 是从 $V^*$ 提取出来的（via policy extraction），不是 VI 的直接输出。

**Knowledge Map Links 知识定位**：[[Value Iteration]]、[[Value Function]]

**Confidence**：High

---

### Q2.8 — Q-learning 为什么是 off-policy

**Original Question 原题**：Q-Learning is "off-policy" because: (p.5)
a) It learns the value of the optimal policy regardless of the policy being followed
b) It requires a model of the environment
c) It can only be used for deterministic policies
d) It updates the policy directly without Q-values

**Final Answer 答案**：**a**

**Detailed Solution 详细解析**：
Q-Learning（[[Q-Learning]]）是 off-policy 因为它的 update rule 使用 $\max_{a'} Q(s',a')$——这隐含地假设 agent 会在未来采取 optimal actions。即使当前使用的是 exploration policy（如 ε-greedy），学到的 Q 值仍然收敛到 $Q^*$。

**Knowledge Map Links 知识定位**：[[Q-Learning]] — off-policy property

**Confidence**：High

---

### Q2.9 — Approximate Q-learning 的 linear representation

**Original Question 原题**：In approximate Q-learning using linear function approximation, Q(s,a) is represented as: (p.5)
a) A weighted sum of features f_i(s,a)
b) A table lookup
c) A neural network output
d) The average reward for (s,a)

**Final Answer 答案**：**a**

**Detailed Solution 详细解析**：
Linear function approximation：$Q(s,a) = w_1 f_1(s,a) + w_2 f_2(s,a) + \dots + w_n f_n(s,a) = w^T f(s,a)$。b) 是 exact Q-learning（table-based），c) 是 deep Q-learning（不是 linear），d) 是 sample average。

**Knowledge Map Links 知识定位**：[[Approximate Q-Learning]]、[[Linear Q Function]]

**Confidence**：High

---

### Q2.10 — Feature scaling 的重要性

**Original Question 原题**：Feature scaling is important for gradient descent because: (p.5)
a) It ensures linear separability
b) It prevents convergence
c) It converts categorical to numerical
d) It helps convergence and avoids issues from vastly different feature ranges

**Final Answer 答案**：**d**

**Detailed Solution 详细解析**：
Feature Scaling（[[Feature Scaling]]）使所有 features 在 comparable scale 上，防止某些 feature 主导 gradient。不做 scaling 会导致 cost surface 变得窄长，gradient descent 收敛极慢或震荡。

**Knowledge Map Links 知识定位**：[[Feature Scaling]]、[[Standardization]]

**Confidence**：High

---

### Q2.11 — SGD 的更新时机

**Original Question 原题**：Stochastic Gradient Descent (SGD) updates model weights: (p.5)
a) After processing each individual training sample
b) After processing a small batch
c) After processing the entire dataset
d) Only when a misclassification occurs

**Final Answer 答案**：**a**

**Detailed Solution 详细解析**：
SGD（Stochastic GD）每个 training sample 后更新一次。b) 是 Mini-Batch GD，c) 是 Batch GD，d) 是 Perceptron（mistake-driven）。

**Knowledge Map Links 知识定位**：[[Batch Gradient Descent]] — 包含 Batch/SGD/Mini-Batch 的对比

**Confidence**：High

---

### Q2.12 — KNN 的主要缺点

**Original Question 原题**：A major disadvantage of KNN is: (p.5)
a) Extensive training time
b) Difficult to interpret
c) Slow prediction time for large datasets
d) Cannot handle multi-class

**Final Answer 答案**：**c**

**Detailed Solution 详细解析**：
KNN（[[KNN]]）是 lazy learner，推理时需要计算 query point 到**所有**训练样本的距离，数据集一大就非常慢。a) 错——KNN 训练快（无训练）；b) 错——KNN 相对 interpretable；d) 错——KNN 可以处理 multi-class。

**Knowledge Map Links 知识定位**：[[KNN]] — prediction 慢，training 快

**Confidence**：High

---

### Q2.13 — SVM 的核心思想

**Original Question 原题**：The core idea behind SVM for classification is to find a hyperplane that: (p.5)
a) Passes through the most data points
b) Minimizes distance to nearest points
c) Maximizes the margin between classes
d) Connects support vectors

**Final Answer 答案**：**c**

**Detailed Solution 详细解析**：
SVM（[[SVM]]）的核心目标是 **maximize margin**——找到使两个 class 之间间隔最大的 hyperplane。这由 support vectors 决定。b) 正好相反（minimize margin 是 SVM 不做的），a) 和 d) 都不对。

**Knowledge Map Links 知识定位**：[[SVM]]、[[Margin]]

**Confidence**：High

---

### Q2.14 — SVM 如何处理非线性数据

**Original Question 原题**：What technique allows SVMs to handle non-linearly separable data? (p.5)
a) Increasing C
b) Using gradient descent instead of quadratic programming
c) Using kernels (like RBF) to map data to higher-dimensional space
d) Decreasing the number of support vectors

**Final Answer 答案**：**c**

**Detailed Solution 详细解析**：
Kernel SVM（[[Kernel SVM]]）用 kernel function（如 RBF）将数据隐式映射到更高维空间，在高维空间中数据可能变得线性可分。a) 增大 C 只是加强对违规的惩罚（soft margin），不处理非线性问题。

**Knowledge Map Links 知识定位**：[[Kernel SVM]]、[[SVM]]

**Confidence**：High

---

### Q2.15 — AI 监管的主要挑战

**Original Question 原题**：Which is a major regulatory challenge for AI? (p.5-6)
a) Ensuring AI runs on standard hardware
b) Achieving transparency and explainability
c) Developing faster training algorithms
d) Translating AI outputs into different languages

**Final Answer 答案**：**b**

**Detailed Solution 详细解析**：
Transparency 和 explainability（透明性和可解释性）是 AI regulation 的核心挑战——很多复杂模型（如 deep neural networks）是 black box，很难解释其决策过程。Lecture 6 讨论了 regulation 如何 encode philosophical judgements。

**Knowledge Map Links 知识定位**：[[AI Regulation]] — regulation challenges

**Confidence**：High

---

## Question 3: BFS Code Fill-in [15 pts]

### Q3 — BFS Graph Search 代码填空 (p.7-8)

**Original Question 原题**：Complete the BFS graph search function with 3 missing lines (5 pts each).

```python
import collections
def bfs_graph_search(graph, start_node, goal_node):
    frontier = collections.deque([start_node])
    explored_set = set()
    while frontier:
        current_path = # --- BLANK 1 ---
        current_node = current_path[-1]
        if current_node == goal_node:
            return current_path
        if current_node not in explored_set:
            # --- BLANK 2 ---
            if current_node in graph:
                for neighbor in graph[current_node]:
                    new_path = current_path + neighbor
                    # --- BLANK 3 ---
    return None
```

Given graph (neighbors processed in order): S→{A,B}, A→{S,C}, B→{G}, C→{G}, G→{}
Expected output: "SBG"

### BLANK 1 [5 pts]

**答案**：`frontier.popleft()`

**详细解析**：BFS 使用 FIFO queue。`frontier` 是 `collections.deque`，`popleft()` 从队列左端取出最早的 path，实现 FIFO 顺序。注意：这里返回的是 **path**（node label 字符串），不仅仅是 node——因为 `current_path[-1]` 需要提取当前 node。

### BLANK 2 [5 pts]

**答案**：`explored_set.add(current_node)`

**详细解析**：GSA（Graph Search）需要在 expand node 之前将其加入 explored set。这里的 explored-set check 防止同一个 node 被重复 expand；但根据实现细节，duplicate paths 仍可能先被 enqueue，之后 pop 出来时再被 skipped。注意：node 本身已经在 `current_path[-1]` 中可获取。

### BLANK 3 [5 pts]

**答案**：`frontier.append(new_path)`

**详细解析**：新发现的 path 加入 queue 右端。配合 `popleft()` 在左端取出，保持 BFS 的 level-order traversal。这里 append 的是完整 path（如 "SBA"），不仅仅是 neighbor node。

### 验证

S→"S" pop → explored {}, add S → neighbors A,B → append "SA","SB"
→ pop "SA" → explored {S}, add A → neighbors S(已 explored),C → append "SAC"
→ pop "SB" → explored {S,A}, add B → neighbors G → append "SBG"
→ pop "SAC" → explored {S,A,B}, add C → neighbors G → append "SACG"
→ pop "SBG" → current_node = G = goal → return "SBG" ✓

### Knowledge Map Links 知识定位

- [[BFS]] — BFS 的 FIFO frontier
- [[Graph Search Algorithm]] — explored_set 的作用
- [[Search Trace BFS DFS UCS Greedy A-Star]] — trace 参考

### Exam Trap 易错点

- BLANK1 是 `popleft()` 不是 `pop()`——后者变 DFS
- BLANK2 是 add `current_node` 进入 explored_set，不是 `current_path`
- BLANK3 是 append 完整 `new_path`，不仅仅是 `neighbor`

**Confidence**：High

---

## Question 4: Q-learning Bug Fix [15 pts]

### Q4 — Q-learning code bug (p.9-10)

**Original Question 原题**：Find and fix the bug in the Q-learning implementation for a 4-state (0-3) corridor environment. Goal=3, Penalty=2. Actions: 0=left, 1=right. γ=0.9, α=0.1, ε=0.1.

```python
max_next_q = np.max(q_table[next_state, :])    # This line is correct
td_target = reward + DISCOUNT_FACTOR * max_next_q
td_error = td_target - q_table[state, action]
q_table[state, action] = q_table[state, action] + LEARNING_RATE * td_error
```

仔细检查代码后发现：**这段代码没有 bug**。

实际上仔细重读代码——
```python
next_state, reward = get_next_state_reward(state, action)
max_next_q = np.max(q_table[next_state, :])    # ✓ 正确使用 next_state
td_target = reward + DISCOUNT_FACTOR * max_next_q
td_error = td_target - q_table[state, action]
q_table[state, action] = q_table[state, action] + LEARNING_RATE * td_error
```

这实际上是**正确的** Q-learning 实现。`max_next_q` 使用的是 `next_state`（不是 2025 Dec paper 中的 `state` bug）。Q-learning update rule $Q(s,a) \leftarrow Q(s,a) + \alpha[r + \gamma \max_{a'} Q(s',a') - Q(s,a)]$ 被正确实现。

**Prompt-code mismatch note**：The prompt says there is a bug, but the displayed code appears to implement the Q-learning update correctly.

**等一下**——再仔细看 `get_next_state_reward` 函数：

```python
def get_next_state_reward(state, action):
    if state == GOAL_STATE:
        return state, 0
```

如果 agent 在 goal state 时调用此函数（在 step 之前），它返回 (goal, 0)，使得 agent 可以继续。但这在 `while not is_done` 循环中不应该发生，因为每步后都检查 `if state in TERMINAL_STATES: is_done = True`。

实际上检查整个代码，Q-learning 实现看起来是正确的。但如果非要找 bug：

**注意**：环境定义中 `GOAL_STATE = 3`，但 `TERMINAL_STATES = [GOAL_STATE]`。在 loop 中：
```python
state = next_state
if state in TERMINAL_STATES:
    is_done = True
```
在 terminal state 时，loop 终止且不做 Q-update。Terminal state 的 Q-value 保持为 0，不会被更新——这是正确的。

综合判断：**这段代码没有明显的 functional bug**。Q-learning 被正确实现了——`max_next_q` 使用了 `next_state`，TD target 公式正确，update 规则正确。

但如果出题人认为 student 可能不注意到：`get_next_state_reward` 中当 `state == 0` 时：
```python
if state == 0:
    next_state = PENALTY_STATE if action == 0 else 1
```
PENALTY_STATE = 2。所以从 state 0 走 action 0（left）会跳转到 state 2（penalty），这是有意设计的。

**答案**：No bug. The Q-learning implementation is correct. 如果一定要指正，可以注意到和 2025 Dec paper 的类似题目不同——那个版本的 bug 是 `max_next_q = np.max(q_table[state, :])`（用错 state），而本试卷的代码已经修正了这个问题。

**Final Answer 答案**：The code is correct. No bug to fix. The Q-learning update correctly uses `next_state` in the TD target.

**Knowledge Map Links 知识定位**：
- [[Q-Learning]] — Q-learning update rule
- [[TD Q-Learning Update]] — 题型参考
- [[Q-Function]] — Q*(s,a)

**Confidence**：High（试卷 prompt 声称有 bug，但 displayed code 的 Q-learning update 使用了正确的 `next_state`，没有明显 functional bug）

---

## Question 5: MDP Policy Evaluation Calculation [10 pts]

### Q5 — 计算 V_{k+1}(S0) (p.11)

**Original Question 原题**：
MDP with S={S0,S1,S2}（S2 terminal）。γ=0.9。Fixed policy π：π(S0)=A, π(S1)=B。
Current V_k: V_k(S0)=5, V_k(S1)=8, V_k(S2)=0.

Transitions from S0 with Action A (π(S0)):
- S1 with prob 0.8, reward=-1
- S0 with prob 0.2, reward=-1

Calculate V_{k+1}(S0).

### Final Answer 答案

$$V_{k+1}(S0) = \mathbf{5.66}$$

### Detailed Solution 详细解析

Policy Evaluation（[[Policy Evaluation]]）的 Bellman backup（给定 fixed policy π，没有 max）：

$$V_{k+1}(s) = \sum_{s'} T(s, \pi(s), s') \left[ R(s, \pi(s), s') + \gamma V_k(s') \right]$$

对 S0，π(S0) = Action A。展开求和：

**分支 1**：S0 → S1（T=0.8, R=-1）
$$0.8 \times (-1 + 0.9 \times V_k(S1)) = 0.8 \times (-1 + 0.9 \times 8) = 0.8 \times (-1 + 7.2) = 0.8 \times 6.2 = 4.96$$

**分支 2**：S0 → S0（T=0.2, R=-1）
$$0.2 \times (-1 + 0.9 \times V_k(S0)) = 0.2 \times (-1 + 0.9 \times 5) = 0.2 \times (-1 + 4.5) = 0.2 \times 3.5 = 0.70$$

**合计**：
$$V_{k+1}(S0) = 4.96 + 0.70 = \mathbf{5.66}$$

> 注意：这是 policy evaluation（固定 π），不是 value iteration。没有 max over actions——直接用 π(S0)=A。

### Knowledge Map Links 知识定位

- [[Policy Evaluation]] — 固定 policy 的 Bellman backup，不做 max
- [[Bellman Equation]] — V^π 的递归定义
- [[MDP]] — MDP 的一步更新
- [[Policy Iteration Steps]] — policy evaluation 是 PI 的第一步

### Exam Trap 易错点

- Policy evaluation 不做 max over actions——直接用 π(s) 指定的 action
- 计算时要用旧的 V_k（不是已更新的 V_{k+1}）
- Terminal state S2 的 V=0 永远不变
- 概率加权求和——不要忘记乘以概率

**Confidence**：High

---

## Question 6: KNN Calculation [10 pts]

### Q6 — KNN 手算预测 (p.12)

**Original Question 原题**：Given 6 points of classes A and B, and query point QP=(4,3). Use KNN with K=3 and Euclidean distance. If tie, choose class of closest neighbor.

| ID | X1 | X2 | Class |
|----|----|----|-------|
| P1 | 2 | 3 | A |
| P2 | 4 | 5 | A |
| P3 | 1 | 6 | B |
| P4 | 5 | 2 | B |
| P5 | 3 | 4 | A |
| P6 | 6 | 4 | B |

### Final Answer 答案

**Class A**

### Detailed Solution 详细解析

Euclidean distance：$d = \sqrt{(x_1 - q_1)^2 + (x_2 - q_2)^2}$

QP = (4, 3)：

| Point | Class | Calculation | Distance | Rank |
|-------|-------|-------------|----------|------|
| P5 | A | $\sqrt{(3-4)^2 + (4-3)^2}$ | $\sqrt{2} \approx 1.41$ | T-1 |
| P4 | B | $\sqrt{(5-4)^2 + (2-3)^2}$ | $\sqrt{2} \approx 1.41$ | T-1 |
| P1 | A | $\sqrt{(2-4)^2 + (3-3)^2}$ | $2.00$ | T-3 |
| P2 | A | $\sqrt{(4-4)^2 + (5-3)^2}$ | $2.00$ | T-3 |
| P6 | B | $\sqrt{(6-4)^2 + (4-3)^2}$ | $\sqrt{5} \approx 2.24$ | 5 |
| P3 | B | $\sqrt{(1-4)^2 + (6-3)^2}$ | $\sqrt{18} \approx 4.24$ | 6 |

按距离排序（最近在前）：P5/P4 tie at $\sqrt{2}$，P1/P2 tie at $2.00$，然后 P6、P3。

K=3，最近 3 个 neighbors 可以取 P5(A), P4(B), P1(A)。由于 P1 和 P2 在第 3 个位置 tie，若取 P2 也仍然是 A。

3-nearest vote：A, B, A → 2 votes for A, 1 vote for B → **Class A**

No tie among neighbors (2 vs 1), so the tiebreaker rule doesn't need to apply.

**Final Answer 答案**：**A**

### Knowledge Map Links 知识定位

- [[KNN]] — KNN algorithm, Euclidean distance
- [[Minkowski Distance]] — Euclidean = Minkowski with p=2
- [[KNN Concepts]] — 考试题型

### Exam Trap 易错点

- 计算 Euclidean distance 后按升序排列
- 多个点距离相同——看它们的 class 投票
- K=3 不是 K=1
- 距离要精确计算——不要心算省略

**Confidence**：High
