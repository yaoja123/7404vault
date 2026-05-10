---
tags:
  - comp7404
  - search
aliases: ["h(n)", "启发式"]
source: "[[_Sources/Lec 1 复习]]"
---

# Heuristic

> Heuristic（启发式）$h(n)$：从 node $n$ 到最近 goal 的最小 cost 的估计值。

## Definition 定义

- $h(n)$：对剩余 cost 的 heuristic 估计
- $h^*(n)$：真实的 optimal remaining cost（搜索过程中未知）
- $h(n)$ 可能 $<$, $=$, 或 $>$ 真实 cost $h^*(n)$

## Key Properties 关键性质

- **Guidance（引导搜索）**：heuristic 用 domain knowledge 让 search 更优先探索看起来接近 goal 的 nodes。
- **Quality affects efficiency（质量影响效率）**：越接近 $h^*(n)$ 且仍满足 admissible/consistent，A* 通常扩展越少 nodes。
- **Correctness condition depends on algorithm（正确性依赖算法）**：Greedy 只靠 $h(n)$ 不保证 optimal；A* 需要满足相应 heuristic 条件。

## Admissibility 可采纳性

$h$ 是 **admissible** 的当且仅当：对所有 $n$ 都有 $0 \le h(n) \le h^*(n)$

- 它永远不会高估真实的剩余 cost
- **TSA-A\* 配合 admissible $h$ = 最优**

## Consistency 一致性

$h$ 是 **consistent** 的当且仅当：$h(a) \le \text{cost}(a, c) + h(c)$

- 从 $a$ 出发的估计不可能大于"先去 $c$，再从 $c$ 估计"
- **GSA-A\* 配合 consistent $h$ = 最优**
- Consistency 蕴含 admissibility

## Exam Usage 考试用法

- 给定一张图，判断一个 heuristic 是否 admissible / consistent
- 解释为什么 GSA-A* 配合 inconsistent heuristic 可能不是最优

## Common Traps 易错点

- Admissible = 永不高估。仅此而已。不要和"接近真实 cost"混淆
- Consistency 比 admissibility 更严格
- 在 TSA 中，admissible 就够用了。在 GSA 中，需要 consistency（或者 reopen nodes）

## Connections 关联概念

- [[A-Star Search]] — A* 的最优性取决于 heuristic 的性质
- [[Informed Search]] — heuristic 定义了 informed search
- [[Greedy Best-First Search]] — 只用 $h(n)$，不用 $g(n)$

## Source 来源

- [[_Sources/Lec 1 复习]]
