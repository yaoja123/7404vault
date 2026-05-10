---
tags:
  - comp7404
  - search
aliases: ["GSA", "图搜索算法"]
source: "[[_Sources/Lec 1 复习]]"
---

# Graph Search Algorithm

> Graph Search Algorithm（图搜索算法）是 Tree Search 加上一个 explored set，用来避免重复访问状态。

## Definition 定义

```text
initialize frontier with initial state
initialize explored set as empty

while frontier is not empty:
    choose a node and remove it from frontier
    if node is goal:
        return solution
    if node state not in explored set:
        add state to explored set
        expand node and add children to frontier
```

## Key Properties 关键性质

- 追踪哪些 **states** 已经被 explored（而不是 paths）
- 避免 cycles 和冗余路径
- 额外内存开销：必须存储 explored set
- Goal check 和 explored set check 发生在不同位置

## Exam Usage 考试用法

- 在 TSA 基础上加 explored set 逻辑，改成 GSA
- 比较内存 tradeoff：TSA 省内存，GSA 防循环

## Common Traps 易错点

- 在 explored set check **之前**（或之后）检查 goal——slides 上的做法是先检查 goal，再跳过 explored
- 忘记 GSA 需要同时为 frontier **和** explored set 分配内存

## Connections 关联概念

- [[Tree Search Algorithm]] — GSA = TSA + explored set
- [[BFS]] — BFS-GSA 是最经典的 BFS 实现
- [[A-Star Search]] — GSA-A* 需要 consistency 才能保证最优性

## Source 来源

- [[_Sources/Lec 1 复习]]
