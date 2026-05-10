---
tags:
  - comp7404
  - exam-pattern
aliases: []
source: "[[_Sources/Lec 1 复习]]"
---

# CSP Solving Pipeline

## Trigger Wording 题目长什么样

看到 "Solve this CSP using backtracking with AC-3 and MRV/LCV heuristics" 这种表述，就是让你用完整的 CSP 求解流程来处理问题。

看到 "Show the steps of forward checking on this map coloring problem"，考察 forward checking 的具体操作。

看到 "Apply AC-3 to enforce arc consistency"，让你手推 AC-3 的剪枝过程。

## Required Concepts 需要掌握的概念

- [[CSP]] — variables、domains、constraints 三个要素
- [[Backtracking Search]] — 每层只赋值一个 variable，赋值后立即检查约束
- [[Forward Checking]] — 赋值后立即剪枝相邻变量的 domain
- [[Arc Consistency AC-3]] — 用 arc queue 逐步精炼 domains
- [[MRV Degree Heuristic LCV]] — variable ordering（选哪个变量）和 value ordering（选哪个值）的启发式

## Formula / Pseudocode 公式 / 伪代码

**AC-3 算法**：
```
queue = all arcs
while queue:
    Xi → Xj = queue.pop()
    if revise(Xi, Xj):
        if Domain(Xi) empty: return failure
        for each Xk (neighbor of Xi, except Xj):
            queue.add(Xk → Xi)
```

**revise(Xi, Xj) 函数**：从 Domain(Xi) 中移除那些在 Domain(Xj) 中没有对应支持值的值。

## Step-by-Step Solving 解题步骤

1. 识别出题目中的 variables、domains 和 constraints。
2. （可选）先运行 AC-3 做预处理，缩小所有 domains。
3. 使用 MRV（最少可选值）选取下一个要赋值的 variable。
4. 如果 MRV 平局，用 Degree Heuristic（与未赋值变量约束最多者）破平。
5. 使用 LCV（最少限制性优先）排列待尝试的 values。
6. 对每个 value：检查一致性 → 赋值 → 执行 forward checking / AC-3 → 递归或回溯。

## Common Traps 常见错误

- Forward checking 只检查已赋值变量到未赋值邻居的约束（不是所有未赋值变量对）。
- AC-3 在某个 domain 缩小后会把邻居重新入队，但**不会**重新入队导致变化的那条弧本身。
- Domain 变空 = 立即回溯（这条路径无解）。
- MRV 是动态变化的 — 随着 domains 缩小，MRV 的选择会随之改变。

## Connections 关联笔记

- [[CSP]] — 问题定义
- [[Backtracking Search]] — 基础算法
- [[Arc Consistency AC-3]] — 传播步骤
- [[MRV Degree Heuristic LCV]] — 排序启发式
- [[Forward Checking]] — AC-3 的弱替代方案

## Source 来源

- [[_Sources/Lec 1 复习]]
