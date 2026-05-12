---
tags:
  - comp7404
  - coverage-audit
---

# 2024 Dec 7404 Coverage Gaps

## Summary

- **Fully covered:** 31/35 (89%)
- **Partially covered:** 3/35 (9%)
- **Missing explicit detail:** 1/35 (3%)
- **Out-of-scope:** 0
- **Low-confidence:** 0 — all High confidence
- **Total marks affected by gaps:** 21/100 (21%)

## Priority Breakdown

| Priority | Count | Gap Topics |
|----------|-------|------------|
| **P0** (must fix) | 1 | A* Python code implementation (Q2.1, 8 marks) |
| **P1** (should fix) | 3 | Optimal policy uniqueness (Q1.14), Sequential multi-episode Q-learning (Q4, 12 marks), KNN imbalanced data (Q7.3, 4 marks) |
| **P2** (optional) | 1 | DFS stack overflow risk (Q1.3, 1 mark) |

---

## Gaps

### Gap 1: A* Python Code Implementation — P0
- **Appears in:** Q2.1
- **Marks affected:** 8/100
- **Current vault status:** [[A-Star Search]] covers algorithm conceptually. [[BFS]] and [[UCS]] have Python code blocks. A* does NOT have a code-level implementation. Student must fill in missing lines requiring: g recovery from f via h, child iteration, f-cost computation, priority queue push.
- **What's tested:** Complete the `# YOUR CODE HERE` section of an A* TSA implementation — recover g from f and h, expand children, push `(new_f, new_path)` onto frontier. This is an **exam-pattern / code-completion gap**, not just an atomic-note definition gap.
- **Suggested action:**
  - Add A* Python code block to [[A-Star Search]] (similar to BFS/UCS code format)
  - Include: frontier init, goal check on pop, g recovery pattern, child expansion with f-cost, `heappush`, Python `heapq` tuple tie-breaking `(f, path)`, and how that tie-breaking changes trace behavior unless an explicit insertion counter is used
- **Suggested links:** [[A-Star Search]]
- **Priority:** **P0** — 8 marks, code completion task, not covered by existing code examples

---

### Resolved Solution Risk: Q2.2 A* Trace Tie-Breaking — P0 Fixed
- **Appears in:** Q2.2
- **Marks affected:** 8/100
- **Issue found by audit:** The previous solution assumed stable insertion tie-breaking and returned S→d→e→G. The provided code actually pushes `(f, path)` tuples, so Python `heapq` breaks ties lexicographically by path string.
- **Correction applied:** [[2024 Dec 7404 Paper Solution]] now reports returned node `(9, 'SdbcG')`, printed explored states before return `S, a, d, b, c`, returned path `S→d→b→c→G`, cost `9`.
- **Status:** **Resolved after P0 fix**.

---

### Gap 2: Optimal Policy Non-Uniqueness — P1
- **Appears in:** Q1.14
- **Marks affected:** 1/100
- **Current vault status:** [[Policy]] defines π: S → A and mentions optimal policy. Does NOT state that optimal policies can be non-unique (multiple actions with same optimal Q-value).
- **What's tested:** T/F — optimal policy is always unique → FALSE. Multiple actions may yield same Q*(s,a).
- **Suggested action:**
  - Add sentence to [[Policy]]: "最优策略不一定唯一：当多个动作具有相同的 Q*(s,a) 时，任意 argmax 动作都构成最优策略。"
- **Suggested links:** [[Policy]], [[MDP]]
- **Priority:** **P1** — 1 mark T/F but tests fundamental MDP understanding

---

### Gap 3: Sequential Multi-Episode Q-Learning Example — P1
- **Appears in:** Q4.1, Q4.2, Q4.3
- **Marks affected:** 12/100
- **Current vault status:** [[TD Q-Learning Update]] shows single-step update formula. No worked example with sequential updates across episodes where Q-values carry over and affect subsequent calculations.
- **What's tested:** Two consecutive episodes with Q-values updated step-by-step within each episode, then greedy action selection based on final Q-values.
- **Suggested action:**
  - Extend [[TD Q-Learning Update]] or [[Approximate Q-Learning Calculation]] with a multi-episode worked example: 2 episodes × 2 steps each, stochastic transitions, Q-values carrying over
- **Suggested links:** [[Q-Learning]], [[TD Q-Learning Update]], [[Approximate Q-Learning Calculation]]
- **Priority:** **P1** — 12 marks, largest calculation question on paper

---

### Gap 4: KNN + Imbalanced Class Data — P1
- **Appears in:** Q7.3 (part 2)
- **Marks affected:** ~2/100 (half of Q7.3)
- **Current vault status:** [[Curse of Dimensionality]] covers high-dim problem. NO note covers how class imbalance affects KNN majority voting or solutions (resampling, weighted voting, distance weighting).
- **What's tested:** Explain how imbalanced classes affect KNN + propose one solution.
- **Suggested action:**
  - Add section to [[KNN]] or [[KNN Concepts]]: imbalance causes majority class to dominate votes; solutions include distance-weighted voting, resampling (SMOTE/undersampling), stratified sampling
- **Suggested links:** [[KNN]], [[KNN Concepts]]
- **Priority:** **P1** — 2 marks, explicitly tested

---

### Gap 5: DFS Stack Overflow Risk — P2
- **Appears in:** Q1.3
- **Marks affected:** 1/100
- **Current vault status:** [[DFS]] discusses space complexity O(bm) and explicit stack. Does NOT explicitly mention risk of recursive stack overflow for very deep graphs.
- **What's tested:** T/F — recursive DFS can fail due to stack overflow → TRUE.
- **Suggested action:**
  - Add Common Trap to [[DFS]]: "Recursive DFS 在极深的图上可能因 call stack overflow 而失败；显式栈实现避免了这个问题。"
- **Suggested links:** [[DFS]]
- **Priority:** **P2** — 1 mark, students can infer from space complexity analysis

---

## Out-of-Scope Check

**No out-of-scope topics found.** All 35 sub-questions map to:
- Lec 1 (Search): Q1.1–1.12, Q2, Q3
- Lec 2 (MDP): Q1.13–1.14
- Lec 3 (RL): Q1.15–1.20, Q4, Q5
- Lec 4 (Linear Classifiers): Q6
- Lec 5 (ML Classifiers): Q7

---

## Action Plan

### P0 (8 marks)
| # | Action | Marks | File |
|---|--------|:---:|------|
| 1 | Add A* Python code block | 8 | Update 01-Search/A-Star Search.md |

### P1 (15 marks)
| # | Action | Marks | File |
|---|--------|:---:|------|
| 2 | Add optimal policy non-uniqueness note | 1 | Update 02-MDP/Policy.md |
| 3 | Extend TD Q-Learning Update with multi-episode example | 12 | Update _Exam-Patterns/TD Q-Learning Update.md |
| 4 | Add KNN imbalance section | 2 | Update 05-ML-Classifiers/KNN.md |

### P2 (1 mark)
| # | Action | Marks | File |
|---|--------|:---:|------|
| 5 | Add DFS stack overflow trap | 1 | Update 01-Search/DFS.md |

---

## 关联

- [[2024 Dec 7404 Paper Solution]] — 详细解答
- [[2024 Dec 7404 Question Map]] — 题目映射表
- [[Coverage Gap Index]] — 所有试卷覆盖缺口汇总
- [[Past Paper Index]] — 全部试卷索引
