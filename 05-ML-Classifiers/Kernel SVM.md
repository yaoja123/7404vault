---
tags:
  - comp7404
  - ml-classifiers
aliases: ["核SVM", "核方法"]
source: "[[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]"
---

# Kernel SVM

> 把数据映射到更高维的空间（在那里数据变得线性可分），而不需要显式地计算这个映射。

## Definition 定义

```
原始空间（线性不可分）
→ 通过 φ(x) 映射到高维空间
→ 在高维空间找到线性分类器
→ 投影回去 → 原始空间中得到非线性边界
```

## Key Idea 核心思想

**Kernel trick（核技巧）**：用 kernel function $K(x, x')$ 计算高维空间中的内积 $\phi(x)^T \phi(x')$——完全不需要显式计算 $\phi(x)$。

## Key Properties 关键性质

- 能够处理 non-linear decision boundaries
- 比 linear SVM 计算成本更高
- 常用 kernels：RBF（高斯核）、polynomial（多项式核）
- 比 linear SVM 更难解释

## RBF Gamma 调参

RBF kernel 的 $\gamma$ 控制单个 training point 的影响范围：

- $\gamma$ 太小 → influence 很宽，decision boundary 太平滑，容易 underfit
- $\gamma$ 太大 → influence 很窄，boundary 很弯，容易 overfit
- 如果 RBF SVM underfits，通常 increase $\gamma$ 或 increase [[C Parameter]]

## Exam Usage 考试用法

- 解释为什么需要 kernel（数据非线性）
- 指出 kernel SVM 仍然是 "linear" 的——只是在一个不同的空间里
- 判断 RBF SVM underfit / overfit 时应该如何调 $\gamma$ 和 $C$

## Common Traps 易错点

- Kernel SVM 如果用错了 kernel/参数也可能 overfit
- Kernel 的选择很重要——RBF 是一个好的默认选择，但不总是最优的
- $\gamma$ 和 $C$ 都会影响 model complexity，但含义不同：$\gamma$ 控制 local influence，$C$ 控制 margin violations 的惩罚

## Connections 关联概念

- [[SVM]] —— linear SVM 就是 kernel SVM 在 $K(x,x') = x^T x'$ 时的特例
- [[Linearly Separable]] —— kernel 让原本不可分的数据变得可分
- [[C Parameter]] —— RBF SVM 调参时常与 $\gamma$ 一起考虑
- [[Decision Tree]] —— 另一种处理非线性边界的方法

## Source 来源

- [[_Sources/Lec 5 Logistic Regression, SVM, Decision Trees, KNN]]
