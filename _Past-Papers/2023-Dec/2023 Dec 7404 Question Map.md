---
tags:
  - comp7404
  - past-paper
  - question-map
---

# 2023 Dec 7404 Question Map

> 2023 Dec COMP7404 试卷题目到 vault 知识网络的映射。

| Q# | Topic | Answer | Key Notes | Exam Pattern | Coverage | Gap? |
|----|-------|--------|-----------|--------------|----------|------|
| Q1.1 | A* optimally efficient | T | [[A-Star Search]] | [[A-Star Optimality]] | Covered | — |
| Q1.2 | Heuristic must be admissible+consistent | F | [[Heuristic]] | [[A-Star Optimality]] | Covered | — |
| Q1.3 | A* time complexity polynomial | F | [[A-Star Search]] | [[Search Algorithm Properties]] | Covered | — |
| Q1.4 | BFS more memory than DFS | T | [[BFS]]、[[DFS]] | [[Search Algorithm Properties]] | Covered | — |
| Q1.5 | A* special case of Greedy | F | [[A-Star Search]]、[[Greedy Best-First Search]] | — | Covered | — |
| Q1.6 | DFS infinite loop in acyclic graph | F | [[DFS]] | — | Covered | — |
| Q1.7 | DFS maintains queue | F | [[DFS]] | — | Covered | — |
| Q1.8 | Degree heuristic definition | T | [[MRV Degree Heuristic LCV]] | [[CSP Solving Pipeline]] | Covered | — |
| Q1.9 | MRV = most legal values | F | [[MRV Degree Heuristic LCV]] | [[CSP Solving Pipeline]] | Covered | — |
| Q1.10 | Alpha-beta changes minimax | F | [[Alpha-Beta Pruning]] | [[Minimax Alpha-Beta Pruning]] | Covered | — |
| Q1.11 | Adversarial search = game tree | T | [[Adversarial Search]] | — | Covered | — |
| Q1.12 | Expectimax for chance | T | [[Expectimax]] | — | Covered | — |
| Q1.13 | MDP trans. depend on history | F | [[MDP]]、[[Transition Probability]] | — | Covered | — |
| Q1.14 | Bellman eq computes V* | T | [[Bellman Equation]] | [[Value Iteration Calculation]] | Covered | — |
| Q1.15 | VI requires multiple passes | T | [[Value Iteration]] | [[Value Iteration Calculation]] | Covered | — |
| Q1.16 | Q-value definition | T | [[Q-Function]] | — | Covered | — |
| Q1.17 | RL is supervised learning | F | [[Reinforcement Learning]] | — | Covered | — |
| Q1.18 | Off-policy = different policy | T | [[Q-Learning]] | [[TD Q-Learning Update]] | Covered | — |
| Q1.19 | Train perf = good indicator | F | [[Overfitting vs Underfitting]] | — | Covered | — |
| Q1.20 | Confusion matrix → F1 | T | — | — | Partially | P2 |
| Q2 | Search graph trace | Concrete traces added | [[BFS]]、[[DFS]]、[[UCS]]、[[A-Star Search]] | [[Search Trace BFS DFS UCS Greedy A-Star]] | Covered | — |
| Q3 | DFS code identification | DFS recursive | [[DFS]]、[[Graph Search Algorithm]] | — | Covered | — |
| Q4 | Q-learning calculation | α=0.5 assumed; see solution | [[Q-Learning]] | [[TD Q-Learning Update]] | Covered | — |
| Q5.1 | Perceptron linear separability | 见 solution | [[Perceptron]]、[[Linearly Separable]] | — | Covered | — |
| Q5.2 | Adaline early stopping | 见 solution | [[Adaline]]、[[Overfitting vs Underfitting]] | — | Covered | — |
| Q6.1 | SVM model identification | Linear SVM | [[SVM]] | — | Covered | — |
| Q6.2 | StandardScaler purpose | 见 solution | [[Standardization]]、[[Feature Scaling]] | [[sklearn Pipeline Code]] | Covered | — |
| Q6.3 | GridSearchCV code | 见 solution | [[C Parameter]] | [[sklearn Pipeline Code]] | Covered | — |
| Q6.4 | Outlier handling | RobustScaler | [[SVM]] | [[sklearn Pipeline Code]] | Covered | — |
| Q7.1 | RF hyperparameters | 4 params | [[Random Forest]] | — | Covered | — |
| Q7.2 | Grid vs random search | 见 solution | — | — | Partially | P2 |
| Q7.3 | CV + tuning + ensemble | 见 solution | [[Bias-Variance Tradeoff]]、[[Stratification]] | [[sklearn Pipeline Code]] | Covered | — |

## 统计 Summary

| 分类 | 数量 |
|------|------|
| Covered（完全覆盖） | 29 |
| Partially covered | 2（Q1.20 Confusion matrix / F1, Q7.2 Grid vs Random search） |
| Methodology only | 0 |
| Missing | 0 |
| Out-of-scope | 0 |
| **Total** | **31**（20 T/F + 11 long-form subquestions） |

## Gaps

| Question | Topic | Priority | Action |
|----------|-------|----------|--------|
| Q1.20 | Confusion matrix / F1 | P2 | Vault 缺少 confusion matrix / precision / recall / F1 的 atomic note |
| Q7.2 | Grid vs random search | P2 | Vault 缺少 hyperparameter search methods 的对比 note |

## 关联 Connections

- [[2023 Dec 7404 Paper Solution]] — 完整解答
- [[2023 Dec 7404 Coverage Gaps]] — 覆盖缺口详情
- [[Past Paper Index]] — 历年真题索引
