---
tags:
  - comp7404
  - coverage-audit
---

# 2024 May 7404 Coverage Gaps

## Summary

- **Fully covered:** 23/28 questions (82%)
- **Partially covered:** 5/28 questions (18%)
- **Missing:** 0
- **Out-of-scope:** 0
- **Low-confidence:** 0 marks
- **Resolved P0:** Q2 graph trace was visually audited against the original PDF and corrected in [[2024 May 7404 Paper Solution]].
- **Total marks affected by gaps:** 18/100

## Priority Breakdown

| Priority | Count | Gap Topics |
|----------|-------|------------|
| **P1** (should fix) | 3 | AC-3 complexity (Q1.20), AC-3 worked trace (Q3.2), RF feature importance (Q6.2) |
| **P2** (optional polish) | 2 | Heuristic dominance (Q1.2), Expectimax optimality (Q1.13) |

---

## Gaps

### Gap 1: AC-3 Time Complexity
- **Appears in:** Q1.20
- **Marks affected:** 2/100
- **Current vault status:** [[Arc Consistency AC-3]] covers algorithm steps and pseudocode but does NOT state time/space complexity.
- **What's tested:** Whether AC-3 is O(n²) (quadratic in variables). Actual complexity is O(n²d³) — depends on domain size d too.
- **Suggested action:** Add complexity row to Arc Consistency AC-3 key properties: Time O(n²d³) / O(ed³), Space O(nd).
- **Suggested links:** [[Arc Consistency AC-3]]
- **Priority:** **P1**

---

### Gap 2: AC-3 Worked Trace Example
- **Appears in:** Q3.2
- **Marks affected:** 6/100
- **Current vault status:** [[Arc Consistency AC-3]] has pseudocode. [[CSP Solving Pipeline]] covers CSP steps generically. Neither has a step-by-step worked trace showing domain elimination.
- **What's tested:** Given code for AC-3 with specific domains and constraint, trace the algorithm and produce the final domains.
- **Suggested action:** Add worked AC-3 trace example to [[Arc Consistency AC-3]] or [[CSP Solving Pipeline]]: show queue state, revise() calls, domain changes per step, final arc-consistent domains.
- **Suggested links:** [[Arc Consistency AC-3]], [[CSP Solving Pipeline]]
- **Priority:** **P1** — 6 marks, procedural skill needed

---

### Gap 3: Random Forest Feature Importance
- **Appears in:** Q6.2
- **Marks affected:** 3/100
- **Current vault status:** [[Random Forest]] covers training (bootstrap, random subspaces, variance reduction) but does NOT discuss feature importance output or how it's computed.
- **What's tested:** MCQ — how RF estimates feature importance (Gini importance = total reduction of criterion by each feature across all trees).
- **Suggested action:** Add paragraph to [[Random Forest]] on feature importance: computed as mean decrease in impurity (Gini/entropy) aggregated across all trees, accessed via `feature_importances_` in sklearn.
- **Suggested links:** [[Random Forest]], [[Decision Tree]]
- **Priority:** **P1** — 3 marks, directly tested

---

### Gap 4: Heuristic Dominance / Different Consistent Heuristics
- **Appears in:** Q1.2
- **Marks affected:** 2/100
- **Current vault status:** [[Heuristic]] covers admissibility and consistency. [[A-Star Optimality]] covers optimality conditions. Neither explicitly states that different consistent heuristics lead to different node expansion counts (i.e., informedness matters beyond consistency).
- **What's tested:** T/F — two consistent heuristics don't necessarily explore same number of nodes. More informed heuristic expands fewer nodes.
- **Suggested action:** Add note to [[Heuristic]] or [[A-Star Optimality]]: "Heuristic dominance: h₁ dominates h₂ if h₂(n) ≤ h₁(n) ≤ h*(n) for all n. A* with h₁ expands no more nodes than with h₂."
- **Suggested links:** [[Heuristic]], [[A-Star Optimality]]
- **Priority:** **P2** — 2 marks, T/F only

---

### Gap 5: Expectimax Optimality Conditions
- **Appears in:** Q1.13
- **Marks affected:** 2/100
- **Current vault status:** [[Expectimax]] covers chance nodes and expected value computation but does not explicitly state when Expectimax is optimal (given correct probability model) vs when it is not (adversarial setting).
- **What's tested:** T/F — Expectimax does NOT guarantee optimal strategy against any adversary (it assumes stochastic environment).
- **Suggested action:** Add optimality line to [[Expectimax]]: "Optimal given correct probability distributions and finite/infinite horizon. NOT optimal against adversarial opponent (use Minimax)."
- **Suggested links:** [[Expectimax]]
- **Priority:** **P2** — 2 marks, T/F only

---

## Out-of-Scope Check

**No out-of-scope topics found.** All questions map to lectures:
- Q1–Q3 → Lec 1 (Search, CSP)
- Q4 → Lec 2 (MDP)
- Q5 → Lec 3 (RL)
- Q6 → Lec 5 (SVM, Random Forest)

Compare to 2021 Dec Q7 (AdaBoost/Ensemble) which IS out-of-scope. This paper is fully within syllabus.

---

## Resolved P0

### Q2 Graph Trace Visual Audit
- **Appears in:** Q2
- **Marks affected:** 12/100
- **Status:** Resolved after visual audit of the original rendered PDF.
- **Correction applied:** Q2 now uses the audited bidirectional graph with S as start, E/G as goals, h(S)=4, h(A)=3, h(B)=2, h(C)=2, h(D)=2, h(E)=0, h(F)=1, h(G)=0.
- **Corrected answers:** BFS-GSA = S,A,B,F,C,D,G / S→F→G; DFS-GSA = S,F,G / S→F→G; UCS-TSA = S→A→D→E cost 4; A*-TSA = S,A,B,C,D,E / S→A→D→E cost 4.
- **Priority:** **P0 fixed**

---

## Action Plan

### P1 — Should Fix (共 11 marks)

| # | Action | Marks | Files |
|---|--------|:---:|------|
| 1 | Add AC-3 complexity to arc consistency note | 2 | Update 01-Search/Arc Consistency AC-3.md |
| 2 | Add AC-3 worked trace to CSP Solving Pipeline | 6 | Update _Exam-Patterns/CSP Solving Pipeline.md |
| 3 | Add RF feature importance to Random Forest note | 3 | Update 05-ML-Classifiers/Random Forest.md |

### P2 — Optional Polish (共 4 marks)

| # | Action | Marks | Files |
|---|--------|:---:|------|
| 4 | Add heuristic dominance note | 2 | Update 01-Search/Heuristic.md |
| 5 | Add Expectimax optimality boundary | 2 | Update 01-Search/Expectimax.md |

---

## 关联

- [[2024 May 7404 Paper Solution]] — 详细解答
- [[2024 May 7404 Question Map]] — 题目映射表
- [[Coverage Gap Index]] — 所有试卷覆盖缺口汇总
- [[Past Paper Index]] — 全部试卷索引
