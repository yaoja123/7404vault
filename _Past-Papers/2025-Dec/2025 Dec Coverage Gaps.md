---
tags:
  - comp7404
  - past-paper
  - coverage-audit
---

# 2025 Dec Coverage Gaps

> 2025 Dec COMP7404 试卷 vs vault 知识网络的覆盖度审计。

## 概览 Summary

| 类别 | 数量 |
|------|------|
| Fully covered（完全覆盖） | 40 / 42 |
| Partially covered（部分覆盖） | 2 / 42 |
| Missing topics（缺失） | 0 |
| Out-of-scope（超出课程） | 0 |
| Low-confidence answers | 0 |

## 缺口详情 Gaps

### Gap 1: Minimax 的 affine transformation 不变性

- **Appears in（出现于）**：Q1.7
- **Question**：Adding constant to all terminal utilities does not change minimax optimality
- **Current vault status（当前 vault 状态）**：
  - [[Minimax]] 覆盖了 minimax 的基本比较逻辑（MAX takes max, MIN takes min）
  - 但没有显式说明 "adding a constant to all terminal utilities does NOT change the optimal decision"
- **Root cause（原因）**：Notes 强调"minimax 依赖 max/min 比较运算"，但没有显式点出 "relative ordering 不变所以 strategy 不变"这一 inference
- **Suggested action（建议操作）**：Strengthen [[Minimax]] — 在 Key Properties 中添加：
  > Adding a constant to all terminal utilities does NOT change the optimal minimax decision — only the relative ordering matters, and max/min operations are invariant under uniform shifts.
- **Suggested links**：[[Minimax]]、[[Minimax Alpha-Beta Pruning]]
- **Priority（优先级）**：**P1**（常见 T/F 考点）

---

### Gap 2: Perceptron 激活函数不可微

- **Appears in（出现于）**：Q1.14
- **Question**：The Perceptron uses a differentiable activation function → gradient descent
- **Current vault status（当前 vault 状态）**：
  - [[Perceptron]] 提到 output 用 sign(z)（step function），但未显式说 "step function is NOT differentiable"
  - [[Perceptron vs Adaline]] 对比表提到 Adaline 用 "differentiable cost function"，间接暗示 Perceptron 不是
  - 但缺乏一句明确的 "Perceptron cannot use gradient descent because its activation is non-differentiable"
- **Root cause（原因）**：这个对比点是 Perceptron/Adaline 区别的核心，但没有用一行显式声明
- **Suggested action（建议操作）**：Strengthen [[Perceptron]] — 在 Key Properties 中添加：
  > The step/threshold activation function is **not differentiable**. Perceptron uses a mistake-driven update rule, not gradient descent. This is a key difference from [[Adaline]] and [[Logistic Regression]].
  > 同时在 [[Perceptron vs Adaline]] 的对比表中加入一行 "Differentiable?" — Perceptron: No / Adaline: Yes
- **Suggested links**：[[Perceptron]]、[[Adaline]]、[[Perceptron vs Adaline]]、[[Perceptron Weight Update]]
- **Priority（优先级）**：**P1**（常见 T/F 考点，经常考）

---

## P2 建议（可选优化，不影响答题）

| 建议 | 说明 |
|------|------|
| 为 [[Search Problem]] 添加 "successor function" 别名 | Q2.4 使用了 "successor function" 术语，vault 中用 "transition model" |
| 在 [[Linear Classifier]] 中添加 "bias term" 专题段落 | Q2.7 专门问 bias term，目前分散在多个 note 中 |

## 已确认无需修改

以下考点 vault 已有充分覆盖，经过 audit 确认无需改动：

- All Search T/F and MCQ（Q1.1-1.8, Q2.4, Q2.8, Q2.12, Q2.14, Q2.15）
- All MDP T/F and MCQ（Q1.9-1.10, Q2.6）
- All RL T/F and MCQ（Q1.11-1.13, Q2.2-2.3）
- All ML Classifier T/F and MCQ（Q1.15-1.20, Q2.1, Q2.5, Q2.7, Q2.9-2.11, Q2.13）
- All Big Questions（Q3 BFS, Q4 Q-learning bug, Q5 Q-learning calc）

## 关联 Connections

- [[2025 Dec Paper Solution]] — 完整解答
- [[2025 Dec Question Map]] — 题目到笔记映射
- [[Coverage Gap Index]] — 跨试卷的缺口汇总
- [[Out-of-Scope Topics]] — 课程范围外的话题

## 来源 Source

Audit based on vault inspection and [[_Sources/Lec 6 Philosophy of AI|Lec 1-6 source notes]].
