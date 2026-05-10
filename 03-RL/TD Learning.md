---
tags:
  - comp7404
  - rl
aliases: ["Temporal Difference Learning", "时序差分学习"]
source: "[[_Sources/Lec 3 sum]]"
---

# TD Learning

TD Learning（时序差分学习，Temporal Difference Learning）是在每一步之后，利用当前估计与观测到的 reward + 下一 state 估计之间的差值来更新 value 估计。

> Temporal Difference Learning: update value estimates after every step using the difference between current estimate and the observed reward + next state estimate.

## Definition 定义

**TD update rule（更新规则）**：
$$V^\pi(s) \leftarrow (1 - \alpha) V^\pi(s) + \alpha \left( r + \gamma V^\pi(s') \right)$$

- $r + \gamma V^\pi(s')$：**TD target** — 单步 return 估计
- $\alpha$：learning rate（学习率，控制新样本的权重）

## TD vs Bellman 对比

| Bellman | TD |
|---------|-----|
| $V^\pi(s) = \sum_{s'} T(s,\pi(s),s') [R + \gamma V^\pi(s')]$ | $V^\pi(s) \leftarrow (1-\alpha)V^\pi(s) + \alpha(r + \gamma V^\pi(s'))$ |
| 对 ALL 可能的 $s'$ 按 T 加权取平均 | 使用 ONE 观测到的 $s'$（抽样） |
| 需要模型 (T, R) | Model-free |

随着时间推移，TD 的样本自然会反映真实的 transition probabilities（常见 outcome 出现得更频繁）。

## Key Properties 关键性质

- 从 **每一步** 学习（不需要等待 episode 结束）
- 利用了 state 之间的关联：当 $B \to C$ 时，$V(B)$ 用 $V(C)$ 来更新
- 有足够的样本和合适的 $\alpha$ 时，会收敛到 $V^\pi$

## TD vs Direct Evaluation 对比

| Direct Evaluation | TD Learning |
|-------------------|-------------|
| 等待 episode 结束 | 每一步都更新 |
| 取完整 returns 的平均值 | 使用 $r + \gamma V(s')$ |
| state 独立学习 | 信息向后传播 |
| 慢 | 更快 |

## Limitation 局限性

TD 是一种 **model-free policy evaluation** 方法——它学习 $V^\pi$，但要得到 policy 还需要 $Q(s,a)$。解决方案：改为学习 Q-values（→ [[Q-Learning]]）。

## Exam Usage 考试用法

- **重要考点**：逐步应用 TD update rule
- 比较 TD 与 Direct Evaluation
- 解释 TD target 与 Bellman equation 之间的关系

## Common Traps 易错点

- TD target 使用的是当前的估计值 $V(s')$，而不是真实值
- $\alpha$ 是 learning rate，不是 discount factor $\gamma$
- TD 只评估固定 policy——它不改进 policy

## Connections 关联概念

- [[Direct Evaluation]] — 更简单但更慢的 passive RL 方法
- [[Bellman Equation]] — TD 用样本近似 Bellman backup
- [[Q-Learning]] — 用于 Q-values 的 TD（从而实现 active RL）
- [[Passive RL]] — TD 是一种 passive RL 方法
- [[Discount Factor]] — TD target 中的 $\gamma$

## Source

- [[_Sources/Lec 3 sum]]
