---
tags:
  - comp7404
  - linear-classifiers
aliases: ["机器学习工作流"]
source: "[[_Sources/Lec 4 Perception and AdaLine]]"
---

# ML Workflow

> ML Workflow（机器学习工作流）是标准的 machine learning pipeline：preprocess → learn → evaluate 三个阶段串行执行。

## Definition 定义

ML Workflow（机器学习工作流）包含三个阶段：

1. **Preprocessing（预处理）**：feature selection、feature extraction、feature scaling、dimensionality reduction、train/test split
2. **Learning（学习阶段）**：model selection、cross-validation、performance metrics、hyperparameter tuning
3. **Evaluation & Prediction（评估与预测）**：test error（即 generalization error），最终部署到新数据上

## Key Properties 关键性质

- **Train-only fitting（只在训练集 fit）**：scaler、PCA、feature selection 等 preprocessing parameters 只能从 training set 学到。
- **Generalization focus（关注泛化）**：最终关心的是 test error / generalization error，而不是只让 training error 好看。
- **Pipeline order matters（顺序重要）**：先 split，再 fit preprocessing，再 train model，最后 evaluate。

## Key Rule 关键规则

> 所有 preprocessing parameters 必须只从 **training set** 学习，然后应用到 test set 和未来新数据上。

| Procedure | Learned from train |
|-----------|-------------------|
| Standardization | $\mu_{\text{train}}$, $\sigma_{\text{train}}$ |
| Min-max scaling | $\min_{\text{train}}$, $\max_{\text{train}}$ |
| PCA | Principal components（从 train data 计算） |
| Feature normalization | Normalization rule（从 train 确定） |

Standardization 公式：$x'_{\text{test}} = \frac{x_{\text{test}} - \mu_{\text{train}}}{\sigma_{\text{train}}}$

## Exam Usage 考试用法

- 解释正确顺序：在 train set 上 fit scaler，然后 transform train 和 test 数据
- 识别错误：如果用整个 dataset（train+test）计算 $\mu$/$\sigma$，就造成了 data leakage

## Common Traps 易错点

- 从完整 dataset（train+test）计算 standardization parameters = data leakage
- 忘记对 test data 应用同样的 preprocessing

## Connections 关联概念

- [[Standardization]] — 最常用的 scaling 方法
- [[Feature Scaling]] — 为什么 scaling 很重要
- [[sklearn Workflow]] — sklearn 中该 pipeline 的具体实现

## Source 来源

- [[_Sources/Lec 4 Perception and AdaLine]]
