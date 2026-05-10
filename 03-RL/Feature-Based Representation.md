---
tags:
  - comp7404
  - rl
aliases: ["基于特征的表示"]
source: "[[_Sources/Lec 3 sum]]"
---
# Feature-Based Representation

Feature-Based Representation（基于特征的表示）是用一个 feature vector 来描述 state，而不是用原子化的 ID，从而在相似 state 之间实现泛化。

> Describe states by a vector of features instead of atomic identities, enabling generalization across similar states.

## Definition 定义

不再把每个 state 当作唯一的 ID，而是将其分解为 features：

$$f(s) = [f_1(s), f_2(s), \dots, f_n(s)]$$

示例（Pacman）：
- $f_1$ = 到最近幽灵的距离
- $f_2$ = 到最近豆子的距离
- $f_3$ = 幽灵的数量
- $f_4$ = Pacman 是否在隧道中？（0/1）

## Key Properties 关键性质

- 相似的 state → 相似的 feature vectors → 相似的 Q-values（泛化）
- 紧凑的表示：$n$ 个 feature vs 指数级的 state space
- Feature engineering 至关重要：错误的 features = 错误的泛化

## Exam Usage 考试用法

- 为给定的 RL 问题设计 features
- 解释 features 如何实现泛化

## Common Traps 易错点

- Feature 太少 → 无法捕捉重要的区分信息
- Feature 太多 → overfitting，学习缓慢
- Features 应该能从 state 中计算出来，而不需要知道模型

## Connections 关联概念

- [[Linear Q Function]] — $Q(s,a) = w^T f(s,a)$ 使用 feature vectors
- [[Approximate Q-Learning]] — 为 features 学习 weights
- [[Feature Scaling]] — 不同尺度的 features 在 RL 中也会导致类似问题

## Source

- [[_Sources/Lec 3 sum]]
