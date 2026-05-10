---
tags:
  - comp7404
  - mdp
aliases: ["π(s)", "策略"]
source: "[[_Sources/Lec 2 MDP]]"
---

# Policy 策略

> $\pi(s)$：从每个 state 到 action 的映射，告诉 agent 在某个 state 下应该做什么。

## Definition 定义

Policy（策略）告诉 agent 在每个可能的 state 下该怎么做：$\pi: S \rightarrow A$

- **Optimal policy** $\pi^*$：在所有可能的 policies 中产生最高 expected utility 的那个
- Policy 是一个完整的 plan，而不是单一路径（因为 outcomes 是 stochastic 的）

## Key Properties 关键性质

- Living reward 会影响 policy 的形状：
  - Living reward 越负 → agent 越急于进入 terminal states
  - Living reward 接近零 → agent 愿意选择更长的安全路线
  - Living reward 为正 → agent 可能会避开 terminal states

## Exam Usage 考试用法

- 给定 value estimates，用 $\arg\max$ 提取 optimal policy
- 解释 living reward 如何改变 optimal policy

## Common Traps 易错点

- Policy 是**state**的函数，不是 state-action pair（那是 Q）
- 在 stochastic MDPs 中，policy extraction 需要用 expected values，不能简单比较邻居

## Connections 关联概念

- [[MDP]] —— policy 是 MDP 的 solution
- [[Q-Function]] —— $\pi^*(s) = \arg\max_a Q^*(s,a)$
- [[Policy Evaluation]] —— 计算给定 policy 的 $V^\pi$
- [[Policy Extraction]] —— 从 value function 中提取 policy
- [[Policy Iteration]] —— 迭代式地改进 policy

## Source 来源

- [[_Sources/Lec 2 MDP]]
