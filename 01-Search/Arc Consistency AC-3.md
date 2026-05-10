---
tags:
  - comp7404
  - search
aliases: ["AC-3", "弧一致性 AC-3"]
source: "[[_Sources/Lec 1 复习]]"
---

# Arc Consistency AC-3

> AC-3（Arc Consistency，弧一致性算法）是一个 constraint propagation 算法，强制所有变量对之间满足 arc consistency。

## Definition 定义

弧 $X_i \rightarrow X_j$ 是 **consistent** 的当且仅当：对 $\text{Domain}(X_i)$ 中的每个值，$\text{Domain}(X_j)$ 中至少存在一个值满足约束。

## AC-3 Algorithm AC-3 算法

```python
queue = all arcs in CSP

while queue not empty:
    take one arc Xi -> Xj

    if revise(Xi, Xj) removes values from Domain(Xi):
        if Domain(Xi) is empty:
            return failure

        for each neighbor Xk of Xi, except Xj:
            add arc Xk -> Xi back to queue

return success
```

**revise(Xi, Xj)**：对 Domain(Xi) 中的每个值，检查 Domain(Xj) 中是否有某个值能满足约束。如果没有，就从 Domain(Xi) 中移除该值。

## Key Properties 关键性质

- 为什么要排除 Xj 重新入队？Xi 的 domain 是因为 Xj 才变化的——不需要立即重新检查 Xj
- 如果 Xi 丢失了值，Xi 的所有 **其他** 邻居都需要重新检查它们与 Xi 的一致性
- 空 domain → CSP 无解

## Exam Usage 考试用法

- 在小型 CSP 上一步步 trace AC-3
- 解释为什么 domain 变化时需要把邻居重新入队

## Common Traps 易错点

- 忘记在 domain 变化时将邻居 **加回** queue
- 把 Xj 加回 queue（浪费，不算错但不高效）
- 混淆弧的方向：Xi → Xj 意味着"每个 Xi 的值都必须能在 Xj 中找到一个合作伙伴"

## Connections 关联概念

- [[CSP]] — AC-3 在 CSP 中强制一致性
- [[Forward Checking]] — FC 只有一步；AC-3 通过整个图传播
- [[Backtracking Search]] — AC-3 可在 backtracking 之前 / 期间使用，实现更强的剪枝
- [[MRV Degree Heuristic LCV]] — AC-3 通过缩小 domains 让 MRV 更精确

## Source 来源

- [[_Sources/Lec 1 复习]]
