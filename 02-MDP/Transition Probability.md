---
tags:
  - comp7404
  - mdp
aliases: ["T(s,a,s')", "转移概率"]
source: "[[_Sources/Lec 2 MDP]]"
---

# Transition Probability 转移概率

> $T(s,a,s') = P(s' \mid s,a)$：在 state $s$ 执行 action $a$ 后进入 state $s'$ 的概率。

## Definition 定义

- Markovian assumption：$P(s' \mid s, a)$ 不依赖于 $s$ 之前的任何历史
- 对给定的 $(s,a)$，所有可能的 $s'$ 的概率之和等于 1

## Key Properties 关键性质

- 在 Grid World 中：action 是不可靠的（例如 80% 走向意图方向，两侧各 10%）
- 撞墙 → 停留在原地（transition probability 已经考虑了这种情况）
- MDP 中 transition probabilities 是已知的，RL 中是未知的

## Exam Usage 考试用法

- 给定一个有 noise 的 grid world，计算特定 $(s,a,s')$ 的 $T(s,a,s')$
- 用表格或矩阵形式写出 transition probabilities
- 在 transition/reward table 中，对同一个 $(s,a)$ 的所有 $s'$ 做 probability-weighted sum

## Common Traps 易错点

- 忘记考虑所有可能的 outcomes（概率之和必须为 1）
- 混淆 deterministic transitions（search）和 stochastic transitions（MDP）
- Grid world 撞墙时通常 stay in same state；这个概率也必须算进 $T(s,a,s)$

## Table Calculation 表格计算

Transition table（转移表）题通常给出多行：

| $s$ | $a$ | $s'$ | $T(s,a,s')$ | $R(s,a,s')$ |
|---|---|---|---|---|

对固定 $(s,a)$，把所有 rows 加起来：

$$Q(s,a)=\sum_{s'}T(s,a,s')\left[R(s,a,s')+\gamma V(s')\right]$$

这类题的重点不是背公式，而是不要漏掉任何 possible next state。

## Connections 关联概念

- [[MDP]] —— T 是定义 MDP 的核心 components 之一
- [[Utility]] —— T 用来计算 expected utility
- [[Bellman Equation]] —— 用 T 来加权 future values
- [[Model-Based Learning]] —— 从经验中估计 T
- [[MDP Transition Table Calculation]] —— 表格手算题型

## Source 来源

- [[_Sources/Lec 2 MDP]]
