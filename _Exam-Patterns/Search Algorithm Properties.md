---
tags:
  - comp7404
  - exam-pattern
aliases: []
source: "[[_Sources/Lec 1 复习]]"
---

# Search Algorithm Properties

## Trigger Wording 题目长什么样

看到 "Compare BFS, DFS, UCS, and A* in terms of completeness, optimality, time complexity, and space complexity" 这种表述时，就是要你对比四种搜素算法的性质。

看到 "Which algorithm would you use if...?" 这种问法，考察的是根据场景选择合适的算法。

## Required Concepts 需要掌握的概念

- [[BFS]] — FIFO 队列，先探索浅层节点，时间空间都是 $O(b^d)$
- [[DFS]] — LIFO 栈，先往深层探索，空间 $O(bm)$，遇循环不保证完备性
- [[UCS]] — 按 $g(n)$ 优先队列，非负 cost 时保证最优
- [[A-Star Search]] — $f=g+h$，admissible heuristic 保证最优

## Formula / Pseudocode 公式 / 伪代码

| Algorithm | Complete? | Optimal? | Time | Space |
|-----------|-----------|----------|------|-------|
| BFS | Yes (有限分支因子) | 仅等 cost 时最优 | $O(b^d)$ | $O(b^d)$ |
| DFS | No (可能出现循环) | No | $O(b^m)$ | $O(bm)$ |
| UCS | Yes ($\varepsilon > 0$) | Yes (非负 cost) | $O(b^{C^*/\varepsilon})$ | $O(b^{C^*/\varepsilon})$ |
| A* (TSA) | Yes | $h$ admissible 时最优 | Exponential | Exponential |
| A* (GSA) | Yes | $h$ consistent 时最优 | Exponential | Exponential |

## Step-by-Step Solving 解题步骤

1. Identify the cost model（先看 cost）：如果每一步 cost 相同，BFS 可以保证 shortest path；如果 step costs 不同但非负，优先考虑 UCS。
2. Check whether a heuristic is given（再看有没有 heuristic）：没有 heuristic 时只比较 BFS / DFS / UCS；有 $h(n)$ 时加入 Greedy 和 A*。
3. Separate priority rule（区分排序规则）：BFS 按 depth；DFS 按 last-in path；UCS 按 $g(n)$；Greedy 按 $h(n)$；A* 按 $f(n)=g(n)+h(n)$。
4. Judge completeness（判断完备性）：BFS 在有限 branching 下 complete；DFS 在 tree search 或无限深度中可能不 complete；UCS 需要 positive minimum step cost；A* 通常继承 UCS 的完备性条件。
5. Judge optimality（判断最优性）：BFS 只在 equal step cost 下 optimal；DFS 和 Greedy 通常 not optimal；UCS optimal；A* tree search 需要 admissible heuristic，graph search 需要 consistent heuristic。
6. Compare memory（比较空间）：DFS memory 最小，约 $O(bm)$；BFS / UCS / A* 通常要保留大量 frontier，space often exponential。
7. Write the final answer as evidence（最后按证据作答）：不要只写算法名；写出选择理由，例如 “Use UCS because costs are non-uniform and non-negative, so it is complete and optimal.”

## Common Traps 常见错误

- BFS 只有在等步长 cost 时才最优 — UCS 才是处理非等 cost 的版本。
- DFS 的完备性：GSA-DFS 对有限图是完备的，但 TSA-DFS 不是。
- A* 的最优条件因搜索变体而异：TSA 要求 admissible，GSA 要求 consistent。
- 做题时注意题目用的是 Tree Search 还是 Graph Search，这直接影响答案。

## Connections 关联笔记

- [[Uninformed Search]] — BFS, DFS, UCS 概览
- [[Informed Search]] — Greedy 和 A*
- [[Heuristic]] — admissibility 和 consistency 的定义
- [[Tree Search Algorithm]] vs [[Graph Search Algorithm]] — 影响完备性和最优性

## Source 来源

- [[_Sources/Lec 1 复习]]
