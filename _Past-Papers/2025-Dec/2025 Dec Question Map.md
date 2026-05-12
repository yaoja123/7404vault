---
tags:
  - comp7404
  - past-paper
  - question-map
---

# 2025 Dec Question Map

> 2025 Dec COMP7404 试卷与 vault 知识网络的完整映射。

| Q#    | Topic                         | Answer           | Key Notes                                            | Exam Pattern                               | Coverage | Gap? |
| ----- | ----------------------------- | ---------------- | ---------------------------------------------------- | ------------------------------------------ | -------- | ---- |
| Q1.1  | UCS optimality                | T                | [[UCS]]                                              | [[Search Algorithm Properties]]            | Covered  | —    |
| Q1.2  | Admissible heuristic          | T                | [[Heuristic]]                                        | [[A-Star Optimality]]                      | Covered  | —    |
| Q1.3  | Admissible ≠ consistent       | F                | [[Heuristic]]                                        | [[A-Star Optimality]]                      | Covered  | —    |
| Q1.4  | Greedy NOT optimal            | F                | [[Greedy Best-First Search]]                         | [[Search Algorithm Properties]]            | Covered  | —    |
| Q1.5  | Arc consistency prunes        | T                | [[Arc Consistency AC-3]]                             | [[CSP Solving Pipeline]]                   | Covered  | —    |
| Q1.6  | MRV = minimum values          | F                | [[MRV Degree Heuristic LCV]]                         | [[CSP Solving Pipeline]]                   | Covered  | —    |
| Q1.7  | Minimax + constant invariant  | T                | [[Minimax]]                                          | [[Minimax Alpha-Beta Pruning]]             | Covered  | P1   |
| Q1.8  | Alpha-beta root value         | T                | [[Alpha-Beta Pruning]]                               | [[Minimax Alpha-Beta Pruning]]             | Covered  | —    |
| Q1.9  | Gamma → 0 = short-sighted     | T                | [[Discount Factor]]                                  | [[Value Iteration Calculation]]            | Covered  | —    |
| Q1.10 | VI convergence γ<1            | F                | [[Value Iteration]]                                  | [[Value Iteration Calculation]]            | Covered  | —    |
| Q1.11 | Off-policy ≠ same policy      | F                | [[Q-Learning]]                                       | [[TD Q-Learning Update]]                   | Covered  | —    |
| Q1.12 | Q-learning = model-free       | F                | [[Q-Learning]]、[[Model-Free Learning]]               | [[TD Q-Learning Update]]                   | Covered  | —    |
| Q1.13 | ε small = more exploit        | T                | [[Epsilon-Greedy]]                                   | —                                          | Covered  | —    |
| Q1.14 | Perceptron NOT differentiable | F                | [[Perceptron]]、[[Perceptron vs Adaline]]             | —                                          | Covered  | P1   |
| Q1.15 | LR output = probability       | T                | [[Logistic Regression]]                              | [[Logistic Regression Concepts]]           | Covered  | —    |
| Q1.16 | LR too large diverges         | F                | [[Batch Gradient Descent]]                           | —                                          | Covered  | —    |
| Q1.17 | KNN high inference cost       | F                | [[KNN]]                                              | [[KNN Concepts]]                           | Covered  | —    |
| Q1.18 | Non-SV don't affect SVM       | T                | [[Support Vector]]                                   | [[SVM Margin and C]]                       | Covered  | —    |
| Q1.19 | Hard-margin needs linear sep  | F                | [[Hard Margin vs Soft Margin]]                       | [[SVM Margin and C]]                       | Covered  | —    |
| Q1.20 | Full DT = high variance       | T                | [[Decision Tree]]、[[Bias-Variance Tradeoff]]         | [[Decision Tree Gini IG Calculation]]      | Covered  | —    |
| Q2.1  | DT greedy impurity splits     | c                | [[Decision Tree]]                                    | [[Decision Tree Gini IG Calculation]]      | Covered  | —    |
| Q2.2  | Q-learning model-free         | d                | [[Q-Learning]]                                       | [[TD Q-Learning Update]]                   | Covered  | —    |
| Q2.3  | Q*(s,a) definition            | c                | [[Q-Function]]                                       | —                                          | Covered  | —    |
| Q2.4  | Successor function            | a                | [[Search Problem]]                                   | —                                          | Covered  | —    |
| Q2.5  | RF decorrelated trees         | d                | [[Random Forest]]                                    | —                                          | Covered  | —    |
| Q2.6  | Bellman policy eval V^π       | b                | [[Policy Evaluation]]                                | [[Policy Iteration Steps]]                 | Covered  | —    |
| Q2.7  | Bias term = intercept         | a                | [[Linear Classifier]]                                | —                                          | Covered  | —    |
| Q2.8  | Consistent = monotonic        | c                | [[Heuristic]]、[[A-Star Search]]                      | [[A-Star Optimality]]                      | Covered  | —    |
| Q2.9  | Mini-Batch GD                 | b                | [[Batch Gradient Descent]]                           | —                                          | Covered  | —    |
| Q2.10 | KNN feature scaling           | c                | [[KNN]]、[[Feature Scaling]]                          | [[KNN Concepts]]                           | Covered  | —    |
| Q2.11 | SVM support vectors           | a                | [[SVM]]、[[Support Vector]]                           | [[SVM Margin and C]]                       | Covered  | —    |
| Q2.12 | Arc consistency               | d                | [[Arc Consistency AC-3]]                             | [[CSP Solving Pipeline]]                   | Covered  | —    |
| Q2.13 | Adaline squared error         | c                | [[Adaline]]                                          | —                                          | Covered  | —    |
| Q2.14 | GSA explored set memory       | b                | [[Graph Search Algorithm]]                           | [[Search Algorithm Properties]]            | Covered  | —    |
| Q2.15 | GSA complete when TSA not     | c                | [[Tree Search Algorithm]]、[[Graph Search Algorithm]] | [[Search Algorithm Properties]]            | Covered  | —    |
| Q3    | BFS code fill-in              | 见 solution       | [[BFS]]、[[Graph Search Algorithm]]                   | [[Search Trace BFS DFS UCS Greedy A-Star]] | Covered  | —    |
| Q4    | Q-learning TD target bug      | `next_state` fix | [[Q-Learning]]                                       | [[TD Q-Learning Update]]                   | Covered  | —    |
| Q5.1  | Q-learning calculation ep1    | 见 solution       | [[Q-Learning]]                                       | [[TD Q-Learning Update]]                   | Covered  | —    |
| Q5.2  | Q-learning calculation ep2    | 见 solution       | [[Q-Learning]]                                       | [[TD Q-Learning Update]]                   | Covered  | —    |
| Q5.3  | Greedy policy from Q          | 见 solution       | [[Q-Learning]]、[[Policy Extraction]]                 | [[TD Q-Learning Update]]                   | Covered  | —    |

## 统计 Summary

| 分类 | 数量 |
|------|------|
| Covered（完全覆盖） | 40 |
| Partially covered（需要 strengthen） | 2（Q1.7, Q1.14） |
| Missing（无对应笔记） | 0 |
| Out-of-scope（超出课程） | 0 |
| **Total questions** | **42** |

## P1 缺口 Gaps

| Question | Topic | Action |
|----------|-------|--------|
| Q1.7 | Minimax + constant utility invariance | Strengthen [[Minimax]] 或 [[Minimax Alpha-Beta Pruning]] |
| Q1.14 | Perceptron NOT differentiable | Strengthen [[Perceptron]] 和 [[Perceptron vs Adaline]] |

## 关联 Connections

- [[2025 Dec Paper Solution]] — 完整解答
- [[2025 Dec Coverage Gaps]] — 覆盖缺口详情
- [[Past Paper Index]] — 历年真题索引
