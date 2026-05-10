---
tags:
  - comp7404
  - search
aliases: ["α-β Pruning", "Alpha-Beta剪枝"]
source: "[[_Sources/Lec 1 复习]]"
---

# Alpha-Beta Pruning

> Alpha-Beta Pruning（Alpha-Beta 剪枝）通过剪掉不影响最终决策的分支来优化 Minimax。

## Definition 定义

- $\alpha$：MAX 目前能保证的最佳值（MAX 不会接受更差的）
- $\beta$：MIN 目前能保证的最佳值（MIN 不会接受更大的）

```text
If at a MAX node, current value ≥ β → prune（MIN 不会让这发生）
If at a MIN node, current value ≤ α → prune（MAX 不会让这发生）
```

## Key Properties 关键性质

- **Root 的 minimax 值在剪枝后不变**
- 中间 node 的值可能不准确（不要用它们来选择 action）
- 在完美的 move ordering 下，复杂度从 $O(b^m)$ 降到 $O(b^{m/2})$
- 好的 ordering = 先检查最强的 moves = 更多剪枝

## Exam Usage 考试用法

- 在 game tree 上 trace alpha-beta，标出被剪掉的分支
- 解释为什么 move ordering 很重要
- 证明剪枝不会改变 root 的最终值

## Common Traps 易错点

- 把被剪枝 node 的值当作最终值——它们是不完整的
- 忘记在 MAX node 更新 $\alpha$、在 MIN node 更新 $\beta$
- 剪枝不总是发生——完全取决于 move ordering

## Connections 关联概念

- [[Minimax]] — alpha-beta 更快地算出同样的 minimax 值
- [[Adversarial Search]] — 深度搜索时的实际必需品
- [[Expectimax]] — alpha-beta **不适用于** expectimax（chance nodes 需要完整评估）
- [[Evaluation Function]] — 好的 eval → 更好的 move ordering → 更多剪枝

## Source 来源

- [[_Sources/Lec 1 复习]]
