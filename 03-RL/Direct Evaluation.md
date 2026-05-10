---
tags:
  - comp7404
  - rl
aliases: ["直接评估"]
source: "[[_Sources/Lec 3 sum]]"
---

# Direct Evaluation

Direct Evaluation（直接评估）是最简单的 passive RL 方法：对每个 state，将其所有 visit 中观测到的 return 取平均。

> Simplest passive RL: for each state, average the observed returns from all visits.

## Definition 定义

$$V^\pi(s) = \text{average observed return from state } s$$

**Return（回报）** 是从 state $s$ 到 episode 结束的总 reward：$\sum r_t$。

## Hand Calculation 手算方法

```
对于每个 episode：
  对于访问到的每个 state：
    记录 return = 从这次 visit 开始的所有未来 reward 之和

最终 V(s) = 为 state s 记录的所有 returns 的平均值
```

## Key Properties 关键性质

| 优点 | 缺点 |
|-----|-----|
| 简单、易于理解 | 每个 state 独立学习 |
| Model-free（不需要 T/R） | 没有利用 state 之间的关联 |
| 样本足够多时最终正确 | 必须等待 episode 结束 |
| | 缓慢 / 样本效率低 |

## Exam Usage 考试用法

- 给定 episode traces，用 direct evaluation 计算 V(s)
- 解释 direct evaluation 浪费了哪些信息

## Common Traps 易错点

- Direct evaluation 没有利用 $V(B) \approx r + \gamma V(C)$ 这一事实（当 $B \to C$）
- 信息不会向后传播——每个 state 的估计是独立的

## Connections 关联概念

- [[TD Learning]] — 通过利用后续 state 的信息，解决了 direct evaluation 的主要缺陷
- [[Passive RL]] — direct evaluation 是一种 passive RL 方法
- [[Policy Evaluation]] — 使用 Bellman backup 的 model-based 对应方法

## Source

- [[_Sources/Lec 3 sum]]
