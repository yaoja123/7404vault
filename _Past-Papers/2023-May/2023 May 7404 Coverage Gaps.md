---
tags:
  - comp7404
  - coverage-audit
---

# 2023 May 7404 Coverage Gaps

## Summary

- **Fully covered questions:** 31/37 (85%)
- **Partially covered questions:** 6/37 (15%)
- **Missing topics:** 0/37 (0%)
- **Out-of-scope / Past-paper-only topics:** 0
- **Low-confidence answers:** 0
- **Total marks affected by gaps:** 15/100 (15%)

## Priority Breakdown

| Priority | Count | Gap Topics |
|----------|-------|------------|
| **P0** (must fix) | 2 | Confusion matrix metrics + rates (Q6), Epsilon-greedy QL code pattern (Q8) |
| **P1** (should fix) | 1 | RL scenario discursive answer framework (Q2.2) |
| **P2** (optional polish) | 1 | Completeness reasoning (Q7.3–7.4) |

---

## Gaps

### Gap 1: Confusion Matrix Metrics and Rate Calculations
- **Appears in:** Q6.1, Q6.2
- **Marks affected:** 8/100
- **Current vault status:** [[Classification Error]] exists but covers error conceptually, not TP/FP/TN/FN definitions or TPR/FPR/TNR/FNR formulas explicitly.
- **What's tested:** Define the four confusion matrix entries in business context; calculate TPR/FPR/TNR/FNR from model predictions; recognize underdetermined confusion matrices from marginal totals.
- **Suggested action:**
  - Add exam-pattern note: Confusion Matrix Calculation (TP/FP/TN/FN, TPR/FPR/TNR/FNR, Accuracy, Precision, Recall, F1)
  - Add atomic note: Confusion Matrix (definitions + 2×2 structure + relationship to Type I/II error)
  - Add atomic note: Classification Metrics (TPR/FPR/TNR/FNR formulas + tradeoffs)
- **Suggested links:** [[Classification Error]], [[Logistic Regression Concepts]]
- **Priority:** **P0** — 8 marks, core ML evaluation concept, appears across multiple papers

---

### Gap 2: Epsilon-Greedy Q-Learning Code Implementation
- **Appears in:** Q8
- **Marks affected:** 20/100
- **Current vault status:** [[Epsilon-Greedy]], [[Q-Learning]], [[TD Q-Learning Update]] all exist individually, but no exam-pattern note synthesizes them into a code-level implementation template.
- **What's tested:** Write epsilon-greedy action selection code with random exploration, Q-value exploitation, tie-breaking, handling unseen states, and integration with Q-learning update loop.
- **Solution status:** The 2023 May solution now uses Appendix-2-specific code with `self.get_available_actions(state)` and `self.q_table[state_bytes]`; the active gap is only the missing reusable exam-pattern note.
- **Suggested action:**
  - Add exam-pattern note: Epsilon-Greedy Q-Learning Code Template (epsilon-greedy action selection + Q-learning update loop + tie-breaking + default Q-value handling)
  - Include: complete code snippet, explanation of each line, common variations (ε-decay, optimistic initialization)
- **Suggested links:** [[Epsilon-Greedy]], [[Q-Learning]], [[TD Q-Learning Update]], [[Approximate Q-Learning Calculation]]
- **Priority:** **P0** — 20 marks, single highest-mark question on the paper

---

### Gap 3: RL Scenario-Based Discursive Answer Framework
- **Appears in:** Q2.2 (also relevant to Q2.1 contextually)
- **Marks affected:** 4/100
- **Current vault status:** [[Exploration vs Exploitation]] and [[Q-Learning]] cover the concepts but don't provide a structured framework for answering scenario-based, discursive questions (e.g., "how would changing the reward signal affect the policy?").
- **What's tested:** Analyze how a large negative penalty changes Q-values → policy → behavior (risk aversion); articulate the safety–efficiency Pareto tradeoff.
- **Suggested action:**
  - Add exam-pattern note: RL Reward Design and Policy Analysis (structured answer framework: reward change → Q-value change → policy shift → behavioral impact → tradeoff articulation)
  - Cover: reward scaling, penalty magnitude, safety–efficiency frontier, risk-averse vs risk-neutral policies
- **Suggested links:** [[Exploration vs Exploitation]], [[Q-Learning]], [[Epsilon-Greedy]]
- **Priority:** **P1** — 4 marks, scenario-based questions are recurring pattern in Section B

---

### Gap 4: Completeness Definition and Reasoning in CSP Context
- **Appears in:** Q7.3, Q7.4
- **Marks affected:** 8/100
- **Current vault status:** [[Search Problem]] defines completeness generally; [[CSP]] and [[Backtracking Search]] cover algorithms but don't explicitly walk through why backtracking is complete.
- **What's tested:** Define completeness; evaluate whether a specific backtracking CSP solver is complete with justification.
- **Suggested action:**
  - Strengthen [[CSP Solving Pipeline]] or [[Backtracking Search]]: add a brief note on why backtracking preserves completeness (systematic search, finite domain, finite depth, backtrack on failure)
  - Already partially covered — vault notes provide enough for students to reason this through, but a short explicit justification section would strengthen confidence
- **Suggested links:** [[Backtracking Search]], [[CSP Solving Pipeline]], [[Search Problem]]
- **Priority:** **P2** — 8 marks but already partially covered; vault provides enough to reason the answer

---

## Out-of-Scope Check

**No out-of-scope topics found.** All questions in the May 2023 paper fall within the course scope as defined by the lecture notes:
- Lec 1 (Search): Q1.1–1.4, Q7 ✅
- Lec 2 (MDP): Q1.5–1.7, Q2 ✅
- Lec 3 (RL): Q1.8–1.10, Q2, Q8 ✅
- Lec 4 (Perceptron & Adaline): Q1.11–1.15, Q3 ✅
- Lec 5 (LR, SVM, DT, KNN): Q1.16–1.20, Q4–Q6 ✅
- Lec 6 (Philosophy): N/A — no philosophy questions in this paper ✅

---

## Action Plan (User to Approve)

### P0 — Must Fix (共 28 marks)

| # | Action | Marks | Files to Create/Update |
|---|--------|:---:|------------------------|
| 1 | Add `Confusion Matrix` atomic note + `Confusion Matrix Calculation` exam pattern | 8 | New 05-ML-Classifiers/ + _Exam-Patterns/ |
| 2 | Add `Epsilon-Greedy QL Code` exam pattern with full code template | 20 | New _Exam-Patterns/ |

### P1 — Should Fix (共 4 marks)

| # | Action | Marks | Files to Create/Update |
|---|--------|:---:|------------------------|
| 3 | Add `RL Scenario Analysis` exam pattern for discursive RL questions | 4 | New _Exam-Patterns/ |

### P2 — Optional Polish (共 8 marks)

| # | Action | Marks | Files to Create/Update |
|---|--------|:---:|------------------------|
| 4 | Strengthen [[Backtracking Search]] with completeness reasoning | 8 | Update 01-Search/Backtracking Search.md |

## Resolved Audit Issues

- **Q1 wrong-source issue resolved**：Q1.1–Q1.20 now use the actual 2023 May T/F question set.
- **Q5 transcription issue resolved**：Q5.1 distances corrected to 2.236, 7.416, 13.038, 3.317, 3.162; Q5.2/Q5.3 reasoning updated accordingly.
- **Q8 code issue resolved**：Q8 now uses Appendix-2-specific `self.q_table[state_bytes]` greedy action selection among available actions.
- **Q6.2 confidence upgraded**：The answer is marked High confidence because the original paper gives only marginal totals, so the confusion matrix is genuinely underdetermined.

---

## 关联 Connections

- [[2023 May 7404 Paper Solution]] — 详细解答
- [[2023 May 7404 Question Map]] — 题目映射表
- [[Coverage Gap Index]] — 所有试卷覆盖缺口汇总
- [[Out-of-Scope Topics]] — 超出课程范围的话题（本次无新增）
- [[Past Paper Index]] — 全部试卷索引
