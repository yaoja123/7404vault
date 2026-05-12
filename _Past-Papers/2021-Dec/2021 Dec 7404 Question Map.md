---
tags:
  - comp7404
  - past-paper
  - question-map
---

# 2021 Dec 7404 Question Map

> 题目到 vault 知识网络的映射表。Link 列使用有效 wikilinks。

## Summary

| Full Coverage | Partial Coverage | Missing | Out-of-Scope | Total |
|:---:|:---:|:---:|:---:|:---:|
| 24 | 8 | 2 | 4 (Q7.1-7.4) | 38 |

## Full Table

| Question | Topic | Type | Knowledge Map Links | Coverage | Gap? |
|----------|-------|------|---------------------|----------|------|
| Q1.1.1 | UCS frontier directed | Calc (1m) | [[UCS]], [[Search Algorithm Properties]], [[Tree Search Algorithm]] | Partial | P1: TSA duplicate path frontier growth |
| Q1.1.2 | DFS frontier directed | Calc (1m) | [[DFS]], [[Search Algorithm Properties]], [[Tree Search Algorithm]] | Full | — |
| Q1.1.3 | UCS frontier undirected | Calc (1m) | [[UCS]], [[Tree Search Algorithm]], [[State Space Graph vs Search Tree]] | Full | — |
| Q1.1.4 | DFS frontier undirected | Calc (1m) | [[DFS]], [[Tree Search Algorithm]], [[State Space Graph vs Search Tree]] | Partial | P1: undirected TSA non-termination |
| Q1.2 | A* properties T/F | Multi (2m) | [[A-Star Search]], [[A-Star Optimality]], [[Heuristic]], [[UCS]] | Full | — |
| Q1.3.1.1 | BFS trace | Written (1m) | [[BFS]], [[Search Trace BFS DFS UCS Greedy A-Star]] | Full | — |
| Q1.3.1.2 | DFS trace | Written (1m) | [[DFS]], [[Search Trace BFS DFS UCS Greedy A-Star]] | Full | — |
| Q1.3.1.3 | A* with H-4 trace | Written (1m) | [[A-Star Search]], [[Search Trace BFS DFS UCS Greedy A-Star]] | Full | — |
| Q1.3.2.1 | H-1 admissibility | Written (1m) | [[Heuristic]], [[A-Star Optimality]] | Full | — |
| Q1.3.2.2 | H-4 admissibility | Written (1m) | [[Heuristic]], [[A-Star Optimality]] | Full | — |
| Q1.4 | Alpha-beta pruning | Diagram (1m) | [[Alpha-Beta Pruning]], [[Minimax Alpha-Beta Pruning]], [[Minimax]], [[Adversarial Search]] | Full | — |
| Q2.1.1 | VI first nonzero | Calc (2m) | [[Value Iteration]], [[Value Iteration Calculation]], [[Value Function]] | Full | — |
| Q2.1.2 | Discount factor equality | Calc (2m) | [[Discount Factor]], [[Value Iteration]], [[Bellman Equation]], [[Stationary Preference]] | Partial | P1: MDP parameter solving |
| Q2.2.1 | Living reward equality | Calc (2m) | [[Discount Factor]], [[Value Iteration]], [[Bellman Equation]], [[Stationary Preference]] | Partial | P1: MDP parameter solving |
| Q2.2.2 | Living reward infinite | Calc (2m) | [[Discount Factor]], [[Stationary Preference]], [[Value Iteration]] | Partial | P1: MDP parameter solving |
| Q3.1 | Q-learning update | Calc (2m) | [[Q-Learning]], [[TD Q-Learning Update]], [[Approximate Q-Learning Calculation]] | Full | — |
| Q3.2 | Exploration rationale | Written (1m) | [[Exploration vs Exploitation]], [[Epsilon-Greedy]], [[Exploration Function]], [[Q-Learning]] | Full | — |
| Q4.1 | Adaline 2-epoch | Calc (2m) | [[Adaline]], [[Perceptron vs Adaline]], [[Stochastic Gradient Descent]] | Partial | P2: Adaline training exam pattern |
| Q4.2 | Perceptron feasibility | Written (2m) | [[Perceptron]], [[Perceptron Weight Update]], [[Perceptron vs Adaline]], [[Linearly Separable]] | Full | — |
| Q5.1 | iris.data slicing | Written (1m) | [[sklearn Workflow]], [[sklearn Pipeline Code]] | Full | — |
| Q5.2 | np.unique output | Written (1m) | [[sklearn Workflow]] | Partial | P2: NumPy output detail |
| Q5.3 | random_state + stratify | Written (1m) | [[Stratification]], [[sklearn Workflow]], [[sklearn Pipeline Code]] | Full | — |
| Q5.4 | Train/test shape output | Written (1m) | [[sklearn Workflow]], [[Stratification]] | Partial | P2: Shape arithmetic detail |
| Q5.5 | First 100 samples | Code (1m) | [[sklearn Workflow]], [[sklearn Pipeline Code]] | Full | — |
| Q5.6.1 | KNN plot + K=1 boundary | Diagram (2m) | [[KNN]], [[KNN Concepts]] | Full | — |
| Q5.6.2.1 | K=2 classification | Calc (1m) | [[KNN]], [[KNN Concepts]] | Full | — |
| Q5.6.2.2 | K=6 classification | Calc (1m) | [[KNN]], [[KNN Concepts]] | Full | — |
| Q5.6.2.3 | K=13 classification | Calc (1m) | [[KNN]], [[KNN Concepts]] | Full | — |
| Q5.6.3.1 | K too small | Written (1m) | [[KNN]], [[KNN Concepts]], [[Overfitting vs Underfitting]], [[Bias-Variance Tradeoff]] | Full | — |
| Q5.6.3.2 | K too large | Written (1m) | [[KNN]], [[KNN Concepts]], [[Overfitting vs Underfitting]], [[Bias-Variance Tradeoff]] | Full | — |
| Q5.7 | ½‖w‖² in SVM vs LR | Written (2m) | [[SVM]], [[SVM Margin and C]], [[Regularization]], [[Logistic Regression]] | Full | — |
| Q6.1 | Cancer screening metrics | Multi (2m) | [MISSING: Confusion Matrix, TP/FP/FN/TN] | Missing | P0: Confusion matrix note |
| Q6.2 | Precision + Recall | Calc (2m) | [MISSING: Precision and Recall definitions] | Missing | P0: Classification metrics |
| Q7.1 | Soft vs hard voting | Calc (2m) | [MISSING: Ensemble voting] | Out-of-scope | Out-of-scope / Past-paper-only |
| Q7.2 | AdaBoost underfit | Written (1m) | [MISSING: AdaBoost] | Out-of-scope | Out-of-scope / Past-paper-only |
| Q7.3 | AdaBoost with DT | Multi (1m) | [MISSING: AdaBoost], [[Decision Tree]], [[Bias-Variance Tradeoff]] | Out-of-scope | Out-of-scope / Past-paper-only |
| Q7.4 | AdaBoost properties | Multi (1m) | [MISSING: AdaBoost] | Out-of-scope | Out-of-scope / Past-paper-only |

## Coverage by Topic

| Topic Area | Questions | Full | Partial | Missing | Out-of-Scope |
|------------|-----------|:---:|:---:|:---:|:---:|
| Search | Q1.1-Q1.4 (12 sub) | 10 | 2 | 0 | 0 |
| MDP | Q2.1-Q2.2 (4 sub) | 1 | 3 | 0 | 0 |
| RL | Q3.1-Q3.2 (2 sub) | 2 | 0 | 0 | 0 |
| Linear Classifiers | Q4.1-Q4.2 (2 sub) | 1 | 1 | 0 | 0 |
| ML Classifiers | Q5-Q6 (14 sub) | 10 | 2 | 2 | 0 |
| Ensemble | Q7 (4 sub) | 0 | 0 | 0 | 4 |
| **Total** | **38** | **24** | **8** | **2** | **4** |

## Mark Coverage

| Coverage Level | Marks | % |
|:---|---:|---:|
| Full | 29 | 58% |
| Partial | 12 | 24% |
| Missing | 4 | 8% |
| Out-of-Scope | 5 | 10% |
| Low-Confidence Image-Dependent | 0 | 0% |

## Visual Confidence Update

- Q1.3 and Q2 image-dependent answers are now visually audited and concrete in [[2021 Dec 7404 Paper Solution]].
- Q1.4 tree structure is readable, but MAX/MIN shape convention is not explicitly labelled in the paper.

## 关联 Connections

- [[2021 Dec 7404 Paper Solution]] — 详细解答
- [[2021 Dec 7404 Coverage Gaps]] — 覆盖度审计
- [[Past Paper Index]] — 全部试卷索引
- [[Exam-Pattern Index]] — 按考试题型整理
