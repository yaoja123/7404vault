---
tags:
  - comp7404
  - rl
aliases: ["线性Q函数"]
source: "[[_Sources/Lec 3 sum]]"
---

# Linear Q Function

Linear Q Function（线性 Q 函数）是 Q-learning 中最简单的 function approximation 形式：Q 是 features 的线性组合。

> The simplest form of function approximation for Q-learning: Q is a linear combination of features.

## Definition 定义

$$Q(s,a) = w_0 + w_1 f_1(s,a) + w_2 f_2(s,a) + \dots + w_n f_n(s,a) = w^T f(s,a)$$

- $w$：weight vector（我们学习的内容）
- $f(s,a)$：描述 state-action pair 的 feature vector

## Key Properties 关键性质

- 在 weight 上是线性的（但不一定在 state 上是线性的）
- 基于梯度的更新易于训练
- 计算高效
- 表达能力有限：只能表示 features 与 Q-values 之间的线性关系

## Exam Usage 考试用法

- 为给定的一组 features 写出 linear Q function
- 解释 weights 的更新规则（TD error 的 gradient）

## Common Traps 易错点

- "Linear" 是指在 weights $w$ 上是线性的，而不是在原始 state 上
- Features $f(s,a)$ 可以是 state 的非线性变换——整体函数在参数上仍然是"线性的"

## Connections 关联概念

- [[Approximate Q-Learning]] — linear Q 是其中一种 approximator 选择
- [[Feature-Based Representation]] — 提供 $f(s,a)$ vectors
- [[Q-Learning]] — 同样的 TD-style 更新，但现在更新的是 weights 而不是 Q-table 条目
- [[Linear Classifier]] — 相同的数学形式（$w^T x$），不同的学习目标

## Source

- [[_Sources/Lec 3 sum]]
