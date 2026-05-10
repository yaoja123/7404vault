---
tags:
  - comp7404
  - mdp
aliases: ["Bellman Equation", "贝尔曼方程"]
source: "[[_Sources/Lec 2 MDP]]"
---

# Bellman Equation 贝尔曼方程

> Bellman Equation（贝尔曼方程）是 optimal values 必须满足的递归关系。

## Definition 定义

**Bellman Equation**（针对 optimal values）：
$$V^*(s) = \max_a \sum_{s'} T(s,a,s') \left[ R(s,a,s') + \gamma V^*(s') \right]$$

**分步解释（Step-by-step interpretation）**：
1. 对每个 action $a$，计算 $Q(s,a) = \sum_{s'} \text{prob} \times (\text{reward} + \gamma \times \text{next value})$
2. $V(s) = \max_a Q(s,a)$
3. $\pi(s) = \arg\max_a Q(s,a)$

## Key Properties 关键性质

- Bellman equation **定义了** optimality —— 它告诉你 $V^*$ 应该长什么样
- 它本身**不是**算法 —— 用 [[Value Iteration]] 来实际计算 $V^*$
- 既是 MDP solving 的基础，也是 RL 方法的基础

## Exam Usage 考试用法

- 为给定的 state 写出 Bellman equation
- 为一个小型 MDP 建立 Bellman equations
- 计算一步 Bellman update

## Common Traps 易错点

- Bellman equation 假设 T 和 R 已知 —— 它是 MDP 工具，不是 RL
- 不要混淆"Bellman equation"（数学公式）和"Bellman update"（迭代计算过程）

## Connections 关联概念

- [[Value Iteration]] —— 反复应用 Bellman update 来收敛到 $V^*$
- [[Policy Evaluation]] —— 去掉 max 的 Bellman equation（使用固定 action）
- [[TD Learning]] —— 基于采样的 Bellman update 近似
- [[Value Function]] —— Bellman equation 递归地定义 $V^*$
- [[Q-Function]] —— Q 版本：$Q(s,a) = \sum_{s'} T(s,a,s')[R + \gamma \max_{a'} Q(s',a')]$

## Source 来源

- [[_Sources/Lec 2 MDP]]
