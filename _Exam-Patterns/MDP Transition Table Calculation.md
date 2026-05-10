---
tags:
  - comp7404
  - exam-pattern
aliases: []
source: "[[_Sources/Lec 2 MDP]]"
---

# MDP Transition Table Calculation

## Trigger Wording 题目长什么样

看到一个表格列出 $s, a, s', T(s,a,s'), R(s,a,s')$，再问 $V_{k+1}(s)$、$Q^*(s,a)$ 或 optimal action，就是 MDP transition table calculation。

## Required Concepts 需要掌握的概念

- [[Transition Probability]] — 每个 $(s,a)$ 对所有 possible $s'$ 做 probability weighting
- [[Value Iteration]] — $V_{k+1}(s)=\max_a Q_{k+1}(s,a)$
- [[Q-Function]] — $Q(s,a)$ 是先做 action $a$ 后的 expected value
- [[Bellman Equation]] — transition table calculation 的递归依据
- [[Policy Extraction]] — 选 $Q$ 最大的 action 作为 policy

## Formula / Pseudocode 公式 / 伪代码

$$Q_{k+1}(s,a)=\sum_{s'}T(s,a,s')\left[R(s,a,s')+\gamma V_k(s')\right]$$

$$V_{k+1}(s)=\max_a Q_{k+1}(s,a)$$

$$\pi(s)=\arg\max_a Q(s,a)$$

## Step-by-Step Solving 解题步骤

1. Group rows by $(s,a)$（先按 state-action 分组）。
2. For each possible $s'$，计算 $T(s,a,s') [R(s,a,s')+\gamma V_k(s')]$。
3. Sum over $s'$，得到该 action 的 $Q_{k+1}(s,a)$。
4. Repeat for every action from the same state。
5. Take max over actions，得到 $V_{k+1}(s)$。
6. 如果题目给的是 $V^*$，同样用表格算 $Q^*(s,a)$，再用 argmax 选 optimal action。

## Common Traps 常见错误

- 同一个 $(s,a)$ 可能有多个 $s'$ rows，必须全部加权求和。
- Probability weighting 乘的是整项 $R+\gamma V$，不是只乘 $V$。
- 计算 $V_{k+1}$ 时使用上一轮 $V_k$，不要把本轮刚算出的值混进去。
- 选 optimal action 时比较的是 $Q(s,a)$，不是单个 transition reward。
- 每个 $(s,a)$ 的 transition probabilities 应该 sum to 1；不满足时先检查是否漏行。

## Connections 关联笔记

- [[Transition Probability]] — 表格里的概率列
- [[Value Iteration]] — 计算 $V_{k+1}$
- [[Q-Function]] — 计算 action value
- [[Bellman Equation]] — 公式来源
- [[Policy Extraction]] — 从 Q-values 选 action

## Source 来源

- [[_Sources/Lec 2 MDP]]
