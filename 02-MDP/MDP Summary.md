---
tags:
  - comp7404
  - mdp
aliases: ["MDP 总结"]
source: "[[_Sources/Lec 2 MDP]]"
---

# MDP Summary MDP 总结

> MDP 算法的 quick-reference 表格。

## What do you want to do? 你想做什么？

| Goal 目标 | Algorithm 算法 |
|------|-----------|
| 找到 optimal values $V^*$ | [[Value Iteration]] 或 [[Policy Iteration]] |
| 计算固定 policy 的 value $V^\pi$ | [[Policy Evaluation]] |
| 从 values 得到 policy | [[Policy Extraction]] |
| 改进当前 policy | [[Policy Improvement]] |
| 交替 evaluation + improvement | [[Policy Iteration]] |

## Key Formulas 关键公式

**Value Iteration**: $V_{k+1}(s) = \max_a \sum_{s'} T(s,a,s')[R + \gamma V_k(s')]$

**Policy Evaluation**: $V_{k+1}^\pi(s) = \sum_{s'} T(s,\pi(s),s')[R + \gamma V_k^\pi(s')]$

**Policy Extraction/Improvement**: $\pi(s) = \arg\max_a \sum_{s'} T(s,a,s')[R + \gamma V(s')]$

## Exam Usage 考试用法

- 考试重点 —— 很可能会出现手算题
- 牢记以上三个公式
- 知道针对不同目标应该使用哪个算法

## Common Traps 易错点

- Value Iteration：要对 actions 取 max
- Policy Evaluation：没有 max，直接使用 $\pi(s)$
- Policy Extraction：用 argmax 做 one-step lookahead

## Connections 关联概念

- [[MDP]] —— 这些算法要解决的问题本身
- [[Bellman Equation]] —— 所有算法背后的理论基础
- [[Reinforcement Learning]] —— 这些算法的 model-free 版本

## Source 来源

- [[_Sources/Lec 2 MDP]]
