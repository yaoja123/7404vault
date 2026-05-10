---
tags:
  - comp7404
  - mdp
  - moc
---

# MDP MOC

> Lecture 2 — Markov Decision Process（马尔可夫决策过程）：在不确定环境中做 sequential decision。

## 核心概念 Core Concepts

- [[MDP]]：states、actions、transition probability、reward
- [[Transition Probability]]：$T(s,a,s') = P(s' \mid s,a)$，Markovian 假设
- [[MDP vs Search]]：MDP 找 policy，search 找 path；MDP 有随机性，search 是确定性的
- [[Policy]]：$\pi(s)$ 告诉你每个 state 该做什么 action
- [[Utility]]：一串 action 的 expected sum of rewards
- [[Discount Factor]]：$\gamma$，现在的 reward 比未来的更值钱
- [[Stationary Preference]]：加相同前缀不改变两个 sequence 的偏好顺序

## Value 与 Q 值 Value & Q

- [[Value Function]]：$V^*(s)$，从 s 出发最优地走，能拿多少 expected reward
- [[Time-Limited Values]]：$V_k(s)$，只剩 k 步时的 finite-horizon value
- [[Q-Function]]：$Q^*(s,a)$，在 s 先做 a，之后最优地走，能拿多少
- [[Bellman Equation]]：定义 $V^*$ 和 $Q^*$ 的递归关系

## 求解 MDP Solving MDPs

- [[MDP Summary]]：quick-reference，总结 VI、policy evaluation、policy extraction 和 policy iteration 的使用场景
- [[Value Iteration]]：反复套 Bellman update，$O(S^2A)$ 每次迭代
- [[Policy Evaluation]]：给定 fixed policy $\pi$，算 $V^\pi$，不做 max
- [[Policy Extraction]]：$\pi(s) = \arg\max_a Q(s,a)$，从 value 提出 policy
- [[Policy Improvement]]：用 one-step lookahead 改进 policy
- [[Policy Iteration]]：evaluation 和 improvement 交替进行

## Exam Patterns 考试题型

- [[MDP Transition Table Calculation]]：从 transition table 计算 $Q$、$V$、optimal action
- [[Value Iteration Calculation]]：手算 value iteration
- [[Policy Iteration Steps]]：policy evaluation + improvement

## 跨主题 Cross-Topic

- [[Reinforcement Learning]]：MDP 里 T 和 R 未知时的学习方法
- [[Bellman Equation]]：连接 [[TD Learning]] 的桥梁
- [[Expectimax]]：MDP 的树形计算视角
