---
tags:
  - comp7404
  - ml-classifiers
aliases: ["分类误差", "分类错误率"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Classification Error

> $I_E(t) = 1 - \max_i p(i|t)$：假设节点预测为 majority class，被误分类的样本比例。

## Definition 定义

$$I_E(t) = 1 - \max_i p(i|t)$$

最简单的 impurity measure："如果我直接预测出现最多的那个类别，会有多大比例分错？"

## Key Properties 关键性质

| 用途 | 推荐？ | 原因 |
|-----|-------------|-----|
| 树生长（Growing） | 不推荐 | 对 class probabilities 的变化不够敏感 |
| 剪枝（Pruning） | 推荐 | 在 pruning 决策中表现不错 |

## Exam Usage 考试用法

- 解释为什么 classification error 适合 pruning 但不适合 tree growing
- 计算某个节点的 classification error

## Common Traps 易错点

- Classification error 比 Gini/Entropy 更不敏感——两个 splits 可能有相同的 error 但 Gini 差异很大
- 用 classification error 来生长树可能导致更差的树

## Connections 关联概念

- [[Gini Impurity]] —— 更推荐用于 tree growing
- [[Information Gain]] —— 通常用 Gini 或 Entropy，而不是 classification error
- [[Decision Tree]] —— error 在 pruning 阶段使用

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
