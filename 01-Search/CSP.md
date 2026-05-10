---
tags:
  - comp7404
  - search
aliases: ["Constraint Satisfaction Problem", "约束满足问题", "CSP"]
source: "[[_Sources/Lec 1 复习]]"
---

# CSP

> CSP（Constraint Satisfaction Problem，约束满足问题）是找到一组满足所有约束的变量赋值。

## Definition 定义

| Component 组件 | Meaning 含义 | Example（Map Coloring 地图着色） |
|-----------|---------|------------------------|
| Variables $X$ 变量 | 要赋值的对象 | WA, NT, Q, NSW, V, SA, T |
| Domains $D$ 值域 | 每个变量可能的取值 | {red, green, blue} |
| Constraints $C$ 约束 | 允许 / 禁止的赋值组合 | 相邻区域 $\neq$ 颜色 |

一个 **state** 是一个（可能部分的）变量赋值（factored representation）。

## Solution Criteria 解的标准

| Term 术语 | Meaning 含义 |
|------|---------|
| Consistent（一致的） | 没有违反任何 constraint |
| Complete（完整的） | 每个变量都被赋值 |
| **Solution（解）** | Consistent + Complete |

## Key Properties 关键性质

- **Factored representation（因子化表示）**：state 由多个 variables 的 assignments 组成，而不是一个不可拆的 single state。
- **Goal test is constraint satisfaction（目标是满足约束）**：CSP 不关心 path cost，只关心最终 assignment 是否 complete and consistent。
- **Search can prune early（可以提前剪枝）**：一旦 partial assignment violates constraints，就不需要继续扩展。

## Constraint Types 约束类型

- **Explicit（显式）**：直接查表（如 $(WA, NT) \in \{(R,G), (R,B), \dots\}$）
- **Implicit（隐式）**：需要计算（如 $X < Y$）

## Exam Usage 考试用法

- 将谜题（Sudoku、地图着色）formulate 成 CSP
- 识别出 variables、domains、constraints

## Common Traps 易错点

- BFS 对 CSP 非常糟糕（深层处的 frontier 会巨大无比）
- CSP 的 state 是 **factored**（按变量分），不同于 search state 的 atomic
- 部分赋值在 CSP 中是一个合法 state

## Connections 关联概念

- [[Backtracking Search]] — CSP 的主要求解算法
- [[Forward Checking]] — 每次赋值后的 filtering
- [[Arc Consistency AC-3]] — constraint propagation
- [[Search Problem]] — CSP vs 寻路：不同的问题结构

## Source 来源

- [[_Sources/Lec 1 复习]]
