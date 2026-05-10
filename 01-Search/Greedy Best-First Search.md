---
tags:
  - comp7404
  - search
aliases: ["贪心最佳优先搜索"]
source: "[[_Sources/Lec 1 复习]]"
---

# Greedy Best-First Search

> Greedy Best-First Search（贪心最佳优先搜索）每次展开 heuristic 值 $h(n)$ 最小的 node——即"看起来离 goal 最近"的 node。

## Definition 定义

- Frontier 使用 priority queue，按 $h(n)$ 排序
- 结构和 UCS 一样，但 priority 是 $h(n)$ 而不是 $g(n)$

## Key Properties 关键性质

| Property 性质 | Value 值 |
|----------|-------|
| Complete？完备性 | TSA: 不完备；GSA: 在有限空间中完备 |
| Optimal？最优性 | 否 |
| Speed 速度 | 通常很快 |
| Weakness 缺点 | 可能被坏的 heuristic 误导 |

## Exam Usage 考试用法

- 与 A* 对比：Greedy 忽略了 $g(n)$，可能找到更长的路径
- 在给定图上判断 Greedy 何时会被误导

## Common Traps 易错点

- "Greedy"不意味着它总是选看起来最好的邻居——它从整个 frontier 中选看起来最好的 node
- 速度快不代表效果好：它可能找到次优路径

## Connections 关联概念

- [[A-Star Search]] — A* = Greedy + UCS（$g+h$ vs 只 $h$）
- [[Informed Search]] — 使用了 heuristic 但忽略了历史 cost
- [[Heuristic]] — 它所依赖的 $h(n)$ 函数

## Source 来源

- [[_Sources/Lec 1 复习]]
