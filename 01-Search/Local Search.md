---
tags:
  - comp7404
  - search
aliases: ["局部搜索"]
source: "[[_Sources/Lec 1 复习]]"
---

# Local Search

> Local Search（局部搜索）只维护当前 state 并迭代式地改进它。没有 frontier，不追踪路径。

## Definition 定义

```text
1. 随机初始化 currentState
2. 如果 cost(currentState) == 0: 返回 currentState
3. 如果 min(cost(neighbors)) > cost(currentState):
       回到 step 1    # 局部最小值，重新开始
4. 选 cost 最低的 neighbor 作为 currentState，跳到 step 2
```

三个 components：State、Successors、Cost Function。

## Key Properties 关键性质

| vs Systematic Search 系统搜索 | Local Search 局部搜索 |
|----------------------|--------------|
| Goal 目标 | 找到最终 state，不是路径 |
| Frontier | 无 |
| Memory 内存 | 非常小 |
| Guarantee 保证 | 通常没有保证 |
| Best for 适用场景 | 优化 / 赋值问题 |

## Exam Usage 考试用法

- 8-Queens：state = 棋盘配置，successors = 移动一个 queen，cost = 互相攻击的对数
- 判断何时适合用 local search，何时用 systematic search

## Common Traps 易错点

- Local search 可能卡在局部最小值 → 需要 random restarts
- 它不找路径，只找 state——不适用于路线规划

## Connections 关联概念

- [[CSP]] — local search 可以解 CSP（min-conflicts heuristic）
- [[A-Star Search]] — 寻路问题的系统搜索对应版本
- [[Search Problem]] — 不同的目标：state vs path

## Source 来源

- [[_Sources/Lec 1 复习]]
