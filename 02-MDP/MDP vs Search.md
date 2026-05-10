---
tags:
  - comp7404
  - mdp
aliases: ["MDP vs Search", "MDP 与搜索对比"]
source: "[[_Sources/Lec 2 MDP]]"
---

# MDP vs Search MDP 与搜索对比

> Search 找到一条固定路径；MDP 找到一个覆盖所有可能 outcomes 的 policy。

## Definition 定义

| Aspect | Search Problem | MDP |
|--------|---------------|-----|
| Transitions | Deterministic | Stochastic $T(s,a,s')$ |
| Solution | 动作序列（path） | Policy $\pi(s)$ |
| Cost/Reward | 路径成本（最小化） | Expected reward（最大化） |
| Uncertainty | 无 | 动作有随机结果 |
| Goal | 到达目标 state | 最大化 expected utility |
| Known | World model | T 和 R |

## Key Properties 关键性质

- Search = MDP 的 special case（deterministic transitions + uniform rewards）
- MDP 需要考虑每个 action 的所有可能 outcomes
- 在 MDP 中，你不能规划单一路径，因为你不知道哪个 outcome 会发生

## Exam Usage 考试用法

- 给定一个 scenario，判断它是 search problem 还是 MDP
- 解释从 search 过渡到 MDP 时发生了什么变化

## Common Traps 易错点

- MDP 中的"fully observable"并**不**意味着 deterministic —— observation 和 determinism 是两个独立的性质
- Search 和 MDP 都可以 fully observable；区别在于 stochastic transitions 和 additive rewards

## Connections 关联概念

- [[Search Problem]] —— deterministic 的对应概念
- [[MDP]] —— MDP 的完整定义
- [[Reinforcement Learning]] —— T 和 R 未知时的 MDP
- [[Expectimax]] —— 树状结构的 MDP value computation

## Source 来源

- [[_Sources/Lec 2 MDP]]
