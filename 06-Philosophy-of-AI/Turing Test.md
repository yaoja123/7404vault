---
tags:
  - comp7404
  - philosophy-of-ai
aliases:
  - 图灵测试
  - Imitation Game
source: "[[_Sources/Lec 6 Philosophy of AI]]"
source_pdf: "6.pdf"
---

# Turing Test

> Turing Test（图灵测试）是 Alan Turing 1950 年提出的 behavior-based criterion：如果 machine 的 text responses 让 human judge 无法区分它和人类，就可以在行为层面 treat it as "thinking"。

## Intuition 直觉

Turing 绕开了"机器能思考吗？"这个难以定义的哲学问题，换成了一个可操作的测试："如果人和机器对话后分不出谁是谁，那机器的行为就等同于思考。"这就像说：如果走路像鸭子、叫声像鸭子、看起来像鸭子——那就当它是鸭子。

## Definition 定义

- **Imitation Game（模仿游戏）**：human judge 通过文字对话与两个实体交流（一个人、一台机器），判断谁是谁
- 如果 machine 的 responses **indistinguishable from a human's** → treat it as "thinking"
- Focus on **behavior**, not internal machinery

## Key Arguments 关键论点

**优点**：
- 避免了讨论神秘的"内部状态"（inner states）
- 给出 operational criterion：你能否骗过人类裁判？
- 惊人地预示了今天的 chatbots 和 LLMs

**局限**：
- 衡量的是 imitation（模仿），不是 inner understanding（内在理解）
- 可以通过 tricks、small talk、deception 来通过测试
- Passing the test ≠ having genuine beliefs、experiences 或 consciousness

## Exam Usage 考试用法

- Short-answer：什么是 Turing Test？它试图回答什么问题？
- Comparison：Turing Test vs [[Chinese Room]] —— 两者如何看待"行为"作为 evidence？
- Essay：讨论 "If an AI passes the Turing Test, should we treat it as thinking?"

## Common Traps 易错点

- Turing Test 测试的是"能不能被区分出来"，不是"回答是否准确"——可以故意犯错来显得更像人
- Turing Test 是 behavior-based —— 它不要求理解，只要求行为不可区分
- 不要把"通过图灵测试"等同于"强人工智能"

## Connections 关联概念

- [[Chinese Room]] — Searle 对行为测试的经典反驳
- [[Weak AI]] vs [[Strong AI]] — Turing Test 能否区分两者？
- [[LLM Understanding]] — 当代 LLMs 差不多已经接近通过 Turing Test
- [[Syntax vs Semantics]] — Turing Test 只测 syntax（外部行为），不测 semantics（内部理解）

## Source 来源

- [[_Sources/Lec 6 Philosophy of AI]]
