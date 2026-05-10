---
tags:
  - comp7404
  - mdp
aliases: ["Policy Evaluation", "策略评估"]
source: "[[_Sources/Lec 2 MDP]]"
---

# Policy Evaluation 策略评估

> 给定一个固定的 policy $\pi$，计算 $V^\pi(s)$：从每个 state 出发遵循 $\pi$ 所能获得的 expected value。

## Definition 定义

$$V_{k+1}^\pi(s) = \sum_{s'} T(s, \pi(s), s') \left[ R(s, \pi(s), s') + \gamma V_k^\pi(s') \right]$$

**没有 max** —— action 被固定为 $\pi(s)$。

## Key Properties 关键性质

| | Value Iteration | Policy Evaluation |
|---|---|---|
| Action 选择 | $\max_a$ over all actions | 只用 $\pi(s)$ |
| 目的 | 找到 $V^*$ | 评估给定的 $\pi$ |
| 用途 | 计算 optimal policy | "这个 policy 有多好？" |

## Exam Usage 考试用法

- 给定 T、R、$\gamma$ 和 $\pi$，计算若干轮迭代的 $V^\pi$
- 解释 policy evaluation 和 value iteration 的区别

## Common Traps 易错点

- Policy evaluation 仍然使用 Bellman-style backup —— 只是没有 argmax
- $V^\pi$ 不一定是 $V^*$ —— 它是在一个可能 suboptimal 的 policy 下的 value
- 到达 reward state 不会自动终止 —— 可能需要 exit action

## Connections 关联概念

- [[Value Iteration]] —— VI 隐式地在 max 和 evaluation 之间交替
- [[Policy Iteration]] —— policy evaluation 是第一步，policy improvement 是第二步
- [[Policy Improvement]] —— 用 $V^\pi$ 来得到更好的 policy
- [[TD Learning]] —— 基于采样的 policy evaluation

## Source 来源

- [[_Sources/Lec 2 MDP]]
