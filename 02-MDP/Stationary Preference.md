---
tags:
  - comp7404
  - mdp
aliases: ["Stationary Preference", "平稳偏好"]
source: "[[_Sources/Lec 2 MDP]]"
---

# Stationary Preference 平稳偏好

> Stationary preference（平稳偏好）是一种关于 reward sequences 的偏好排序，添加相同的前缀后排序不变。

## Definition 定义

$(r, s_1, s_2, \dots) \succ (r, s'_1, s'_2, \dots) \iff (s_1, s_2, \dots) \succ (s'_1, s'_2, \dots)$

如果两个 sequences 的第一个 reward 相同，移除它不会改变哪个 sequence 更被偏好。

## Key Properties 关键性质

- **Additive rewards** 和 **discounted rewards** 都满足 stationary preference
- 取一个 sequence 中的 maximum reward 则**不**满足 stationarity

## Exam Usage 考试用法

- 给定一个 utility 定义，测试它是否满足 stationary preference
- 解释为什么 stationarity 对于一致的决策制定很重要

## Common Traps 易错点

- 这里的"Stationary"是关于 time-invariant preferences，不是 stationary distributions
- Quiz 例子：取 sequence 中的"max reward"会失败，因为给两个 sequences 添加相同前缀可能会改变相对的 max values

## Connections 关联概念

- [[Utility]] —— stationary preference 是 utility functions 的一个理想性质
- [[Discount Factor]] —— discounted utility 满足 stationarity
- [[MDP]] —— 假设 stationary preferences 以保证一致的 optimal policy

## Source 来源

- [[_Sources/Lec 2 MDP]]
