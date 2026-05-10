---
tags:
  - comp7404
  - ml-classifiers
aliases: ["sklearn工作流", "流水线"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# sklearn Workflow

> 标准的 sklearn 模式就是：split（分割）、scale（缩放，只在 train 上 fit）、fit（训练）、predict（预测）、score（评估）。

## Definition 定义

sklearn Workflow（sklearn 工作流）是把 train-test split、preprocessing、model fitting、prediction 和 evaluation 串起来的标准 coding pattern。

```python
# 1. Split 分割
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=1, stratify=y
)

# 2. Scale 缩放（只在 train 上 fit，然后 transform 两者）
scaler = StandardScaler()
X_train_std = scaler.fit_transform(X_train)
X_test_std = scaler.transform(X_test)       # 绝对不能写成 fit_transform！

# 3. Fit 训练
model = Classifier(...)
model.fit(X_train_std, y_train)

# 4. Predict & Score 预测与评估
y_pred = model.predict(X_test_std)
acc = accuracy_score(y_test, y_pred)
# 或者直接用：acc = model.score(X_test_std, y_test)
```

## Key Properties 关键性质

- **Estimator API（估计器接口）**：大多数 sklearn models 都遵循 `.fit()`, `.predict()`, `.score()`。
- **Transformer API（转换器接口）**：scaler 这类 preprocessing objects 用 `.fit()`, `.transform()`, `.fit_transform()`。
- **No test leakage（禁止测试集泄露）**：test set 只能被 transform/evaluate，不能参与 fit preprocessing 或 model selection。

## Key Methods 关键方法

| Method 方法 | Purpose 作用 |
|--------|---------|
| `fit(X, y)` | 训练模型 |
| `predict(X)` | 输出类别标签 |
| `score(X, y)` | 默认返回 accuracy（分类器） |
| `predict_proba(X)` | 输出属于每个类别的 probability |
| `transform(X)` | 应用已经学到的缩放 |
| `fit_transform(X)` | 学习缩放参数并同时应用（仅训练集才能用！） |

## Exam Usage 考试用法

- 默写完整的 sklearn pipeline
- 找出 bug：对 test data 用了 `fit_transform` = data leakage（数据泄露）
- 解释为什么 `stratify=y` 很重要

## Common Traps 易错点

- `StandardScaler().fit_transform(X_test)` —— 错！测试集只能用 `.transform()`
- 忘记加 `stratify=y` —— 会导致 train/test 的 class distribution 不均匀
- `score()` 对分类器默认返回 accuracy

## Connections 关联概念

- [[Stratification]] —— 为什么 `stratify=y` 这么重要
- [[Standardization]] —— StandardScaler 到底做了什么
- [[One-vs-All]] —— sklearn 处理 multi-class 的默认策略
- [[ML Workflow]] —— 这个 pipeline 的概念版本

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
