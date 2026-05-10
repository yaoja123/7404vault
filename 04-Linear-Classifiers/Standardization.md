---
tags:
  - comp7404
  - linear-classifiers
aliases: ["标准化"]
source: "[[_Sources/Lec 4 Perception and AdaLine]]"
---

# Standardization

> Standardization（标准化）将 features 转化为 mean 为 0、standard deviation 为 1 的分布。

## Definition 定义

$$x' = \frac{x - \mu_{\text{train}}}{\sigma_{\text{train}}}$$

正确流程：
```
Step 1: 仅从 training set 计算 μ_train, σ_train
Step 2: 用 μ_train, σ_train 标准化 training set
Step 3: 用相同的 μ_train, σ_train 标准化 test set
Step 4: 对所有新数据都使用同一套 μ_train, σ_train
```

## Key Properties 关键性质

- 经过 standardization 后，每个 feature：mean ≈ 0, std ≈ 1
- 让所有 features 在可比较的尺度上做出贡献
- 帮助 gradient descent 更快收敛（cost surface 呈球形而不是椭圆形）
- 对 regularization-based 模型至关重要（所有 weights 被平等 penalize）

## Exam Usage 考试用法

- 写出正确的 standardization 流程（在 train 上 fit，transform 两份数据）
- 识别常见错误：$x'_{\text{test}} = \frac{x_{\text{test}} - \mu_{\text{test}}}{\sigma_{\text{test}}}$ 是**错误**的

## Common Traps 易错点

- 用 test set 的统计量来标准化 test data = data leakage
- 对新数据忘记使用已保存的 train parameters 做 standardization

## Connections 关联概念

- [[Feature Scaling]] — standardization 是 scaling 的一种
- [[ML Workflow]] — standardization 是 preprocessing 的一步
- [[Regularization]] — standardization 保证所有 weights 被平等 penalty
- [[sklearn Workflow]] — sklearn 中 StandardScaler 的实现

## Source 来源

- [[_Sources/Lec 4 Perception and AdaLine]]
