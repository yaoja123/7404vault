---
tags:
  - comp7404
  - ml-classifiers
aliases: ["偏差-方差权衡"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Bias-Variance Tradeoff

> ML 中最基本的矛盾：简单模型 bias 高（underfit），复杂模型 variance 高（overfit）。

## Definition 定义

- **Bias（偏差）**：由错误假设带来的误差（模型太简单，错过了数据中的模式）
- **Variance（方差）**：由对训练数据过于敏感带来的误差（模型学到了噪声）
- **Total error（总误差）** = bias + variance + irreducible noise（不可减少的噪声）

## The Tradeoff 权衡

| Model complexity 模型复杂度 | Bias 偏差 | Variance 方差 | Result 结果 |
|-----------------|------|----------|--------|
| 太简单 | 高 | 低 | Underfit |
| 恰到好处 | 平衡 | 平衡 | Good fit |
| 太复杂 | 低 | 高 | Overfit |

## Key Properties 关键性质

- 增加模型复杂度：bias ↓，variance ↑
- 降低模型复杂度：bias ↑，variance ↓
- 不同模型在这个 tradeoff 上处于不同的位置

## Exam Usage 考试用法

- 解释改变某个 hyperparameter 对 bias 和 variance 的影响
- 判断某个模型变化是增加了 bias 还是增加了 variance

## Common Traps 易错点

- Bias 和 variance 并**不**总是严格反比关系——但它们确实倾向于此消彼长
- 零训练误差 = bias 低但 variance 可能很高

## Connections 关联概念

- [[Overfitting vs Underfitting]] —— 这个 tradeoff 的实际表现
- [[Regularization]] —— 增加 bias，降低 variance
- [[C Parameter]] —— 小的 C = bias 更高，variance 更低
- [[KNN]] —— 大的 k = bias 更高，variance 更低
- [[Random Forest]] —— 降低单棵 Decision Tree 的 variance

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
