---
tags:
  - comp7404
  - ml-classifiers
aliases: ["分层抽样", "stratify"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Stratification

> `stratify=y` 确保训练集和测试集保持和原始数据相同的 class proportions（类别比例）。

## Definition 定义

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=1, stratify=y
)
```

举个例子（Iris 数据集：150 个样本，每个类别 50 个）：
- Test（30%）：每类 15 个 —— 不是随机，而是 stratified（分层）
- Train（70%）：每类 35 个

## Key Properties 关键性质

- 在 train 和 test 中都保持原有的 class distribution
- 对 imbalanced datasets（不平衡数据集）特别重要
- 可以避免某个类别在 train 或 test 中完全消失的情况

## Exam Usage 考试用法

- 解释为什么要用 stratification
- 计算 stratification 下的 expected class counts（期望类别数量）

## Common Traps 易错点

- 没有 stratification 的话，random split 可能导致 class distributions 严重不一致
- Stratification 不能解决严重的 class imbalance——它只是保持原始比例而已

## Connections 关联概念

- [[sklearn Workflow]] —— `stratify=y` 是个关键参数
- [[ML Workflow]] —— 属于 proper preprocessing 的一部分

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
