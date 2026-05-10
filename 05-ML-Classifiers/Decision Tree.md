---
tags:
  - comp7404
  - ml-classifiers
aliases: ["决策树", "DT"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Decision Tree

> Decision Tree（决策树）通过一连串的是非问题来分类，每一步都选择能最大化 purity 的 split。

## Definition 定义

```
在每个节点：
    尝试所有可能的 splits
    计算 impurity reduction
    选择 Information Gain 最大的 split
    递归直到满足停止条件
```

输出：一棵由形如 "花瓣宽度 ≤ 0.75？" 这样的问题组成的树。

## Key Properties 关键性质

- **可解释性强** —— 对于任意 prediction，你都可以追踪它的决策路径
- **不需要 feature scaling**（基于 split，不是基于距离）
- 如果树长得太深容易 overfit（用 `max_depth` 控制）
- 学到的是 axis-aligned（轴对齐）的决策边界（分段常数）

## Training Flow 训练流程

1. 计算父节点的 impurity（Gini 或 entropy）
2. 对每个候选 split，计算加权后的子节点 impurity
3. IG = 父节点 impurity − 加权子节点 impurity
4. 选 IG 最大的 split
5. 递归直到达到停止条件

## Exam Usage 考试用法

- 手算 Gini 和 IG（针对小数据集）
- 在多个候选 splits 中选出最好的一个
- 解释为什么 Decision Trees 不需要 feature scaling

## Common Traps 易错点

- 树太深很容易 overfit —— `max_depth` 是主要的控制手段
- Splits 都是 axis-aligned 的（不是斜的）—— 对某些数据形状有限制
- Gini vs Entropy：两者都可以，sklearn 默认用 Gini（计算更快）

## Connections 关联概念

- [[Gini Impurity]] —— impurity 的度量方式
- [[Information Gain]] —— split 的评判标准
- [[Classification Error]] —— 另一种度量方式，适合 pruning（剪枝）
- [[Random Forest]] —— 多棵 Decision Tree 的集成方法
- [[Overfitting vs Underfitting]] —— 树太深 = overfit

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
