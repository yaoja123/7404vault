---
tags:
  - comp7404
  - linear-classifiers
  - moc
---

# Linear Classifiers MOC

> Lecture 4 — Perceptron 和 Adaline：机器学习分类器的起点。

## ML Fundamentals 机器学习基础

- [[ML Workflow]]：preprocessing → learning → evaluation，机器学习流程的三步主线
- [[Feature Scaling]]：feature scale 会影响 distance、gradient 和 convergence，需要时先缩放
- [[Standardization]]：$x' = (x - \mu)/\sigma$，只在 training set 上 fit 参数

## Core Models 核心模型

- [[Linear Classifier]]：$w^T x + b = 0$ 这条线就是 decision boundary
- [[Perceptron]]：threshold 激活，错了才更新（mistake-driven）
- [[Perceptron Weight Update]]：$\Delta w_j = \eta(y - \hat{y})x_j$
- [[Linearly Separable]]：Perceptron 收敛的前提条件
- [[Adaline]]：linear 激活，最小化 SSE
- [[Batch Gradient Descent]]：把所有 sample 的 error 累加后再更新
- [[Stochastic Gradient Descent]]：每个 sample 更新一次，快但 noisy
- [[Mini-Batch Learning]]：每个小 batch 更新一次，速度与稳定性的折中
- [[Perceptron vs Adaline]]：threshold vs linear output，逐样本 vs batch

## Exam Patterns 考试题型

- [[Perceptron Weight Update Exam Pattern]]：按样本手算 perceptron weights 和 bias 更新

## Cross-Topic 跨主题

- [[Logistic Regression]]：把 hard threshold 换成 sigmoid probability output
- [[SVM]]：同样是 linear classifier，但目标是 maximize margin
