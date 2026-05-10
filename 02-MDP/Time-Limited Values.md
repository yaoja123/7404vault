---
tags:
  - comp7404
  - mdp
aliases: ["Finite-Horizon Values", "Depth-Limited Values", "有限步价值"]
source: "[[_Sources/Lec 2 MDP]]"
---

# Time-Limited Values

> Time-Limited Values（有限步价值）是在只剩 $k$ steps 时，从 state $s$ 出发最多能得到的 expected discounted reward。

## Definition 定义

$V_k(s)$ 表示从 state $s$ 出发、还剩 $k$ 个 time steps 时的 optimal value。

$$V_0(s)=0$$

$$V_{k+1}(s)=\max_a \sum_{s'}T(s,a,s')\left[R(s,a,s')+\gamma V_k(s')\right]$$

## Key Properties 关键性质

- **Finite horizon（有限视野）**：$k$ 越大，agent 看得越远。
- **Base case（起点）**：$V_0(s)=0$，因为没有剩余 action 就没有未来 reward。
- **Bridge to VI（连接 Value Iteration）**：[[Value Iteration]] 就是在不断计算更深的 $V_k$，直到接近 $V^*$。

## Exam Usage 考试用法

- 给定 grid world 或 transition table，手算 $V_0, V_1, V_2, \dots$。
- 解释为什么 early iterations 只看到近处 reward，later iterations 才传播远处 reward。
- 比较 $\gamma$ 对 convergence speed 的影响。

## Common Traps 易错点

- $V_0$ 不是 immediate reward；$V_0(s)=0$ 表示没有剩余步数。
- $V_{k+1}$ 必须由上一轮 $V_k$ 计算，不能在同一轮混用新值。
- 如果 $\gamma=1$ 且存在循环 reward，要小心 infinite-horizon utility 是否会发散。

## Connections 关联概念

- [[Value Iteration]] — 反复计算 time-limited values
- [[Bellman Equation]] — 递归公式来源
- [[Discount Factor]] — 控制未来 reward 权重
- [[Value Function]] — $V_k$ 收敛后对应 $V^*$

## Source 来源

- [[_Sources/Lec 2 MDP]]
