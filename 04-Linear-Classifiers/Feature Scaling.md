---
tags:
  - comp7404
  - linear-classifiers
aliases: ["特征缩放"]
source: "[[_Sources/Lec 4 Perception and AdaLine]]"
---

# Feature Scaling

> Feature Scaling（特征缩放）的目的是将 features 缩放到可比较的范围，避免某个 feature 在 weight update 或 distance calculation 中占据主导地位。

## Definition 定义

| Method | Formula | Parameters from train |
|--------|---------|----------------------|
| Standardization | $x' = \frac{x - \mu}{\sigma}$ | $\mu$, $\sigma$ |
| Min-max scaling | $x' = \frac{x - \min}{\max - \min}$ | min, max |

## Why It Matters 为什么重要

不做 scaling 时：
```
x1: 0 to 1
x2: 0 to 10000
→ w2 direction 的敏感度是 w1 的 10000 倍 → cost surface 又窄又长
→ Gradient descent 收敛极慢
```

做了 standardization（mean=0, std=1）之后：所有 features 按比例贡献。

## Key Properties 关键性质

- **必须做 scaling** 的模型：gradient descent models、SVM、KNN、带 regularization 的 Logistic Regression
- **不太需要** scaling 的模型：Decision Trees、Random Forests（基于 split，不基于 distance）
- 也可以只对部分 features 做 standardization

## Exam Usage 考试用法

- 解释为什么 feature scaling 对 gradient-based 和 distance-based 模型很重要
- 判断哪些模型需要 scaling、哪些不需要

## Common Traps 易错点

- Scaling 必须只用 training set 的统计量（与所有 preprocessing 规则一致）
- 不是所有模型都需要 scaling——Decision Trees 不关心 feature magnitudes

## Connections 关联概念

- [[Standardization]] — 最常用的 scaling 方法
- [[ML Workflow]] — scaling 是 preprocessing 的一步
- [[Batch Gradient Descent]] — scaling 能加速 gradient descent 收敛
- [[KNN]] — 基于 distance，极其依赖 scaling
- [[SVM]] — 基于 margin，对 feature scales 敏感

## Source 来源

- [[_Sources/Lec 4 Perception and AdaLine]]
