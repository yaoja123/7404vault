---
tags:
  - comp7404
  - ml-classifiers
aliases: ["支持向量", "支撑向量"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Support Vector

> 位于 margin 边缘的训练样本。它们决定了 decision boundary。

## Definition 定义

Support vectors 是离 separating hyperplane 最近的那些数据点，正好位于 margin boundary 上。

- 如果你移除或移动一个 support vector，decision boundary 就会改变
- 如果你移除一个远离边界的非 support vector，boundary 保持不变

## Key Properties 关键性质

- SVM 的解**只依赖**于 support vectors
- Sparse solution：通常只有一小部分训练点是 support vectors
- 某个点是 support vector 意味着约束 $y^{(i)}(w^T x^{(i)} + w_0) \ge 1$ 取等号（tight）

## Exam Usage 考试用法

- 在图中圈出 support vectors
- 解释什么是 support vectors，以及它们为什么重要

## Common Traps 易错点

- "Support vector" ≠ "任何靠近边界的训练样本" —— 它们是精确地位于 margin 边缘的
- 不是所有数据点都重要——只有 support vectors 起作用（sparse solution）

## Connections 关联概念

- [[SVM]] —— support vectors 定义了 SVM 的解
- [[Margin]] —— support vectors 位于 margin boundary 上
- [[Kernel SVM]] —— support vector 的概念可以推广到 kernel space

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
