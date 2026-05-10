---
tags:
  - comp7404
  - ml-classifiers
aliases: ["逻辑回归", "LR"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Logistic Regression

> Logistic Regression（逻辑回归）虽然名字叫 regression，但其实是一个 classification model。它用 linear score + sigmoid 输出 probability。

## Definition 定义

Logistic Regression（逻辑回归）是一种 linear classification model：先计算 linear score，再用 sigmoid 把它转换成 class probability。

1. Linear score：$z = w^T x + b$
2. Sigmoid：$\phi(z) = \frac{1}{1 + e^{-z}}$ → $P(y=1 \mid x)$
3. 预测：要么 threshold（默认 0.5），要么 multi-class 用 $\arg\max$

## Core Assumption 核心假设

Features 和 **log-odds** 之间是线性关系：
$$\log\frac{p}{1-p} = w^T x + b$$

虽然输出的是 probability，但它本质上依然是一个 [[Linear Classifier]]。

## Key Properties 关键性质

- **Probability output（概率输出）**：输出 $P(y=1 \mid x)$，比 hard label 更可解释。
- **Likelihood training（似然训练）**：训练目标是 maximize likelihood，也等价于 minimize [[Log Loss]]。
- **Regularization（正则化）**：sklearn 默认使用 L2 penalty，强度由 [[C Parameter]] 控制。
- **Multi-class handling（多分类处理）**：可用 [[One-vs-All]]（OvR）把多分类拆成多个 binary tasks。

## Cost Function 代价函数

$$J(w) = -\sum_i \left[ y^{(i)}\log(\phi(z^{(i)})) + (1-y^{(i)})\log(1-\phi(z^{(i)})) \right]$$

| Prediction 预测 | True Label 真实标签 | Loss 损失 |
|-----------|------------|------|
| $\phi \approx 0$ | $y = 1$ | 非常大 |
| $\phi \approx 1$ | $y = 0$ | 非常大 |
| $\phi \approx y$ | 匹配 | 很小 |

## Exam Usage 考试用法

- 默写 sigmoid function
- 解释 logistic regression 实际上 regress 的是 log-odds
- 计算给定 prediction 下的 log loss
- 解释 [[C Parameter]] 变化带来的影响

## Common Traps 易错点

- 名字里带 "Regression"，但它是个 classification model
- Logistic regression 仍然是 linear classifier（在 $x$ 上是线性的，不是在输出上）
- `predict()` 返回 class labels；`predict_proba()` 返回 probabilities

## Connections 关联概念

- [[Sigmoid Function]] —— 把 linear score 变成 probability 的 activation function
- [[Log-Odds]] —— logistic regression 线性建模的对象
- [[Log Loss]] —— 它的 cost function
- [[Regularization]] —— 默认用 L2
- [[C Parameter]] —— inverse regularization strength
- [[Adaline]] —— 前身：linear activation → sigmoid
- [[Linear Classifier]] —— logistic regression 就是 linear classifier

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
