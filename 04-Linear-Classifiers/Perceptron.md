---
tags:
  - comp7404
  - linear-classifiers
aliases: ["感知机"]
source: "[[_Sources/Lec 4 Perception and AdaLine]]"
---

# Perceptron

> Perceptron（感知机）是最简单的 neural classifier：weighted sum → threshold → binary output，用 mistake-driven 方式更新 weights。

## Definition 定义

- Input：$x = [x_1, \dots, x_m]$
- Weights：$w = [w_1, \dots, w_m]$，bias $b = w_0$
- Net input：$z = w^T x + b$
- Output：$\hat{y} = \text{sign}(z)$ 或 threshold

## Training Algorithm 训练算法

```
1. 初始化 weights
2. 对每个 training sample x^(i)：
   a. 计算 y_hat = sign(w^T x^(i))
   b. 如果 y_hat != y^(i)，更新 weights
```

## Key Properties 关键性质

- **只有在**数据是 [[Linearly Separable]] 且 learning rate 足够小时，Perceptron 才保证收敛
- 如果数据不是 linearly separable：需要设置 max epochs 或容忍一定量的 misclassifications
- 受生物神经元启发：接收输入、整合信号、超过阈值则激活

## Exam Usage 考试用法

- 在小数据集上手动 trace 一个 epoch 的 Perceptron training
- 解释 Perceptron 的收敛条件

## Common Traps 易错点

- 如果数据不是 linearly separable，Perceptron **不会收敛**——weights 会振荡
- "同时更新所有 weights"——用旧 weights 计算 prediction，然后一次性更新所有 weights

## Connections 关联概念

- [[Perceptron Weight Update]] — 更新规则 $\Delta w_j = \eta(y - \hat{y}) x_j$
- [[Adaline]] — 连续输出版本，使用 gradient descent
- [[Perceptron vs Adaline]] — threshold vs linear activation 的对比
- [[Linear Classifier]] — Perceptron 是其中的一种
- [[Linearly Separable]] — 收敛条件

## Source 来源

- [[_Sources/Lec 4 Perception and AdaLine]]
