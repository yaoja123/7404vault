---
tags:
  - comp7404
  - search
aliases: ["极小化极大算法"]
source: "[[_Sources/Lec 1 复习]]"
---

# Minimax

> Minimax（极小化极大算法）是二人零和博弈中的最优策略：MAX 选择能最大化最小收益的 move。

## Definition 定义

- **MAX node**：轮到 MAX 走——选择 utility 最大的 child
- **MIN node**：轮到 MIN 走——选择 utility 最小的 child（utility 仍然按 MAX 的角度算）

```text
if terminal: return utility(state)
if MAX node: return max(minimax(child) for each child)
if MIN node: return min(minimax(child) for each child)
```

## Key Properties 关键性质

| Property 性质 | Value 值 |
|----------|-------|
| Complete？完备性 | 有限 game tree 下完备 |
| Optimal？最优性 | 面对最优对手时最优 |
| Time 时间复杂度 | $O(b^m)$ |
| Space 空间复杂度 | $O(bm)$（类似 DFS） |
| Problem 问题 | 真实游戏太大，无法到达 leaves |

- Minimax **不能保证**对非最优对手最优——它会做出保守的选择
- 面对完美对手时，minimax 是最优的

## Exam Usage 考试用法

- 在小型 game tree 上 trace minimax（如井字棋的深度）
- 解释为什么 minimax != 总是最优（取决于对手）

## Common Traps 易错点

- MIN node 的值仍然是从 MAX 的角度看的——值越小对 MIN 越好
- Minimax 是保守的：它假设对手永远做出最坏的选择，即使对手可能犯错
- 实践中很少能到达 terminal nodes → 需要用 Depth Limit Search + Evaluation Function

## Connections 关联概念

- [[Adversarial Search]] — minimax 是核心的对抗搜索算法
- [[Alpha-Beta Pruning]] — 结果相同，但搜索的 nodes 更少
- [[Expectimax]] — 用 CHANCE 替换 MIN，用于随机环境
- [[DFS]] — minimax 使用类似 DFS 的 depth-first traversal
- [[Depth Limit Search]] — 当树太深时的实际替代方案

## Source 来源

- [[_Sources/Lec 1 复习]]
