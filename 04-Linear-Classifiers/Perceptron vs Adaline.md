---
tags:
  - comp7404
  - linear-classifiers
aliases: ["Perceptron 与 Adaline 对比"]
source: "[[_Sources/Lec 4 Perception and AdaLine]]"
---

# Perceptron vs Adaline

> Perceptron 和 Adaline 都是 linear classifiers。它们的核心区别在于 weight update 时使用的 output 类型。

## Definition 定义

Perceptron vs Adaline（感知机与 Adaline 对比）比较的是两种 linear classifiers 的 learning rule：Perceptron 用 threshold 后的 predicted label 更新，Adaline 用 threshold 前的 continuous linear output 最小化 SSE。

## Key Properties 关键性质

- **Same prediction family（同属线性分类）**：两者最终都用 linear decision boundary 做分类。
- **Different update signal（更新信号不同）**：Perceptron 用 classification mistake；Adaline 用 continuous error。
- **Different optimization view（优化视角不同）**：Adaline 有明确 differentiable cost function，Perceptron 更像 mistake-driven correction。

## Comparison 对比

| | Perceptron | Adaline（Batch GD） |
|---|---|---|
| Error term | $y - \hat{y}$（threshold 后的值） | $y - \phi(z)$（连续值） |
| 更新用的 output | 经过 threshold 之后 | threshold 之前（线性输出） |
| 更新时机 | 每个 sample | 每个 epoch（累加所有 samples） |
| Cost function | 无显式目标函数 | SSE $\frac{1}{2}\sum(y - \phi(z))^2$ |
| 优化方式 | Mistake-driven | Gradient descent |
| 收敛条件 | 只有 linearly separable 才收敛 | 始终收敛（SSE 是凸函数） |

## Key Intuition 关键直觉

- **Perceptron**："我分错了，把 decision boundary 朝这个点移动"
- **Adaline**："让我最小化所有点上的平均平方误差"

## Exam Usage 考试用法

- 从多个维度对比两个模型
- 给定一个小数据集，展示两个模型分别如何更新

## Common Traps 易错点

- 两者在最终预测时都使用 threshold——Adaline 只是在 weight update 时跳过了 threshold
- Perceptron 在每次错误预测时都更新；Adaline 每个 epoch 只更新一次，与是否正确无关

## Connections 关联概念

- [[Perceptron]] — 基于 threshold 的模型
- [[Adaline]] — 基于 continuous output 的模型
- [[Linear Classifier]] — 两者都属于这个家族
- [[Logistic Regression]] — 下一阶段的进化：sigmoid activation + log loss
- [[Batch Gradient Descent]] — Adaline 的优化方法

## Source 来源

- [[_Sources/Lec 4 Perception and AdaLine]]
