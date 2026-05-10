---
tags:
  - comp7404
  - rl
aliases: ["Q Learning", "Q学习"]
source: "[[_Sources/Lec 3 sum]]"
---

# Q-Learning

Q-Learning（Q 学习）是一种 sample-based Q-value iteration，不需要知道 T 和 R。

> Sample-based Q-value iteration: learn $Q^*(s,a)$ from observed transitions without a model.

## Definition 定义

**Q-Learning update rule（更新规则）**：
$$Q(s,a) \leftarrow (1 - \alpha) Q(s,a) + \alpha \left[ r + \gamma \max_{a'} Q(s', a') \right]$$

- Old estimate：$Q(s,a)$
- Sample estimate：$r + \gamma \max_{a'} Q(s', a')$（使用 max 的单步 lookahead）
- $\alpha$：learning rate（学习率）

这是一个 **convex combination（凸组合）**——新旧估计的加权平均。

## Key Properties 关键性质

- **即使 agent 采取次优行动，仍然收敛到 $Q^*$**（off-policy learning）
- 收敛条件：
  1. 充分的探索（足够多次地访问所有 (s,a)）
  2. Learning rate $\alpha$ 随时间适当衰减
  3. $\alpha$ 不能衰减得太快（需要持续学习的能力）

## Q-Learning vs Q-Value Iteration 对比

| Q-Value Iteration | Q-Learning |
|-------------------|------------|
| $Q_{k+1}(s,a) = \sum_{s'} T(s,a,s')[R + \gamma \max_{a'} Q_k(s',a')]$ | $Q(s,a) \leftarrow (1-\alpha)Q(s,a) + \alpha[r + \gamma \max_{a'} Q(s',a')]$ |
| 需要 T（完整期望） | 使用一个样本 $s'$ |
| Offline planning | Online learning |

## Exam Usage 考试用法

- **重要考点**：给定一个 transition (s, a, s', r)，应用 Q-learning 更新
- 解释为什么即使行为是次优的，Q-learning 仍然能收敛到最优值
- 说明收敛条件

## Common Traps 易错点

- Q-learning 中的 $\max_{a'}$ 意味着"假设未来的行动是最优的"——这就是为什么它学的是 $Q^*$ 而不是 $Q^\pi$
- Q-learning 是 **off-policy**：behavior policy 可以是探索性的，而 learned policy 是贪婪的
- 不要混淆 $\alpha$（learning rate）和 $\gamma$（discount factor）

## Connections 关联概念

- [[TD Learning]] — 同样的思路，但是学 V（passive）而不是学 Q（active）
- [[Q-Function]] — Q-learning 估计 $Q^*$
- [[Value Iteration]] — Q-learning 是采样的 Q-value iteration
- [[Exploration vs Exploitation]] — Q-learning 需要探索才能收敛
- [[Approximate Q-Learning]] — 将 Q-learning 扩展到大型 state space

## Source

- [[_Sources/Lec 3 sum]]
