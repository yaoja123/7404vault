---
tags:
  - comp7404
  - mdp
aliases: ["Utility", "效用"]
source: "[[_Sources/Lec 2 MDP]]"
---

# Utility 效用

> Utility（效用）是对一个 action 序列的 expected sum of (discounted) rewards。它评估的是完整序列，而不是单一步骤。

## Definition 定义

对于 reward 序列 $r_0, r_1, r_2, \dots$：
- **Additive（可加）**：$U = r_0 + r_1 + r_2 + \dots$
- **Discounted（折扣）**：$U = r_0 + \gamma r_1 + \gamma^2 r_2 + \dots$

## Key Properties 关键性质

- Additive utility 如果没有 terminal state 可能会发散到无穷大
- Discounted utility 是有界的：$\le r_{\max} / (1-\gamma)$
- Discounted utility 保证了 [[Stationary Preference]]

## Exam Usage 考试用法

- 解释为什么 discounted utility 比 additive 更好
- 给定一个序列和 $\gamma$，计算 discounted utility

## Common Traps 易错点

- 没有 discount 的 additive utility 在 infinite-horizon 问题中会发散到无穷大
- Utility 是一种期望值（所有可能 outcomes 的平均），不是单一实现值

## Connections 关联概念

- [[Discount Factor]] —— $\gamma$ 控制现在和未来的权重
- [[Stationary Preference]] —— discounted utility 满足此性质
- [[Value Function]] —— $V^*(s)$ = 从 state $s$ 出发 optimal 行动下的 expected utility
- [[Bellman Equation]] —— utility 的递归定义

## Source 来源

- [[_Sources/Lec 2 MDP]]
