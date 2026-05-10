---
tags:
  - comp7404
  - exam-pattern
---

# Exam-Pattern Index

> 常见考试题型及对应解题方法汇总。考前快速定位题目模式，直接跳转到对应笔记。

## Search 搜索

- [[Search Algorithm Properties]] — 比较 BFS/DFS/UCS/A-Star 的完备性、最优性、复杂度
- [[Search Trace BFS DFS UCS Greedy A-Star]] — 手动 trace frontier、explored set、goal-test timing
- [[A-Star Optimality]] — admissibility、consistency、goal-check 时机
- [[CSP Solving Pipeline]] — BT + AC-3 + MRV/Degree/LCV
- [[Minimax Alpha-Beta Pruning]] — 遍历 game tree、计算 values、标记被剪枝的 branches

## MDP

- [[MDP Transition Table Calculation]] — 从 transition/reward table 计算 Q、V 和 optimal action
- [[Value Iteration Calculation]] — 手算 2-3 轮 value iteration
- [[Policy Iteration Steps]] — eval → improve → 循环至收敛

## RL 强化学习

- [[Direct Evaluation from Episodes]] — 从 episode traces 中平均 returns
- [[TD Q-Learning Update]] — 逐步应用 TD 或 Q-learning 更新公式
- [[Approximate Q-Learning Calculation]] — 用 features 和 weights 手算 approximate Q-learning update

## Classifiers 分类器

- [[Perceptron Weight Update Exam Pattern]] — 针对给定样本计算权重更新量
- [[Logistic Regression Concepts]] — sigmoid、log-loss、C 参数的影响
- [[SVM Margin and C]] — margin 公式、C 对 bias/variance 的影响、support vectors
- [[Decision Tree Gini IG Calculation]] — Gini、IG、选择最优 split
- [[KNN Concepts]] — k 的影响、scaling、维度灾难、Minkowski p
- [[sklearn Pipeline Code]] — 编写/补全 sklearn 流水线代码

## Philosophy of AI 人工智能哲学

- [[Philosophy of AI Concept Comparison]] — Weak AI/Strong AI、Turing Test/Chinese Room、functionalism/biological views 等对比题
- [[AI Understanding and Consciousness Essay Questions]] — understanding、consciousness、governance 相关的 essay 题

## Connections 关联笔记

- [[COMP7404 Home]] — 返回 vault 首页
