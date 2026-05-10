---
tags:
  - comp7404
  - linear-classifiers
aliases: ["批量梯度下降"]
source: "[[_Sources/Lec 4 Perception and AdaLine]]"
---

# Batch Gradient Descent

> Batch Gradient Descent（批量梯度下降）在每次更新前先累加所有 training samples 的 error，然后一次性更新 weights。

## Definition 定义

1. 计算所有 training samples 的 gradients
2. 对 gradients 求和（或求平均）
3. 一次性更新 weights

$$\Delta w_j = \eta \sum_i (y^{(i)} - \phi(z^{(i)})) x_j^{(i)}$$

## Key Properties 关键性质

- 每次更新都使用整个 training set
- 对于凸 cost function（如 SSE），保证收敛到 global minimum
- 在大数据集上可能很慢（每次更新都要处理所有 samples）
- 收敛稳定：gradient 是在所有样本上平均得到的

## Variants 变体

| Variant | Update frequency | Pros/Cons |
|---------|-----------------|-----------|
| Batch GD | 每个 epoch 一次 | 稳定，大数据集慢 |
| SGD | 每个 sample | 快，但 noisy |
| Mini-batch GD | 每个小 batch | 速度和稳定性的平衡 |

## Optimization Pitfalls 优化陷阱

- 如果 learning rate 太大，cost / validation error 可能持续上升，说明 updates overshoot。
- 如果 learning rate 太小，cost 会下降但非常慢。
- 对 Logistic Regression 这类 convex objective，Gradient Descent 不会卡在 bad local minimum；问题通常是 scale、learning rate 或 stopping。
- Validation error 持续上升通常表示 overfitting 或 learning rate 不合适；单次上升不足以立刻停止，尤其在 [[Mini-Batch Learning]] 中。

## Exam Usage 考试用法

- 给定一个小数据集，为 Adaline 手动计算一个 epoch 的 Batch GD
- 解释 Batch GD 和 SGD 的区别
- 判断 validation error 曲线说明了什么，以及如何调整 learning rate / stopping

## Common Traps 易错点

- Batch GD ≠ SGD——Batch 是在**所有** samples 都处理完才更新
- Learning rate $\eta$ 需要谨慎选择——太大则发散，太小则收敛太慢

## Connections 关联概念

- [[Adaline]] — Batch GD 是 Adaline 的标准训练方法
- [[Feature Scaling]] — 能加速 gradient descent 收敛
- [[Standardization]] — 让 cost surface 更接近球形，从而更快收敛
- [[Stochastic Gradient Descent]] — 每个 sample 更新一次
- [[Mini-Batch Learning]] — batch 与 SGD 的折中

## Source 来源

- [[_Sources/Lec 4 Perception and AdaLine]]
