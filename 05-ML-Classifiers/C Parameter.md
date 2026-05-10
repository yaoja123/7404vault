---
tags:
  - comp7404
  - ml-classifiers
aliases: ["C参数", "逆正则化强度"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# C Parameter

> $C = 1/\lambda$：sklearn 里的 inverse regularization strength。$C$ 小 = 正则化强。

## Definition 定义

$C$ Parameter（C 参数）是 regularization strength 的倒数：$C = 1/\lambda$。在 sklearn 中，$C$ 越小表示 regularization 越强，模型越被限制。

| $C$ | $\lambda$ | Regularization | Model 模型 |
|-----|-----------|----------------|-------|
| 大 | 小 | 弱 | 更复杂，可能 overfit |
| 小 | 大 | 强 | 更简单，bias 更高 |

## Key Properties 关键性质

- **Inverse relation（反向关系）**：$C \uparrow$ means $\lambda \downarrow$，所以 regularization 变弱。
- **Bias-variance control（控制偏差方差）**：小 $C$ 通常 high bias / low variance；大 $C$ 通常 low bias / high variance。
- **Model-specific meaning（模型内含义不同）**：Logistic Regression 中控制 L2 penalty；SVM 中控制 margin violation penalty。

## In Logistic Regression 在逻辑回归中

- $C$ 很大 → 正则化弱 → 模型可以紧贴训练数据 → variance 高
- $C$ 很小 → 正则化强 → weights 被推向 0 → bias 高

## In SVM 在支持向量机中

- $C$ 很大 → 对 margin violations 惩罚重 → margin 更窄，更贴合数据 → variance 高
- $C$ 很小 → 对 violations 惩罚轻 → margin 更宽，允许更多错误 → bias 高

## Exam Usage 考试用法

- 预测增大/减小 $C$ 对 bias 和 variance 的影响
- 在 $C$ 和 $\lambda$ 之间转换
- 解释同一个参数在 LR 和 SVM 中方向的差异

## Common Traps 易错点

- $C$ 是 regularization strength 的**倒数** —— $C \uparrow$ 意味着 regularization $\downarrow$
- $C$ 在 SVM（违规惩罚）和 LogisticRegression（$\lambda$ 的倒数）中的含义不同
- 但直觉是一样的：$C$ 小 = 模型更简单

## Connections 关联概念

- [[Regularization]] —— $C = 1/\lambda$
- [[Logistic Regression]] —— 用 $C$ 来控制 L2 强度
- [[SVM]] —— $C$ 控制 violation penalty
- [[Bias-Variance Tradeoff]] —— $C$ 在两者之间调节

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
