---
tags:
  - comp7404
  - past-paper
  - coverage-audit
---

# 2023 Dec 7404 Coverage Gaps

> 2023 Dec COMP7404 试卷 vs vault 的覆盖度分析。

## 概览 Summary

| 类别 | 数量 |
|------|------|
| Fully covered | 29 / 31 |
| Partially covered | 2 / 31 |
| Methodology only | 0 |
| Missing topics | 0 |
| Out-of-scope | 0 |
| Low-confidence answers | 0 |

## 缺口详情 Gaps

### Gap 1: Confusion Matrix / Precision / Recall / F1 Score

- **Appears in（出现于）**：Q1.20
- **Question**：Confusion matrix can be used to calculate F1 Score
- **Current vault status**：没有 confusion matrix、precision、recall、F1 score 的 atomic note
- **Root cause**：这些是 ML evaluation metrics，课程可能在 Lec 4/5 中有提及，但 vault 缺少专门的 evaluation metrics notes
- **Suggested action**：Add atomic note for confusion matrix / F1 / evaluation metrics，或 add exam-pattern note
- **Priority**：P2（T/F 题靠常识可以答）

### Gap 2: Grid Search vs Random Search

- **Appears in（出现于）**：Q7.2
- **Question**：Discuss grid search and random search — advantages and disadvantages
- **Current vault status**：sklearn Workflow 和 exam-pattern 中没有 hyperparameter search 的对比笔记
- **Root cause**：Hyperparameter tuning methods 是 sklearn/practical ML 的一部分，vault 偏重 theory
- **Suggested action**：Add exam-pattern note 覆盖 GridSearchCV / RandomizedSearchCV / grid vs random
- **Priority**：P2

### Resolved Note: Q4 Learning rate ambiguity

- **Appears in（出现于）**：Q4
- **Issue**：题目没有明确给出 learning rate α，只说 "initial Q-values all equal to zero"。2025 Dec paper 的类似题给出了 α=0.5。如果 α=1（full replacement），答案不同。
- **Resolution**：Resolved by explicit α = 0.5 assumption in the solution, per user instruction.
- **Priority**：Resolved record（not an active coverage gap）

### Gap 3: RobustScaler / Outlier Handling

- **Appears in（出现于）**：Q6.4
- **Question**：Explain why the model is sensitive to outliers and implement a robust handling method
- **Current vault status**：[[Hard Margin vs Soft Margin]] 和 [[SVM]] 覆盖了 outlier sensitivity 的一部分，但缺少 RobustScaler / IQR-style preprocessing 的明确 note
- **Suggested action**：Add a small practical ML preprocessing note later, or extend sklearn workflow coverage
- **Priority**：P2

## 与 2025 May / Dec 的比较

| 方面 | 2023 Dec | 2025 May | 2025 Dec |
|------|----------|----------|----------|
| T/F 数量 | 20 (2pts each) | 20 (1pt each) | 20 (1pt each) |
| MCQ 数量 | 0 | 15 | 15 |
| Long-form | 6 (Q2-Q7) | 4 (Q3-Q6) | 3 (Q3-Q5) |
| Search 大题 | Q2 trace + Q3 DFS code | Q3 BFS code | Q3 BFS code |
| QL 大题 | Q4 calc (no given α) | Q4 bug fix | Q4 bug + Q5 calc |
| ML 大题 | Q5 Perceptron+Adaline, Q6 SVM code, Q7 RF+ensemble | Q6 KNN calc | Q5 QL calc |
| Hyperparam search | Q7.2 grid vs random | — | — |
| Confusion matrix | Q1.20 | — | — |

## 关联 Connections

- [[2023 Dec 7404 Paper Solution]] — 完整解答
- [[2023 Dec 7404 Question Map]] — 题目到笔记映射
- [[Coverage Gap Index]] — 跨试卷缺口汇总
