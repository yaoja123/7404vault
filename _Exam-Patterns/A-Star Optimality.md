---
tags:
  - comp7404
  - exam-pattern
aliases: []
source: "[[_Sources/Lec 1 复习]]"
---

# A-Star Optimality

## Trigger Wording 题目长什么样

看到 "Is this heuristic admissible? Is it consistent?" 这类问题，就是让你检查 heuristic 的数学性质。

看到 "Will A* find the optimal path with this heuristic?" 就是在考察 admissible/consistent 对 A* 最优性的影响。

看到 "Show why checking the goal on generation can lead to a suboptimal solution" 这种题目，考察的是 goal-check 时机导致的细节陷阱。

## Required Concepts 需要掌握的概念

- [[A-Star Search]] — $f(n) = g(n) + h(n)$
- [[Heuristic]] — admissibility 要求 $0 \le h(n) \le h^*(n)$；consistency 要求 $h(a) \le \text{cost}(a,c) + h(c)$
- [[Tree Search Algorithm]] vs [[Graph Search Algorithm]]

## Formula / Pseudocode 公式 / 伪代码

**Admissibility check 可采纳性检查**：对每个状态 $n$，验证 $h(n) \le h^*(n)$（永远不高估真实 cost）。

**Consistency check 一致性检查**：对每条边 $a \to c$，验证 $h(a) \le \text{cost}(a,c) + h(c)$（满足三角不等式）。

## Step-by-Step Solving 解题步骤

1. 对每个状态计算或估计 $h^*(n)$（到达目标的真实剩余 cost）。
2. 逐个对比 $h(n)$ 与 $h^*(n)$：如果存在任意 $h(n) > h^*(n)$，则不可 admissible。
3. 检查 consistency：对每条边应用三角不等式。
4. 给出结论：TSA + admissible → 最优；GSA + consistent → 最优。
5. 如果 GSA 用了 admissible 但不 consistent 的 heuristic，可能返回次优解（explored set 锁住了错误的值）。

## Common Traps 常见错误

- Admissible 的意思是"不高估"，不是"接近真实值" — 低估多少都没关系，只要不超就行。
- GSA 加上 admissible 但不 consistent 的 heuristic → 有可能返回次优解，这是一个高频考点。
- 如果 goal-check 在生成节点时做（而不是弹出时做）→ 可能因为同一个状态有更便宜的路径而错过最优解。
- $h=0$ 永远既是 admissible 又是 consistent 的（此时 A* 退化为 UCS）。

## Connections 关联笔记

- [[A-Star Search]] — 算法本身
- [[Heuristic]] — admissibility 和 consistency 的详细定义
- [[UCS]] — A* 在 $h=0$ 时等价于 UCS

## Source 来源

- [[_Sources/Lec 1 复习]]
