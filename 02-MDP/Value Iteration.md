---
tags:
  - comp7404
  - mdp
aliases: ["VI", "Value Iteration", "值迭代"]
source: "[[_Sources/Lec 2 MDP]]"
---

# Value Iteration 值迭代

> 反复应用 Bellman update，直到 state values 收敛到 $V^*$。

## Definition 定义

$$V_{k+1}(s) = \max_a \sum_{s'} T(s,a,s') \left[ R(s,a,s') + \gamma V_k(s') \right]$$

- $V_0(s) = 0$ 对所有 $s$ —— 没有剩余步骤 = 没有 reward 机会
- $V_1(s)$：只剩 1 步时的 optimal value
- 当 $k \to \infty$ 时，$V_k \to V^*$

## Hand Calculation Method 手算方法

```
For each state:
  1. 对每个 action a，计算 Q(s,a) = Σ T(s,a,s') [R + γ V_k(s')]
  2. V_{k+1}(s) = max_a Q(s,a)
  3. π(s) = argmax_a Q(s,a)
```

## Time-Limited View 有限步视角

[[Time-Limited Values]] 把 value iteration 看成 depth-limited planning：

- $V_0(s)=0$：没有剩余步数
- $V_1(s)$：只看一步 reward
- $V_2(s)$：reward 可以从更远的 state 传播回来
- $V_k(s)$ 随着 $k$ 增大逐渐接近 $V^*(s)$

## Key Properties 关键性质

- 复杂度：每次 iteration $O(S^2 A)$
- $\gamma$ 越接近 1 → 需要更多 iterations 才能收敛
- 各个 state 并非均匀更新：有些收敛得比其他的快

## Exam Usage 考试用法

- **考试重点**：在一个小型 MDP grid 上手算 2-3 轮 iteration
- 展示 V values 如何演化以及 policy 如何浮现
- 解释为什么 $\gamma$ 影响收敛速度

## Common Traps 易错点

- 必须对**每一个** action 计算 Q，然后取 max —— 不要跳过任何 action
- $V_0(s) = 0$ 是所有地方的标准初始化方式
- Value iteration 只给出 $V^*$；你仍然需要用 policy extraction 来得到 $\pi^*$

## Connections 关联概念

- [[Bellman Equation]] —— VI 是对 Bellman equation 的迭代计算
- [[Policy Iteration]] —— 另一种方法：先 evaluate 再 improve（与 VI 的合并方式不同）
- [[Q-Learning]] —— 基于采样的 VI（T 和 R 未知时）
- [[Value Function]] —— VI 计算的是 $V^*$
- [[Time-Limited Values]] —— VI 的有限步解释
- [[MDP Transition Table Calculation]] —— 表格型 VI 手算
- [[TD Learning]] —— 针对固定 policy 的 model-free 版本

## Source 来源

- [[_Sources/Lec 2 MDP]]
