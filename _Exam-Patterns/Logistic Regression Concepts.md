---
tags:
  - comp7404
  - exam-pattern
aliases: []
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Logistic Regression Concepts

## Trigger Wording 题目长什么样

看到 "Write the sigmoid function. What does its output represent?" 这种表述，就是考 sigmoid 的数学形式和含义。

看到 "Explain the relationship between log-odds and features in logistic regression"，考察 log-odds 与线性得分之间的关系。

看到 "Describe the effect of changing C on the model"，考的是正则化参数 C 对模型复杂度的影响。

看到 "Compute the log loss for a given prediction"，让你手算 log loss。

## Required Concepts 需要掌握的概念

- [[Logistic Regression]] — 线性得分 + sigmoid → 概率输出
- [[Sigmoid Function]] — $\phi(z) = \frac{1}{1+e^{-z}}$
- [[Log-Odds]] — $\log\frac{p}{1-p} = w^T x + b$
- [[Log Loss]] — $-\sum[y\log(\phi) + (1-y)\log(1-\phi)]$
- [[C Parameter]] — $C = 1/\lambda$，C 越小正则化越强

## Formula / Pseudocode 公式 / 伪代码

**Sigmoid 函数**：$\phi(z) = \frac{1}{1+e^{-z}}$

**预测概率**：$P(y=1 \mid x) = \phi(w^T x + b)$

**Log loss（单样本）**：$-y\log(\phi) - (1-y)\log(1-\phi)$

## Step-by-Step Solving 解题步骤

1. 计算 $z = w^T x + b$（线性得分）。
2. 用 sigmoid 转为概率：$\phi(z)$。
3. 做分类预测：设定阈值（默认 0.5）。
4. 做评估：用真实标签计算 log loss。

## Common Traps 常见错误

- 名字带 "Regression" 但实际是分类算法，别搞混。
- $\phi(z)$ 不是类别预测 — 它是 P(class 1) 的概率。
- C 越小 = 正则化越强 = 模型越简单（因为 C 是 $\lambda$ 的**倒数**）。
- Log loss 中的 $y$ 必须是 0/1 编码（不是 -1/+1）。
- `predict()` 返回类别标签，`predict_proba()` 返回概率值。

## Connections 关联笔记

- [[Logistic Regression]] — 模型概览
- [[Sigmoid Function]] — 激活函数
- [[Log-Odds]] — 线性模型建模的对象
- [[Log Loss]] — 损失函数
- [[C Parameter]] — 正则化控制

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
