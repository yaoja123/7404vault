---
tags:
  - comp7404
  - search
aliases: ["Depth-First Search", "深度优先搜索", "DFS"]
source: "[[_Sources/Lec 1 复习]]"
---

# DFS

> DFS（Depth-First Search，深度优先搜索）优先展开最深的未展开 node，空间效率远高于 BFS，但可能找不到最优解。

## Definition 定义

和 BFS 的代码几乎一样，但：
- `popleft()` 改成 `pop()`（LIFO stack 替换 FIFO queue）
- Frontier 变成了一个 stack

```python
frontier = [startState]  # list 当作 stack 用

node = frontier.pop()    # LIFO — 和 BFS 的唯一区别
```

## Key Properties 关键性质

| Property 性质 | Value 值 |
|----------|-------|
| Complete？完备性 | 若存在 infinite depth 或 cycles，不完备 |
| Optimal？最优性 | 否，返回第一个找到的解（可能非常深） |
| Time 时间复杂度 | $O(b^m)$，其中 $m$ = max depth |
| Space 空间复杂度 | Tree DFS 为 $O(bm)$ |
| Main weakness 主要缺点 | 可能沿着错误/无限路径一直走 |

## Exam Usage 考试用法

- DFS vs BFS 的 tradeoff：DFS 省内存但可能找不到最优解
- DFS 找到的第一个解很大程度上取决于 children 的排列顺序

## Common Traps 易错点

- GSA 版本的 DFS 在有限状态空间中是完备的（explored set 防止了循环）
- DFS 的空间复杂度 $O(bm)$ **远优于** BFS 的 $O(b^d)$
- TSA 版本的 DFS（没有 explored set）可能会无限循环

## Connections 关联概念

- [[BFS]] — stack vs queue，深度优先 vs 广度优先
- [[Uninformed Search]] — 三种 blind search 算法之一
- [[Backtracking Search]] — DFS 在 CSP 中的适配版本
- [[Minimax]] — 使用 DFS 式的 depth-first traversal

## Source 来源

- [[_Sources/Lec 1 复习]]
