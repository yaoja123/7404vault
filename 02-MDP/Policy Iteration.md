---
tags:
  - comp7404
  - mdp
aliases: ["Policy Iteration", "策略迭代"]
source: "[[_Sources/Lec 2 MDP]]"
---

# Policy Iteration 策略迭代

> 在 policy evaluation 和 policy improvement 之间交替，直到 policy 不再变化。

## Definition 定义

```
Repeat:
  1. Policy Evaluation: 计算当前 policy 的 V^{π_i}
  2. Policy Improvement: π_{i+1}(s) = argmax one-step lookahead using V^{π_i}
  If π_{i+1} = π_i → 完成（找到 optimal policy）
```

## Key Properties 关键性质

- Policy 通常比 values 先收敛（values 变化慢，policy 可以更早稳定）
- 比 [[Value Iteration]] 需要的 iterations 更少，但每次 iteration 代价更高（需要完整 policy evaluation）
- 在有限 iterations 内收敛到 optimal policy $\pi^*$（有限 state/action spaces）

## Value Iteration vs Policy Iteration

| | Value Iteration | Policy Iteration |
|---|---|---|
| 每次 iteration 的代价 | $O(S^2 A)$ | 更高（需要完整 evaluation）|
| Iterations 数量 | 更多 | 更少 |
| 何时使用 | 较小的问题 | 当 policy 收敛很快时 |

## Exam Usage 考试用法

- 在一个小型 MDP 上追踪 policy iteration 的一个完整循环（eval + improve）
- 与 value iteration 比较：对于给定问题，哪个更高效？

## Common Traps 易错点

- Policy iteration 内部的 policy evaluation 可以近似完成（不需要精确的 $V^\pi$）
- 不要混淆外层循环（policy iteration）和内层循环（policy evaluation）

## Connections 关联概念

- [[Policy Evaluation]] —— 第一步
- [[Policy Improvement]] —— 第二步
- [[Value Iteration]] —— 将两步合二为一的替代方法
- [[Bellman Equation]] —— 理论基础

## Source 来源

- [[_Sources/Lec 2 MDP]]
