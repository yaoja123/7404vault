---
tags:
  - comp7404
  - ml-classifiers
aliases: ["对数损失", "Binary Cross-Entropy", "二元交叉熵"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Log Loss

> Negative log-likelihood（负对数似然）：Logistic regression 最小化的 cost function。也叫 binary cross-entropy（二元交叉熵）。

## Definition 定义

$$J(w) = -\sum_i \left[ y^{(i)}\log(\phi(z^{(i)})) + (1-y^{(i)})\log(1-\phi(z^{(i)})) \right]$$

对于单个样本：
$$\text{loss} = \begin{cases} -\log(\phi(z)) & \text{if } y = 1 \\ -\log(1-\phi(z)) & \text{if } y = 0 \end{cases}$$

## Key Properties 关键性质

- 从 maximum likelihood estimation（极大似然估计）推导而来
- 对 confident wrong predictions（高置信度的错误预测）惩罚非常重
- $y \in \{0, 1\}$（不是 {−1, +1} —— 和 Perceptron 的编码方式不同）

## Exam Usage 考试用法

- 默写 log loss 公式
- 计算单个 prediction 的 log loss
- 解释为什么 confident mispredictions 会受到更重的惩罚

## Common Traps 易错点

- $y$ 必须编码成 0/1，不能是 −1/+1
- $\log(0)$ 没有定义——实际应用中，predictions 会被 clip 掉，避免正好等于 0 或 1

## Connections 关联概念

- [[Logistic Regression]] —— 最小化 log loss
- [[Sigmoid Function]] —— $\phi(z)$ 就是 predicted probability
- [[Regularization]] —— L2 penalty 是加在 log loss 上的

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
