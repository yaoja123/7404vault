---
tags:
  - comp7404
  - linear-classifiers
aliases: ["Δw", "感知机权重更新"]
source: "[[_Sources/Lec 4 Perception and AdaLine]]"
---

# Perceptron Weight Update

> Perceptron Weight Update（感知机权重更新规则）根据 prediction error 和 input 值，按比例调整 weights。

## Definition 定义

$$\Delta w_j = \eta (y^{(i)} - \hat{y}^{(i)}) x_j^{(i)}$$

$$w_j := w_j + \Delta w_j$$

- $\eta$：learning rate（学习率）
- $y^{(i)}$：真实标签 true label（+1 或 −1）
- $\hat{y}^{(i)}$：预测标签 predicted label（+1 或 −1）
- $x_j^{(i)}$：第 $i$ 个样本的第 $j$ 个 feature

## Update Cases 更新情况

| True $y$ | Predicted $\hat{y}$ | $y - \hat{y}$ | Effect |
|----------|-------------------|---------------|--------|
| +1 | +1 | 0 | 不更新（分类正确） |
| −1 | −1 | 0 | 不更新（分类正确） |
| +1 | −1 | +2 | 增大 weights → 推向 +1 |
| −1 | +1 | −2 | 减小 weights → 推向 −1 |

## Key Properties 关键性质

- **所有 weights 必须同时更新**（向量操作，不能依次更新）
- Weight update 与 $x_j$ 成正比——值大的 features 会主导更新（所以要 [[Feature Scaling]]）
- Bias $w_0$ 用同样的方式更新（将 $x_0$ 视为 1）

## Exam Usage 考试用法

- 给定一个样本和当前 weights，计算一步 weight update
- 解释为什么 feature scaling 对 Perceptron 很重要

## Common Traps 易错点

- 不要更新一个 weight 后就重新计算 prediction——所有 weights 必须用**同一个** prediction 值
- $y$ 和 $\hat{y}$ 必须用相同的编码方式（都是 {+1, −1} 或都是 {1, 0}）

## Connections 关联概念

- [[Perceptron]] — 该 update rule 训练的模型
- [[Adaline]] — 不同的更新方式：用 continuous output，batch accumulation
- [[Perceptron vs Adaline]] — 两种 update rule 的详细对比
- [[Feature Scaling]] — 为什么 scaling 对这个更新规则很重要

## Source 来源

- [[_Sources/Lec 4 Perception and AdaLine]]
