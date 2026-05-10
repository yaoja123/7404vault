---
tags:
  - comp7404
  - linear-classifiers
aliases: ["ADAptive LInear NEuron", "自适应线性神经元"]
source: "[[_Sources/Lec 4 Perception and AdaLine]]"
---

# Adaline

> Adaline（ADAptive LInear NEuron，自适应线性神经元）是一种 linear classifier，使用连续的 linear activation，通过 gradient descent 最小化 SSE。

## Definition 定义

- Net input 与 Perceptron 相同：$z = w^T x + b$
- Activation：$\phi(z) = z$（线性/identity——训练时**不**用 threshold）
- 最终预测（训练完成后）：对 $\phi(z)$ 施加 threshold
- 目标函数：最小化 $SSE = \frac{1}{2} \sum_i (y^{(i)} - \phi(z^{(i)}))^2$

## Weight Update (Batch GD) 权重更新

$$\Delta w_j = \eta \sum_i (y^{(i)} - \phi(z^{(i)})) x_j^{(i)}$$

将所有 training samples 的 error 累加起来，每个 epoch 统一更新一次。

## Key Properties 关键性质

| | Perceptron | Adaline |
|---|---|---|
| 更新用的 activation | Threshold output | Linear output $\phi(z) = z$ |
| 更新时机 | 每个 sample | 每个 epoch（batch） |
| Objective | 无显式目标函数 | SSE cost function |
| 优化方式 | Mistake-driven | Gradient descent |

## Exam Usage 考试用法

- 比较 Perceptron 和 Adaline 的 update rule
- 解释为什么 Adaline 在 weight update 中使用 continuous output
- 对一个小数据集手动计算一个 epoch 的 Adaline Batch GD

## Common Traps 易错点

- Adaline 在最终预测时**仍然使用** threshold（仅在训练过程中不用）
- "Linear" activation 意味着没有 squashing——output 直接等于 $w^T x$
- Batch GD 是在**所有** samples 的 error 累加完之后才更新

## Connections 关联概念

- [[Perceptron]] — 基于 threshold 的对应模型
- [[Perceptron vs Adaline]] — 详细对比
- [[Batch Gradient Descent]] — Adaline 使用的优化算法
- [[Linear Classifier]] — Adaline 是一种 linear classifier
- [[Logistic Regression]] — 用 sigmoid 替代了 linear activation

## Source 来源

- [[_Sources/Lec 4 Perception and AdaLine]]
