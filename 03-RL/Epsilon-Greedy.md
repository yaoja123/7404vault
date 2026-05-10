---
tags:
  - comp7404
  - rl
aliases: ["ε-greedy", "ϵ-贪婪策略"]
source: "[[_Sources/Lec 3 sum]]"
---

# Epsilon-Greedy

Epsilon-Greedy（ϵ-贪婪策略）是最简单的 exploration 策略：以概率 $\varepsilon$ 随机选择 action，否则选择已知最优的 action。

> Simplest exploration strategy: with probability $\varepsilon$, take a random action; otherwise, take the best-known action.

## Definition 定义

```
以概率 ε：
    随机选择 action（explore）

以概率 1 - ε：
    选择 argmax_a Q(s,a)（exploit）
```

## Key Properties 关键性质

- 实现简单
- $\varepsilon$ 通常随时间衰减（学得越多，探索越少）
- 问题：即使学习完成，$\varepsilon > 0$ 意味着仍在持续随机探索

## Exam Usage 考试用法

- 用 pseudocode 写出 $\varepsilon$-greedy action selection
- 解释其弱点：在已经充分了解的 state 上浪费探索

## Common Traps 易错点

- 固定的 $\varepsilon$ 永远不会停止随机 action——即使 optimal policy 已经找到
- $\varepsilon$-greedy 平等对待所有非贪婪 action，忽略了不确定性

## Connections 关联概念

- [[Exploration vs Exploitation]] — $\varepsilon$-greedy 是其中一种解决方案
- [[Exploration Function]] — 解决了 $\varepsilon$-greedy 的主要弱点
- [[Q-Learning]] — 常与 $\varepsilon$-greedy 搭配使用
- [[Regret]] — 固定 $\varepsilon$ 的 $\varepsilon$-greedy 可能产生很高的 regret

## Source

- [[_Sources/Lec 3 sum]]
