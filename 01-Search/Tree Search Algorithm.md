---
tags:
  - comp7404
  - search
aliases: ["TSA", "树搜索算法"]
source: "[[_Sources/Lec 1 复习]]"
---

# Tree Search Algorithm

> Tree Search Algorithm（树搜索算法）是最简单的搜索算法：展开 nodes 但不记录去过哪里。

## Definition 定义

```text
initialize frontier with initial state

while frontier is not empty:
    choose a node and remove it from frontier
    if node is goal:
        return solution
    expand node and add children to frontier
```

BFS、DFS 和 UCS 在 TSA 形式下的唯一区别是 **如何从 frontier 中选择 node**。

## Key Properties 关键性质

- 没有 explored set——每个生成的 node 都被保留
- 实现简单
- 如果 state space 有 cycles，可能无限循环
- 同一个 state 可以通过不同路径被多次访问

## Exam Usage 考试用法

- 在小图上模拟 TSA 的展开顺序（BFS / DFS / UCS 三种变体）
- 判断何时 TSA 会陷入循环，何时需要用 GSA

## Common Traps 易错点

- 忘记 TSA 没有防循环机制
- 混淆 frontier 的数据结构：queue = BFS，stack = DFS，priority queue = UCS

## Connections 关联概念

- [[Graph Search Algorithm]] — 加入 explored set 防止重复访问
- [[BFS]] — TSA 用 FIFO queue
- [[DFS]] — TSA 用 LIFO stack
- [[UCS]] — TSA 用 priority queue

## Source 来源

- [[_Sources/Lec 1 复习]]
