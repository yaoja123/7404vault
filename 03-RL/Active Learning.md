---
tags:
  - comp7404
  - rl
aliases: ["Active RL", "主动强化学习"]
source: "[[_Sources/Lec 3 sum]]"
---

# Active Learning

Active Learning（主动强化学习）是 agent 自己选择 action 来学习 optimal policy 的 RL 方式，而不仅仅是评估给定的 policy。

> RL where the agent chooses its own actions to learn an optimal policy, not just evaluate a given one.

## Definition 定义

| Passive RL | Active RL |
|------------|-----------|
| Policy $\pi$ 给定 | 没有给定 policy |
| 只学 $V^\pi$ | 学习选择 action |
| 不能改变行为 | 必须决定尝试什么 |

## 为什么从 V 转向 Q？

- $V(s)$ 告诉你一个 state 有多好，但 **不能告诉你该采取哪个 action**
- $Q(s,a)$ 直接告诉你哪个 action 最好
- $\pi(s) = \arg\max_a Q(s,a)$ 不需要模型
- $\pi(s) = \arg\max_a \sum_{s'} T(s,a,s')[R + \gamma V(s')]$ 需要知道 T 和 R

**Active RL 需要 Q-values。**

## Key Properties 关键性质

- Agent 必须平衡 [[Exploration vs Exploitation]]
- 目标：通过交互学习 $Q^*$（optimal action-values）
- 主要算法：[[Q-Learning]]

## Exam Usage 考试用法

- 解释为什么 active RL 需要 Q-values，而不仅仅是 V
- 对比 passive RL 与 active RL 两种场景

## Common Traps 易错点

- Active RL 不是说 agent 永远在 active——而是说它主动选择 action
- 没有 T 和 R 的模型时，仅靠 $V(s)$ 无法告诉你最优 action

## Connections 关联概念

- [[Passive RL]] — 固定 policy 的对应方法
- [[Q-Learning]] — 主要的 active RL 算法
- [[Q-Function]] — active RL 直接针对 Q 进行学习
- [[Exploration vs Exploitation]] — active RL 的核心困境

## Source

- [[_Sources/Lec 3 sum]]
