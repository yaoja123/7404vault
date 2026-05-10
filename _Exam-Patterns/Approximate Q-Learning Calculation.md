---
tags:
  - comp7404
  - exam-pattern
aliases: []
source: "[[_Sources/Lec 3 sum]]"
---

# Approximate Q-Learning Calculation

## Trigger Wording 题目长什么样

看到 "Given features and weights, compute Q(s,a)" 或 "update the weights after this Q-learning sample"，就是 approximate Q-learning calculation。

## Required Concepts 需要掌握的概念

- [[Approximate Q-Learning]] — 用 weights + features 近似 Q-table
- [[Linear Q Function]] — $Q(s,a)=w^T f(s,a)$
- [[Q-Learning]] — target 使用 $r+\gamma\max_{a'}Q(s',a')$
- [[Feature-Based Representation]] — features 决定模型能泛化什么

## Formula / Pseudocode 公式 / 伪代码

$$Q(s,a)=\sum_i w_i f_i(s,a)$$

$$\text{difference}=r+\gamma\max_{a'}Q(s',a')-Q(s,a)$$

$$w_i \leftarrow w_i+\alpha \cdot \text{difference}\cdot f_i(s,a)$$

## Step-by-Step Solving 解题步骤

1. Compute current $Q(s,a)$：用当前 weights 和 current features 做 dot product。
2. Compute next-state values：对 $s'$ 的每个 candidate action 计算 $Q(s',a')$。
3. Take max：找出 $\max_{a'}Q(s',a')$。
4. Compute difference：$r+\gamma\max Q(s',a')-Q(s,a)$。
5. Update each weight：只用 current sample 的 feature $f_i(s,a)$ 更新对应 $w_i$。
6. Recompute if asked：如果题目连续给 samples，每个 sample 都使用上一步更新后的 weights。

## Common Traps 常见错误

- 更新 $w_i$ 时乘的是 current feature $f_i(s,a)$，不是 next-state feature。
- $\max_{a'}Q(s',a')$ 要比较 next state 的所有 legal actions。
- 如果某个 feature 为 0，对应 weight 本步不变。
- Approximate Q-learning 更新 weights，不直接写 Q-table。

## Connections 关联笔记

- [[Approximate Q-Learning]] — 方法概览
- [[Linear Q Function]] — dot product 形式
- [[Q-Learning]] — sample-based target
- [[Feature-Based Representation]] — features 的意义

## Source 来源

- [[_Sources/Lec 3 sum]]
