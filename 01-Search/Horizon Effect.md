---
tags:
  - comp7404
  - search
aliases: ["地平线效应"]
source: "[[_Sources/Lec 1 复习]]"
---

# Horizon Effect

> Horizon Effect（地平线效应）是有限搜索深度带来的 artifact：AI 通过把坏结果推到搜索 horizon 之外来避免它。

## Definition 定义

- **Horizon** = 搜索能看到的最远的未来（由 depth limit 决定）
- **Horizon Effect** = AI 采取行动，把不可避免的坏结果推迟到 horizon 之外，使其对搜索"不可见"

## Key Properties 关键性质

- 由 depth-limited search 引起
- AI 不知道坏结果是不可避免的——它只是看不到而已
- 可能导致 AI 把事情搞得更糟（拖延会让最终的损失更大）

## Exam Usage 考试用法

- 在游戏 AI 例子中识别 horizon effect
- 解释它为什么发生以及有什么后果

## Common Traps 易错点

- Horizon effect **不等于** 坏的 evaluation function——eval 可能很完美，但仍然会错过 horizon 之外的事件
- 加深搜索有帮助，但不能完全消除这个问题

## Connections 关联概念

- [[Depth Limit Search]] — horizon effect 的根源
- [[Evaluation Function]] — 在 horizon cutoff 处使用
- [[Minimax]] — horizon effect 影响带 depth limit 的 minimax

## Source 来源

- [[_Sources/Lec 1 复习]]
