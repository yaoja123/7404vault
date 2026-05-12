---
tags:
  - comp7404
  - past-paper
  - question-map
---

# 2023 May 7404 Question Map

> 题目到 vault 知识网络的映射表。Link 列使用有效 wikilinks。

## Summary

| Full Coverage | Partial Coverage | Missing | Total Questions |
|:---:|:---:|:---:|:---:|
| 31 | 6 | 0 | 37 |

## Full Table

| Question | Topic | Answer Type | Knowledge Map Links | Coverage | Gap? |
|----------|-------|-------------|---------------------|----------|------|
| Q1.1 | DFS not guaranteed optimal | T/F | [[DFS]], [[Search Algorithm Properties]] | Full | — |
| Q1.2 | A* worst-case complexity | T/F | [[A-Star Search]], [[Heuristic]] | Full | — |
| Q1.3 | Greedy selects lowest h(n), not highest | T/F | [[Greedy Best-First Search]], [[Heuristic]] | Full | — |
| Q1.4 | Greedy worst-case complexity | T/F | [[Greedy Best-First Search]], [[Informed Search]] | Full | — |
| Q1.5 | Depth-limited search avoids infinite depth | T/F | [[Depth Limit Search]], [[DFS]] | Full | — |
| Q1.6 | UCS is uninformed, not heuristic-guided | T/F | [[UCS]], [[Uninformed Search]], [[Informed Search]] | Full | — |
| Q1.7 | Backtracking completeness for finite CSPs | T/F | [[Backtracking Search]], [[CSP]] | Full | — |
| Q1.8 | Arc consistency removes unsupported values | T/F | [[Arc Consistency AC-3]], [[CSP]] | Full | — |
| Q1.9 | MRV vs Degree heuristic | T/F | [[MRV Degree Heuristic LCV]] | Full | — |
| Q1.10 | Evaluation function considers opponent | T/F | [[Evaluation Function]], [[Adversarial Search]] | Full | — |
| Q1.11 | Alpha-beta is for zero-sum minimax | T/F | [[Alpha-Beta Pruning]], [[Minimax]] | Full | — |
| Q1.12 | Practical minimax uses heuristic evaluation | T/F | [[Minimax]], [[Evaluation Function]], [[Horizon Effect]] | Full | — |
| Q1.13 | Minimax completeness in finite game tree | T/F | [[Minimax]], [[Adversarial Search]] | Full | — |
| Q1.14 | Q-learning convergence under assumptions | T/F | [[Q-Learning]], [[TD Q-Learning Update]] | Full | — |
| Q1.15 | Value iteration convergence | T/F | [[Value Iteration]], [[Bellman Equation]] | Full | — |
| Q1.16 | Policy iteration convergence | T/F | [[Policy Iteration]], [[Policy Evaluation]], [[Policy Improvement]] | Full | — |
| Q1.17 | Optimal policy not necessarily unique | T/F | [[Policy]], [[Q-Function]], [[Policy Extraction]] | Full | — |
| Q1.18 | TD is model-free bootstrapping | T/F | [[TD Learning]], [[Model-Free Learning]], [[Model-Based Learning]] | Full | — |
| Q1.19 | Bellman equation updates values, not policy directly | T/F | [[Bellman Equation]], [[Q-Learning]], [[Policy Extraction]] | Full | — |
| Q1.20 | RL maximizes expected cumulative reward | T/F | [[Reinforcement Learning]], [[Utility]] | Full | — |
| Q2.1 | Exploration-Exploitation | Written (4m) | [[Exploration vs Exploitation]], [[Epsilon-Greedy]], [[Exploration Function]] | Full | — |
| Q2.2 | Reward Design Impact | Written (4m) | [[Exploration vs Exploitation]], [[Q-Learning]] | Partial | P1: RL scenario discursive answer framework |
| Q3.1 | Adaline Weight Update | Written (4m) | [[Adaline]], [[Perceptron vs Adaline]], [[Stochastic Gradient Descent]] | Full | — |
| Q3.2 | Adaline vs Perceptron Activation | Written (4m) | [[Perceptron vs Adaline]], [[Adaline]], [[Perceptron]] | Full | — |
| Q3.3 | Unnormalized Data Effects | Written (4m) | [[Feature Scaling]], [[Standardization]] | Full | — |
| Q4.1 | Root Gini Impurity | Calc (4m) | [[Gini Impurity]], [[Decision Tree Gini IG Calculation]] | Full | — |
| Q4.2 | Information Gain | Calc (4m) | [[Information Gain]], [[Decision Tree Gini IG Calculation]] | Full | — |
| Q5.1 | Euclidean distances corrected | Calc (4m) | [[KNN]], [[Minkowski Distance]], [[KNN Concepts]] | Full | — |
| Q5.2 | K=3 Prediction with corrected nearest neighbors | Calc (2m) | [[KNN]], [[KNN Concepts]] | Full | — |
| Q5.3 | K=5 Prediction | Calc (2m) | [[KNN]], [[KNN Concepts]] | Full | — |
| Q6.1 | Define TP/FP/TN/FN | Written (4m) | [[Classification Error]] | Partial | P0: Confusion matrix metrics note |
| Q6.2 | TPR/FPR/TNR/FNR | Calc (4m) | [[Classification Error]] | Partial | P0: Confusion matrix rate calculation exam pattern |
| Q7.1 | Name Algorithm (Backtracking) | Written (4m) | [[Backtracking Search]], [[CSP]] | Full | — |
| Q7.2 | Faster Algorithm (FC/AC-3) | Written (4m) | [[Forward Checking]], [[Arc Consistency AC-3]], [[MRV Degree Heuristic LCV]], [[CSP Solving Pipeline]] | Full | — |
| Q7.3 | Define Completeness | Written (1m) | [[Search Problem]], [[CSP]] | Partial | P2: Completeness definition note |
| Q7.4 | Is Code Complete? | Written (7m) | [[Backtracking Search]], [[CSP Solving Pipeline]] | Partial | P2: CSP completeness reasoning note |
| Q8 | Appendix-2-specific greedy action code | Code (20m) | [[Epsilon-Greedy]], [[Q-Learning]], [[TD Q-Learning Update]] | Partial | P0: Epsilon-greedy Q-learning code exam pattern |

## Coverage by Topic

| Topic Area | Questions | Fully Covered | Partial | P0/P1/P2 |
|------------|-----------|:---:|:---:|:---:|
| Search/CSP | Q1.1–1.13, Q7.1–7.4 | 15/17 | 2/17 (Q7.3/7.4) | P2 |
| MDP/RL | Q1.14–1.20, Q2.1–2.2, Q8 | 8/10 | 2/10 (Q2.2, Q8) | P0, P1 |
| Linear Classifiers | Q3.1–3.3 | 3/3 | 0/3 | — |
| ML Classifiers | Q4.1–4.2, Q5.1–5.3, Q6.1–6.2 | 5/7 | 2/7 (Q6.1, Q6.2) | P0 |
| Philosophy of AI | — | — | — | — |
| **Total** | **37** | **31** | **6** | **P0×2, P1×1, P2×2** |

## Mark Coverage

| Coverage Level | Marks | % of Total |
|:---|---:|---:|
| Full | 85 | 85% |
| Partial | 15 | 15% |
| Missing | 0 | 0% |
| **Total** | **100** | **100%** |

## 关联 Connections

- [[2023 May 7404 Paper Solution]] — 详细解答
- [[2023 May 7404 Coverage Gaps]] — 覆盖度审计
- [[Past Paper Index]] — 全部试卷索引
- [[Exam-Pattern Index]] — 按考试题型整理
