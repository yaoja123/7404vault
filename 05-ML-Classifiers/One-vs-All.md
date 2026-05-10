---
tags:
  - comp7404
  - ml-classifiers
aliases: ["一对多", "OvR", "One-vs-Rest"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# One-vs-All

> 把多分类问题拆成多个二分类器：每个分类器负责区分"这个类别" vs "其他所有类别"。

## Definition 定义

对于 $k$ 个类别，训练 $k$ 个 binary classifiers：
- Classifier $i$：类别 $i$ vs 其他所有类别
- 做预测时：选 confidence score 最高的那个类别

## Key Properties 关键性质

- sklearn 中 LogisticRegression 处理 multi-class 的默认方式
- 方法简单，但每个 binary sub-problem 会有严重的 class imbalance
- 另一种方案：One-vs-One（OvO），SVM 默认用这个

## Exam Usage 考试用法

- 解释 OvR 是如何把 multi-class 问题转化为 binary classification 的
- 给定一组 confidence scores，判断最终预测的是哪个类别

## Common Traps 易错点

- 每个 binary classifier 面对的都是 imbalanced dataset（一类 vs 其余所有）
- 所谓的 "confidence" 不一定是 probability——具体要看模型

## Connections 关联概念

- [[sklearn Workflow]] —— sklearn 会自动应用 OvR
- [[Logistic Regression]] —— 在 sklearn 中默认用 OvR 处理多分类

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
