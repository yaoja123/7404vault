---
tags:
  - comp7404
  - search
aliases: ["BT", "回溯搜索"]
source: "[[_Sources/Lec 1 复习]]"
---

# Backtracking Search

> Backtracking Search（回溯搜索）是 CSP 版的 DFS：一次赋值一个变量，立即检查约束，冲突就 backtrack。

## Definition 定义

关键思路：
1. **一次一个变量**——赋值顺序不影响结果，因此每层固定一个变量
2. **立即检查约束**——每次赋值后，检查是否与已赋值变量冲突
3. **失败时 backtrack**——撤销当前赋值，尝试下一个值

## Key Properties 关键性质

- 比 naive DFS 对 CSP 高效得多（避免了深入无关分支）
- 如果不加 filtering，仍可能深入很远才发现不可避免的失败
- 变量排序方式显著影响效率

## Exam Usage 考试用法

- 在小型 CSP 上 trace backtracking（如 4-queens、地图着色）
- 与 naive DFS 方法对比

## Common Traps 易错点

- "每层只赋值一个变量"是关键效率思路——不要在所有变量上同时分支
- Early checking 只检查已赋值的邻居，不检查所有未来的约束

## Connections 关联概念

- [[CSP]] — backtracking 是标准的 CSP 求解器
- [[DFS]] — backtracking 是 DFS 在 CSP 中的适配版
- [[Forward Checking]] — 加入 filtering 以更早剪枝
- [[Arc Consistency AC-3]] — 在 backtracking 之前 / 期间做更强的 propagation
- [[MRV Degree Heuristic LCV]] — backtracking 的排序启发式

## Source 来源

- [[_Sources/Lec 1 复习]]
