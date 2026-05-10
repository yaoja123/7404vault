---
tags:
  - comp7404
  - rl
aliases: ["后悔值"]
source: "[[_Sources/Lec 3 sum]]"
---

# Regret

Regret（后悔值）是在学习过程中由于没有始终采取最优行动而造成的累积损失。

> The cumulative loss during learning due to not always acting optimally.

## Definition 定义

$$\text{Regret} = \text{optimal expected reward} - \text{actual expected reward during learning}$$

即使你最终学到了 optimal policy，你在过程中也犯过错误。Regret 衡量了这些错误的代价。

## Key Properties 关键性质

- 算法 A：大量随机探索 → high regret（浪费了许多步）
- 算法 B：智能地探索 → low regret（快速学习，错误很少）
- 我们更偏好 regret 更低的算法

## Exam Usage 考试用法

- 解释为什么 regret 很重要：即使最终学到了正确答案，如果在学习过程中浪费太多也不够好
- 从期望 regret 的角度比较两种 exploration 策略

## Common Traps 易错点

- Regret 是累积的——它关注的是过程，而不仅仅是最终结果
- Low regret ≠ 快速学习（但两者相关）
- 即使是最优的 exploration 策略，regret 也不为零（你必须要探索）

## Connections 关联概念

- [[Exploration vs Exploitation]] — regret 量化了探索的代价
- [[Epsilon-Greedy]] — 固定 $\varepsilon$ 导致 linear regret
- [[Exploration Function]] — 通常实现 sublinear regret
- [[Q-Learning]] — 学到 optimal policy，但在学习过程中 incur regret

## Source

- [[_Sources/Lec 3 sum]]
