---
tags:
  - comp7404
  - ml-classifiers
aliases: ["维度灾难", "维数灾难"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Curse of Dimensionality

> 随着维度增加，数据变得稀疏，基于距离的方法（比如 KNN）会失效。

## Definition 定义

在低维（比如二维）中：点之间距离很近，nearest neighbors 确实是真正相似的。
在高维（比如 1000 维）中：所有点之间的距离大致相等，"最近" 这个概念失去了意义。

## Key Properties 关键性质

- Feature space 随着维度增加呈指数级稀疏
- 最近邻可能仍然很远 → 预测不可靠
- KNN 尤其容易受此影响

## Solutions 解决方案

- **Feature selection（特征选择）**：只保留相关维度
- **Dimensionality reduction（降维）**：PCA、t-SNE 等

## Exam Usage 考试用法

- 解释为什么 KNN 在高维下会失效
- 提出解决方案（feature selection、dimensionality reduction）

## Common Traps 易错点

- 这个 "curse" 主要影响基于距离的方法，不是所有 ML 模型
- 加更多 feature 不一定有帮助——无关 feature 只会徒增维度

## Connections 关联概念

- [[KNN]] —— 受 curse of dimensionality 影响最直接
- [[Feature Scaling]] —— scaling 有帮助但解决不了 curse
- [[Minkowski Distance]] —— 距离在高维中变得不那么有意义

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
