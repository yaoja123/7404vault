---
tags:
  - comp7404
  - past-paper
  - coverage-audit
---

# 2025 May Coverage Gaps

> 2025 May COMP7404 试卷 vs vault 的覆盖度分析。

## 概览 Summary

| 类别 | 数量 |
|------|------|
| Fully covered | 39 / 40 |
| Partially covered | 1 / 40（Q1.19 RLHF） |
| Missing topics | 0 |
| Out-of-scope / Past-paper-only | 0 |
| Low-confidence answers | 0 |

## 缺口详情 Gaps

### Gap 1: RLHF（Reinforcement Learning from Human Feedback）

- **Appears in（出现于）**：Q1.19
- **Question**：RLHF uses human preferences to fine-tune language models
- **Current vault status**：
  - [[Reinforcement Learning]] 覆盖了 RL 的基本概念
  - [[LLM Understanding]] 讨论了 LLM 的能力和局限
  - 没有专门的 RLHF 原子笔记或考试题型
- **Root cause**：RLHF 是 LLM 时代的 RL 应用，不在 traditional RL  syllabus 的核心范围，但在 2024-2025 成为热点
- **Suggested action**：**P2** — 可加 exam-pattern note 或标记为 past-paper-only。不是 core syllabus 的核心概念。
- **Priority**：P2（optional）
- **Audit note**：这是 2025 May 试卷中最明确的 May-specific weak spot。答案可以靠常识和 [[Reinforcement Learning]] / [[LLM Understanding]] 推出，但 vault 没有直接的 RLHF note。

### Gap 2: Perceptron activation（polish）

- **Appears in（出现于）**：Q1.13
- **Current vault status**：[[Perceptron]]、[[Perceptron vs Adaline]]、[[Linear Classifier]] 已经覆盖 threshold/step activation，并能支持 Q1.13。
- **Suggested action**：**P2 polish** — 如需更保险，可补一句 "not linear activation"，但这不是当前 May paper 的实质缺口。
- **Priority**：P2（polish）

### Gap 3: Q4 prompt-code mismatch

- **Appears in（出现于）**：Q4
- **Issue**：The prompt says there is a bug, but the displayed code appears to implement the Q-learning update correctly. `max_next_q = np.max(q_table[next_state, :])` 使用了正确的 `next_state`，与 2025 Dec 试卷中类似题目的 bug（使用了 `state`）不同。
- **Confidence**：High
- **Priority**：P2 — 作为 prompt-code mismatch 记录即可，不是 vault 知识缺口

### Process Note: Lecture-folder file touched

- **File**：`03-RL/Feature-Based Representation.md`
- **Issue**：该文件在 2025 May paper generation pass 中被修改，但该 pass 本应只更新 `_Past-Papers/` 和 `_Coverage-Audits/`。
- **Follow-up audit result**：后续 read-only audit 发现该 note 内容 coherent、source-grounded，且只是正常结构化/链接/metadata 改进。
- **Recommendation**：Keep；不需要 revert，但记录为 process violation。

## 与 2025 Dec 试卷的比较

| 方面 | 2025 Dec | 2025 May |
|------|----------|----------|
| 题目数量 | 42（20 T/F + 15 MCQ + 3大题含子题） | 40（20 T/F + 15 MCQ + 3大题 + 2小题） |
| BFS 代码 | Q3: BFS distances，3 blanks | Q3: BFS graph search path，3 blanks |
| QL 代码 | Q4: QL bug（state vs next_state） | Q4: QL code（可能正确） |
| MDP 计算 | Q5: Q-learning update 手算 | Q5: Policy evaluation update 手算 |
| ML 计算 | — | Q6: KNN classification 手算 |
| RLHF/AGI | — | Q1.19, Q1.20 涉及 LLM 相关话题 |
| Chinese Room | — | Q1.18 |

## 关联 Connections

- [[2025 May Paper Solution]] — 完整解答
- [[2025 May Question Map]] — 题目到笔记映射
- [[Coverage Gap Index]] — 跨试卷缺口汇总
- [[Out-of-Scope Topics]] — 课程范围外话题
