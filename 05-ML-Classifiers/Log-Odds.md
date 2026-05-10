---
tags:
  - comp7404
  - ml-classifiers
aliases: ["对数几率", "logit", "对数赔率"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Log-Odds

> $\log\frac{p}{1-p}$：odds ratio 的对数。Logistic regression 把它建模为 features 的线性函数。

## Definition 定义

- **Odds（几率）**：$\frac{p}{1-p}$ —— 比如 $p=0.8$ 的时候 odds $= 4$（类别 1 出现的可能性是 4 倍）
- **Log-odds（logit）**：$\log\frac{p}{1-p}$ —— 把 probability 从 $(0,1)$ 映射到 $(-\infty, +\infty)$

## Core Relationship 核心关系

$$\log\frac{p}{1-p} = w^T x + b$$

流程就是：Features → linear combination → log-odds → sigmoid → probability。

## Key Properties 关键性质

- Logit 是 [[Sigmoid Function|sigmoid]] 的逆函数：$\text{logit}(p) = z \iff \text{sigmoid}(z) = p$
- 把 probability 扩展到全体实数范围（这样才能做线性建模）

## Exam Usage 考试用法

- 在 probability、odds 和 log-odds 之间相互转换
- 解释 "logistic regression 假设 features 和 log-odds 之间呈线性关系"

## Common Traps 易错点

- Odds ≠ probability：$p=0.8$ 时 odds $=4$，不是 $0.8$
- 所谓 "linear" 是在 log-odds space 里，不是在 probability space

## Connections 关联概念

- [[Logistic Regression]] —— 基于这个关系构建的模型
- [[Sigmoid Function]] —— 把 log-odds 转回 probability
- [[Log Loss]] —— 从这个公式推导出来的 cost function

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
