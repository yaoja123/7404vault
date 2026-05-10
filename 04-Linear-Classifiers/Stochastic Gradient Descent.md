---
tags:
  - comp7404
  - linear-classifiers
aliases: ["SGD", "随机梯度下降"]
source: "[[_Sources/Lec 4 Perception and AdaLine]]"
---

# Stochastic Gradient Descent

> Stochastic Gradient Descent（随机梯度下降）每看到一个 training sample 就更新一次 weights，是 [[Batch Gradient Descent]] 的 online / faster variant。

## Definition 定义

SGD 用单个 sample 的 error 近似整个 dataset 的 gradient：

$$w_j \leftarrow w_j + \eta (y^{(i)}-\phi(z^{(i)}))x_j^{(i)}$$

## Key Properties 关键性质

- **Frequent updates（更新频繁）**：每个 sample 更新一次，不必等完整 epoch。
- **Noisy but fast（有噪声但快）**：路径不如 Batch GD 平滑，但大数据集上通常更快。
- **Can escape small plateaus（能跳出平坦区域）**：noise 有时帮助优化继续前进。

## Exam Usage 考试用法

- 对比 Batch GD、SGD、Mini-batch GD 的 update frequency。
- 解释为什么 training order / shuffle 对 SGD 有影响。
- 判断 validation error 持续上升时是否需要降低 learning rate 或 early stopping。

## Common Traps 易错点

- SGD 不是每个 epoch 才更新；它是每个 sample 更新。
- SGD 的 cost curve 会抖动，不能期待每一步都下降。
- Feature scaling 对 SGD 仍然重要，否则某些 weights 会更新过大或过慢。

## Connections 关联概念

- [[Adaline]] — SGD 可作为 Adaline 的训练方式
- [[Batch Gradient Descent]] — 使用所有 samples 的稳定版本
- [[Feature Scaling]] — 加速并稳定 gradient descent
- [[ML Workflow]] — preprocessing 后进入 learning 阶段

## Source 来源

- [[_Sources/Lec 4 Perception and AdaLine]]
