---
tags:
  - comp7404
  - search
aliases: ["期望极大算法"]
source: "[[_Sources/Lec 1 复习]]"
---

# Expectimax

> Expectimax（期望极大算法）是 Minimax 在随机环境下的推广：用 CHANCE nodes 替代 MIN nodes。

## Definition 定义

- **MAX node**：选择最大化 expected utility 的 action
- **CHANCE node**：计算期望值（对所有可能 outcome 做加权平均）
- 没有 MIN 玩家——随机性替代了对手

```text
if terminal: return utility(state)
if MAX node: return max(expectimax(child))
if CHANCE node: return Σ P(outcome) × expectimax(outcome)
```

## Key Properties 关键性质

- Alpha-beta pruning **不适用**（需要所有 outcome 才能算期望）
- 有界深度的 expectimax 可能被风险不敏感的 averaging 误导

## Exam Usage 考试用法

- 比较 Minimax 和 Expectimax 的使用场景
- 解释为什么 chance nodes 下不能用 pruning

## Common Traps 易错点

- Chance node = 加权平均，不是 min 也不是 max
- Expectimax 可能低估风险（平均会掩盖最坏情况）
- 只有知道 outcomes 的概率分布时才有用

## Connections 关联概念

- [[Minimax]] — Expectimax 用 CHANCE 替换了 MIN
- [[MDP]] — Expectimax tree 等价于有限 horizon 下的 MDP value computation
- [[Value Iteration]] — 从 expectimax 视角看的递归 value computation

## Source 来源

- [[_Sources/Lec 1 复习]]
