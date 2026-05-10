---
tags:
  - comp7404
  - search
aliases: ["状态空间图 vs 搜索树"]
source: "[[_Sources/Lec 1 复习]]"
---

# State Space Graph vs Search Tree

> State Space Graph（状态空间图）是问题本身；Search Tree（搜索树）是求解的过程。

## Definition 定义

| | State Space Graph 状态空间图 | Search Tree 搜索树 |
|---|---|---|
| 表示什么 | 问题本身 | 搜索过程 |
| Nodes 代表 | States 状态 | Action sequences / paths |
| 同一个 state 出现次数 | 一次（不重复） | 多次（不同路径） |
| 可以是无限的？ | 否（有限图） | 是（cycles 会生成无限树） |

## Key Properties 关键性质

- Search tree **是在搜索过程中构建的**，不是事先给出的
- 同一个 state 可以在 tree 的多个 node 中出现（通过不同路径到达）
- 图中的 cycles 会在 tree 中产生无限分支（如果没有 cycle detection）

## Exam Usage 考试用法

- 解释为什么即使 state space 是有限的，search tree 也可能是无限的
- 在 search tree 图中识别出重复的 states

## Common Traps 易错点

- 认为 search tree 在搜索开始前就存在了——它是 on-the-fly 构建的
- 忘记 TSA 不追踪重复状态，因此可能无限循环

## Connections 关联概念

- [[Tree Search Algorithm]] — TSA 在 search tree 上操作
- [[Graph Search Algorithm]] — GSA 避免了重复状态
- [[Search Problem]] — state space graph 来自问题定义

## Source 来源

- [[_Sources/Lec 1 复习]]
