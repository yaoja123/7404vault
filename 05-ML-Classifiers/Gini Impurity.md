---
tags:
  - comp7404
  - ml-classifiers
aliases: ["基尼不纯度", "Gini"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Gini Impurity

> $I_G(n) = 1 - \sum_i p(i|t)^2$：如果按照当前节点的 class distribution 来随机标注一个样本，误分类的概率。

## Definition 定义

$$I_G(t) = 1 - \sum_{i=1}^{c} p(i|t)^2$$

- $p(i|t)$：节点 $t$ 中类别 $i$ 的比例
- $c$：类别总数

## Key Properties 关键性质

- Gini = 0 → **pure（纯节点）**（所有样本属于同一类）
- Gini 最大值 = $1 - 1/c$ → 最不纯（各类比例相等）
- sklearn 中 Decision Tree 默认使用的 impurity measure

## Exam Calculation 考试计算

```
1. 统计节点中每个类别的频数
2. 对每个比例求平方
3. 把所有平方加起来
4. Gini = 1 - 这个和
```

## Exam Usage 考试用法

- **考试重点**：手算一个节点的 Gini
- 用 Gini 计算 Information Gain 来选择最佳 split

## Common Traps 易错点

- Gini 最大值**不是** 1.0 —— 而是 $1 - 1/c$（比如二分类且各类相等时是 0.5）
- Gini 小 = 好（纯）。Gini 大 = 不好（不纯）。

## Connections 关联概念

- [[Information Gain]] —— 用 Gini（或 entropy）来衡量 split 的质量
- [[Classification Error]] —— 另一种 impurity measure
- [[Decision Tree]] —— Gini 是默认的 split criterion

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
