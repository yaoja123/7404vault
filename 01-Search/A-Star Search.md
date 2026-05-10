---
tags:
  - comp7404
  - search
aliases: ["A* Search", "A*搜索"]
source: "[[_Sources/Lec 1 复习]]"
---

# A-Star Search

> A* Search（A*搜索）结合了 UCS 和 Greedy：$f(n) = g(n) + h(n)$。在给定 heuristic 下，它是 optimally efficient 的。

## Definition 定义

- $g(n)$：从 start 到 $n$ 的 path cost（backward cost，和 UCS 一样）
- $h(n)$：从 $n$ 到 goal 的估计 cost（forward cost，和 Greedy 一样）
- $f(n) = g(n) + h(n)$：经过 $n$ 的 estimated total path cost

Frontier 使用 priority queue，按 $f(n)$ 排序。

> "我不只看已经花了多少，也不只看离目标看起来有多近——我估计如果走这个 node，整个路径的总 cost 是多少。"

## Key Properties 关键性质

- **TSA + admissible $h$** → 最优
- **GSA + consistent $h$** → 最优
- **GSA + admissible 但 inconsistent 的 $h$** → 可能返回次优解（explored set 锁住了错误的值）
- Goal check 应该在 **pop** 时做（不是在生成时），否则可能错过更便宜的路径

## Exam Usage 考试用法

- 在小图上手算 trace A* 的搜索过程
- 验证一个给定 heuristic 是否 admissible 和 consistent
- 解释为什么 A* 需要在 pop 时（而非生成时）检查 goal

## Common Traps 易错点

- 在生成 node 时而不是 pop 时检查 goal → 可能返回次优路径
- 混淆 admissibility（TSA-A* 最优的条件）和 consistency（GSA-A* 最优的条件）
- $h=0$ 时 A* 退化为 UCS —— A* 能正确退化

## Connections 关联概念

- [[UCS]] — A* 在 $h=0$ 时 = UCS
- [[Greedy Best-First Search]] — A* 在 $g=0$ 时 = Greedy
- [[Heuristic]] — admissibility 和 consistency 决定了最优性
- [[Informed Search]] — A* 是 informed search 的黄金标准

## Source 来源

- [[_Sources/Lec 1 复习]]
