---
tags:
  - comp7404
  - rl
aliases: ["基于模型的学习"]
source: "[[_Sources/Lec 3 sum]]"
---

# Model-Based Learning

Model-Based Learning（基于模型的学习）是从经验中学到一个 empirical MDP model，然后用标准的 MDP 算法来求解它。

> Learn an empirical MDP model from experience, then solve it with standard MDP algorithms.

## Definition 定义

**Step 1**：从经验中学习 empirical MDP model
- $\hat{T}(s,a,s') = \frac{\text{count}(s,a,s')}{\text{count}(s,a)}$
- $\hat{R}$ = 每次 transition 中观测到的 reward

**Step 2**：求解学到的 MDP（例如用 [[Value Iteration]] 或 [[Policy Iteration]]）

## Hand Calculation 手算方法

```
1. 选定一个 (s, a) pair
2. 统计它出现了多少次
3. 统计每个 s' 跟随了多少次
4. T̂ = count(s,a,s') / count(s,a)
5. R̂ = 该 transition 的 reward
```

## Expected Outcome Example 期望结果例子

Lecture 的 expected-age 类型题本质上是 model-based estimation：

- 先从 observed samples 估计 outcome probabilities。
- 再用 probability-weighted average 计算 expected value。
- 如果后续要选 action，就把学到的 $\hat{T}$ 和 $\hat{R}$ 当成一个 MDP 来解。

## Key Properties 关键性质

- 简单直观
- 当 state space 足够小、能够估计 T 和 R 时效果很好
- 可能会浪费精力去建模那些对 optimal policy 无关紧要的 MDP 部分

## Exam Usage 考试用法

- 给定一组 episodes，计算 empirical transition probabilities
- 比较 model-based 与 model-free 两种方法

## Common Traps 易错点

- 需要足够多的样本才能得到可靠的估计（稀疏的 (s,a) 计数意味着 noisy model）
- 当 state space 很大时，构建完整模型的代价很高

## Connections 关联概念

- [[MDP]] — 学到的模型就是一个 MDP
- [[Transition Probability]] — $\hat{T}$ 的估计目标
- [[Model-Free Learning]] — 跳过模型，直接学习 value
- [[Reinforcement Learning]] — 两种主要 RL 方法之一

## Source

- [[_Sources/Lec 3 sum]]
