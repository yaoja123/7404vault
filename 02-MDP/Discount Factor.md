---
tags:
  - comp7404
  - mdp
aliases: ["γ", "gamma", "折扣因子"]
source: "[[_Sources/Lec 2 MDP]]"
---

# Discount Factor 折扣因子

> $\gamma \in [0,1]$：未来 reward 相对于即时 reward 的价值有多大。

## Definition 定义

Discounted utility（折扣效用）：$U = r_0 + \gamma r_1 + \gamma^2 r_2 + \dots$

- $\gamma = 0$：agent 只关心 immediate reward（极度短视）
- $\gamma \approx 1$：agent 几乎和看重当前 reward 一样看重未来 reward（有远见）

## Key Properties 关键性质

- $\gamma$ 越小 → agent 越短视 → [[Value Iteration]] 收敛越快
- $\gamma$ 越大 → agent 越有耐心 → 需要更多 iterations 才能收敛
- $\gamma$ 防止了 infinite-horizon 问题中的 infinite utility

## Exam Usage 考试用法

- 解释 $\gamma$ 如何影响 optimal policy（短视 vs 有远见）
- 从 $\gamma$ 的角度解释 value iteration 的收敛速度

## Common Traps 易错点

- $\gamma$ 不是 learning rate（$\alpha$）——那是 RL 更新用的
- $\gamma$ 越大不一定就"越好"——取决于问题的 horizon

## Connections 关联概念

- [[Utility]] —— discount factor 定义了 discounted utility
- [[Value Iteration]] —— $\gamma$ 出现在 Bellman update 中，影响收敛速度
- [[Bellman Equation]] —— $V(s) = \max_a \sum_{s'} T(s,a,s')[R + \gamma V(s')]$
- [[TD Learning]] —— $\gamma$ 出现在 TD target $r + \gamma V(s')$ 中

## Source 来源

- [[_Sources/Lec 2 MDP]]
