---
tags:
  - comp7404
  - mdp
aliases: ["Policy Improvement", "策略改进"]
source: "[[_Sources/Lec 2 MDP]]"
---

# Policy Improvement 策略改进

> 给定 $V^{\pi_i}$，通过 one-step lookahead 找到一个严格更好的 policy $\pi_{i+1}$。

## Definition 定义

$$\pi_{i+1}(s) = \arg\max_a \sum_{s'} T(s,a,s') \left[ R(s,a,s') + \gamma V^{\pi_i}(s') \right]$$

如果 $\pi_{i+1} = \pi_i$，说明 policy 已经 optimal —— 无法进一步改进了。

## Key Properties 关键性质

- 一步 improvement 就能得到一个至少和之前一样好的 policy
- 与 [[Policy Evaluation]] 结合 → [[Policy Iteration]]
- 使用与 [[Policy Extraction]] 相同的计算方式

## Exam Usage 考试用法

- 给定 $V^\pi$，执行一步 policy improvement
- 解释为什么新 policy 一定不比旧 policy 差

## Common Traps 易错点

- 仅靠 policy improvement 不能找到 optimal policy —— 需要反复 eval + improve
- Improvement step 需要 model（T 和 R），而 Q-learning 不需要

## Connections 关联概念

- [[Policy Evaluation]] —— 为 improvement 提供所需的 V
- [[Policy Iteration]] —— eval + improve 循环
- [[Policy Extraction]] —— 完全相同的计算方式
- [[Value Iteration]] —— 将 eval 和 improvement 隐式合并为一步

## Source 来源

- [[_Sources/Lec 2 MDP]]
