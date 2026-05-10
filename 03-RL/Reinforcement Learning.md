---
tags:
  - comp7404
  - rl
aliases: ["RL", "强化学习"]
source: "[[_Sources/Lec 3 sum]]"
---

# Reinforcement Learning

Reinforcement Learning（强化学习）是在 transition model T 和 reward model R 未知的情况下，通过与环境的交互来学习如何行动。

> Learning what to do by interacting with an environment, when the transition and reward models are unknown.

## Definition 定义

```
Agent --action a--> Environment
Agent <--state s, reward r-- Environment
```

- Agent 收到的只有 **reward feedback（奖励反馈）**，而不是正确的 action 指令
- Utility 由 reward function 定义
- 目标：最大化 expected total reward（期望总回报）
- 所有学习都来自 **observed samples of outcomes（观测到的结果样本）**

## MDP vs RL 对比

| | MDP / Planning | RL / Learning |
|---|---|---|
| 是否知道 T 和 R？ | 是 | 否（或部分） |
| 是否需要行动？ | 否（offline） | 是（online） |
| 方法 | VI / PI | TD / Q-Learning |
| 目标 | 计算 optimal policy | 通过交互学习好的 policy |

## Key Properties 关键性质

- 仍然假设 underlying MDP structure（状态、动作、Markovian 转移）
- 新的挑战：必须通过探索来学习 T 和 R
- Offline = MDP planning；Online = RL

## Exam Usage 考试用法

- 区分 MDP planning 与 RL
- 解释为什么需要 RL（模型未知）

## Common Traps 易错点

- RL 仍然假设 MDP 结构——它是解决 MDP 的一种方法，不是一类不同的问题
- RL 中的 "Online" 是指与环境交互，而不是连接互联网

## Connections 关联概念

- [[MDP]] — RL 假设 MDP 结构，但通过经验学习
- [[Model-Based Learning]] — 先学 T 和 R，再求解
- [[Model-Free Learning]] — 跳过模型，直接学习 value
- [[Q-Learning]] — 标志性的 model-free RL 算法

## Source

- [[_Sources/Lec 3 sum]]
