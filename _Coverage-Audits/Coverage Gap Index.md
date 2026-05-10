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

## 缺口摘要 Gap Summary

| 优先级 | 数量 | 说明 |
|--------|------|------|
| P0（考试关键） | 0 | — |
| P1（重要） | 2 | Minimax 常数不变量、Perceptron 不可微 |
| P2（锦上添花） | 4 | Successor function 别名、Bias term 专题、RLHF note、Perceptron activation wording polish |
| P2（记录） | 1 | Q4 May 2025 prompt-code mismatch |

## P1 缺口（待确认后修复）

1. **Minimax 的 affine transformation 不变性** — 终端 utility 全加常数不影响 optimal decision（Dec Q1.7 考点）
2. **Perceptron 不可微** — step function 不是 differentiable，不能用 gradient descent（Dec Q1.14 考点）
## P2 polish / records

1. **Perceptron 不是 linear activation** — [[Perceptron]] 相关 notes 已覆盖 threshold/step activation；可选补强 wording。
2. **Q4 May 2025 prompt-code mismatch** — prompt says there is a bug, but displayed Q-learning code uses `next_state` correctly.
3. **2025 May process note** — `03-RL/Feature-Based Representation.md` was modified during a pass that should not have touched lecture folders；后续 read-only audit found it coherent and safe to keep。

## 关联 Connections

- [[Past Paper Index]] — 历年真题
- [[COMP7404 Home]] — vault 首页
- [[Out-of-Scope Topics]] — 超出课程范围的 past-paper-only 话题
