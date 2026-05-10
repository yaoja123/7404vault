---
tags:
  - comp7404
  - ml-classifiers
aliases: ["随机森林", "RF"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Random Forest

> Random Forest（随机森林）是很多棵深 Decision Tree 的 ensemble，每棵树都在 bootstrap sample 上训练，并随机选择 feature subsets。通过 averaging 来降低 variance。

## Definition 定义

```
对 k 棵树：
    1. Bootstrap sample：从 n 个点中**有放回**地抽取 n 个
    2. 生长一棵深的 Decision Tree：
       - 在每个节点，随机选 d 个 features
       - 只在这 d 个 features 中找最佳 split
    3. 重复
最终预测：majority vote（多数投票）
```

## Why it works 为什么有效

- 单棵树：variance 高、容易 overfit
- 多棵多样的树 → 错误互相抵消 → variance 降低
- 两个随机来源：bootstrap samples + 随机选取 feature subsets

## Key Properties 关键性质

- **降低 variance**——比单个 Decision Tree 更低
- 比单棵树更难解释
- Bootstrap size：越小 → 多样性越大 → 越不容易 overfit（但太小会降低 accuracy）
- 不需要 feature scaling（和 Decision Trees 一样）

## Bootstrap Sample Size 样本大小

Lecture 中的 Random Forest creation 强调：每棵树通常从 $n$ 个 training instances 中有放回抽取 $n$ 个作为 bootstrap sample。

- 因为是 with replacement，同一个 sample 可以出现多次。
- 某些 samples 不会进入该 tree 的 bootstrap sample。
- bootstrap sample size 影响 trees 的 diversity：更小更随机，但单棵树信息更少。

## Exam Usage 考试用法

- 解释两个随机来源分别是什么
- 描述 Random Forest 的创建过程
- 和单棵 Decision Tree 比较（variance 降低）
- 解释 bootstrap sample 为什么是 with replacement，以及 sample size 如何影响 diversity

## Common Traps 易错点

- Random Forest 并**不是**在每个 split 都用全部 features——随机选取 feature subset 是关键
- Bootstrap sampling 是**有放回**的（同一个样本可以出现多次）
- 树越多 ≠ 永远更好（收益递减）

## Connections 关联概念

- [[Decision Tree]] —— 基础学习器
- [[Bias-Variance Tradeoff]] —— RF 降低 variance 而不会大幅增加 bias
- [[Overfitting vs Underfitting]] —— RF 比单棵 DT 更不容易 overfit

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
