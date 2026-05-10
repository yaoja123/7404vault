---
tags:
  - comp7404
  - rl
  - moc
---

# Reinforcement Learning MOC

> Lecture 3 — Reinforcement Learning（强化学习）：模型未知时通过交互学习 policy。

## 核心概念 Core Concepts

- [[Reinforcement Learning]]：agent 通过和环境互动来学，不知道 T 和 R
- [[Model-Based Learning]]：先从经验估计 T 和 R，再解 MDP
- [[Model-Free Learning]]：不建模型，直接从经验估计 V 或 Q

## 被动强化学习 Passive RL（固定 policy）

- [[Passive RL]]：给定 fixed $\pi$，学 $V^\pi$
- [[Direct Evaluation]]：把每个 state 的 observed returns 平均
- [[TD Learning]]：每一步都更新 $V(s)$，用 sample target $r + \gamma V(s')$

## 主动强化学习 Active RL（自己选 action）

- [[Active Learning]]：agent 自己选择 action，同时学习
- [[Q-Learning]]：sample-based Q-value iteration，收敛到 $Q^*$
- [[Exploration vs Exploitation]]：试新的 vs 用已知的
- [[Epsilon-Greedy]]：以概率 $\varepsilon$ 随机选 action
- [[Exploration Function]]：给访问少的 (s,a) 加 bonus
- [[Regret]]：学习过程中因为非最优行为造成的累计损失

## 规模扩展 Scaling Up

- [[Approximate Q-Learning]]：学 weights 而不是 Q-table
- [[Feature-Based Representation]]：用 features 向量描述 state
- [[Linear Q Function]]：$Q(s,a) = w^T f(s,a)$

## Exam Patterns 考试题型

- [[Direct Evaluation from Episodes]]：从 episodes 计算 average returns
- [[TD Q-Learning Update]]：手算 TD / Q-learning update
- [[Approximate Q-Learning Calculation]]：用 features 和 weights 更新参数

## 跨主题 Cross-Topic

- [[Bellman Equation]]：TD target 在近似 Bellman backup
- [[Value Iteration]]：Q-learning 是 sampled VI
- [[MDP]]：RL 假设底层是 MDP 结构，只是 T 和 R 未知
