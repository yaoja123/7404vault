---
tags:
  - comp7404
  - rl
aliases: ["无模型学习"]
source: "[[_Sources/Lec 3 sum]]"
---

# Model-Free Learning

Model-Free Learning（无模型学习）是直接从经验中学习 value 或 policy，而不需要估计 T 和 R。

> Learn values or policies directly from experience without estimating T and R.

## Definition 定义

```
Model-Based:  学 T̂, R̂ → 再求解 MDP
Model-Free:   跳过 T̂, R̂，直接从经验中估计 V 或 Q
```

## Key Properties 关键性质

- 没有显式的环境模型
- 更直接：专注于重要的东西（value/policy），而不是完整的 dynamics
- 比 model-based 方法更适合大规模 state space

## Model-Free Methods 无模型方法

| 方法 | 学习什么 | Passive/Active |
|--------|---------------|----------------|
| [[Direct Evaluation]] | $V^\pi$ | Passive |
| [[TD Learning]] | $V^\pi$ | Passive |
| [[Q-Learning]] | $Q^*$ | Active |

## Exam Usage 考试用法

- 比较 model-based vs model-free：什么时候该用哪一种
- 解释为什么 model-free 可以比 model-based 更高效

## Common Traps 易错点

- "Model-free" 不是说不需要学习——而是说不需要显式的 T/R 模型
- Model-free 方法仍然需要大量的经验数据

## Connections 关联概念

- [[Model-Based Learning]] — 显式模型的对应方法
- [[Passive RL]] — 对固定 policy 的 model-free 评估
- [[Active Learning]] — 学习 optimal policy 的 model-free 方法
- [[Reinforcement Learning]] — 整体框架

## Source

- [[_Sources/Lec 3 sum]]
