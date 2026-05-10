---
tags:
  - comp7404
  - exam-pattern
aliases: []
source: "[[_Sources/Lec 2 MDP]]"
---

# Value Iteration Calculation

## Trigger Wording 题目长什么样

看到 "Perform 2 iterations of value iteration on this MDP" 这种表述，就是让你手算 value iteration，通常要求 2-3 轮。

看到 "Compute V1, V2 for each state given the MDP parameters"，明确要求逐轮计算每个状态的 V 值。

看到 "γ = 0.9. Find V* after convergence"，不仅要算，还要分析收敛后的结果。

## Required Concepts 需要掌握的概念

- [[Value Iteration]] — $V_{k+1}(s) = \max_a \sum_{s'} T(s,a,s')[R + \gamma V_k(s')]$
- [[Bellman Equation]] — VI 背后的理论基础
- [[MDP]] — states、actions、T（转移概率）、R（reward）、γ（折扣因子）
- [[Discount Factor]] — $\gamma$，控制未来 reward 的权重

## Formula / Pseudocode 公式 / 伪代码

```
Initialize V₀(s) = 0 for all states

For k = 0, 1, 2, ...:
    For each state s:
        For each action a:
            Q(s,a) = Σ_s' T(s,a,s') [R(s,a,s') + γ V_k(s')]
        V_{k+1}(s) = max_a Q(s,a)
```

## Step-by-Step Solving 解题步骤

1. 画出或列出所有 states。
2. 对每个 state，列出所有可能的 actions。
3. 对每个 (s,a) 组合计算 Q(s,a)：
   - 对每个可能的 s'：概率 ×（reward + γ × 当前轮 V(s')）
   - 全部求和
4. $V_{k+1}(s)$ 取各 action 中的最大值。
5. $\pi(s) = \arg\max_a$ 可选，如果要输出 policy 的话。
6. 重复以上步骤进入下一轮迭代。

## Common Traps 常见错误

- $V_0(s) = 0$ 对所有 state 都成立 — 包括那些有 reward 但没 exit action 的状态。
- 必须考虑 stochastic action 的**所有** outcome，概率之和必须为 1。
- $\gamma$ 越接近 1，收敛需要的迭代次数越多。
- 每轮迭代用的是上一轮的 $V_k$（旧值），不是本轮刚算出来的 $V_{k+1}$。

## Connections 关联笔记

- [[Value Iteration]] — 算法细节
- [[Bellman Equation]] — VI 背后的数学原理
- [[Policy Iteration]] — 另一种 MDP 求解方法
- [[Q-Function]] — 每轮迭代内部计算的 Q(s,a)

## Source 来源

- [[_Sources/Lec 2 MDP]]
