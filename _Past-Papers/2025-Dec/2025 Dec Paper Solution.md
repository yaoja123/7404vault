---
tags:
  - comp7404
  - past-paper
  - solution
---

# 2025 Dec Paper Solution

## Paper Metadata 试卷信息

| 字段 | 内容 |
|------|------|
| Course | COMP7404 Computational Intelligence and Machine Learning |
| Date | 2025-12-19 |
| Duration | 2 hours（下午 6:30 - 8:30） |
| Total marks | 100 |
| Format | Closed book |
| Marking | Q1: +1 / -1 / 0, min 0; Q2: +2 / 0; Q3-Q5: partial credit |

---

## Question 1: True/False [20 marks, 每题 1 分]

对于每道 T/F 题：正确 +1，错误 -1，不答 0。本大题最低 0 分。

### Q1.1 — UCS optimality

**Original Question 原题**：Uniform-Cost Search（一致代价搜索）保证在所有 action costs strictly positive 时找到最优解。

**Final Answer 答案**：**T（正确）**

**Detailed Solution 详细解析**：
UCS（[[UCS]]）使用 priority queue 按 path cost $g(n)$ 展开 node。当所有 step costs 严格为正时，costs 非负，第一次从 frontier 中 pop 出的 goal node 对应的路径一定是最优的。因为队列中所有其他路径的累积 cost 至少等于当前的 $g$。这是 UCS 的 optimality guarantee。

**Knowledge Map Links 知识定位**：
- [[UCS]] — UCS 的性质：对非负 step costs 保证 optimal
- [[Uninformed Search]] — 三种盲搜算法的对比表
- [[Search Algorithm Properties]] — 考试题型中的算法性质对比

**Lecture Coverage 覆盖度**：Covered ✅

**Exam Trap 易错点**：
- 不要把 UCS 和 BFS 混淆：BFS 只在等 cost 时 optimal；UCS 在非负不等 cost 时也 optimal
- "strictly positive" 确保了没有零 cost 或负 cost 的问题

**Confidence**：High

---

### Q1.2 — Admissible heuristic 的定义

**Original Question 原题**：如果 heuristic $h(n)$ 小于或等于从 $n$ 到任意可达 goal state 的最优路径 cost，则 $h(n)$ 是 admissible。

**Final Answer 答案**：**T（正确）**

**Detailed Solution 详细解析**：
这是 admissible heuristic 的标准定义：$0 \le h(n) \le h^*(n)$，其中 $h^*(n)$ 是从 $n$ 到最近 goal 的 true optimal cost。Admissible = 永不高估。

**Knowledge Map Links 知识定位**：
- [[Heuristic]] — admissibility 的定义
- [[A-Star Search]] — A* 的最优性条件
- [[A-Star Optimality]] — 考试题型

**Lecture Coverage 覆盖度**：Covered ✅

**Exam Trap 易错点**：
- Admissible = 不高估，不是"尽可能精确"
- 低估再多也没关系，只要不超就行

**Confidence**：High

---

### Q1.3 — Admissible 是否蕴含 consistency

**Original Question 原题**：如果启发式函数是可采纳的，则它必然满足三角不等式 $h(n) \le c(n,n') + h(n')$。

**Final Answer 答案**：**F（错误）**

**Detailed Solution 详细解析**：
Admissibility 和 consistency 是两个不同的性质。Consistency（也称 monotonicity）要求 $h(n) \le c(n,n') + h(n')$。Consistency 蕴含 admissibility，但 admissibility 不蕴含 consistency。反例：设 $h(A)=5$, $h(B)=1$, $c(A,B)=1$，$h(A) \le h^*(A)$ 成立，但 $h(A) = 5 > c(A,B) + h(B) = 2$，所以 admissible 但 not consistent。

**Knowledge Map Links 知识定位**：
- [[Heuristic]] — admissibility vs consistency 的区别
- [[A-Star Optimality]] — TSA-A* 需要 admissible，GSA-A* 需要 consistent

**Lecture Coverage 覆盖度**：Covered ✅

**Exam Trap 易错点**：
- 混淆 admissibility 和 consistency 的 implication 方向：consistency → admissibility，反过来不成立

**Confidence**：High

---

### Q1.4 — Greedy best-first search 的最优性

**Original Question 原题**：Greedy best-first search 使用 admissible heuristic 时保证找到最优解。

**Final Answer 答案**：**F（错误）**

**Detailed Solution 详细解析**：
Greedy Best-First Search（[[Greedy Best-First Search]]）只使用 $h(n)$ 来选择展开哪个 node，完全忽略了已经积累的 path cost $g(n)$。即使 heuristic 是 admissible 的，greedy search 也可能被误导，找到 suboptimal 的路径。只有 A*（$f(n) = g(n) + h(n)$）在 admissible heuristic 下保证 optimality。

**Knowledge Map Links 知识定位**：
- [[Greedy Best-First Search]] — Optimal? 否
- [[A-Star Search]] — A* 才保证 optimality
- [[Informed Search]] — Greedy vs A* 的对比

**Lecture Coverage 覆盖度**：Covered ✅

**Exam Trap 易错点**：
- "Informed" 不等于 "optimal" — Greedy 是有信息的（informed），但不 optimal

**Confidence**：High

---

### Q1.5 — Arc consistency 可以检测无解

**Original Question 原题**：在 CSP 中强制弧一致性可以从变量域中移除值，甚至在变量被完全赋值之前就能检测到 CSP 无解。

**Final Answer 答案**：**T（正确）**

**Detailed Solution 详细解析**：
AC-3（[[Arc Consistency AC-3]]）在 enforce arc consistency 时，如果任何一个 variable 的 domain 变为空（empty domain），说明没有赋值能满足所有 constraint，CSP 无解——而且这是在 backtracking search 开始之前就能检测到的。这正是 constraint propagation 的核心优势。

**Knowledge Map Links 知识定位**：
- [[Arc Consistency AC-3]] — revise 函数和 empty domain 检测
- [[CSP]] — constraint propagation 的概念
- [[CSP Solving Pipeline]] — BT + AC-3 组合流程

**Lecture Coverage 覆盖度**：Covered ✅

**Exam Trap 易错点**：
- Empty domain ≠ backtrack——它意味着整个 CSP 无解，不只是当前分支

**Confidence**：High

---

### Q1.6 — MRV 的定义

**Original Question 原题**：用于变量排序的 MRV 启发式选择当前 domain 中合法值最多的变量。

**Final Answer 答案**：**F（错误）**

**Detailed Solution 详细解析**：
MRV（Minimum Remaining Values）选择 domain 中剩余合法值 **最少** 的变量，不是最多。直觉：选最难满足的变量先赋值（fail-fast），从而减小 search tree 的 branching factor。

**Knowledge Map Links 知识定位**：
- [[MRV Degree Heuristic LCV]] — MRV = Minimum Remaining Values，最少剩余值

**Lecture Coverage 覆盖度**：Covered ✅

**Exam Trap 易错点**：
- "Minimum" = 最少，不是最多。名字本身已经包含了正确含义

**Confidence**：High

---

### Q1.7 — Minimax 加常数不改变策略

**Original Question 原题**：在零和博弈中，给所有玩家的所有 terminal utility 加上同一个常数不会改变 minimax 策略的最优性。

**Final Answer 答案**：**T（正确）**

**Detailed Solution 详细解析**：
Minimax（[[Minimax]]）只使用比较操作（max 和 min）来做决策。给所有 terminal utility 加上常数 $c$，所有 leaf value 平移 $c$，所有内部 node 的 value 也平移 $c$。因为所有值同时平移，相对顺序不变，所以 root 的 argmax 选择不变，optimal strategy 不变。

**Knowledge Map Links 知识定位**：
- [[Minimax]] — minimax 只依赖相对比较
- [[Adversarial Search]] — 零和博弈的基本性质

**Lecture Coverage 覆盖度**：Covered ✅（但 vault 未显式提到 affine invariance，建议 strengthen）

**Exam Trap 易错点**：
- 加常数改变 absolute values 但不改变 relative ordering——因此不影响决策

**Confidence**：High

---

### Q1.8 — Alpha-beta pruning 保持 root value

**Original Question 原题**：无论 game tree children 的排列顺序如何，alpha-beta pruning 都保持根节点正确的 minimax 值。

**Final Answer 答案**：**T（正确）**

**Detailed Solution 详细解析**：
Alpha-Beta Pruning（[[Alpha-Beta Pruning]]）返回和 full minimax 完全相同的 root minimax value。children 的排序影响剪枝数量（好的排序可以剪更多），但不影响 root 最终结果的正确性。最坏情况（完全不剪枝）下 alpha-beta 退化为 full minimax。

**Knowledge Map Links 知识定位**：
- [[Alpha-Beta Pruning]] — root value 不变
- [[Minimax]] — 基础的 minimax 算法

**Lecture Coverage 覆盖度**：Covered ✅

**Exam Trap 易错点**：
- Ordering 影响的是 pruning 的 **数量**，不是 root value 的 **正确性**
- 但中间 node 被剪枝后的值可能不准确

**Confidence**：High

---

### Q1.9 — Discount factor 接近 0

**Original Question 原题**：在带折扣的 MDP 中，discount factor 接近 0 会使 agent 主要关注即时奖励。

**Final Answer 答案**：**T（正确）**

**Detailed Solution 详细解析**：
$\gamma \approx 0$ 时，$\gamma^k$ 随着 $k$ 增加急速衰减——未来 reward 在经过几步之后对 return 的贡献几乎为零。Agent 的 optimal policy 会优先考虑 immediate rewards，不管长远后果。

**Knowledge Map Links 知识定位**：
- [[Discount Factor]] — $\gamma = 0$：agent 只关心 immediate reward
- [[Utility]] — discounted utility 的定义

**Lecture Coverage 覆盖度**：Covered ✅

**Exam Trap 易错点**：
- $\gamma \to 0$ = 短视，$\gamma \to 1$ = 有远见

**Confidence**：High

---

### Q1.10 — Value iteration 的收敛性

**Original Question 原题**：对于任何 discount factor $0 \le \gamma \le 1$ 的有限 MDP，反复应用 Bellman optimality update（value iteration）收敛到 optimal value function。

**Final Answer 答案**：**F（错误）**

**Detailed Solution 详细解析**：
Value Iteration（[[Value Iteration]]）在 $\gamma < 1$ 时对任何有限 MDP 收敛。但当 $\gamma = 1$（undiscounted）时，如果没有 terminal states 来保证 episode 终止，value function 可能发散到无穷大。题目说的 "$0 \le \gamma \le 1$" 包含了 $\gamma = 1$，所以不总是成立。

**Knowledge Map Links 知识定位**：
- [[Value Iteration]] — 收敛条件
- [[Discount Factor]] — $\gamma$ 对收敛的影响
- [[MDP]] — MDP 的收敛性

**Lecture Coverage 覆盖度**：Covered ✅

**Exam Trap 易错点**：
- $\gamma = 1$ 的 undiscounted infinite-horizon MDP 不一定收敛
- VI 通常要求 $\gamma < 1$ 才保证收敛

**Confidence**：High

---

### Q1.11 — Off-policy 不等于 same policy

**Original Question 原题**：在 off-policy RL 中，用于生成经验的 behavior policy 必须和正在学习 value 的 target policy 相同。

**Final Answer 答案**：**F（错误）**

**Detailed Solution 详细解析**：
Off-policy learning 的 defining feature 就是 behavior policy 和 target policy **不同**。Behavior policy（如 $\varepsilon$-greedy）用于探索和生成样本；target policy（如 greedy）是我们想学的最优策略。如果两者相同，那是 on-policy（如 SARSA）。Q-Learning 是经典的 off-policy 算法。

**Knowledge Map Links 知识定位**：
- [[Q-Learning]] — off-policy：behavior policy 可以 different from learned policy
- [[Exploration vs Exploitation]] — off-policy 的动机

**Lecture Coverage 覆盖度**：Covered ✅

**Exam Trap 易错点**：
- Off-policy ≠ same policy——"off" 意味着可以"偏离" target policy 来探索

**Confidence**：High

---

### Q1.12 — Q-learning 是 model-free 还是 model-based

**Original Question 原题**：Q-learning 是 model-based 强化学习算法，因为它显式学习环境的转移概率 T(s,a,s')。

**Final Answer 答案**：**F（错误）**

**Detailed Solution 详细解析**：
Q-Learning（[[Q-Learning]]）是 **model-free** 算法。它不学习 $T(s,a,s')$ 或 reward function，直接用 TD update $Q(s,a) \leftarrow Q(s,a) + \alpha[r + \gamma \max_{a'} Q(s',a') - Q(s,a)]$ 从 sampled transitions 学习。Model-based 算法（如 Dyna-Q）会先估计 T 和 R 再求解。

**Knowledge Map Links 知识定位**：
- [[Q-Learning]] — sample-based, model-free
- [[Model-Free Learning]] — 不显式学习 T 和 R
- [[Model-Based Learning]] — 先学 T 和 R 再解 MDP

**Lecture Coverage 覆盖度**：Covered ✅

**Exam Trap 易错点**：
- Q-learning 不需要 model（T, R）就能学习——这就是它"model-free"的含义

**Confidence**：High

---

### Q1.13 — Epsilon-greedy 的 exploit/explore

**Original Question 原题**：$\varepsilon$-greedy 中，更小的 $\varepsilon$ 通常导致更多 exploitation 和更少 exploration。

**Final Answer 答案**：**T（正确）**

**Detailed Solution 详细解析**：
[[Epsilon-Greedy]]：以概率 $1-\varepsilon$ exploit（选 greedy action），以概率 $\varepsilon$ explore（随机选）。$\varepsilon$ 越小 → exploitation 概率 $1-\varepsilon$ 越大 → 更多 exploitation，更少 exploration。

**Knowledge Map Links 知识定位**：
- [[Epsilon-Greedy]] — $\varepsilon$ 控制 explore/exploit 平衡
- [[Exploration vs Exploitation]] — explore vs exploit 的 tradeoff

**Lecture Coverage 覆盖度**：Covered ✅

**Exam Trap 易错点**：
- $\varepsilon$ = exploration probability，不是 exploitation

**Confidence**：High

---

### Q1.14 — Perceptron 是否可微

**Original Question 原题**：Perceptron 使用可微的激活函数，从而可以用梯度下降训练。

**Final Answer 答案**：**F（错误）**

**Detailed Solution 详细解析**：
Perceptron（[[Perceptron]]）使用 **step（Heaviside）activation function**，输出 $\text{sign}(z)$ 或 threshold。这个函数在 0 处不可微（non-differentiable），其他地方 gradient 为 0。Perceptron 的 learning rule 是 mistake-driven：$\Delta w_j = \eta(y - \hat{y})x_j$，不是 gradient descent。**Adaline** 才使用 differentiable linear activation + gradient descent。

**Knowledge Map Links 知识定位**：
- [[Perceptron]] — threshold activation, mistake-driven update
- [[Adaline]] — differentiable linear activation, gradient descent
- [[Perceptron vs Adaline]] — 关键区别

**Lecture Coverage 覆盖度**：Covered ✅（但建议 strengthen：显式标注 "not differentiable"）

**Exam Trap 易错点**：
- Perceptron 不能 gradient descent——update 是 discrete 的（对/错驱动的）
- 把 Perceptron 的激活函数和 Adaline/Logistic Regression 的混淆

**Confidence**：High

---

### Q1.15 — Logistic regression 输出 = 概率

**Original Question 原题**：Logistic regression 对给定输入的输出是介于 0 和 1 之间的值，可以解释为正类的估计概率。

**Final Answer 答案**：**T（正确）**

**Detailed Solution 详细解析**：
Logistic Regression（[[Logistic Regression]]）对线性 score $z = w^T x + b$ 应用 sigmoid 函数：$\phi(z) = \frac{1}{1+e^{-z}} \in (0,1)$。输出值可以被解释为 $P(y=1 \mid x)$——正类的 estimated probability。

**Knowledge Map Links 知识定位**：
- [[Logistic Regression]] — sigmoid 输出 probability
- [[Sigmoid Function]] — $\phi(z) \in (0,1)$

**Lecture Coverage 覆盖度**：Covered ✅

**Exam Trap 易错点**：
- Output 是 probability，不是 class label——还需要 threshold 来分类

**Confidence**：High

---

### Q1.16 — 增大 learning rate 是否总加速收敛

**Original Question 原题**：增大梯度下降中的 learning rate 总能加速收敛。

**Final Answer 答案**：**F（错误）**

**Detailed Solution 详细解析**：
Learning rate $\eta$ 有 optimal range。太小 → 收敛慢；太大 → 可能 overshoot、oscillate、甚至 diverge。题目说"always speeds up"——使用绝对词"always"使其 unconditionally false。

**Knowledge Map Links 知识定位**：
- [[Batch Gradient Descent]] — learning rate 过大会发散
- [[Feature Scaling]] — scaling 有助于稳定 gradient descent

**Lecture Coverage 覆盖度**：Covered ✅

**Exam Trap 易错点**：
- "增大"不等于"变好"——存在一个 sweet spot

**Confidence**：High

---

### Q1.17 — KNN 的 inference cost

**Original Question 原题**：KNN 的推理成本很低，因为所有必要计算都在训练阶段完成。

**Final Answer 答案**：**F（错误）**

**Detailed Solution 详细解析**：
KNN（[[KNN]]）是 lazy learner。训练阶段几乎不计算（只存储数据）。**所有**计算发生在 inference 阶段：需要计算 query point 到所有训练样本的距离、排序、找 k 近邻。所以 KNN 的 training cost 低，inference cost 高——和题目说的正好相反。

**Knowledge Map Links 知识定位**：
- [[KNN]] — Training: 无；Prediction: 慢

**Lecture Coverage 覆盖度**：Covered ✅

**Exam Trap 易错点**：
- Lazy learning = 不训练但预测慢——不要记反了

**Confidence**：High

---

### Q1.18 — 移除非 support vectors 不影响 SVM boundary

**Original Question 原题**：在训练好的 SVM 中，移除任何非 support vector 训练样本不会改变最终决策边界。

**Final Answer 答案**：**T（正确）**

**Detailed Solution 详细解析**：
SVM（[[SVM]]）的解只依赖 support vectors（$\alpha_i > 0$ 的点）。非 support vectors（$\alpha_i = 0$）不参与 decision function $f(x) = \sum \alpha_i y_i K(x_i, x) + b$ 的计算。移除它们 boundary 不变。

**Knowledge Map Links 知识定位**：
- [[Support Vector]] — 只有 SVs 决定 boundary
- [[SVM]] — SVM 解的稀疏性

**Lecture Coverage 覆盖度**：Covered ✅

**Exam Trap 易错点**：
- SVs 是"撑起"boundary 的点——其他点无关

**Confidence**：High

---

### Q1.19 — Hard-margin SVM 的处理能力

**Original Question 原题**：即使数据不是线性可分的，也可以成功训练 hard-margin SVM。

**Final Answer 答案**：**F（错误）**

**Detailed Solution 详细解析**：
Hard-margin SVM 要求所有训练点正确分类 **且** 在 margin 之外（$y^{(i)}(w^T x^{(i)} + w_0) \ge 1$）。如果数据非线性可分，这些 constraints 无法同时满足，优化问题无 feasible solution。必须使用 soft-margin SVM（introduce slack variables $\xi_i$）。

**Knowledge Map Links 知识定位**：
- [[Hard Margin vs Soft Margin]] — hard margin 需要 linearly separable
- [[SVM]] — SVM 的分类

**Lecture Coverage 覆盖度**：Covered ✅

**Exam Trap 易错点**：
- Hard margin 要求线性可分——实际上大多数数据都不是，所以要 soft margin

**Confidence**：High

---

### Q1.20 — Fully grown decision tree 的 variance

**Original Question 原题**：完全生长的决策树（生长至所有叶节点纯度高）通常具有高方差。

**Final Answer 答案**：**T（正确）**

**Detailed Solution 详细解析**：
Decision Tree（[[Decision Tree]]）如果生长到所有 leaf nodes 都 pure（每个 leaf 只含同一类样本），会完美拟合训练数据——这就是 overfitting。树学会了训练数据的 noise 和 idiosyncrasy。小的训练数据变化会导致树的结构完全不同，这正是 **high variance** 的特征。解决方案是 pruning（剪枝）或限制 max_depth。

**Knowledge Map Links 知识定位**：
- [[Decision Tree]] — 过深的树 overfit
- [[Bias-Variance Tradeoff]] — 复杂模型 = high variance
- [[Overfitting vs Underfitting]] — overfitting 的表现

**Lecture Coverage 覆盖度**：Covered ✅

**Exam Trap 易错点**：
- "Pure leaves" 听起来好，但对 generalization 是坏事（overfitting）

**Confidence**：High

---

## Question 2: MCQ [30 marks, 每题 2 分]

### Q2.1 — Decision tree 的正确说法

**Original Question 原题**：Which statement about decision trees is correct?
a) Always produce linear decision boundaries
b) Guarantee globally optimal splits at each node
c) Greedily select splits based on a chosen impurity measure
d) Prevent overfitting without pruning

**Final Answer 答案**：**c**

**Detailed Solution 详细解析**：
Decision Tree（[[Decision Tree]]）在每个 node 用 greedy 方式选择 split：评估所有候选 split，选 Information Gain 最大的。这是 locally optimal，不是 globally optimal。

- a) 错：DT 产生 axis-aligned piecewise constant boundary，不是 linear
- b) 错：split 是 greedy 的（locally optimal），不能保证 globally optimal
- d) 错：无 pruning 的 DT 极易 overfit

**Knowledge Map Links 知识定位**：[[Decision Tree]]、[[Gini Impurity]]、[[Information Gain]]

**Exam Trap 易错点**：Greedy ≠ globally optimal

**Confidence**：High

---

### Q2.2 — Q-learning 为什么不需要环境模型

**Original Question 原题**：Why does Q-learning not require an environment model?

**Final Answer 答案**：**d) It directly learns expected returns from sampled transitions**

**Detailed Solution 详细解析**：
Q-Learning（[[Q-Learning]]）是 model-free 的——它直接用 sampled transitions $(s,a,r,s')$ 做 TD update：$Q(s,a) \leftarrow Q(s,a) + \alpha[r + \gamma \max_{a'} Q(s',a') - Q(s,a)]$。不需要学习或使用 $T(s,a,s')$ 或 reward model。

**Knowledge Map Links 知识定位**：[[Q-Learning]]、[[Model-Free Learning]]

**Exam Trap 易错点**：Model-free ≠ 不需要数据——是说不显式建模 T/R

**Confidence**：High

---

### Q2.3 — Q*(s,a) 的定义

**Original Question 原题**：Which correctly defines Q*(s,a) in reinforcement learning?

**Final Answer 答案**：**c) The expected return when taking action a in state s and then following the optimal policy**

**Detailed Solution 详细解析**：
$Q^*(s,a)$（optimal action-value function）定义为：在 state $s$ 执行 action $a$，**之后**遵循 optimal policy $\pi^*$ 所能获得的 expected discounted cumulative reward。$Q^*(s,a) = \max_\pi \mathbb{E}[\sum_t \gamma^t r_t \mid s_0=s, a_0=a, \pi]$。

**Knowledge Map Links 知识定位**：[[Q-Function]] — "在 s 先做 a，之后最优地走"

**Exam Trap 易错点**：$Q^*(s,a)$ 不是 single-step reward，是 cumulative return

**Confidence**：High

---

### Q2.4 — Successor function 的定义

**Original Question 原题**：In a search problem, what does the successor function specify?

**Final Answer 答案**：**a) The available actions from a state and the resulting next states**

**Detailed Solution 详细解析**：
Successor function（后继函数）$\text{successors}(s)$ 返回 state $s$ 的所有可用 action 以及对应的 resulting next states（和可能的 costs）。它定义了 search problem 的 dynamics。

**Knowledge Map Links 知识定位**：[[Search Problem]] — Transition model 部分

**Exam Trap 易错点**：Successor function 包含 action + next state + cost，不只是 next state

**Confidence**：High

---

### Q2.5 — Random Forest 为什么减少过拟合

**Original Question 原题**：One reason Random Forest reduces overfitting compared to a single decision tree is:

**Final Answer 答案**：**d) It averages the predictions of many decorrelated trees**

**Detailed Solution 详细解析**：
Random Forest（[[Random Forest]]）通过两个随机性来源使多棵树 decorrelated：bootstrap sampling（每棵树用不同的数据子集）和 random feature subsets（每个 split 随机选部分 features）。然后 average（regression）或 majority vote（classification）来降低 variance。

**Knowledge Map Links 知识定位**：[[Random Forest]]、[[Bias-Variance Tradeoff]]

**Exam Trap 易错点**：
- RF 中的每棵树通常是 deep 的（high variance individually）
- 每个 tree 用 **different** bootstrap sample，不是同一个

**Confidence**：High

---

### Q2.6 — Bellman policy evaluation 计算什么

**Original Question 原题**：In MDPs, what does the Bellman policy evaluation equation compute for a fixed policy π?

**Final Answer 答案**：**b) The expected return from each state when following π**

**Detailed Solution 详细解析**：
Bellman Policy Evaluation（[[Policy Evaluation]]）计算 $V^\pi(s)$：从 state $s$ 出发遵循 policy $\pi$ 所能获得的 expected return。公式：$V^\pi(s) = \sum_{s'} T(s,\pi(s),s')[R + \gamma V^\pi(s')]$。注意没有 max——这是 evaluate，不是 optimize。

**Knowledge Map Links 知识定位**：[[Policy Evaluation]]、[[Bellman Equation]]

**Exam Trap 易错点**：
- Policy evaluation ≠ value iteration——前者没有 max
- 评价（evaluate）和优化（optimize）的区别

**Confidence**：High

---

### Q2.7 — 偏置项的作用

**Original Question 原题**：In linear regression, what is the role of the bias term?

**Final Answer 答案**：**a) It enables the model to fit data that does not pass through the origin**

**Detailed Solution 详细解析**：
如果没有 bias term（$y = w^T x$），decision boundary 或 regression line 必须经过原点。加上 bias $b$（$y = w^T x + b$）后，hyperplane 可以平移到任意位置，拟合不过原点的数据。没有 bias 会导致 high bias（underfitting）。

**Knowledge Map Links 知识定位**：[[Linear Classifier]] — $z = w^T x + b$

**Exam Trap 易错点**：Bias term 不是关于"偏见"——是数学上的截距

**Confidence**：High

---

### Q2.8 — Consistent heuristic 的单调性

**Original Question 原题**：For A* search, when does using a consistent heuristic guarantee that nodes never need to be re-expanded?

**Final Answer 答案**：**c) Always, because a consistent heuristic guarantees monotonicity**

**Detailed Solution 详细解析**：
Consistent heuristic（[[Heuristic]]）满足 $h(n) \le c(n,n') + h(n')$。这保证了 $f$ 值沿任意路径 non-decreasing（monotonicity）：$f(n') = g(n') + h(n') = g(n) + c(n,n') + h(n') \ge g(n) + h(n) = f(n)$。因此 node 第一次被 pop 时就找到了最优路径，无需 re-expand。

**Knowledge Map Links 知识定位**：[[Heuristic]]、[[A-Star Search]]、[[A-Star Optimality]]

**Exam Trap 易错点**：Consistency 保证的是"不需要 reopen nodes"，不一定保证"最快求解"

**Confidence**：High

---

### Q2.9 — Mini-Batch Gradient Descent

**Original Question 原题**：Which optimization method updates model parameters using only a subset of training data at each step?

**Final Answer 答案**：**b) Mini-Batch Gradient Descent**

**Detailed Solution 详细解析**：
- Batch GD：使用全部数据每步更新一次
- Mini-Batch GD：使用一个 subset（如 32/64 个样本）每步更新一次
- SGD：使用 1 个样本每步更新一次
- Newton's Method：二阶方法，使用全部数据但计算 Hessian

**Knowledge Map Links 知识定位**：[[Batch Gradient Descent]] — 包含 batch/SGD/mini-batch 对比

**Exam Trap 易错点**：
- Batch GD = all data；SGD = 1 sample；Mini-Batch = subset——区分清楚

**Confidence**：High

---

### Q2.10 — KNN 为什么需要 feature scaling

**Original Question 原题**：Why is feature scaling important when using KNN?

**Final Answer 答案**：**c) It prevents features with larger numeric ranges from dominating the distance metric**

**Detailed Solution 详细解析**：
KNN（[[KNN]]）依赖 distance metric（如 Euclidean distance）。如果 feature 的数值范围差异巨大（如 age 0-100 vs income 0-100000），large-range feature 会 dominate distance 计算。Feature scaling（如 standardization）使所有 features 在 comparable scale 上。

**Knowledge Map Links 知识定位**：[[KNN]]、[[Feature Scaling]]、[[Minkowski Distance]]

**Exam Trap 易错点**：Scaling 不是为了让数据"线性可分"——是为了让距离有意义

**Confidence**：High

---

### Q2.11 — SVM 的正确说法

**Original Question 原题**：Which statement about SVM is correct?

**Final Answer 答案**：**a) Support vectors are training points closest to the decision boundary**

**Detailed Solution 详细解析**：
- a) ✓：Support vectors 是离 decision boundary 最近的训练点，决定 boundary 的位置
- b) ✗：SVM 支持 continuous features
- c) ✗：SVM 可以用多种 kernel（RBF、polynomial 等）
- d) ✗：C 减小 → margin 变**大**（weak penalty → more violations allowed）

**Knowledge Map Links 知识定位**：[[SVM]]、[[Support Vector]]、[[Margin]]

**Exam Trap 易错点**：
- C 变小 = margin 变大（C 是 violation penalty，不是 regularization）

**Confidence**：High

---

### Q2.12 — CSP 中的弧一致性

**Original Question 原题**：In CSPs, which method ensures that every pair of connected variables satisfies consistency in both directions?

**Final Answer 答案**：**d) Arc consistency**

**Detailed Solution 详细解析**：
Arc consistency（[[Arc Consistency AC-3]]）通过 AC-3 算法确保每条弧 $X_i \rightarrow X_j$ 和 $X_j \rightarrow X_i$ 都是 consistent 的——即每个方向上的每个 domain value 都有另一个 domain 中的 support。

- Forward checking：只检查 assigned → unassigned，单向
- LCV：值排序启发式，不是 consistency check
- Domain splitting：搜索策略，不是 consistency check

**Knowledge Map Links 知识定位**：[[Arc Consistency AC-3]]、[[CSP]]

**Exam Trap 易错点**：AC-3 是"双向"的——$X_i \rightarrow X_j$ 和 $X_j \rightarrow X_i$ 都要检查

**Confidence**：High

---

### Q2.13 — Adaline 的误差项

**Original Question 原题**：In the Adaline learning algorithm, what error term is used to update the weights?

**Final Answer 答案**：**c) Squared difference between predicted output and target**

**Detailed Solution 详细解析**：
Adaline（[[Adaline]]）使用 **linear activation** 输出连续值，最小化 SSE（Sum of Squared Errors）：$J(w) = \frac{1}{2}\sum(y_i - \text{net}_i)^2$。Weight update 使用 gradient of squared error：$\Delta w_j = \eta\sum_i (y^{(i)} - \phi(z^{(i)}))x_j^{(i)}$。

- a) ✗：Perceptron 用 binary error signal
- b) ✗：SVM 用 hinge loss
- d) ✗：不相关

**Knowledge Map Links 知识定位**：[[Adaline]] — MSE/SSE cost function

**Exam Trap 易错点**：
- Adaline 的 activation 是 linear，但 error 是 squared——不要和 Perceptron 混淆

**Confidence**：High

---

### Q2.14 — 图搜索为什么需要更多内存

**Original Question 原题**：What is the main reason graph search requires more memory than tree search?

**Final Answer 答案**：**b) Graph search stores the set of expanded states to avoid revisiting them**

**Detailed Solution 详细解析**：
Graph Search（[[Graph Search Algorithm]]）维护一个 **explored set**（closed set）来跟踪已经 expand 过的 states，避免重复访问。这是 tree search 没有的额外内存开销。在大型搜索问题中，explored set 可能远大于 frontier。

**Knowledge Map Links 知识定位**：[[Graph Search Algorithm]] vs [[Tree Search Algorithm]]

**Exam Trap 易错点**：GSA 多出来的内存是 explored set，不是 frontier 更大

**Confidence**：High

---

### Q2.15 — Tree search vs graph search 完备性

**Original Question 原题**：Which correctly compares tree search and graph search regarding completeness?

**Final Answer 答案**：**c) Graph search can be complete even when tree search is not, because graph search avoids infinite loops**

**Detailed Solution 详细解析**：
Tree search（TSA）在存在 cycles 的 graph 中可能无限循环（因为没有 explored set 来检测 repeated states）。Graph search（GSA）因为记录了 explored states，可以检测并避免循环，在相同条件下提供完备性。

**Knowledge Map Links 知识定位**：[[Tree Search Algorithm]]、[[Graph Search Algorithm]]、[[Search Algorithm Properties]]

**Exam Trap 易错点**：TSA 在 finite graph 中可能不完备的唯一原因就是 cycles/loops

**Confidence**：High

---

## Question 3: BFS Code [15 marks]

### Q3 — BFS 距离计算代码填空

**Original Question 原题**：Complete the BFS shortest-distance function by filling in 3 blanks (5 marks each).

```python
import collections

def bfs_distances(graph, start_node):
    frontier = collections.deque([start_node])
    explored_set = {start_node}
    distances = {start_node: 0}

    while frontier:
        current = __________  # BLANK 1
        for neighbor in graph.get(current, []):
            if neighbor not in explored_set:
                explored_set.add(neighbor)
                distances[neighbor] = __________  # BLANK 2
                __________  # BLANK 3
    return distances
```

### BLANK 1 [5 marks]

**答案**：`frontier.popleft()`

**详细解析**：BFS 使用 FIFO queue。`frontier` 是 `collections.deque`，`popleft()` 移除并返回最左边的（最旧的）元素，实现 FIFO 顺序。这保证了 node 按距离从近到远的顺序被处理。

### BLANK 2 [5 marks]

**答案**：`distances[current] + 1`

**详细解析**：在 unweighted graph 中（BFS），每个 neighbor 的距离是当前 node 的距离加 1。由于 BFS 的 level-order traversal 性质，第一次遇到 neighbor 时就是最短路径。

### BLANK 3 [5 marks]

**答案**：`frontier.append(neighbor)`

**详细解析**：新发现的 node 加入 deque 的右端。配合 `popleft()` 在左端取出，保持 FIFO 顺序，实现 level-by-level traversal。

### 验证

```python
example_graph = {'A': ['B','C'], 'B': ['A','C','D'], 'C': ['A','B','D'], 'D': []}
# bfs_distances(example_graph, 'A')
# → {'A': 0, 'B': 1, 'C': 1, 'D': 2}
```

### Knowledge Map Links 知识定位

- [[BFS]] — BFS 的算法逻辑和 FIFO frontier
- [[Graph Search Algorithm]] — explored set 的使用
- [[Uninformed Search]] — BFS 是 blind search 之一
- [[Search Trace BFS DFS UCS Greedy A-Star]] — trace 模式

### Exam Trap 易错点

- `popleft()` 不是 `pop()`——`pop()` 移除的是最右边的（LIFO，变 DFS）
- `distances[current] + 1` 不是加其他数——unweighted BFS 每次加 1
- `append` 不是 `appendleft`——`appendleft` 会变 LIFO

**Confidence**：High

---

## Question 4: Q-learning Bug Fix [15 marks]

### Q4 — Q-learning 的 TD target bug

**Original Question 原题**：Find and fix the bug in the Q-learning implementation.

**Environment**：5 states (0-4), 2 actions (0=左, 1=右), start=0, goal=4, trap=2, terminal=[4], γ=0.9, α=0.1, ε=0.1

**Buggy Line**：
```python
max_next_q = np.max(q_table[state, :])    # ← BUG: uses 'state' instead of 'next_state'
```

**Corrected Line**：
```python
max_next_q = np.max(q_table[next_state, :])
```

**详细解析**：

Q-Learning 的 TD target 是 $r + \gamma \max_{a'} Q(s', a')$，其中 $s'$ 是 **next state**——执行 action 之后到达的状态。Bug 代码使用了 `state`（当前状态）的 Q-values 来计算 TD target，变成了 $r + \gamma \max_{a'} Q(s, a')$。

这意味着 agent 用当前 state 的最大 Q-value 来估计 future return——完全错误。Future return 应该用 **下一个** state 的 value 来估计，这样 value information 才能从 future states 向后传播（backpropagation of values）。

**为什么这是关键 bug**：
- Bellman optimality 需要 look ahead to the **next** state
- 使用当前 state 的 Q 代替 next state 的 Q 会阻止值信息沿 time steps 向后传播
- Q-values 无法正确反映从 future states 可获得的最佳 return

| 方面 | Buggy code | Correct code |
|------|-----------|-------------|
| Line | `np.max(q_table[state, :])` | `np.max(q_table[next_state, :])` |
| 含义 | 在当前 state 找最大 Q | 在 next state 找最大 Q |
| 结果 | TD target 错误，Q 无法收敛到 Q* | TD target 正确，off-policy bootstrapping |

### Knowledge Map Links 知识定位

- [[Q-Learning]] — Q-learning update rule：$r + \gamma \max_{a'} Q(s', a')$
- [[TD Q-Learning Update]] — 考试题型中的 step-by-step update
- [[Q-Function]] — $Q^*(s,a)$ 的定义
- [[Bellman Equation]] — Q-learning 的理论基础

### Exam Trap 易错点

- 不要混淆 `state` 和 `next_state`——Q-learning 的 max 在 **next state** 上
- 代码中变量名 `state` 在循环里是当前 state（还没被 reassign），但语义上 max 应该在 `next_state`
- 注意 Q-learning 的 max 是对 $s'$（下一个 state 的 Q-values），不是对当前 state

**Confidence**：High

---

## Question 5: Q-learning Calculation [20 marks]

### Given 给定条件

- States: {S0, S1, S2, S3}（S3 terminal）
- Actions: {A0, A1}
- Transitions（deterministic）:
  - S0/A0 → S1, reward +3 | S0/A1 → S2, reward +5
  - S1/A0 → S3, reward +10 | S1/A1 → S3, reward +4
  - S2/A0 → S1, reward +1 | S2/A1 → S3, reward +4
- $\gamma = 0.8$, $\alpha = 0.5$
- 所有 Q-values 初始为 0
- S3 terminal, Q(S3, any) = 0（不更新）

**Q-learning Update Formula（更新公式）**：
$$Q(s,a) \leftarrow Q(s,a) + \alpha\left[r + \gamma \max_{a'} Q(s', a') - Q(s,a)\right]$$

---

### Q5.1 [8 marks] — Episode 1

**Episode**：S0 —A0→ S1(+3) —A0→ S3(+10)

**初始 Q 值（全 0）**：

| Q(s,a) | S0 | S1 | S2 |
|--------|----|----|-----|
| A0 | 0 | 0 | 0 |
| A1 | 0 | 0 | 0 |

**Step 1**：(S0, A0) → S1, reward = +3

$$\text{TD target} = r + \gamma \max_{a'} Q(S1, a') = 3 + 0.8 \cdot \max(0,0) = 3 + 0 = 3$$

$$\text{TD error} = 3 - Q(S0,A0) = 3 - 0 = 3$$

$$Q(S0,A0) = 0 + 0.5 \cdot 3 = \mathbf{1.5}$$

**Step 2**：(S1, A0) → S3, reward = +10

(S3 is terminal, $\max_{a'} Q(S3,a') = 0$)

$$\text{TD target} = 10 + 0.8 \cdot 0 = 10$$

$$Q(S1,A0) = 0 + 0.5 \cdot 10 = \mathbf{5}$$

**Q5.1 结果**：

| Q(s,a) | Value |
|--------|-------|
| Q(S0,A0) | **1.5** |
| Q(S0,A1) | 0 |
| Q(S1,A0) | **5** |
| Q(S1,A1) | 0 |
| Q(S2,A0) | 0 |
| Q(S2,A1) | 0 |

---

### Q5.2 [8 marks] — Episode 2

**Episode**：S0 —A1→ S2(+5) —A0→ S1(+1) —A1→ S3(+4)

使用 Q5.1 的 Q 值作为起点。

**Step 1**：(S0, A1) → S2, reward = +5

$$\text{TD target} = 5 + 0.8 \cdot \max(Q(S2,A0), Q(S2,A1)) = 5 + 0.8 \cdot \max(0,0) = 5$$

$$Q(S0,A1) = 0 + 0.5 \cdot 5 = \mathbf{2.5}$$

**Step 2**：(S2, A0) → S1, reward = +1

$$\text{TD target} = 1 + 0.8 \cdot \max(Q(S1,A0), Q(S1,A1)) = 1 + 0.8 \cdot \max(5,0) = 1 + 4 = 5$$

$$Q(S2,A0) = 0 + 0.5 \cdot 5 = \mathbf{2.5}$$

**Step 3**：(S1, A1) → S3, reward = +4

$$\text{TD target} = 4 + 0.8 \cdot 0 = 4$$

$$Q(S1,A1) = 0 + 0.5 \cdot 4 = \mathbf{2}$$

**Q5.2 结果**：

| Q(s,a) | Value |
|--------|-------|
| Q(S0,A0) | 1.5 |
| Q(S0,A1) | **2.5** |
| Q(S1,A0) | 5 |
| Q(S1,A1) | **2** |
| Q(S2,A0) | **2.5** |
| Q(S2,A1) | 0 |

---

### Q5.3 [4 marks] — Greedy Policy (ε=0)

以 $\varepsilon=0$（纯粹 greedy），选择每个 state 中 Q-value 最高的 action：

| State | Q(S,A0) | Q(S,A1) | Greedy Action | Reason |
|-------|---------|---------|---------------|--------|
| S0 | 1.5 | **2.5** | **A1** | 2.5 > 1.5 |
| S1 | **5** | 2 | **A0** | 5 > 2 |
| S2 | **2.5** | 0 | **A0** | 2.5 > 0 |

**简要解释**：
- **S0 选 A1**：Q(S0,A1)=2.5 因为 A1 通向 S2，经过 Episode 2 后 S2→A0→S1 的值链被 update 了
- **S1 选 A0**：Q(S1,A0)=5 是 Q-table 中的最大值，因为 A0 直接到 S3 并得到 +10
- **S2 选 A0**：Q(S2,A0)=2.5 因为在 Episode 2 中 Q-learning 发现了 A0 通向 S1（之后就能拿 +10）

### Knowledge Map Links 知识定位

- [[Q-Learning]] — Q-learning update rule
- [[TD Q-Learning Update]] — 考试题型：step-by-step Q update
- [[Q-Function]] — Q*(s,a) 的定义
- [[Policy Extraction]] — 从 Q-value 提取 greedy policy

### Exam Trap 易错点

- 使用旧的 Q-values 来计算 TD target（不是更新后的）
- 忘记 $\max_{a'}$ 是在 **next state** 的所有 action 上取 max
- Terminal state 的 Q 永远为 0，不需要更新
- $\alpha = 0.5$ 意味着新旧估计 weight 相等，不是完全覆盖旧的

**Confidence**：High

---

## 关联 Connections

- [[2025 Dec Question Map]] — 题目到 vault 的映射表
- [[2025 Dec Coverage Gaps]] — 覆盖度缺口
- [[Past Paper Index]] — 历年真题索引
- [[COMP7404 Home]] — vault 首页
