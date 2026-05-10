---
tags:
  - comp7404
  - exam-pattern
aliases: []
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# SVM Margin and C

## Trigger Wording 题目长什么样

看到 "Identify the support vectors in this diagram" 这种表述，就是给你一个 SVM 分类图，标出哪些是 support vectors。

看到 "Compute the margin width given w"，给了 w 让你算 margin 宽度。

看到 "Explain how changing C affects bias and variance in SVM"，考察 C 对 bias-variance tradeoff 的影响。

看到 "Compare hard-margin and soft-margin SVM"，让你对比两种 SVM 变体。

看到 "RBF SVM underfits / overfits. Should gamma or C increase?" 就是在考 kernel SVM 调参。

## Required Concepts 需要掌握的概念

- [[SVM]] — 最大化 margin 的分类器
- [[Margin]] — $\frac{2}{\lVert w \rVert}$
- [[Support Vector]] — 位于 margin 边界上的数据点
- [[Hard Margin vs Soft Margin]] — 是否允许违反 margin 约束
- [[Slack Variable]] — $\xi$，软间隔中的松弛变量
- [[C Parameter]] — 违反 margin 的惩罚权重
- [[Kernel SVM]] — RBF kernel 中还要考虑 $\gamma$

## Formula / Pseudocode 公式 / 伪代码

**决策边界**：$w^T x + w_0 = 0$

**Margin 宽度**：$\frac{2}{\lVert w \rVert}$

**Hard margin 约束**：$y^{(i)}(w^T x^{(i)} + w_0) \ge 1$

**Soft margin 约束**：$y^{(i)}(w^T x^{(i)} + w_0) \ge 1 - \xi^{(i)}$

**Soft margin 优化目标**：$\min \frac{1}{2}\lVert w \rVert^2 + C \sum \xi^{(i)}$

## Step-by-Step Solving 解题步骤

1. 观察数据分布：线性可分吗？有没有 outliers？
2. 选择 hard margin 还是 soft margin。
3. 给定 C 的 SVM：预测 bias/variance 的变化趋势。
4. 找出 support vectors：位于 margin 上或 margin 内的点。
5. 根据 w 计算 margin 宽度。
6. 如果是 RBF kernel：判断 underfit / overfit，再调整 $\gamma$ 和 $C$。

## RBF Gamma / C Tuning 调参

| Situation | Likely issue | Adjustment |
|---|---|---|
| Underfitting | boundary 太平滑 / constraint 太弱 | increase $\gamma$ or increase $C$ |
| Overfitting | boundary 太复杂 / 太贴 training data | decrease $\gamma$ or decrease $C$ |

- $\gamma \uparrow$：单个 point 影响范围变窄，boundary 更弯，variance 上升。
- $C \uparrow$：margin violation penalty 变重，模型更努力分对 training data，variance 上升。

## Common Traps 常见错误

- SVM 中的 C = 违反 margin 的惩罚（和 LogisticRegression 里的 C 虽然都控制复杂度，但角色不同）。
- C 越小 → margin 越宽 → 允许更多违规 → high bias、low variance。
- C 越大 → margin 越窄 → 更少违规 → low bias、high variance。
- RBF 的 $\gamma$ 不是 learning rate；它控制 kernel influence range。
- Margin 宽度是 $\frac{2}{\lVert w \rVert}$，不是 $\lVert w \rVert$。
- SVM 需要对特征做 scaling（margin 是基于距离的）。

## Connections 关联笔记

- [[SVM]] — 模型概览
- [[Margin]] — SVM 最大化的目标
- [[Support Vector]] — 定义边界的点
- [[Hard Margin vs Soft Margin]] — 变体对比
- [[C Parameter]] — 对 bias/variance 的影响
- [[Kernel SVM]] — RBF kernel 和 $\gamma$

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
