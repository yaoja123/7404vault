---
tags:
  - comp7404
  - search
aliases: ["Breadth-First Search", "广度优先搜索", "BFS"]
source: "[[_Sources/Lec 1 复习]]"
---

# BFS

> BFS（Breadth-First Search，广度优先搜索）按照 depth 从浅到深展开 nodes，是三大 blind search 算法之一。

## Definition 定义

```python
def bfsGsa(stateSpaceGraph, startState, goalState):
    frontier = collections.deque([startState])
    exploredSet = set()

    while frontier:
        node = frontier.popleft()       # FIFO

        if node.endswith(goalState):
            return node

        if node[-1] not in exploredSet:
            exploredSet.add(node[-1])
            for child in stateSpaceGraph[node[-1]]:
                frontier.append(node + child)
```

Frontier 使用 **FIFO queue**（`popleft` / `append`）。

## Key Properties 关键性质

| Property 性质 | Value 值 |
|----------|-------|
| Complete？完备性 | 当 $b$ 有限时，完备 |
| Optimal？最优性 | 仅当所有 action 的 cost 相等时最优 |
| Time 时间复杂度 | $O(b^d)$ |
| Space 空间复杂度 | $O(b^d)$ |
| Main weakness 主要缺点 | Memory explosion（内存爆炸） |

## Exam Usage 考试用法

- BFS vs DFS：何时用哪个
- 在小图上手算 simulate BFS 的展开顺序
- BFS-GSA 代码中，`popleft()` 是关键行

## Common Traps 易错点

- 当 edge costs 不相等时，BFS **不是最优的**——应该用 UCS
- 复杂度中的 $d$ 是 shallowest solution depth（最浅解深度），不是最大深度
- BFS 的内存消耗增长极快：$b=10, d=10 \rightarrow 10^{10}$ 个 nodes

## Connections 关联概念

- [[DFS]] — queue vs stack，广度优先 vs 深度优先
- [[UCS]] — 当所有 step cost 相等时，UCS 退化为 BFS
- [[Uninformed Search]] — BFS 是三种 blind search 算法之一
- [[Tree Search Algorithm]] — BFS-TSA 是最简单的形式
- [[Graph Search Algorithm]] — BFS-GSA 通过 explored set 避免重复访问状态

## Source 来源

- [[_Sources/Lec 1 复习]]
