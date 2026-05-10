---
tags:
  - comp7404
  - search
aliases: ["Blind Search", "无信息搜索", "盲目搜索"]
source: "[[_Sources/Lec 1 复习]]"
---

# Uninformed Search

> Uninformed Search（无信息搜索 / 盲目搜索）除了问题定义本身外不使用任何 domain knowledge，没有 heuristic。

## Definition 定义

Uninformed search 只知道：
- Initial state（初始状态）
- Successor function（后继函数，包含 actions 和 transitions）
- Goal test（目标测试）
- Path cost（路径代价）

Agent 对哪个方向更接近 goal 毫无概念。

## Algorithms 算法

| Algorithm 算法 | Frontier 数据结构 | Key property 关键性质 |
|-----------|----------|--------------|
| [[BFS]] | FIFO queue | 最浅的先展开 |
| [[DFS]] | LIFO stack | 最深的先展开 |
| [[UCS]] | Priority queue（按 $g(n)$） | cost 最低的先展开 |

## Key Properties 关键性质

| Metric 指标 | BFS | DFS | UCS |
|--------|-----|-----|-----|
| Complete？完备性 | 是（finite $b$） | 否（cycles/infinite） | 是（$\varepsilon > 0$） |
| Optimal？最优性 | 仅当 cost 相等 | 否 | 是（非负 cost） |
| Time 时间复杂度 | $O(b^d)$ | $O(b^m)$ | $O(b^{C^*/\varepsilon})$ |
| Space 空间复杂度 | $O(b^d)$ | $O(bm)$ | $O(b^{C^*/\varepsilon})$ |

- $b$：branching factor（分支因子）
- $d$：shallowest solution 的 depth
- $m$：最大路径长度
- $C^*$：optimal solution 的 cost
- $\varepsilon$：最小 step cost

## Exam Usage 考试用法

- 比较 BFS / DFS / UCS 的性质（completeness、optimality、complexity）
- 根据问题描述选择合适的 uninformed search 算法

## Common Traps 易错点

- BFS 仅在 step costs 都相等时才最优
- DFS 在有 cycles 时不完备（需要用 GSA 版本或加 depth limit）
- UCS 是"展开 cost 最低的 node"，不是"展开最浅的 node"

## Connections 关联概念

- [[BFS]] — 展开最浅的未展开 node
- [[DFS]] — 展开最深的未展开 node
- [[UCS]] — 展开 $g(n)$ 最低的 node
- [[Informed Search]] — 加入 heuristic 来引导搜索

## Source 来源

- [[_Sources/Lec 1 复习]]
