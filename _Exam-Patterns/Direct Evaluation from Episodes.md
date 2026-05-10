---
tags:
  - comp7404
  - exam-pattern
aliases: []
source: "[[_Sources/Lec 3 sum]]"
---

# Direct Evaluation from Episodes

## Trigger Wording 题目长什么样

看到 "Given these episodes, compute V(s) for each state using direct evaluation" 这种表述，就是给你几条 episodes，让你用直接评估法算每个 state 的值。

看到 "γ = 1.0 (no discount). Estimate the value of each state"，明确 discount 为 1，可以直接累加 future rewards。

## Required Concepts 需要掌握的概念

- [[Direct Evaluation]] — $V^\pi(s) = \text{从 s 出发的 observed return 的均值}$
- [[Passive RL]] — policy 固定，只学 values，不改变 policy
- [[Utility]] — return = 未来所有 rewards 之和

## Formula / Pseudocode 公式 / 伪代码

```
For each episode:
    For each state s visited at time t:
        return_t = r_t + r_{t+1} + ... + r_T    (if γ=1)
        record return_t for state s

V(s) = average of all recorded returns for state s
```

## Step-by-Step Solving 解题步骤

1. 列出每条 episode 及其每步的 reward。
2. 对每一次 state 访问，计算 return（从该步到 episode 结束的 rewards 之和）。
3. 把每次计算出的 return 记录到对应 state 下。
4. 对每个 state 的所有 recorded returns 求平均。
5. 从未被访问过的 states → 没有估计值（默认可以视为 0）。

## Common Traps 常见错误

- Return 是从**当前这次访问**到 episode 结束，不是从 episode 开始到结束。
- 每次访问 state 都是独立的数据点 — 一条 episode 可能多次经过同一个 state B，每次都要单独算。
- 在所有 episodes 中都没出现过的 state 没有估计值。
- 这种方法**收敛很慢**：信息不会向后传播（V(B) 即使知道 B→C 也忽略了 V(C) 的信息）。

## Connections 关联笔记

- [[Direct Evaluation]] — 方法细节
- [[TD Learning]] — 更快的替代方案，利用了 state 之间的关联
- [[Passive RL]] — direct evaluation 的使用场景

## Source 来源

- [[_Sources/Lec 3 sum]]
