---
tags:
  - comp7404
  - exam-pattern
aliases: []
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Decision Tree Gini IG Calculation

## Trigger Wording 题目长什么样

看到 "Compute the Gini impurity of this node" 这种表述，就是让你算某个节点的 Gini 不纯度。

看到 "Calculate the Information Gain for each candidate split"，要求对每个可能的划分计算信息增益。

看到 "Which split should the Decision Tree choose?" 让你根据 IG 选出最优 split。

看到 "If a Decision Tree is overfitting / underfitting, should max_depth change?" 是 decision tree concept trap。

## Required Concepts 需要掌握的概念

- [[Decision Tree]] — 每一步选 Information Gain 最大的 split
- [[Gini Impurity]] — $I_G = 1 - \sum p_i^2$
- [[Information Gain]] — $IG = I_{parent} - \sum \frac{N_j}{N_p} I_j$
- [[Classification Error]] — $I_E = 1 - \max p_i$

## Formula / Pseudocode 公式 / 伪代码

**Gini 不纯度**：$I_G = 1 - \sum_{i=1}^c p_i^2$

**IG（二元划分）**：$IG = I_{parent} - \frac{N_L}{N_p} I_L - \frac{N_R}{N_p} I_R$

## Step-by-Step Solving 解题步骤

1. **计算父节点 Gini**：统计各类别频率，代入 $1 - \sum p_i^2$。
2. **对每个候选 split**：
   a. 将样本分为左孩子和右孩子。
   b. 统计每个孩子中各类别频率。
   c. 计算每个孩子的 Gini。
   d. 按 $N_{child}/N_{parent}$ 加权。
   e. $IG = I_{parent} - \text{加权后的孩子不纯度}$。
3. **选择 IG 最大的 split**。

## Conceptual Traps 概念题陷阱

- **max_depth**：如果 tree overfits，decrease `max_depth` / add restrictions；如果 underfits，increasing `max_depth` may help。
- **Depth with many samples**：unrestricted binary tree depth grows roughly with $\log_2(n)$ when balanced, but can be much deeper if splits are unbalanced。
- **Child impurity vs parent impurity**：weighted average child impurity should decrease for the chosen split, but an individual child node can be less pure than expected; do not claim every child is always lower without checking。
- **Scaling**：Decision Trees split by feature thresholds, so feature scaling usually does not affect tree decisions.

## Common Traps 常见错误

- 子节点加权时必须按**样本数**加权，不是直接平均。
- 二分类等比例时 Gini 最大值是 0.5（**不是** 1.0）。
- IG 是不纯度的**减少量** → 要最大化 IG，不是最小化。
- Classification error 不如 Gini 敏感 — 两个 split 可能 error 相同但 Gini 不同 → 建树时应该用 Gini。
- 不要把 KNN/SVM 的 scaling requirement 套到 Decision Tree 上。

## Connections 关联笔记

- [[Decision Tree]] — 模型概览
- [[Gini Impurity]] — 不纯度定义和公式
- [[Information Gain]] — 划分标准的细节
- [[Classification Error]] — 另一种不纯度度量

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
