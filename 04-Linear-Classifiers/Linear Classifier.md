---
tags:
  - comp7404
  - linear-classifiers
aliases: ["线性分类器"]
source: "[[_Sources/Lec 4 Perception and AdaLine]]"
---

# Linear Classifier

> Linear Classifier（线性分类器）通过学习一个线性 decision boundary 来分类：$w^T x + b = 0$。

## Definition 定义

- Decision function：$z = w^T x + b = w_1 x_1 + w_2 x_2 + \dots + w_m x_m + b$
- Decision boundary：$w^T x + b = 0$（二维中是直线，高维中是 hyperplane）
- 分类规则：$\text{sign}(z)$ 或 $\text{threshold}(z)$

## Models Covered 包含的模型

| Model | Activation | Learning |
|-------|-----------|----------|
| [[Perceptron]] | Threshold（step function） | Mistake-driven |
| [[Adaline]] | Linear（identity） | Gradient descent on SSE |
| [[Logistic Regression]] | Sigmoid | Gradient descent on log loss |
| [[SVM]] | Sign | Margin maximization |

## Key Properties 关键性质

- 都是从数据中学习 $w$ 和 $b$
- Decision boundary 始终是线性的（可以通过 kernels 或 polynomial features 扩展为非线性）
- 可解释性强：weight 的大小反映 feature 的重要性

## Exam Usage 考试用法

- 解释 linear classifier 中的 "linear" 具体指什么
- 从 activation 和 objective 两个角度比较不同的 linear classifiers

## Common Traps 易错点

- "Linear" 指的是 decision boundary，不是模型的表达能力
- 对 features 做 nonlinear transformations 后，linear classifier 在原始空间中也能实现非线性分类

## Connections 关联概念

- [[Perceptron]] — 最古老/最简单的 linear classifier
- [[Adaline]] — 输出连续的 linear classifier
- [[Logistic Regression]] — 输出概率的 linear classifier
- [[SVM]] — 最大化 margin 的 linear classifier

## Source 来源

- [[_Sources/Lec 4 Perception and AdaLine]]
