---
tags:
  - comp7404
  - exam-pattern
aliases: []
source: "[[_Sources/Lec 1 复习]]"
---

# Minimax Alpha-Beta Pruning

## Trigger Wording 题目长什么样

看到 "Compute the minimax value of this game tree" 这种表述，就是让你手算 minimax 值，从叶子节点向上传播。

看到 "Apply alpha-beta pruning and mark the pruned branches"，就是在 minimax 基础上加上 alpha-beta 剪枝，并且要标出被剪掉的分支。

看到 "What is the best move for MAX at the root?" 问的是根据 minimax 值，MAX 在根节点应该选哪个 action。

## Required Concepts 需要掌握的概念

- [[Minimax]] — MAX 层取最大值，MIN 层取最小值
- [[Alpha-Beta Pruning]] — $\alpha$ 记录 MAX 的最佳选择，$\beta$ 记录 MIN 的最佳选择，当边界被突破时剪枝
- [[Adversarial Search]] — 对弈场景的基本组件

## Formula / Pseudocode 公式 / 伪代码

```
alpha-beta(state, depth, α, β, isMax):
    if terminal or depth == limit:
        return eval(state)
    if isMax:
        v = -∞
        for child:
            v = max(v, alpha-beta(child, depth+1, α, β, false))
            α = max(α, v)
            if v ≥ β: break    # 剪枝
        return v
    else:  # MIN
        v = +∞
        for child:
            v = min(v, alpha-beta(child, depth+1, α, β, true))
            β = min(β, v)
            if v ≤ α: break    # 剪枝
        return v
```

## Step-by-Step Solving 解题步骤

1. 从叶子节点开始，拿到 terminal values。
2. 向上传播：MAX 节点取子节点最大值，MIN 节点取子节点最小值。
3. 做 alpha-beta 剪枝时：根节点初始化 $\alpha = -\infty$，$\beta = +\infty$。
4. 遍历过程中：在 MAX 节点更新 $\alpha$，在 MIN 节点更新 $\beta$。
5. 当当前值无法改变祖先决策时剪枝：MAX 节点 $v \ge \beta$ 时剪枝，MIN 节点 $v \le \alpha$ 时剪枝。
6. 被剪枝的分支下方用 `//` 标记。

## Common Traps 常见错误

- 剪枝不会改变根节点的 minimax 值 — 这一点务必记住。
- 但是，被剪枝分支的中间节点值可能是错误的，不能拿来用。
- 好的 move ordering 能剪掉更多分支，复杂度从 $O(b^m)$ 降到 $O(b^{m/2})$。
- $\alpha$ 和 $\beta$ 是边界值，不是最终值 — 它们随着搜索深入而不断收窄。

## Connections 关联笔记

- [[Minimax]] — 完整算法
- [[Alpha-Beta Pruning]] — 优化技术
- [[Expectimax]] — 包含机会节点，不能做 alpha-beta 剪枝
- [[Depth Limit Search]] — 实际对弈中因时间限制使用的深度限制 + 评估函数

## Source 来源

- [[_Sources/Lec 1 复习]]
