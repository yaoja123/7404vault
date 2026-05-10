---
tags:
  - comp7404
  - ml-classifiers
aliases: ["硬间隔 vs 软间隔"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Hard Margin vs Soft Margin

> Hard margin 要求完美的线性可分；soft margin 允许一些点违反 margin 约束。

## Definition 定义

| | Hard Margin 硬间隔 | Soft Margin 软间隔 |
|---|---|---|
| 允许错误？ | 否 | 是（$\xi > 0$）|
| 需要线性可分？ | 是 | 否 |
| 对 outliers 敏感？ | 非常敏感 | 鲁棒 |
| 约束条件 | $y^{(i)}(w^T x^{(i)} + w_0) \ge 1$ | $y^{(i)}(w^T x^{(i)} + w_0) \ge 1 - \xi^{(i)}$ |

## Soft Margin Objective 软间隔目标函数

$$\min_{w,\xi} \frac{1}{2}\lVert w \rVert^2 + C \sum_i \xi^{(i)}$$

- 第一项：最大化 margin（最小化 $\lVert w \rVert$）
- 第二项：惩罚违规（slack variables）
- $C$：margin width 和 violation penalty 之间的 trade-off

## Key Properties 关键性质

- Hard margin 在数据不是线性可分时会完全失效
- Soft margin 是实际应用中的默认选择（真实数据很少完美可分）
- $C$ 控制 violations 的惩罚力度

## Exam Usage 考试用法

- 比较 hard vs soft margin 的约束条件
- 解释 $C$ 在 soft margin objective 中的作用
- 给出带 outliers 的数据图，判断该用哪种变体

## Common Traps 易错点

- Soft margin 不是 "忽略" outliers —— 它仍然惩罚它们，只是允许它们存在
- SVM 中的 $C$ = 惩罚权重；$C$ 小 = 允许更多 violations = margin 更宽

## Connections 关联概念

- [[SVM]] —— 两者都是 SVM 的变体
- [[Slack Variable]] —— $\xi$ 让 soft margin 的违规成为可能
- [[C Parameter]] —— soft margin objective 中的 $C$
- [[Margin]] —— soft margin 在 margin 宽度和违规之间做权衡

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
