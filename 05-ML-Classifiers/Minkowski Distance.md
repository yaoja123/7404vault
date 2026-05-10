---
tags:
  - comp7404
  - ml-classifiers
aliases: ["闵可夫斯基距离", "p范数距离"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Minkowski Distance

> $d(x,x') = (\sum_j |x_j - x'_j|^p)^{1/p}$：通用的 distance metric。$p=2$ 是 Euclidean，$p=1$ 是 Manhattan。

## Definition 定义

$$d(x, x') = \left( \sum_j |x_j - x'_j|^p \right)^{1/p}$$

| $p$ | 名称 | Formula 公式 |
|-----|------|---------|
| 2 | Euclidean（欧氏距离） | $\sqrt{\sum (x_j - x'_j)^2}$ |
| 1 | Manhattan（曼哈顿距离） | $\sum |x_j - x'_j|$ |

## Key Properties 关键性质

- $p=2$：直线距离（KNN 的默认值）
- $p=1$：网格距离（沿坐标轴的步长之和）
- 是 Euclidean 和 Manhattan 距离的推广形式

## Exam Usage 考试用法

- 根据 $p$ 值判断是哪种距离
- 解释为什么 scaling 对 Minkowski distance 很重要

## Common Traps 易错点

- $p=2$ 不是唯一的选择——$p=1$ 在高维空间中可能更鲁棒
- 距离计算严重依赖 feature 的尺度

## Connections 关联概念

- [[KNN]] —— Minkowski 是 KNN 做最近邻搜索时的 distance metric
- [[Feature Scaling]] —— 不 scaling 的话，距离计算会被扭曲
- [[Curse of Dimensionality]] —— 在高维空间中，距离的意义会减弱

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
