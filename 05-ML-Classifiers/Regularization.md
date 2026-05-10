---
tags:
  - comp7404
  - ml-classifiers
aliases: ["正则化", "L2 Regularization", "L2正则化"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Regularization

> 在 loss function 上加一个对大权重的 penalty，从而防止 overfitting。

## Definition 定义

**L2 Regularization（L2 正则化）**：
$$J(w) = \text{Log Loss} + \frac{\lambda}{2} \lVert w \rVert^2$$

- $\lambda$：regularization strength（越大 = 惩罚越强）
- 惩罚 magnitude 大的 weights（鼓励小而分散的权重）

## Why Regularization? 为什么要正则化？

1. **减少 overfitting** —— 更简单的模型泛化能力更好
2. **处理 collinearity（多重共线性）** —— 当 features 之间相关时，正则化可以稳定 weights
3. **过滤噪声** —— 无关 features 的 weights 会趋近于 0
4. **模型更简单、更稳定**

> Regularization + gradient-based model → 通常需要 [[Standardization]]（这样所有 weights 才能被公平地惩罚）。

## Key Properties 关键性质

- L2 把所有 weights 往零的方向缩小（但不强制变成精确的 0）
- L1（Lasso）把一些 weights 强制变成精确的 0（相当于 feature selection）
- sklearn 用 $C = 1/\lambda$，所以 **$C$ 小 = 正则化强**

## Exam Usage 考试用法

- 解释为什么 regularization 需要 standardization
- 在 $C$ 和 $\lambda$ 之间做转换

## Common Traps 易错点

- $C$ 和 $\lambda$ 是反比关系——很多同学会搞混
- sklearn 里默认正则化也会惩罚 bias term $w_0$

## Connections 关联概念

- [[C Parameter]] —— sklearn 里的 inverse regularization
- [[Logistic Regression]] —— 默认用 L2
- [[Standardization]] —— 正则化需要它才能公平地起作用
- [[Overfitting vs Underfitting]] —— 正则化是用来对抗 overfitting 的

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
