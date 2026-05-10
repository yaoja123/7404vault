---
tags:
  - comp7404
  - past-paper
  - question-map
---

# 2025 May Question Map

> 2025 May COMP7404 试卷题目到 vault 知识网络的映射。

| Q# | Topic | Answer | Key Notes | Exam Pattern | Coverage | Gap? |
|----|-------|--------|-----------|--------------|----------|------|
| Q1.1 | DFS space vs BFS | T | [[DFS]]、[[BFS]] | [[Search Algorithm Properties]] | Covered | — |
| Q1.2 | Local search no frontier | F | [[Local Search]] | — | Covered | — |
| Q1.3 | CSP partial assignments | F | [[CSP]]、[[Backtracking Search]] | [[CSP Solving Pipeline]] | Covered | — |
| Q1.4 | LCV definition | F | [[MRV Degree Heuristic LCV]] | [[CSP Solving Pipeline]] | Covered | — |
| Q1.5 | Minimax opponent optimal | T | [[Minimax]] | [[Minimax Alpha-Beta Pruning]] | Covered | — |
| Q1.6 | Alpha-beta root value | F | [[Alpha-Beta Pruning]] | [[Minimax Alpha-Beta Pruning]] | Covered | — |
| Q1.7 | T(s,a,s') ≠ reward | F | [[Transition Probability]]、[[MDP]] | — | Covered | — |
| Q1.8 | Optimal policy deterministic | T | [[Policy]]、[[MDP]] | — | Covered | — |
| Q1.9 | Policy Iteration alternates | T | [[Policy Iteration]] | [[Policy Iteration Steps]] | Covered | — |
| Q1.10 | MDP = offline, not online | F | [[MDP]]、[[Reinforcement Learning]] | — | Covered | — |
| Q1.11 | TD updates every step | F | [[TD Learning]] | [[TD Q-Learning Update]] | Covered | — |
| Q1.12 | Approx QL trades precision | T | [[Approximate Q-Learning]] | — | Covered | — |
| Q1.13 | Perceptron ≠ linear act. | F | [[Perceptron]]、[[Perceptron vs Adaline]] | — | Covered | P1 |
| Q1.14 | L2 prevents overfit not underfit | F | [[Regularization]]、[[Overfitting vs Underfitting]] | — | Covered | — |
| Q1.15 | Batch GD = all data | T | [[Batch Gradient Descent]] | — | Covered | — |
| Q1.16 | RF lower variance than DT | T | [[Random Forest]]、[[Bias-Variance Tradeoff]] | — | Covered | — |
| Q1.17 | KNN no training phase | F | [[KNN]] | [[KNN Concepts]] | Covered | — |
| Q1.18 | Chinese Room = no understanding | F | [[Chinese Room]]、[[Syntax vs Semantics]] | [[Philosophy of AI Concept Comparison]] | Covered | — |
| Q1.19 | RLHF definition | T | [[Reinforcement Learning]]、[[LLM Understanding]] | — | Partially | P2 |
| Q1.20 | AGI = general not narrow | F | [[Weak AI]]、[[Strong AI]] | — | Covered | — |
| Q2.1 | State space definition | b | [[Search Problem]] | — | Covered | — |
| Q2.2 | TSA vs GSA explored set | b | [[Tree Search Algorithm]]、[[Graph Search Algorithm]] | [[Search Algorithm Properties]] | Covered | — |
| Q2.3 | Admissible heuristic 0≤h≤h* | c | [[Heuristic]] | [[A-Star Optimality]] | Covered | — |
| Q2.4 | Arc consistency definition | b | [[Arc Consistency AC-3]] | [[CSP Solving Pipeline]] | Covered | — |
| Q2.5 | MRV = fewest values | c | [[MRV Degree Heuristic LCV]] | [[CSP Solving Pipeline]] | Covered | — |
| Q2.6 | Markov property | a | [[MDP]]、[[Transition Probability]] | — | Covered | — |
| Q2.7 | VI computes V*(s) | d | [[Value Iteration]] | [[Value Iteration Calculation]] | Covered | — |
| Q2.8 | Q-learning off-policy | a | [[Q-Learning]] | [[TD Q-Learning Update]] | Covered | — |
| Q2.9 | Linear Q = weighted features | a | [[Approximate Q-Learning]]、[[Linear Q Function]] | — | Covered | — |
| Q2.10 | Feature scaling for GD | d | [[Feature Scaling]]、[[Standardization]] | — | Covered | — |
| Q2.11 | SGD = per sample | a | [[Batch Gradient Descent]] | — | Covered | — |
| Q2.12 | KNN slow prediction | c | [[KNN]] | [[KNN Concepts]] | Covered | — |
| Q2.13 | SVM max margin | c | [[SVM]]、[[Margin]] | [[SVM Margin and C]] | Covered | — |
| Q2.14 | Kernel for nonlinear | c | [[Kernel SVM]] | [[SVM Margin and C]] | Covered | — |
| Q2.15 | AI transparency challenge | b | [[AI Regulation]] | [[Philosophy of AI Concept Comparison]] | Covered | — |
| Q3 | BFS graph search code | 见solution | [[BFS]]、[[Graph Search Algorithm]] | [[Search Trace BFS DFS UCS Greedy A-Star]] | Covered | — |
| Q4 | Q-learning code (no bug) | 见solution | [[Q-Learning]] | [[TD Q-Learning Update]] | Covered | — |
| Q5 | Policy eval calculation | V=5.66 | [[Policy Evaluation]]、[[Bellman Equation]] | [[Policy Iteration Steps]] | Covered | — |
| Q6 | KNN hand calculation | Class A | [[KNN]]、[[Minkowski Distance]] | [[KNN Concepts]] | Covered | — |

## 统计 Summary

| 分类 | 数量 |
|------|------|
| Covered（完全覆盖） | 39 |
| Partially covered（部分覆盖） | 1（Q1.19 RLHF） |
| Missing（无对应笔记） | 0 |
| Out-of-scope（超出课程） | 0 |
| **Total questions** | **40**（20 T/F + 15 MCQ + 5 大题 / 子题） |

## Gaps

| Question | Topic                 | Priority | Action                                                            |
| -------- | --------------------- | -------- | ----------------------------------------------------------------- |
| Q1.19    | RLHF                  | P2       | 非 core syllabus，可 add exam-pattern note 或 mark as past-paper-only |
| Q1.13    | Perceptron activation | P1       | Strengthen [[Perceptron]] 显式标注 "not linear, uses step function"   |
| Q4       | Q-learning code       | P2       | 此题 Q-learning 代码看似正确，与 Dec 2025 版本不同——需确认出题意图                     |

## 关联 Connections

- [[2025 May Paper Solution]] — 完整解答
- [[2025 May Coverage Gaps]] — 覆盖缺口详情
- [[Past Paper Index]] — 历年真题索引
