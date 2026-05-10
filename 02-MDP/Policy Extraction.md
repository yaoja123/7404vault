---
tags:
  - comp7404
  - mdp
aliases: ["Policy Extraction", "策略提取"]
source: "[[_Sources/Lec 2 MDP]]"
---

# Policy Extraction 策略提取

> 从 value function $V$ 中推导出对应的 policy，选择预期结果最好的那个 action。

## Definition 定义

$$\pi(s) = \arg\max_a \sum_{s'} T(s,a,s') \left[ R(s,a,s') + \gamma V(s') \right]$$

这是一个 **one-step lookahead（一步前瞻）**：对每个 action，计算执行它之后遵循 $V$ 所能得到的 expected value。

## Key Properties 关键性质

- 需要 T 和 R（model required）—— policy extraction 需要知道 model
- 在 stochastic MDPs 中，必须计算 expected value，不能只看 $V$ 最高的邻居
- $\arg\max$ 给出最佳 action(s)；如果平局，任意选一个

## Exam Usage 考试用法

- 给定 V values 和 MDP model，提取 optimal policy
- 解释为什么在 stochastic MDPs 中不能只看邻居的 V values

## Common Traps 易错点

- "直接选 V 最高的邻居"只在 deterministic MDPs 中成立
- Policy extraction 需要完整的 transition model T（不像 Q-values 直接把 action 编码在内）

## Connections 关联概念

- [[Policy]] —— $\pi(s)$ 是 extraction 的输出
- [[Policy Improvement]] —— 相同的计算方式，用于迭代过程
- [[Q-Function]] —— 如果你有 Q，可以直接 $\pi(s) = \arg\max_a Q(s,a)$（不需要 model）
- [[Value Function]] —— extraction 把 V 转换成可用的 policy

## Source 来源

- [[_Sources/Lec 2 MDP]]
