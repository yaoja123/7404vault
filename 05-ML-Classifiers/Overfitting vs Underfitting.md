---
tags:
  - comp7404
  - ml-classifiers
aliases: ["过拟合 vs 欠拟合"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Overfitting vs Underfitting

> Overfitting（过拟合）：模型太复杂，把噪声也记住了。Underfitting（欠拟合）：模型太简单，学不到数据中的模式。

## Definition 定义

| Condition 状态 | Train Error | Test Error | Problem 问题 |
|-----------|------------|------------|---------|
| Good fit 良好 | 低 | 低 | 好 |
| Overfitting 过拟合 | 低 | 高 | 模型太复杂 |
| Underfitting 欠拟合 | 高 | 高 | 模型太简单 |

## Key Properties 关键性质

- Overfitting → variance 高（对训练数据过于敏感）
- Underfitting → bias 高（对数据做了错误假设）
- 目标：找到 bias 和 variance 之间的最佳平衡点

## Exam Usage 考试用法

- 根据 train/test error 诊断 overfitting 还是 underfitting
- 提出修正方案：overfitting 用 regularization，underfitting 增加模型 capacity

## Common Traps 易错点

- 训练误差低 + 测试误差高 = overfitting（不是 "表现好"）
- 加更多数据能缓解 overfitting，但解决不了 underfitting

## Connections 关联概念

- [[Bias-Variance Tradeoff]] —— over/underfitting 的理论基础
- [[Regularization]] —— 通过惩罚复杂度来解决 overfitting
- [[Decision Tree]] —— 树太深 = overfit，树太浅 = underfit
- [[C Parameter]] —— 小的 C = 更多正则化 = 抑制 overfitting

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
