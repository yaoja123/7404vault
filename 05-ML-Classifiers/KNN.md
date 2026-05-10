---
tags:
  - comp7404
  - ml-classifiers
aliases: ["K近邻", "K-Nearest Neighbors"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# KNN

> K-Nearest Neighbors（K 近邻）：一种 lazy、memory-based 的分类器。找到最近的 k 个训练样本，然后 majority vote。

## Definition 定义

```
1. 选好 k 和 distance metric
2. 对新样本，找出它的 k 个最近邻训练样本
3. 通过 majority vote 决定类别
```

## Key Properties 关键性质

| Property 属性 | Detail 细节 |
|----------|--------|
| Type 类型 | Lazy / memory-based / instance-based |
| Training 训练 | 没有——只是存数据 |
| Prediction 预测 | 慢（需要扫描所有训练样本）|
| Storage 存储 | 高（必须保留全部训练数据）|
| Sensitivity 敏感性 | 需要 feature scaling |

## Choosing k 如何选择 k

| k | Effect 效果 |
|---|--------|
| 小 | Variance 高，容易 overfit，决策边界复杂 |
| 大 | Bias 高，容易 underfit，决策边界平滑 |

## Exam Usage 考试用法

- 解释 "lazy learning" 是什么意思
- 预测改变 k 会带来什么效果
- 解释为什么 KNN 需要 scaling，以及为什么受 curse of dimensionality 影响

## Common Traps 易错点

- KNN "训练" 是瞬间完成的（只是存数据），但预测很慢
- 不做 feature scaling 的话 Euclidean distance 毫无意义
- k = 1 的时候训练误差永远是 0，但泛化能力极差

## Connections 关联概念

- [[Minkowski Distance]] —— 所用的 distance metric
- [[Curse of Dimensionality]] —— KNN 在高维度下会失效
- [[Feature Scaling]] —— 对基于距离的方法至关重要
- [[Bias-Variance Tradeoff]] —— k 控制着 bias-variance 的权衡

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
