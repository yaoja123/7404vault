---
tags:
  - comp7404
  - exam-pattern
aliases: []
source: "[[_Sources/Lec 1 复习]]"
---

# Search Trace BFS DFS UCS Greedy A-Star

## Trigger Wording 题目长什么样

看到 "Perform BFS-GSA and write down the order of explored states"，就是要你按 frontier 和 explored set 手动 trace。

看到 "Trace UCS / Greedy / A* on this graph"，通常要写出每一步 pop 哪个 node、frontier 如何更新、什么时候 goal test。

## Required Concepts 需要掌握的概念

- [[BFS]] — priority rule 是 shallowest first，GSA 中用 FIFO queue
- [[DFS]] — priority rule 是 deepest/newest first，GSA 中用 stack
- [[UCS]] — priority rule 是 smallest path cost $g(n)$
- [[Greedy Best-First Search]] — priority rule 是 smallest heuristic $h(n)$
- [[A-Star Search]] — priority rule 是 smallest $f(n)=g(n)+h(n)$
- [[Graph Search Algorithm]] — 用 explored set 避免重复 expansion
- [[Tree Search Algorithm]] — frontier 里通常存 path，不用 explored set

## Formula / Pseudocode 公式 / 伪代码

```text
frontier = [start]
explored = {}

repeat:
  node/path = pop according to algorithm priority
  if node is goal: return solution
  add node to explored
  expand children in the required order
  skip children already explored in GSA
  push/update frontier with priority
```

| Algorithm | Frontier priority |
|---|---|
| BFS-GSA | FIFO / shallowest depth |
| DFS-GSA | LIFO / newest deepest path |
| UCS-GSA | lowest $g(n)$ |
| Greedy | lowest $h(n)$ |
| A* | lowest $f(n)=g(n)+h(n)$ |

## Step-by-Step Solving 解题步骤

1. Mark the search variant（先标变体）：TSA 还是 GSA；如果是 GSA，必须维护 explored set。
2. Initialize frontier（初始化）：把 start 放入 frontier，BFS/DFS 写 path，UCS/Greedy/A* 写 priority。
3. Pop one item（取出一个）：严格按算法 priority 取出；若题目规定 alphabetical order，平局按字母顺序处理。
4. Goal test timing（检查 goal）：按 lecture trace，通常在 node/path 被 popped 后检查 goal，不是在刚生成 child 时立刻结束。
5. Expand children（扩展子节点）：列出 children，计算需要的 priority：BFS/DFS depth，UCS 的 $g$，Greedy 的 $h$，A* 的 $g+h$。
6. Update frontier and explored（更新表格）：写清 explored set 和 frontier 当前内容。
7. Stop only when the goal is selected（终止）：goal 在 frontier 里不等于已经找到答案，除非题目明确使用 generation-time goal test。

## Common Traps 常见错误

- 把 goal 一生成就返回，会导致 UCS/A* trace 出错；通常要等 goal 被 popped。
- BFS 不是 cost-aware；有边权时 shortest depth 不等于 cheapest path。
- UCS / A* 的 frontier priority 要用完整 path cost $g(n)$，不是只看最后一条 edge cost。
- Greedy 只看 $h(n)$，不看已经走过的 cost，所以可能很快但 not optimal。
- GSA 中 explored set 记录的是 expanded states，不是 frontier 里所有 states。
- TSA 可能同一个 state 出现在多条 path 中；GSA 才会去重。

## Connections 关联笔记

- [[BFS]] — BFS trace 规则
- [[DFS]] — DFS trace 规则
- [[UCS]] — weighted graph trace 规则
- [[Greedy Best-First Search]] — heuristic-only trace
- [[A-Star Search]] — $f=g+h$ trace
- [[Graph Search Algorithm]] — explored set
- [[Tree Search Algorithm]] — path frontier

## Source 来源

- [[_Sources/Lec 1 复习]]
