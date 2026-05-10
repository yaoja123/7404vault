---
tags:
  - comp7404
  - mdp
aliases: ["Q*(s,a)", "Q-state", "Q 函数"]
source: "[[_Sources/Lec 2 MDP]]"
---

# Q-Function Q 函数

> $Q^*(s,a)$：在 state $s$ 执行 action $a$ 后始终 optimal 地行动，所能获得的 expected sum of discounted rewards。

## Definition 定义

$Q^*(s,a) =$ "我在 state $s$，已经决定要做 action $a$（但环境还没有回应），之后我会 optimal 地行动。"

**Q-state** 是这个中间时刻：action 已选但 outcome 尚未实现。

## Key Properties 关键性质

- $V^*(s) = \max_a Q^*(s,a)$
- $\pi^*(s) = \arg\max_a Q^*(s,a)$
- Q-values 直接告诉你哪个 action 最好（不需要知道 $T$ 或 $R$）
- 这就是为什么 [[Q-Learning]] 是 model-free 的：它直接学习 Q

## Exam Usage 考试用法

- 给定 $T$、$R$ 和 $V(s')$，计算 $Q(s,a)$
- 解释为什么 Q-values 能实现 model-free RL

## Common Traps 易错点

- Q-state 不是普通的 state —— 它是 stochastic outcome 之前的 (state, action)
- 知道 $V(s)$ 不能告诉你哪个 action 最好；知道 $Q(s,a)$ 可以

## Connections 关联概念

- [[Value Function]] —— $V^*$ 是 Q-values 的最大值
- [[Bellman Equation]] —— Q 版本：$Q(s,a) = \sum_{s'} T(s,a,s')[R + \gamma \max_{a'} Q(s',a')]$
- [[Policy]] —— $\pi^*(s) = \arg\max_a Q^*(s,a)$
- [[Q-Learning]] —— 基于采样的 Q-value iteration

## Source 来源

- [[_Sources/Lec 2 MDP]]
