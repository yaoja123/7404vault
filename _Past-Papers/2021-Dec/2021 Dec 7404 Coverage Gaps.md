---
tags:
  - comp7404
  - coverage-audit
---

# 2021 Dec 7404 Coverage Gaps

## Summary

- **Fully covered questions:** 30/38 (79%)
- **Partially covered questions:** 2/38 (5%)
- **Missing topics:** 2/38 (5%)
- **Out-of-scope / Past-paper-only:** 4/38 (11%)
- **Resolved solution issues:** Q1.3 graph trace, Q2 gridworld concrete answers, Q4 Adaline/Perceptron, Q1.1 frontier analysis, Q1.4 tree facts, Q7.4.
- **Remaining visual caveat:** Q1.4 tree is readable, but the paper does not explicitly label MAX/MIN shape convention.
- **Total marks affected by real coverage gaps:** 17/50 if including past-paper-only AdaBoost/ensemble; 12/50 for in-scope vault gaps.

## Priority Breakdown

| Priority | Count | Gap Topics |
|----------|-------|------------|
| **P0** (must fix) | 1 | Confusion matrix / classification metrics (Q6) |
| **P0 scope TBD** | 1 | AdaBoost / ensemble voting (Q7) — out-of-scope for current lecture vault, important for past-paper prep |
| **P1** (should fix) | 2 | MDP parameter solving (Q2.1.2, Q2.2.1, Q2.2.2), TSA frontier growth (Q1.1) |
| **P2** (optional polish) | 2 | sklearn output detail (Q5.2, Q5.4), Adaline training exam pattern (Q4.1) |

## Resolved in 2021 Dec Solution File

- **Q1.3 graph trace:** fixed using actual graph edges S→A(3), S→B(1), A→G1(9), A→C(4), C→G1(5), C→G2(2), B→G3(12).
- **Q2 gridworld / MDP:** fixed with concrete grid facts and numeric answers.
- **Q4 Adaline / Perceptron:** fixed Batch GD result and linearly separable perceptron result.
- **Q1.1 frontier analysis:** fixed directed UCS and undirected DFS TSA reasoning.
- **Q1.4 alpha-beta:** replaced wrong 9-leaf reconstruction with actual 15-leaf tree facts and convention caveat.
- **Q7.4 AdaBoost:** changed answer to likely a only and removed posterior-probability overclaim.

---

## Gaps

### Gap 1: Confusion Matrix and Classification Metrics
- **Appears in:** Q6.1, Q6.2
- **Marks affected:** 4/50
- **Current vault status:** [[Classification Error]] exists but covers error conceptually, not TP/FP/TN/FN definitions, TPR/FPR/TNR/FNR, precision, recall, or F1 formulas.
- **What's tested:** Medical screening scenario analysis (FP vs FN tradeoff), precision and recall calculation from IR example.
- **Also appears in:** 2023 May Q6 (8 marks), 2023 Dec Q1.20. **Already listed as P0 in Coverage Gap Index.**
- **Suggested action:**
  - Add atomic note: Confusion Matrix (TP/FP/TN/FN, 2×2 structure, Type I/II error)
  - Add atomic note: Classification Metrics (precision, recall, F1, accuracy, TPR, FPR, TNR, FNR, with formulas and examples)
  - Add exam-pattern note: Confusion Matrix and Classification Metrics (medical screening, IR, cost-sensitive scenarios)
- **Suggested links:** [[Classification Error]], [[Logistic Regression Concepts]]
- **Priority:** **P0** — recurring across multiple papers (2023 May Q6, 2023 Dec Q1.20, 2021 Dec Q6)

---

### Gap 2: AdaBoost and Ensemble Voting
- **Appears in:** Q7.1, Q7.2, Q7.3, Q7.4
- **Marks affected:** 5/50
- **Current vault status:** [[Decision Tree]] and [[Random Forest]] exist but cover bagging not boosting. AdaBoost, hard voting, soft voting, weighted voting, and AdaBoost's sequential training are absent.
- **What's tested:** Hard vs soft voting results, AdaBoost underfitting diagnosis, AdaBoost properties (sequential vs parallel, bias reduction, weighted voting vs majority), AdaBoost applicability to neural networks.
- **Scope check:** AdaBoost / ensemble voting is NOT covered in any lecture source (_Sources/Lec 1-6). Lec 5 covers SVM, Logistic Regression, Decision Tree, KNN, Random Forest. Lec 6 is Philosophy. No lecture contains AdaBoost, hard/soft voting, or boosting.
- **Verdict:** Out-of-scope / Past-paper-only. Do NOT add to main vault unless user confirms AdaBoost is now in syllabus.
- **Suggested action:**
  - If user confirms in-scope: Add atomic note AdaBoost + exam-pattern Ensemble Methods (hard/soft voting, AdaBoost, Bagging vs Boosting)
  - If user confirms out-of-scope: Record in Out-of-Scope Topics.md for reference
  - Wait for user confirmation
- **Suggested links:** [MISSING: AdaBoost], [[Decision Tree]], [[Bias-Variance Tradeoff]], [[Random Forest]]
- **Priority:** **P0** for exam preparation, but **Out-of-scope** for vault knowledge network

---

### Gap 3: MDP Parameter Solving (Backward Algebraic Reasoning)
- **Appears in:** Q2.1.2, Q2.2.1, Q2.2.2
- **Marks affected:** 6/50
- **Current vault status:** [[Value Iteration]], [[Value Iteration Calculation]] cover forward computation. [[Discount Factor]] covers γ's directional effects. But solving FOR a parameter (γ or living reward) that equalizes two policies is not covered as a problem type.
- **What's tested:** Given two policies or two exit options, find the parameter value that makes them yield equal expected discounted reward. Requires algebraic manipulation of the Bellman equation.
- **Suggested action:**
  - Add exam-pattern note: MDP Parameter Solving (solving for γ, solving for living reward, Bellman equation algebra with geometric series)
  - Covers: 1/(1-γ) infinite horizon formula, equalizing two policy values, backward reasoning
- **Suggested links:** [[Discount Factor]], [[Value Iteration]], [[Bellman Equation]], [[Stationary Preference]]
- **Priority:** **P1** — 6 marks, specific algebraic skill needed

---

### Gap 4: sklearn Output Details (P2)
- **Appears in:** Q5.2, Q5.4
- **Marks affected:** 2/50
- **Current vault status:** [[sklearn Workflow]] and [[sklearn Pipeline Code]] cover the workflow but don't explicitly document np.unique output format or train/test shape arithmetic.
- **What's tested:** Exact output of np.unique(y), exact shape of train/test splits with stratification.
- **Suggested action:**
  - Strengthen [[sklearn Workflow]] with a short section on expected output formats (np.unique, np.bincount, .shape)
- **Suggested links:** [[sklearn Workflow]], [[sklearn Pipeline Code]], [[Stratification]]
- **Priority:** **P2** — low marks, implicit knowledge

---

### Gap 5: Adaline Training Exam Pattern (P2)
- **Appears in:** Q4.1
- **Marks affected:** 2/50
- **Current vault status:** [[Adaline]] and [[Perceptron vs Adaline]] cover the update formula conceptually. [[Perceptron Weight Update Exam Pattern]] covers Perceptron training table format. No dedicated Adaline training exam pattern exists.
- **What's tested:** 2-epoch batch GD for Adaline with tabular update steps.
- **Suggested action:**
  - Add exam-pattern note: Adaline Training Calculation (batch GD table format, linear activation, MSE update)
  - Or extend [[Perceptron Weight Update Exam Pattern]] to include Adaline variant
- **Suggested links:** [[Adaline]], [[Perceptron vs Adaline]], [[Perceptron Weight Update Exam Pattern]], [[Stochastic Gradient Descent]]
- **Priority:** **P2** — 2 marks, similar pattern to existing perceptron note

---

### Gap 6: TSA Frontier Growth
- **Appears in:** Q1.1.1, Q1.1.4
- **Marks affected:** 2/50
- **Current vault status:** [[Tree Search Algorithm]] and [[Search Algorithm Properties]] are linked, but the generated solution initially undercounted duplicate path growth and did not treat undirected DFS non-termination strongly enough.
- **What's tested:** Difference between graph states and tree-search path copies; finite DAG path-count frontier vs unbounded DFS on undirected cycles.
- **Suggested action:**
  - Strengthen exam-pattern wording for tree-search frontier growth, especially duplicate paths and cycle behavior without visited set.
- **Suggested links:** [[Tree Search Algorithm]], [[State Space Graph vs Search Tree]], [[Search Algorithm Properties]]
- **Priority:** **P1** — small marks, but easy to mis-answer.

---

## Out-of-Scope Check

**Q7 (Ensemble Methods) is out-of-scope.** Checking against lecture sources:

| Topic | Lec 1 | Lec 2 | Lec 3 | Lec 4 | Lec 5 | Lec 6 |
|-------|:---:|:---:|:---:|:---:|:---:|:---:|
| Hard/Soft Voting | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| AdaBoost | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Boosting | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |
| Weighted Voting | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ |

Lec 5 covers Random Forest (bagging) but not AdaBoost (boosting). All 4 Q7 sub-questions test topics absent from lectures.

**Action:** Record in [[Out-of-Scope Topics]] and update [[Coverage Gap Index]]. Mark as "Past-paper-only / Needs user confirmation."

---

## Action Plan (User to Approve)

### P0 — Must Fix (共 5 marks + recurring)

| # | Action | Marks | Files |
|---|--------|:---:|------|
| 1 | Add confusion matrix atomic note + classification metrics exam pattern | 4 | New notes in 05-ML-Classifiers/ + _Exam-Patterns/ |
| 2 | Confirm AdaBoost/Ensemble scope with user; if in-scope, add notes | 5 | New notes or _Coverage-Audits/Out-of-Scope Topics.md |

### P1 — Should Fix (共 6 marks)

| # | Action | Marks | Files |
|---|--------|:---:|------|
| 3 | Add MDP Parameter Solving exam pattern | 6 | New _Exam-Patterns/ |

### P2 — Optional Polish (共 4 marks)

| # | Action | Marks | Files |
|---|--------|:---:|------|
| 4 | Strengthen sklearn Workflow with output format detail | 2 | Update 05-ML-Classifiers/sklearn Workflow.md |
| 5 | Add Adaline Training exam pattern | 2 | New _Exam-Patterns/ |

---

## Image-Dependent Questions

The original low-confidence image issues were re-audited visually:
- **Q1.3** (3 marks): resolved; graph and edge costs are readable.
- **Q1.4** (1 mark): tree structure and leaves are readable; exact pruning still depends on MAX/MIN shape convention not labelled in the paper.
- **Q2.1–2.2** (8 marks): resolved; grid positions are readable and concrete answers are now in the solution file.

**Status:** no remaining unreadable visual information for Q1.3 or Q2. Q1.4 needs convention confirmation, not better scan quality.

---

## 关联 Connections

- [[2021 Dec 7404 Paper Solution]] — 详细解答
- [[2021 Dec 7404 Question Map]] — 题目映射表
- [[Coverage Gap Index]] — 所有试卷覆盖缺口汇总
- [[Out-of-Scope Topics]] — 超出课程范围的话题
- [[Past Paper Index]] — 全部试卷索引
