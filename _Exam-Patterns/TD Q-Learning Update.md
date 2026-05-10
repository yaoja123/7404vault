---
tags:
  - comp7404
  - exam-pattern
aliases: []
source: "[[_Sources/Lec 3 sum]]"
---

# TD Q-Learning Update

## Trigger Wording 题目长什么样

看到 "Apply one step of TD learning with α = 0.5, γ = 0.9" 这种表述，就是给你参数让你手算一步 TD 更新。

看到 "The agent takes action a in state s, reaches s', gets reward r. Update Q(s,a)"，明确给出 transition，让你更新 Q 值。

看到 "Show the Q-learning update for this transition"，就是考 Q-learning 的 off-policy 更新公式。

## Required Concepts 需要掌握的概念

- [[TD Learning]] — $V(s) \leftarrow (1-\alpha)V(s) + \alpha(r + \gamma V(s'))$，被动策略评估
- [[Q-Learning]] — $Q(s,a) \leftarrow (1-\alpha)Q(s,a) + \alpha(r + \gamma \max_{a'} Q(s',a'))$，主动、off-policy

## Formula / Pseudocode 公式 / 伪代码

**TD（被动，固定 policy π）**：
$$V(s) \leftarrow (1-\alpha)V(s) + \alpha \left( r + \gamma V(s') \right)$$

**Q-Learning（主动）**：
$$Q(s,a) \leftarrow (1-\alpha)Q(s,a) + \alpha \left( r + \gamma \max_{a'} Q(s', a') \right)$$

## Step-by-Step Solving 解题步骤

1. 标注出 transition 信息：(s, a, s', r) 或者被动 TD 的 (s, s', r)。
2. 找到旧估计值：V(s) 或 Q(s,a)。
3. 计算 TD target：$r + \gamma V(s')$ 或 $r + \gamma \max_{a'} Q(s',a')$。
4. 应用更新公式：new = $(1-\alpha) \times \text{old} + \alpha \times \text{target}$。
5. 写出更新后的值。

## Common Traps 常见错误

- $\alpha$ 是**学习率**，$\gamma$ 是**折扣因子** — 别搞混了。
- Q-learning 用了 $\max_{a'} Q(s', a')$（假设未来按最优策略行动，这就是它 being off-policy 的原因）。
- TD 直接用 V(s')（没有 max — 它是在评估当前 policy）。
- Q-learning 的 max 是对 s'（**下一个**状态）的 actions 取，不是对当前状态。

## Connections 关联笔记

- [[TD Learning]] — 被动版，学 V
- [[Q-Learning]] — 主动版，学 Q
- [[Bellman Equation]] — TD target 的理论基础
- [[Value Iteration]] — Q-learning 可以看作 sampled 版的 VI

## Source 来源

- [[_Sources/Lec 3 sum]]
