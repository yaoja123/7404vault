---
tags:
  - comp7404
  - search
aliases: ["MRV", "Degree Heuristic", "LCV"]
source: "[[_Sources/Lec 1 复习]]"
---

# MRV Degree Heuristic LCV

> 三个用于 CSP backtracking 中变量和值排序的启发式。

## Definition 定义

MRV, Degree Heuristic, and LCV（最少剩余值、度启发式、最少约束值）是一组用于 [[CSP]] backtracking 的 ordering heuristics：MRV/Degree 决定下一个 variable，LCV 决定先尝试哪个 value。

## Key Properties 关键性质

- **MRV is fail-fast（快速失败）**：优先选择 legal values 最少的 variable，尽早暴露 contradiction。
- **Degree Heuristic breaks ties（平局处理）**：MRV 打平时，优先选择约束最多其他 unassigned variables 的 variable。
- **LCV preserves flexibility（保留灵活性）**：优先尝试对 neighbors 削减最少的 value，让后续 assignment 更容易成功。

## MRV — 下一个选哪个变量

**Minimum Remaining Values（最少剩余值）**：选择 domain 中剩余合法值最少的变量。

- 也称为"most constrained variable（约束最多的变量）"
- 直觉：先啃最硬的骨头（fail-fast）

## Degree Heuristic — MRV 的平局破解器

如果 MRV 出现平局，选择与 **其他未赋值变量之间约束最多** 的变量。

- 直觉：连接最多的变量对其他人约束最强

## LCV — 先试哪个值

**Least Constraining Value（最少约束值）**：选择从邻居 domains 中移除选项最少的那个值。

- 与 MRV 的哲学相反：要温和，不要激进
- 直觉：为未来的赋值留下最大的灵活性

## Combined Pipeline 组合流程

```text
1. MRV: 选约束最多的变量
2. Degree（平局时）: 选连接最多的变量
3. LCV: 按从最不限制到最限制的顺序排列值
4. 按 LCV 顺序尝试值（配合 AC-3 propagation）
```

## Exam Usage 考试用法

- 给定一个部分求解的 CSP，判断 MRV 会选哪个变量
- 解释为什么 MRV + LCV 使用相反的哲学（fail-fast vs leave-flexibility）

## Common Traps 易错点

- MRV 和 LCV 用途不同：MRV 是变量排序，LCV 是值排序
- MRV 让搜索树更浅；LCV 让第一个分支更可能成功

## Connections 关联概念

- [[Backtracking Search]] — 这些启发式指导 backtracking
- [[Arc Consistency AC-3]] — AC-3 更新 domains，从而改变 MRV 的计算结果
- [[CSP]] — 三者都是 CSP 特有的启发式

## Source 来源

- [[_Sources/Lec 1 复习]]
