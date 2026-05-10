---
tags:
  - comp7404
  - search
aliases: ["搜索问题"]
source: "[[_Sources/Lec 1 复习]]"
---

# Search Problem

> Search Problem（搜索问题）是把一个现实问题 formalize 成搜索 action sequence 来解决的形式化框架。

## Definition 定义

一个 search problem 由以下 5 个 components 组成：

| Component 组件 | Purpose 作用 |
|-----------|---------|
| States 状态 | 所有可能的 configurations of the world |
| Initial state 初始状态 | agent 开始的地方 |
| Actions 行动 | agent 在每个 state 下可以做什么 |
| Transition model 转移模型 | 执行某个 action 后到达哪个 state |
| Goal test 目标测试 | 判断某个 state 是否是 goal |
| Path cost 路径代价 | 一个 action sequence 的总 cost |

一个 **solution 解**是从 initial state 到 goal state 的一个 action sequence（即一条 path）。

## Key Properties 关键性质

- 同一个现实问题可以用多种方式 formulate 成 search problem
- 好的 formulation 能大幅缩小 search space
- World state（完整现实）vs Search state（抽象后的搜索状态）：search state 会忽略无关细节

## Exam Usage 考试用法

- 给出一段问题描述，identify 出 5 个 components
- 比较同一个问题的不同 formulation

## Common Traps 易错点

- 混淆 world state（完整现实）和 search state（为求解而做的抽象）
- 忘记 path cost 也很重要——步数最短不一定 cost 最低

## Connections 关联概念

- [[State Space Graph vs Search Tree]] — search tree 从这个 formulation 中生成
- [[Tree Search Algorithm]] — 利用这些 components 来找 solution
- [[MDP]] — 在 search 基础上扩展了 probability 和 reward
- [[MDP vs Search]] — search 和 MDP 的关键区别

## Source 来源

- [[_Sources/Lec 1 复习]]
