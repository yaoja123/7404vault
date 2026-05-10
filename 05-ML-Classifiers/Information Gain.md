---
tags:
  - comp7404
  - ml-classifiers
aliases: ["信息增益", "IG"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Information Gain

> $IG = I(\text{parent}) - \sum_j \frac{N_j}{N_p} I(\text{child}_j)$：split 带来的 impurity 减少量。

## Definition 定义

$$IG(D_p, f) = I(D_p) - \sum_{j} \frac{N_j}{N_p} I(D_j)$$

对于二分裂：
$$IG = I(D_p) - \frac{N_L}{N_p} I(D_L) - \frac{N_R}{N_p} I(D_R)$$

- $I$：impurity measure（Gini 或 entropy）
- $N$：样本数量

## Calculation Steps 计算步骤

```
1. 计算父节点的 impurity
2. 分割数据，计算子节点的 impurity
3. 按样本比例对子节点加权
4. IG = 父节点 impurity - 加权子节点 impurity
5. 选 IG 最大的 split
```

## Key Properties 关键性质

- IG 越大 = split 越好（去除了更多 impurity）
- IG = 0 意味着 split 没有帮助（子节点和父节点一样不纯）
- 理论最大值：IG = 父节点 impurity（子节点完全纯的时候）

## Exam Usage 考试用法

- **考试重点**：给一个小数据集，计算候选 splits 的 IG 并选出最好的

## Common Traps 易错点

- 必须按样本数量加权（$N_L/N_p$），不能直接取平均
- IG 是 reduction，所以越大越好（和 impurity 相反）

## Connections 关联概念

- [[Decision Tree]] —— IG 是 split 的评判标准
- [[Gini Impurity]] —— 计算 IG 时 $I$ 的一种选择
- [[Classification Error]] —— 也可以用来算 IG，但不够敏感

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
