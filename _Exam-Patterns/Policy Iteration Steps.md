---
tags:
  - comp7404
  - exam-pattern
aliases: []
source: "[[_Sources/Lec 2 MDP]]"
---

# Policy Iteration Steps

## Trigger Wording 题目长什么样

看到 "Perform one iteration of policy iteration on this MDP" 这种表述，就是让你手算一轮 policy iteration。

看到 "Evaluate policy π, then improve it"，分两步走：先 evaluation，再 improvement。

看到 "Show that policy iteration converges faster than value iteration"，考察你对两种方法收敛速度的对比理解。

## Required Concepts 需要掌握的概念

- [[Policy Evaluation]] — $V_{k+1}^\pi(s) = \sum_{s'} T(s,\pi(s),s')[R + \gamma V_k^\pi(s')]$，注意这里没有 max，直接用 $\pi(s)$ 选 action
- [[Policy Improvement]] — $\pi_{new}(s) = \arg\max_a \sum_{s'} T(s,a,s')[R + \gamma V^{\pi}(s')]$，一步 lookahead 后更新 policy
- [[Policy Iteration]] — 交替执行 evaluation 和 improvement，直到 policy 不再变化

## Formula / Pseudocode 公式 / 伪代码

```
Repeat:
    # Step 1: Policy Evaluation
    Compute V^π for current policy π
    (iterate until convergence or fixed # of steps)

    # Step 2: Policy Improvement
    For each state s:
        π_new(s) = argmax_a Σ_s' T(s,a,s')[R + γ V^π(s')]

    If π_new == π: return π (optimal)
    Else: π = π_new and repeat
```

## Step-by-Step Solving 解题步骤

1. 从一个初始 policy $\pi_0$ 开始（例如：所有状态都选 "向右"）。
2. Policy Evaluation：计算 $V^\pi$（没有 max，直接用 $\pi(s)$ 指定的 action）。
3. Policy Improvement：对每个 state，用 $V^\pi$ 做一步 lookahead。
4. 更新 policy 为 $\pi_{new}$。
5. 如果 policy 变了就回到第 2 步；如果没变，就结束了，当前 policy 最优。

## Common Traps 常见错误

- Policy evaluation 阶段**没有 max** — 只用 $\pi(s)$ 指定的那个 action。
- Policy improvement 需要 T 和 R 信息，也就是说需要知道模型（model-based）。
- Policy 往往比 values 先收敛 — 没必要在已稳定的 policy 上浪费 iterations 做高精度 evaluation。
- Evaluation 内部用的是上一轮的 $V_k$（旧值），不是本轮回传的新值。

## Connections 关联笔记

- [[Policy Iteration]] — 完整算法
- [[Policy Evaluation]] — 第 1 步详解
- [[Policy Improvement]] — 第 2 步详解
- [[Value Iteration]] — 另一种方法：把 evaluation 和 improvement 合并为一步

## Source 来源

- [[_Sources/Lec 2 MDP]]
