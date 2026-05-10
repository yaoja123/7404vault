---
tags:
  - comp7404
  - philosophy-of-ai
aliases:
  - 大语言模型理解
source: "[[_Sources/Lec 6 Philosophy of AI]]"
source_pdf: "6.pdf"
---

# LLM Understanding

> LLM Understanding（大语言模型的理解问题）：今天的 LLMs 把"AI 是否真正理解"这个哲学问题从 thought experiment 变成了 daily reality。三种立场：skeptic、instrumentalist、optimist。

## Intuition 直觉

你问 ChatGPT 一个问题，它给出一个聪明、贴切的回答。它真的"理解"你的问题吗？还是只是统计上极高概率的下一个 token？这个问题在 Turing 和 Searle 的时代只是思想实验，现在变成了每天使用 AI 时的实际问题。

## Definition 定义

**三种立场**：

| 立场 | 观点 |
|------|------|
| **Skeptic（怀疑派）** | "They're just stochastic parrots（随机鹦鹉），no understanding at all." |
| **Instrumentalist（工具派）** | "If it behaves as if it understands, that's good enough for practical purposes." |
| **Optimist（乐观派）** | "Complex internal representations might count as a thin form of understanding." |

## Key Arguments 关键论点

**Skeptic 的论据**：
- LLMs 只是 next-token prediction，没有真正的 intentionality
- 可以产生看似深刻但实际无意义的输出（hallucination 是证据）
- 没有 embodied experience、没有 persistent goals

**Instrumentalist 的论据**：
- 实用层面上，"表现得像理解"就够了
- 类比：你无法证明其他人有意识，但实用上你 treat them as 有意识

**Optimist 的论据**：
- 内部表示（internal representations）可能已经 capture 了概念的深层结构
- 在足够多的 context 中正确使用概念 → [[Meaning as Use]] → thin understanding

**Lecture 强调的 limitation**：LLMs 没有 direct perception 或 embodiment，没有 persistent goals、needs 或 lived experience。

## Exam Usage 考试用法

- Short-answer：列出并解释三种关于 LLM understanding 的立场
- Essay：讨论 "Do LLMs genuinely understand language?"
- Comparison：把 LLM understanding 放在 Turing-Searle 辩论的脉络中理解

## Common Traps 易错点

- "Stochastic parrots" 不是指 LLMs"不会说话"——它们很会说话——而是指它们"不理解自己说的话"
- 不要把 behavior（行为层面的能力）和 understanding（理解）混为一谈
- Thin understanding ≠ full human understanding

## Connections 关联概念

- [[Turing Test]] — LLMs 差不多已经通过了这个行为测试
- [[Chinese Room]] — LLMs 是 Chinese Room 的现代实例吗？
- [[Syntax vs Semantics]] — LLMs 的操作本质上是 syntax 还是 semantics？
- [[Meaning as Use]] — 为 optimism 提供了哲学基础
- [[Symbol Grounding Problem]] — LLMs 的符号接地了吗？
- [[Weak AI]] vs [[Strong AI]] — LLMs 是哪一种？

## Source 来源

- [[_Sources/Lec 6 Philosophy of AI]]
