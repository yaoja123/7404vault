---
tags:
  - comp7404
  - ml-classifiers
aliases: ["间隔", "分类间隔"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Margin

> 指 separating hyperplane 和离它最近的训练样本之间的距离。

## Definition 定义

$$\text{Margin} = \frac{2}{\lVert w \rVert}$$

- Positive class 在 street 的一侧
- Negative class 在另一侧
- 中心线 = decision boundary
- 位于 street 边缘的点 = support vectors

## Key Properties 关键性质

- Margin 越大 → 模型越鲁棒，对噪声越不敏感
- Margin 越小 → 模型对训练数据拟合更紧，可能 overfit
- 最大化 margin $\iff$ 最小化 $\lVert w \rVert$（或 $\frac{1}{2}\lVert w \rVert^2$）

## Exam Usage 考试用法

- 默写 margin 公式
- 解释为什么更大的 margin = 更好的泛化能力（直觉上理解）

## Common Traps 易错点

- Margin 宽度是 $\frac{2}{\lVert w \rVert}$，**不是** $\lVert w \rVert$
- Margin 是垂直于 decision boundary 测量的
- Decision boundary 本身是 $w^T x + w_0 = 0$，**不是** margin

## Connections 关联概念

- [[SVM]] —— 以最大化 margin 为目标的模型
- [[Support Vector]] —— 位于 margin 边缘的点
- [[Hard Margin vs Soft Margin]] —— hard margin 要求所有点在 margin 之外；soft margin 允许违规

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
