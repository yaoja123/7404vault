---
tags:
  - comp7404
  - search
aliases: ["有信息搜索"]
source: "[[_Sources/Lec 1 复习]]"
---

# Informed Search

> Informed Search（有信息搜索）利用 heuristic $h(n)$ 来引导搜索方向，让 agent 更高效地找到 goal。

## Definition 定义

相比于 [[Uninformed Search]]，informed search 多了一个：
- Heuristic function $h(n)$，用来估计从 node $n$ 到 goal 的剩余 cost
- 这种"方向感"能让搜索聚焦在更有希望的路径上

## Algorithms 算法

| Algorithm 算法 | Priority 优先级 | Properties 性质 |
|-----------|----------|------------|
| [[Greedy Best-First Search]] | 只看 $h(n)$ | 速度快，但不最优 |
| [[A-Star Search]] | $g(n) + h(n)$ | 若 $h$ admissible 则最优 |

## Key Properties 关键性质

- Heuristic $h(n)$：估计从 $n$ 到 goal 的剩余 cost
- $h^*(n)$：真实的 optimal remaining cost（实际搜索中未知）
- Heuristic 越好，需要的搜索量就越少
- $h(n) = 0$ 时，informed search 退化为 [[UCS]]

## Exam Usage 考试用法

- 在一张给定图上比较 Greedy 和 A* 的行为差异
- 判断一个给定的 heuristic 是否 admissible / consistent

## Common Traps 易错点

- "有信息"不等于"最优"——Greedy 是有信息的，但不是最优的
- Heuristic 的质量至关重要：坏的 heuristic 会导致大量无效搜索

## Connections 关联概念

- [[Heuristic]] — 让搜索"有信息"的 $h(n)$ 函数
- [[Greedy Best-First Search]] — 只看 forward cost
- [[A-Star Search]] — backward + forward cost 综合
- [[Uninformed Search]] — 没有 heuristic 的对应版本

## Source 来源

- [[_Sources/Lec 1 复习]]
