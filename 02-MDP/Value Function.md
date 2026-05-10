---
tags:
  - comp7404
  - mdp
aliases: ["V*(s)", "Value Function", "价值函数"]
source: "[[_Sources/Lec 2 MDP]]"
---

# Value Function 价值函数

> $V^*(s)$：从 state $s$ 出发，之后每一步都采取 optimal action，所能获得的 expected sum of discounted rewards。

## Definition 定义

$V^*(s) =$ "如果我站在 state $s$，从这里开始每一步都选最优的 action，我能期待多少 discounted reward？"

## Key Properties 关键性质

- $V^*(s)$ 对每个 state 都有定义
- 在 terminal states 中，$V^* = 0$（没有未来 reward）
- 与 Q-values 的关系：$V^*(s) = \max_a Q^*(s, a)$

## Exam Usage 考试用法

- 给定一个 MDP grid，找出哪个 state 的 $V^*$ 最高/最低
- 用 [[Value Iteration]] 计算 $V^*$

## Common Traps 易错点

- $V(s)$ 告诉你一个 state 有多好，但**不能**告诉你应该选哪个 action —— 你需要 $Q(s,a)$ 来做 action selection
- $V^*$ 假设未来始终 optimal —— 这与 $V^\pi$（遵循固定 policy）不同

## Connections 关联概念

- [[Q-Function]] —— $V^*(s) = \max_a Q^*(s,a)$
- [[Bellman Equation]] —— $V^*$ 的递归定义
- [[Value Iteration]] —— 计算 $V^*$ 的算法
- [[Policy Evaluation]] —— 计算 $V^\pi$（而非 $V^*$）
- [[TD Learning]] —— 从样本中学习 $V^\pi$

## Source 来源

- [[_Sources/Lec 2 MDP]]
