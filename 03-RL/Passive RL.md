---
tags:
  - comp7404
  - rl
aliases: ["被动强化学习"]
source: "[[_Sources/Lec 3 sum]]"
---

# Passive RL

Passive RL（被动强化学习）是在不知道 T 和 R 的情况下，学习一个固定 policy 的 value。

> Learning the value of a fixed policy without knowing T or R.

## Definition 定义

Agent 遵循一个 **给定的固定 policy** $\pi$。它不能选择 action——只能观察 outcome 并学习 $V^\pi(s)$。

| | Lecture 2 Policy Evaluation | Passive RL |
|---|---|---|
| 是否知道 T、R？ | 是 | 否 |
| 方法 | Bellman equation | Sample-based |
| 场景 | Offline planning | Online experience |

## Key Properties 关键性质

- Policy 是固定的——agent 不能改变它
- 目标：从观测到的 episodes 中估计 $V^\pi(s)$
- 方法：[[Direct Evaluation]]、[[TD Learning]]

## Exam Usage 考试用法

- 解释 passive RL 和 active RL 的区别
- 识别哪些方法适用于 passive RL

## Common Traps 易错点

- Passive RL 仍然需要学习——它不知道 T 和 R
- Passive RL 只能评估 policy，不能改进 policy

## Connections 关联概念

- [[Active Learning]] — agent 在学习的同时自己选择 action
- [[Direct Evaluation]] — 最简单的 passive RL 方法
- [[TD Learning]] — 更高效的 passive RL，利用了 Bellman 结构
- [[Policy Evaluation]] — 已知模型下的 MDP 对应方法

## Source

- [[_Sources/Lec 3 sum]]
