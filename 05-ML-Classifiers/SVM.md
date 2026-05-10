---
tags:
  - comp7404
  - ml-classifiers
aliases: ["支持向量机", "Support Vector Machine"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# SVM

> Support Vector Machine（支持向量机）：在类别之间最大化 margin，而不只是把数据分开。

## Definition 定义

| Model 模型 | Goal 目标 |
|-------|------|
| [[Perceptron]] | 最小化分类错误 |
| SVM | **最大化 margin** |

找到一条 separating hyperplane，让它在类别之间形成尽可能宽的 "street"。

## Core Concepts 核心概念

- **Margin**：$\frac{2}{\lVert w \rVert}$ —— 决策边界那条 "street" 的宽度
- **Support Vectors（支持向量）**：位于 margin 边缘的点（它们 "支撑" 着决策边界）
- 最大化 margin = 最小化 $\lVert w \rVert$
- 只有 [[Support Vector|support vectors]] 决定决策边界——其他点无关紧要

## Key Properties 关键性质

- 最大化 margin → 对噪声更鲁棒
- 对 [[Feature Scaling]] 很敏感（因为 margin 基于距离计算）
- 约束条件：$y^{(i)}(w^T x^{(i)} + w_0) \ge 1$（hard margin）
- 两种变体：hard margin 和 soft margin

## Exam Usage 考试用法

- 解释 SVM 到底在优化什么（margin，不只是 accuracy）
- 在图中标出 support vectors
- 默写 margin 公式

## Common Traps 易错点

- SVM 最大化的是 margin，而不是最小化 error——和 Perceptron 不同
- Support vectors 是 data points，不是线性代数意义上的 vector
- SVM 需要 feature scaling（和 Decision Trees 不同）

## Connections 关联概念

- [[Margin]] —— SVM 最大化的对象
- [[Support Vector]] —— 位于 margin 边缘的数据点
- [[Hard Margin vs Soft Margin]] —— SVM 的两种变体
- [[Slack Variable]] —— 允许 soft margin 违规
- [[Kernel SVM]] —— 非线性扩展
- [[Linear Classifier]] —— 线性 SVM 就是一个 linear classifier
- [[C Parameter]] —— 控制 soft-margin SVM 中的 violation penalty

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
