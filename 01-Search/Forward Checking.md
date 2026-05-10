---
tags:
  - comp7404
  - search
aliases: ["FC", "前向检查"]
source: "[[_Sources/Lec 1 复习]]"
---

# Forward Checking

> Forward Checking（前向检查）在赋值一个变量后，立即从尚未赋值的邻居的 domains 中移除冲突的值。

## Definition 定义

Forward checking 是一种 **filtering** 技术：
- 当 $X$ 被赋值为 $v$
- 对 $X$ 的每个未赋值邻居 $Y$：
  - 移除 $\text{Domain}(Y)$ 中与 $(X=v)$ 冲突的值
- 如果有任何 domain 变为空 → 立即 backtrack

## Key Properties 关键性质

| Aspect 方面 | Detail 说明 |
|--------|--------|
| Scope 范围 | 只检查刚赋值变量的直接邻居 |
| Strength 强度 | 比完整 arc consistency 弱 |
| Cost 代价 | 便宜——只做局部 propagation |
| Early failure 提前失败 | 比纯 backtracking 更早发现冲突 |

> 注意：FC **不会**检查两个未赋值变量之间的约束。只检查 `已赋值 → 未赋值邻居`。

## Exam Usage 考试用法

- 在地图着色或 Sudoku CSP 上 trace FC
- 解释当 domain 变空时发生了什么

## Common Traps 易错点

- FC 只剪枝当前赋值的邻居——不是所有未赋值的变量
- FC 不会进一步传播（不像 AC-3 那样在整个图中 ripple）

## Connections 关联概念

- [[Backtracking Search]] — FC 是 backtracking 的 filtering 附加组件
- [[Arc Consistency AC-3]] — 比 FC 更强，通过所有弧传播
- [[CSP]] — filtering 在 CSP 求解中减少搜索空间

## Source 来源

- [[_Sources/Lec 1 复习]]
