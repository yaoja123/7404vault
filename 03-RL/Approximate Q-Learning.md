---
tags:
  - comp7404
  - rl
aliases: ["近似Q学习"]
source: "[[_Sources/Lec 3 sum]]"
---

# Approximate Q-Learning

Approximate Q-Learning（近似 Q 学习）通过使用 features 和 weights 来代替 Q-table，将 Q-learning 扩展到大型 state space。

> Scale Q-learning to large state spaces by using features and weights instead of a Q-table.

## Definition 定义

不再为每个 $(s,a)$ pair 存储一个 Q-value，而是学习一个将 features 映射到 Q-values 的函数：

$$Q(s,a) = w_1 f_1(s,a) + w_2 f_2(s,a) + \dots + w_n f_n(s,a) = w^T f(s,a)$$

## 为什么需要近似 Q-Learning？

- Exact Q-learning：为每个 $(s,a)$ 维护一个条目——对于大型/连续 state space 不可能
- Approximate Q-learning：学习 **weights（权重）** 在相似的 state 之间共享 → 实现泛化

|      | Exact Q-Learning    | Approximate Q-Learning |        |     |     |                 |
| ---- | ------------------- | ---------------------- | ------ | --- | --- | --------------- |
| 存储什么 | 每个 (s,a) 一个 Q-value | 一组 weights $w$         |        |     |     |                 |
| 内存   | $                   | S                      | \times | A   | $   | $n$（feature 数量） |
| 泛化能力 | 无                   | 相似 state → 相似 Q        |        |     |     |                 |
| 风险   | 表格太大                | Feature 设计可能误导         |        |     |     |                 |

## Key Properties 关键性质

- 从见过的 state 泛化到相似的未见过的 state
- 质量严重依赖于 feature 设计
- Linear function approximation 是最简单的形式

## Weight Update 权重更新

Approximate Q-learning 不直接改 table，而是改 weights：

$$\text{difference}=r+\gamma\max_{a'}Q(s',a')-Q(s,a)$$

$$w_i \leftarrow w_i+\alpha \cdot \text{difference}\cdot f_i(s,a)$$

直觉：如果 sample target 比当前 $Q(s,a)$ 高，就增加当前 active features 对应的 weights；反之降低。

## Exam Usage 考试用法

- 解释为什么需要 approximate Q-learning
- 给定 features，写出 Q(s,a) 的线性组合
- 给定一个 transition sample，手算 difference 和每个 weight 的更新

## Common Traps 易错点

- 不好的 features → 不好的泛化 → 不好的 policy
- Features 必须捕捉对决策至关重要的信息
- weight update 乘的是当前 $(s,a)$ 的 feature，不是 next state 的 feature

## Connections 关联概念

- [[Q-Learning]] — 精确版本，限于小型 state space
- [[Feature-Based Representation]] — 如何描述 state
- [[Linear Q Function]] — 具体形式 $Q(s,a) = w^T f(s,a)$
- [[Approximate Q-Learning Calculation]] — 手算题型

## Source

- [[_Sources/Lec 3 sum]]
