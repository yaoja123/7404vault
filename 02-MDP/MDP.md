---
tags:
  - comp7404
  - mdp
aliases: ["Markov Decision Process", "马尔可夫决策过程"]
source: "[[_Sources/Lec 2 MDP]]"
---

# MDP

> MDP（Markov Decision Process，马尔可夫决策过程）是一个 fully observable、stochastic、sequential decision problem，具有 Markovian transitions 和 additive rewards。

## Definition 定义

MDP（Markov Decision Process，马尔可夫决策过程）由以下 components 定义：
- **States** $s \in S$ —— agent 可能处于的所有状态
- **Actions** $a \in A$ —— agent 可以执行的所有动作
- **Transition probability** $T(s,a,s') = P(s' \mid s,a)$ —— Markovian，只依赖于当前的 $s,a$
- **Reward** $R(s,a,s')$ —— 每次 transition 之后收到的 reward
- **(Discounted)** additive utility over time

## Key Properties 关键性质

- **Fully observable**：agent 始终知道当前 state
- **Stochastic**：action 的结果是不确定的
- **Markovian**：未来只依赖于当前的 state-action，不依赖于历史
- **Additive rewards**：utility = sum of (discounted) rewards

## MDP vs Search 搜索问题对比

| Search Problem 搜索问题 | MDP 马尔可夫决策过程 |
|---------------|-----|
| Deterministic transitions，动作结果通常确定 | Probabilistic transitions，动作结果带概率 |
| Finds a path，输出一条路径 | Finds a policy，输出每个 state 的 action rule |
| Path cost，比较路径代价 | Expected sum of rewards，比较期望累计 reward |
| Goal test，关注是否到达目标 | Terminal/reward states，关注长期 reward |

## Exam Usage 考试用法

- 判断一个 given scenario 是否属于 MDP
- 针对一个具体问题列出 MDP 的 components（S, A, T, R）

## Common Traps 易错点

- "Fully observable" 并**不**意味着 deterministic —— 你能看到 state 但 action 的结果仍然是随机的
- MDP 的 solution 是一个 policy $\pi(s)$，而不是 fixed path（因为 outcomes 是 stochastic 的）

## Connections 关联概念

- [[Policy]] —— MDP 的 solution 是 policy 而不是 path
- [[Transition Probability]] —— 随机性（stochastic）的核心 component
- [[Bellman Equation]] —— 递归地定义 optimal values
- [[MDP vs Search]] —— 详细对比表格
- [[Reinforcement Learning]] —— 当 T 和 R 未知时的 MDP

## Source 来源

- [[_Sources/Lec 2 MDP]]
