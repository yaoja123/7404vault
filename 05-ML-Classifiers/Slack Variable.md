---
tags:
  - comp7404
  - ml-classifiers
aliases: ["松弛变量", "ξ", "slack"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Slack Variable

> $\xi^{(i)} \ge 0$：表示 soft-margin SVM 中允许样本 $i$ 违反 margin 的程度。

## Definition 定义

引入 slack 后的约束条件：
$$y^{(i)}(w^T x^{(i)} + w_0) \ge 1 - \xi^{(i)}$$

- $\xi^{(i)} = 0$：样本在 margin 之外或正好在 margin 上（分类正确）
- $0 < \xi^{(i)} < 1$：在 margin 内部但仍然被正确分类
- $\xi^{(i)} > 1$：被错误分类（在 decision boundary 的错误一侧）

## Key Properties 关键性质

- 在 objective function 中受到惩罚：$C \sum_i \xi^{(i)}$
- $C$ 很大 → slack variables 被重罚 → 对 violations 容忍度低
- $C$ 很小 → slack variables 惩罚轻 → 容忍度更高

## Exam Usage 考试用法

- 根据图中具体点的位置解释 $\xi$ 的值
- 写出带 slack 的 soft margin 约束条件

## Common Traps 易错点

- $\xi$ 是 per-sample 的（每个点都有自己的 slack）
- $\xi > 1$ 意味着点位于 hyperplane 的错误一侧，不只是 margin 内部

## Connections 关联概念

- [[Hard Margin vs Soft Margin]] —— slack 使 soft margin 成为可能
- [[C Parameter]] —— $C$ 控制 slack penalty 的大小
- [[SVM]] —— soft-margin SVM 使用 slack variables

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
