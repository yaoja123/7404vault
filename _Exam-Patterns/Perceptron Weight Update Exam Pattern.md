---
tags:
  - comp7404
  - exam-pattern
aliases: []
source: "[[_Sources/Lec 4 Perception and AdaLine]]"
---

# Perceptron Weight Update (Exam)

## Trigger Wording 题目长什么样

看到 "Apply one epoch of Perceptron training to this dataset" 这种表述，就是让你对数据集完整跑一轮 perceptron 训练。

看到 "Compute the weight updates for the following misclassified samples"，明确要求对分类错误的样本计算权重更新量。

看到 "Will the Perceptron converge on this data? Why or why not?" 考察你对线性可分性（linear separability）的理解。

## Required Concepts 需要掌握的概念

- [[Perceptron]] — 阈值分类器（threshold classifier）
- [[Perceptron Weight Update]] — $\Delta w_j = \eta(y - \hat{y})x_j$
- [[Linearly Separable]] — perceptron 收敛的充要条件

## Formula / Pseudocode 公式 / 伪代码

```
Initialize w = [0, 0, ..., 0], b = 0

For each sample (x, y):
    y_hat = sign(w^T x + b)
    if y_hat != y:
        Δw = η × (y - y_hat) × x
        w = w + Δw
        b = b + η × (y - y_hat)
```

## Step-by-Step Solving 解题步骤

1. 初始化所有 weights 为 0（或题目给定的初始值）。
2. 对每个样本：计算 $z = w^T x + b$。
3. $\hat{y} = \text{sign}(z)$ → $z \ge 0$ 输出 +1，$z < 0$ 输出 -1。
4. 如果 $\hat{y} \neq y$：**同时**更新所有 weights（向量更新，不是逐个更新）。
5. Bias 更新：$b \leftarrow b + \eta(y - \hat{y})$。

## Common Traps 常见错误

- 所有 weights 要**同时**更新（向量更新），不是逐个依次更新。
- $y$ 和 $\hat{y}$ 必须使用 {+1, -1} 编码。
- $(y - \hat{y})$ 的值可能是 0（正确）、+2（真实 +1 但预测 -1）、或 -2（真实 -1 但预测 +1）。
- 如果数据**不是**线性可分的，Perceptron 不会收敛（weights 会来回振荡）。

## Connections 关联笔记

- [[Perceptron]] — 模型概览
- [[Perceptron Weight Update]] — 更新规则详解
- [[Linearly Separable]] — 收敛条件
- [[Perceptron vs Adaline]] — 与 Adaline 更新规则的对比

## Source 来源

- [[_Sources/Lec 4 Perception and AdaLine]]
