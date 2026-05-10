---
tags:
  - comp7404
  - ml-classifiers
aliases: ["S型函数", "ϕ(z)", "逻辑函数"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Sigmoid Function

> $\phi(z) = \frac{1}{1 + e^{-z}}$：把任意实数映射到 (0, 1) 区间，被解释为 probability。

## Definition 定义

$$\phi(z) = \frac{1}{1 + e^{-z}}$$

- $z = w^T x + b$（linear score）
- $\phi(z) \in (0, 1)$
- $\phi(0) = 0.5$
- $z \to +\infty \implies \phi(z) \to 1$
- $z \to -\infty \implies \phi(z) \to 0$

## Key Properties 关键性质

- 是 [[Log-Odds|logit]] 函数的 inverse（反函数）
- 光滑、可微（可以用 gradient-based learning）
- S 形曲线
- 输出被解释为 $P(y=1 \mid x; w)$

## Exam Usage 考试用法

- 默写 sigmoid 公式
- 计算给定 $z$ 的 sigmoid 输出值
- 解释输出代表什么（类别 1 的概率）

## Common Traps 易错点

- Sigmoid 输出不是最终的 class prediction——还需要一个 threshold 来做决策
- $\phi(z) + \phi(-z) = 1$（对 binary classification 很有用的性质）

## Connections 关联概念

- [[Logistic Regression]] —— sigmoid 就是它的 activation function
- [[Log-Odds]] —— logit 是 sigmoid 的逆函数
- [[Log Loss]] —— 使用 sigmoid 的输出值
- [[Adaline]] —— 也是 $w^T x$，但用的是 linear activation 而不是 sigmoid

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
