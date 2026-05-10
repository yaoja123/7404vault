---
tags:
  - comp7404
  - search
aliases: ["Uniform-Cost Search", "一致代价搜索", "UCS"]
source: "[[_Sources/Lec 1 复习]]"
---

# UCS

> UCS（Uniform-Cost Search，一致代价搜索）每次展开当前 path cost $g(n)$ 最低的 node，是唯一保证最优性的 blind search 算法。

## Definition 定义

```python
from heapq import heappush, heappop

frontier = []
heappush(frontier, (0, startState))       # (cost, path)
exploredSet = set()

while frontier:
    node = heappop(frontier)               # 最低 cost 最先出队
    if node[1].endswith(goalState):
        return node
    if node[1][-1] not in exploredSet:
        exploredSet.add(node[1][-1])
        for child in stateSpaceGraph[node[1][-1]]:
            heappush(frontier, (node[0] + child[0], node[1] + child[1]))
```

Frontier 使用 **priority queue**，按 $g(n)$ 排序。

## Key Properties 关键性质

| Property 性质 | Value 值 |
|----------|-------|
| Complete？完备性 | 当 step costs $\ge \varepsilon > 0$ 时完备 |
| Optimal？最优性 | 对非负 step costs 保证最优 |
| Time 时间复杂度 | $O(b^{C^*/\varepsilon})$ |
| Space 空间复杂度 | $O(b^{C^*/\varepsilon})$ |
| Strength 优点 | 总能找到最小 cost 的路径 |
| Weakness 缺点 | 会展开很多便宜但无关的路径 |

- $C^*$：optimal solution 的 cost
- $\varepsilon$：最小 step cost

## Exam Usage 考试用法

- UCS vs BFS：UCS = BFS 的推广，适用于非均匀 cost
- UCS 是唯一在 cost 可变时保证最优性的 **uninformed** 算法

## Common Traps 易错点

- UCS 可能陷入一条很长的、便宜但方向错误的路径中无法自拔
- "Uniform cost" 指的是 cost function 是均匀的——**不是**说所有边的 cost 都相等

## Connections 关联概念

- [[BFS]] — 当所有 step cost 相等时，UCS 退化为 BFS
- [[A-Star Search]] — UCS 是 A* 在 $h(n) = 0$ 时的特例
- [[Uninformed Search]] — 能感知 cost 的 blind search 算法

## Source 来源

- [[_Sources/Lec 1 复习]]
