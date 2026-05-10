---
tags:
  - comp7404
  - exam-pattern
aliases: []
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# KNN Concepts

## Trigger Wording 题目长什么样

看到 "How does changing k affect the KNN classifier?" 这种表述，就是考察 k 对 bias-variance tradeoff 的影响。

看到 "Explain why KNN requires feature scaling"，问你 KNN 为什么需要特征缩放。

看到 "What is the curse of dimensionality and how does it affect KNN?" 考察维度灾难的概念及其对 KNN 的影响。

看到 "Name the distance metric with p=1 and p=2"，考 Minkowski distance 中 p 参数对应的距离度量。

## Required Concepts 需要掌握的概念

- [[KNN]] — lazy learning、memory-based、k 个近邻的多数投票
- [[Minkowski Distance]] — $(\sum |x_j - x'_j|^p)^{1/p}$
- [[Curse of Dimensionality]] — 高维空间使距离度量失去意义
- [[Feature Scaling]] — 对基于距离的方法至关重要
- [[Bias-Variance Tradeoff]] — k 控制着 bias 和 variance 的平衡

## Formula / Pseudocode 公式 / 伪代码

**KNN 算法**：找 k 个最近邻 → 多数投票决定类别

**Minkowski 距离**：$d(x,x') = (\sum |x_j - x'_j|^p)^{1/p}$

## Key Relationships 关键关系

| k | Bias | Variance | 决策边界 |
|---|------|----------|----------|
| 小 | 低 | 高 | 复杂、过拟合 |
| 大 | 高 | 低 | 平滑、欠拟合 |

## Step-by-Step Solving 解题步骤

1. k=1：训练精度完美，但泛化能力极差。
2. k 很大：边界平滑，但可能遗漏局部结构。
3. 使用 KNN 前务必对特征做缩放（用 StandardScaler）。
4. 高维数据：考虑做 feature selection 或 dimensionality reduction。
5. 距离选择：p=2（欧氏距离）是默认选项；p=1（曼哈顿距离）在高维空间中更鲁棒。

## Common Traps 常见错误

- KNN 没有真正的 "训练" 过程 — 它是 lazy learning（只是存储数据）。
- 预测时速度慢（需要扫描全部训练数据）。
- KNN 极度依赖特征缩放（因为它是基于距离的算法）。
- k=1 一定会过拟合（训练误差为 0 = 最大 variance）。
- 维度灾难：在高维空间中，每个点都离其他点很远，距离度量基本失效。

## Connections 关联笔记

- [[KNN]] — 模型概览
- [[Minkowski Distance]] — 距离度量
- [[Curse of Dimensionality]] — 高维问题
- [[Feature Scaling]] — 必需的预处理步骤
- [[Bias-Variance Tradeoff]] — k 改变平衡点

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
