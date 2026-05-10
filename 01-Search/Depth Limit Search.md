---
tags:
  - comp7404
  - search
aliases: ["DLS", "深度限制搜索"]
source: "[[_Sources/Lec 1 复习]]"
---

# Depth Limit Search

> Depth Limit Search（深度限制搜索）在 fixed depth 处截断 Minimax，用 evaluation function 代替到达 terminal state。

## Definition 定义

```text
if terminal: return true utility
if depth == limit: return Eval(state)
if MAX: return max(children)
if MIN: return min(children)
```

## Key Properties 关键性质

- 真实游戏太大，无法搜索到 terminal leaves → 需要 depth limit
- 在 cutoff 处用 evaluation function 替代 terminal utility
- 搜索越深，耗时越多，但能看得更远

## Exam Usage 考试用法

- 解释为什么现实游戏中 depth limit 是必要的
- 在给定树上 trace depth-limited minimax

## Common Traps 易错点

- Depth limit 的选择是一个 tradeoff：太浅会错过战术，太深则耗时过长
- Depth limit 会引入 horizon effect（地平线效应）

## Connections 关联概念

- [[Minimax]] — depth-limited minimax 是实际可用的版本
- [[Horizon Effect]] — 由 depth limit 引起
- [[Evaluation Function]] — 在 depth cutoff 处使用
- [[Alpha-Beta Pruning]] — 在 depth limit 下仍然有效

## Source 来源

- [[_Sources/Lec 1 复习]]
