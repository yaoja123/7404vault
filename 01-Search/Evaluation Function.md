---
tags:
  - comp7404
  - search
aliases: ["Eval", "评估函数"]
source: "[[_Sources/Lec 1 复习]]"
---

# Evaluation Function

> Evaluation Function（评估函数）为非 terminal 的 state 打分，估算其 utility，用在搜索无法到达游戏结尾的情况。

## Definition 定义

Evaluation function 估算某个 state 对当前玩家有多好，用在 [[Depth Limit Search]] 的 depth limit 处。

它可由多个 features / factors 组成（例如在国际象棋中，material balance、棋子位置、mobility 等）。

## Trade-off 权衡

| Approach 方法 | Benefit 好处 | Cost 代价 |
|----------|---------|------|
| 更复杂的 Eval | 对每个 state 的判断更准确 | 每个 node 的计算更慢 |
| 更深的搜索 | 看得更远 | Node 数量指数级增长 |

## Key Properties 关键性质

- Eval 越好，shallow search 的可靠性就越高
- 当 game tree 太深时，Eval + depth limit 替代了 terminal utility

## Exam Usage 考试用法

- 解释 eval-vs-depth 的 tradeoff
- 判断何时简单的 eval + 深度搜索比复杂的 eval + 浅层搜索更好

## Common Traps 易错点

- 坏的 eval 无论搜索多深都可能误导搜索
- Eval 必须足够快——它在每个 leaf node 都会被调用

## Connections 关联概念

- [[Depth Limit Search]] — eval 在 depth limit 处被调用
- [[Minimax]] — 带 depth limit 的 minimax 用 eval 替代 terminal utility
- [[Horizon Effect]] — eval 在 horizon 处无法看到更远的事件

## Source 来源

- [[_Sources/Lec 1 复习]]
