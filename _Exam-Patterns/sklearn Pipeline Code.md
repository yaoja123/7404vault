---
tags:
  - comp7404
  - exam-pattern
aliases: []
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# sklearn Pipeline Code

## Trigger Wording 题目长什么样

看到 "Write the sklearn code to train and evaluate a classifier" 这种表述，就是让你写完整的 sklearn 训练评估代码。

看到 "Complete the missing lines in this ML pipeline"，给你部分代码，需要你补全缺失行。

看到 "What is wrong with this code?" 让你找代码中的错误（通常是 data leakage 或漏掉 stratify）。

## Required Concepts 需要掌握的概念

- [[sklearn Workflow]] — 标准 sklearn 流程
- [[Stratification]] — 保持训练集和测试集的类别分布一致
- [[Standardization]] — 只在训练集上 fit，在测试集上 transform
- [[ML Workflow]] — 预处理 → 训练 → 评估

## Formula / Pseudocode 公式 / 伪代码

```python
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import accuracy_score

# 1. 分割数据集（带分层抽样）
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=1, stratify=y
)

# 2. 特征缩放 — 只在训练集上 FIT
scaler = StandardScaler()
X_train_std = scaler.fit_transform(X_train)
X_test_std = scaler.transform(X_test)         # 注意：不是 fit_transform！

# 3. 训练模型
model = Classifier(...)
model.fit(X_train_std, y_train)

# 4. 评估模型
y_pred = model.predict(X_test_std)
acc = accuracy_score(y_test, y_pred)
# 或者直接用：acc = model.score(X_test_std, y_test)
```

## Step-by-Step Solving 解题步骤

1. `train_test_split` 加上 `stratify=y` → 保持各类别比例一致。
2. `StandardScaler()` → 对训练集用 `fit_transform`，对测试集用 `transform`。
3. `model.fit()` → 训练分类器。
4. `model.predict()` → 获取预测类别。
5. `accuracy_score()` 或 `model.score()` → 评估准确率。

## Common Traps 常见错误

- **在测试集上用了 `fit_transform` = data leakage**。测试集永远只用 `.transform()`。
- 忘记在 `train_test_split` 中加 `stratify=y`。
- `score()` 与 `accuracy_score()`：`score()` 调用模型内置的评分函数（分类器默认是 accuracy）。
- `predict()` 返回类别标签，`predict_proba()` 返回概率值（LogisticRegression 等模型）。
- `axis=0`：按列操作；`axis=1`：按行操作（例如 `np.argmax(proba, axis=1)` 取每行最大概率对应的类别）。

## Connections 关联笔记

- [[sklearn Workflow]] — 完整流程
- [[Stratification]] — 为什么要用 `stratify=y`
- [[Standardization]] — StandardScaler 的原理
- [[ML Workflow]] — 概念框架

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
