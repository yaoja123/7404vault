---
tags:
  - comp7404
  - search
  - moc
---

# Search MOC

> Lecture 1 — Search（搜索）：在 state space 中找到从初始状态到目标状态的 solution。

## 搜索基础 Foundations

- [[Search Problem]]：state、action、transition、goal test、path cost 五大要素
- [[State Space Graph vs Search Tree]]：问题本身 vs 搜索过程的树
- [[Tree Search Algorithm]]：TSA（Tree Search），不记录 explored states
- [[Graph Search Algorithm]]：GSA（Graph Search），用 explored set 避免重复

## 盲搜 Uninformed Search

- [[Uninformed Search]]：没有 heuristic，只知道问题的基本定义
- [[BFS]]：FIFO queue，从浅到深展开，时间空间都是 $O(b^d)$
- [[DFS]]：LIFO stack，一路走到黑，空间只要 $O(bm)$
- [[UCS]]：priority queue 按 $g(n)$ 排序，non-negative cost 下 optimal

## 启发式搜索 Informed Search

- [[Informed Search]]：用 heuristic $h(n)$ 引导搜索方向
- [[Heuristic]]：admissibility（不高估）、consistency（三角不等式）
- [[Greedy Best-First Search]]：只看 $h(n)$，快但不 optimal
- [[A-Star Search]]：$f(n) = g(n) + h(n)$，heuristic 满足 admissible 就 optimal

## 局部搜索与约束满足 Local Search & CSP

- [[Local Search]]：不维护 frontier，只改 current state，内存极低
- [[CSP]]：variables、domains、constraints，用 factored representation
- [[Backtracking Search]]：DFS + 赋值后立刻检查冲突
- [[Forward Checking]]：赋值后剪掉邻居 domain 中冲突的值
- [[Arc Consistency AC-3]]：用 queue 反复 enforce arc consistency
- [[MRV Degree Heuristic LCV]]：CSP 的变量排序和取值排序启发式

## 博弈搜索 Adversarial Search

- [[Adversarial Search]]：multi-agent，对手会回应你的动作
- [[Minimax]]：MAX node 取最大，MIN node 取最小
- [[Alpha-Beta Pruning]]：$\alpha$-$\beta$ 剪枝，不影响 root value
- [[Expectimax]]：CHANCE node 取期望值，用于随机环境
- [[Horizon Effect]]：搜索深度不够时，AI 把坏事推到 horizon 之外
- [[Evaluation Function]]：给 non-terminal state 打分
- [[Depth Limit Search]]：搜到固定深度就 cut off，用 eval 代替 true utility

## 跨主题 Cross-Topic

- [[MDP vs Search]]：search 找 path，MDP 找 policy
- [[Reinforcement Learning]]：模型未知时的 search/MDP
