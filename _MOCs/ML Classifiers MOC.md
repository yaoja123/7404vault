---
tags:
  - comp7404
  - ml-classifiers
  - moc
---

# ML Classifiers MOC

> Lecture 5 — Logistic Regression、SVM、Decision Tree、KNN。

## sklearn Foundations sklearn 基础

- [[sklearn Workflow]]：fit / predict / score 标准流程，先 train-test split 再训练评估
- [[Stratification]]：`stratify=y` keeps class distribution stable，保证 train/test 类别比例一致
- [[One-vs-All]]：OvR multi-class strategy，把多分类拆成多个「一类 vs 其他」的 binary classifiers

## Logistic Regression 逻辑回归

- [[Logistic Regression]]：linear score + sigmoid → probability
- [[Sigmoid Function]]：$\phi(z) = \frac{1}{1+e^{-z}}$，把实数压到 (0,1)
- [[Log-Odds]]：$\log\frac{p}{1-p} = w^T x + b$，LR 建模的就是 log-odds
- [[Log Loss]]：negative log-likelihood，也叫 binary cross-entropy
- [[Regularization]]：L2 penalty 防止 overfitting
- [[C Parameter]]：$C = 1/\lambda$，C 越小 = regularization 越强

## SVM 支持向量机

- [[SVM]]：不止要分对，还要 margin 最大
- [[Margin]]：$\frac{2}{\lVert w \rVert}$，decision boundary 两侧街道的宽度
- [[Support Vector]]：撑起 margin 边缘的那些点，决定 boundary
- [[Hard Margin vs Soft Margin]]：是否允许 margin violation
- [[Slack Variable]]：$\xi$，容许的 violation 量
- [[Kernel SVM]]：把数据映射到高维，让非线性数据变得线性可分

## Decision Tree & Ensemble 决策树与集成

- [[Decision Tree]]：一连串问题，interpretability 很强
- [[Gini Impurity]]：$1 - \sum p_i^2$，衡量 node 的纯度
- [[Information Gain]]：IG = parent impurity - weighted child impurity
- [[Classification Error]]：$1 - \max p_i$，适合 pruning 不适合 growing
- [[Random Forest]]：bootstrap + random feature subsets + majority vote

## KNN K 近邻

- [[KNN]]：lazy learning，存数据不训练，预测时找 k 个最近 neighbor 投票
- [[Minkowski Distance]]：$(\sum |x_j - x'_j|^p)^{1/p}$，p=2 即 Euclidean
- [[Curse of Dimensionality]]：维度一高，距离就失去意义

## Generalization 泛化

- [[Overfitting vs Underfitting]]：high variance vs high bias
- [[Bias-Variance Tradeoff]]：模型复杂度的平衡

## Exam Patterns 考试题型

- [[Logistic Regression Concepts]]：sigmoid、log loss、regularization / C
- [[SVM Margin and C]]：margin、support vectors、soft margin、RBF $\gamma$ / C tuning
- [[Decision Tree Gini IG Calculation]]：Gini、information gain、tree depth traps
- [[KNN Concepts]]：k、scaling、distance、curse of dimensionality
- [[sklearn Pipeline Code]]：split、scale、fit、predict、score
