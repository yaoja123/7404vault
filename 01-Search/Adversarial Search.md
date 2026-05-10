---
tags:
  - comp7404
  - search
aliases: ["对抗搜索"]
source: "[[_Sources/Lec 1 复习]]"
---

# Adversarial Search

> Adversarial Search（对抗搜索）是在多 agent 环境中进行的搜索——对手会对你的行动做出反应。

## Definition 定义

之前：单个 agent 找自己的路径 / 解法。
现在：**多 agent**——"我走一步，然后对手走一步。"

关键问题："如果我做 $X$，对手会如何反应？"

目标：最大化自己的 utility，而不仅仅是到达 goal state。

## Game Components 博弈组件

| Component 组件 | Meaning 含义 |
|-----------|---------|
| $s$ | Game state（游戏状态）|
| $s_0$ | Initial state（初始状态）|
| $\text{Player}(s)$ | 轮到谁走 |
| $\text{Actions}(s)$ | 合法 moves |
| $\text{Result}(s,a)$ | 执行 move 后的 state |
| $\text{TerminalTest}(s)$ | 游戏是否结束 |
| $\text{Utility}(s,p)$ | 玩家 $p$ 在 $s$ 结束时的 payoff |

## Key Properties 关键性质

- Zero-sum（零和）：MAX 得到的，就是 MIN 失去的
- Perfect information（完美信息）：双方都能看到完整状态（国际象棋可以，扑克不行）

## Exam Usage 考试用法

- 为给定的游戏 identify 出 game components
- 区分 adversarial search 和 single-agent search

## Common Traps 易错点

- Utility 是按每个玩家定义的，但在零和博弈中，MIN 的 utility = -MAX 的 utility
- Terminal utility 是已知的；非 terminal states 需要估计

## Connections 关联概念

- [[Minimax]] — 在最优对手面前的最优玩法
- [[Alpha-Beta Pruning]] — 通过剪枝加速 minimax
- [[Expectimax]] — 用于随机对手 / 环境
- [[MDP]] — adversarial search 是 MDP 思维的多 agent 扩展

## Source 来源

- [[_Sources/Lec 1 复习]]
