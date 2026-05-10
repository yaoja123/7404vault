---
tags:
  - comp7404
  - linear-classifiers
aliases: ["Mini-Batch Gradient Descent", "小批量学习"]
source: "[[_Sources/Lec 4 Perception and AdaLine]]"
---

# Mini-Batch Learning

> Mini-Batch Learning（小批量学习）每次用一小组 samples 估计 gradient，在 [[Batch Gradient Descent]] 的稳定性和 [[Stochastic Gradient Descent]] 的速度之间折中。

## Definition 定义

Mini-batch learning 将 training set 切成多个 batches，每个 batch 更新一次 weights：

$$\Delta w_j = \eta \sum_{i \in \text{batch}} (y^{(i)}-\phi(z^{(i)}))x_j^{(i)}$$

## Key Properties 关键性质

- **Balanced updates（折中更新）**：比 SGD 稳定，比 full batch 更快。
- **Batch size matters（batch 大小重要）**：小 batch 噪声大但更新快；大 batch 稳定但更新慢。
- **Validation behavior（验证集行为）**：单次 validation error 上升不一定要立刻停止，要看持续趋势。

## Exam Usage 考试用法

- 比较 Batch GD / SGD / Mini-batch GD 的更新频率和 tradeoff。
- 解释为什么 mini-batch 不应在 validation error 第一次上升时马上停止。
- 说明 feature scaling 为什么能让 mini-batch optimization 更稳定。

## Common Traps 易错点

- Mini-batch 不是只随机抽一次；通常每个 epoch 会遍历多个 batches。
- 不要把 batch size 和 learning rate 混为一谈。
- Validation error 偶尔上升可能只是噪声；持续上升才更像 overfitting 或 learning rate 问题。

## Connections 关联概念

- [[Adaline]] — 可用 mini-batch 训练 linear activation model
- [[Batch Gradient Descent]] — full-batch baseline
- [[Feature Scaling]] — 改善梯度下降形状
- [[ML Workflow]] — 属于 learning 阶段的 optimization choice

## Source 来源

- [[_Sources/Lec 4 Perception and AdaLine]]
