---
tags:
  - comp7404
  - rl
aliases: ["探索函数"]
source: "[[_Sources/Lec 3 sum]]"
---

# Exploration Function

Exploration Function（探索函数）是一种更智能的 exploration 策略：给探索不足的 (s,a) pair 添加 bonus value，而不是随机行动。

> A smarter exploration strategy: give bonus value to under-explored (s,a) pairs instead of acting randomly.

## Definition 定义

$f(x, y)$，其中：
- $x$：当前 value estimate $Q(s,a)$
- $y$：(s,a) 的 visit count
- 当 $y \to \infty$ 时：$f \to x$（使用真实估计，无 bonus）
- 当 $y$ 较小时：$f > x$（为未访问的 action 添加 exploration bonus）

Action selection：$\arg\max_a f(Q(s,a), \text{count}(s,a))$

## Key Properties 关键性质

- **Uncertainty-directed exploration（基于不确定性的探索）**：尝试你不了解的，而不是随机尝试
- 随着 visit count 增长，bonus 消失——actions 在真实 value 上竞争
- 比 $\varepsilon$-greedy 更高效：在已知不好的 action 上浪费的探索更少

## Exam Usage 考试用法

- 比较 exploration function 与 $\varepsilon$-greedy
- 解释 $f(x,y)$ 的作用以及为什么它更好

## Common Traps 易错点

- Bonus 必须最终衰减到零才能保证收敛
- $f$ 的具体形式很重要——常见选择：$f(x,y) = x + k / \sqrt{y}$

## Connections 关联概念

- [[Epsilon-Greedy]] — 更简单但效率更低的替代方案
- [[Exploration vs Exploitation]] — exploration function 是一种解决方案
- [[Regret]] — exploration function 通常比 $\varepsilon$-greedy 实现更低的 regret

## Source

- [[_Sources/Lec 3 sum]]
