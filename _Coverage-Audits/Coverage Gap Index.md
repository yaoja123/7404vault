---
tags:
  - comp7404
  - coverage-audit
---

# Coverage Gap Index

> 每次做完 past paper 后发现的 vault 覆盖缺口汇总。

## 审计报告 Audit Reports

- [[2025 Dec Coverage Gaps]] — 2025 Dec 试卷
- [[2025 May Coverage Gaps]] — 2025 May 试卷
- [[2024 Dec 7404 Coverage Gaps]] — 2024 Dec 试卷
- [[2024 May 7404 Coverage Gaps]] — 2024 May 试卷
- [[2021 Dec 7404 Coverage Gaps]] — 2021 Dec 试卷
- [[2023 May 7404 Coverage Gaps]] — 2023 May 试卷
- [[2023 Dec 7404 Coverage Gaps]] — 2023 Dec 试卷

## 缺口摘要 Gap Summary

| 优先级 | 数量 | 说明 |
|--------|------|------|
| P0（考试关键） | 3 | Confusion matrix 指标与计算 (May Q6, Dec Q6)、Epsilon-greedy QL 代码模板 (May Q8)、A* Python code implementation / heapq trace behavior (2024 Dec Q2) |
| P0（待确认范围） | 1 | AdaBoost / Ensemble voting — past-paper-only，不在 lecture 范围内 (Dec 2021 Q7) |
| P1（重要） | 5 | Minimax 常数不变量、Perceptron 不可微、RL 场景分析答题框架 (May Q2.2)、MDP 参数求解 (Dec 2021 Q2)、TSA frontier growth (Dec 2021 Q1.1) |
| P2（锦上添花） | 10 | Successor function 别名、Bias term 专题、RLHF note、Perceptron activation wording、Confusion matrix/F1、Grid vs random search、RobustScaler/outlier handling、Minimax affine invariance、Completeness reasoning、Adaline training + sklearn detail (Dec 2021 Q4/Q5) |
| P2（记录） | 1 | Q4 May 2025 prompt-code mismatch |

## P0 缺口（待确认后修复）

1. **Confusion matrix 指标与计算** — TP/FP/TN/FN 定义、TPR/FPR/TNR/FNR 计算，缺少 atomic note 和 exam pattern（2023 May Q6, 8 marks；2023 Dec Q1.20 也有相关）
2. **Epsilon-greedy Q-learning 代码模板** — epsilon-greedy action selection + Q-learning update loop + tie-breaking + default Q-value，缺少代码级 exam pattern（2023 May Q8, 20 marks）
3. **A* Python code implementation exam pattern** — code-completion gap for A* TSA: recover g from f, push `(f, path)` into `heapq`, goal-test on pop, and handle Python tuple tie-breaking behavior（2024 Dec Q2.1/Q2.2, 16 marks）

## P1 缺口（待确认后修复）

1. **Minimax 的 affine transformation 不变性** — 终端 utility 全加常数不影响 optimal decision（Dec Q1.7 考点）
2. **Perceptron 不可微** — step function 不是 differentiable，不能用 gradient descent（Dec Q1.14 考点）
3. **RL 场景分析答题框架** — reward design 对 policy 的影响，safety–efficiency tradeoff 的 structured answer framework（May Q2.2, 4 marks）
4. **MDP 参数求解** — solve for γ / living reward to equalize two policies（2021 Dec Q2）
5. **TSA frontier growth** — tree-search duplicate paths and undirected DFS non-termination（2021 Dec Q1.1）
## P2 polish / records

1. **Perceptron 不是 linear activation** — [[Perceptron]] 相关 notes 已覆盖 threshold/step activation；可选补强 wording。
2. **Q4 May 2025 prompt-code mismatch** — prompt says there is a bug, but displayed Q-learning code uses `next_state` correctly.
3. **2025 May process note** — `03-RL/Feature-Based Representation.md` was modified during a pass that should not have touched lecture folders；后续 read-only audit found it coherent and safe to keep。
4. **Confusion matrix / F1 score** — 2023 Dec Q1.20，vault 缺少 ML evaluation metrics 笔记
5. **Grid vs Random search** — 2023 Dec Q7.2，vault 缺少 hyperparameter search 对比笔记
6. **RobustScaler / outlier handling** — 2023 Dec Q6.4，vault 缺少 robust preprocessing 笔记

## Resolved records

1. **2023 Dec P0 solution fixes applied** — Q2 graph trace now has concrete answers; Q4 uses explicit α=0.5 assumption; Q3.2 contradictory output removed.
2. **2023 May P0/P1 solution fixes applied** — Q1 now uses the actual 2023 May T/F set; Q5 KNN distances/transcription corrected; Q8 uses Appendix-2-specific epsilon-greedy code; Q6.2 confidence upgraded to High.
3. **2021 Dec P0/P1 solution fixes applied** — Q1.3 graph trace and Q2 gridworld now use visual-audited structures; Q4 Adaline/Perceptron corrected; Q1.1 frontier analysis and Q7.4 corrected; Q1.4 now records actual tree facts with MAX/MIN convention caveat.
4. **2024 May Q2 P0 solution fix applied** — Q2 search graph was visually audited from the original PDF; BFS/DFS/UCS/A* trace answers now use the corrected bidirectional graph.
5. **2024 Dec Q2.2 P0 solution fix applied** — A* trace now follows actual Python `heapq` tuple tie-breaking `(f, path)`, returning `(9, 'SdbcG')` rather than the stable-insertion path.

## 关联 Connections

- [[Past Paper Index]] — 历年真题
- [[COMP7404 Home]] — vault 首页
- [[Out-of-Scope Topics]] — 超出课程范围的 past-paper-only 话题
