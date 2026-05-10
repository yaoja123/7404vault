---
tags:
  - comp7404
  - linear-classifiers
aliases: ["线性可分"]
source: "[[_Sources/Lec 4 Perception and AdaLine]]"
---

# Linearly Separable

> Linearly Separable（线性可分）指的是两个类别可以用一条直线（二维）或一个 hyperplane（高维）完美分开。

## Definition 定义

一个数据集是 linearly separable 的，当且仅当存在 weight vector $w$ 和 bias $b$ 使得：
- $w^T x^{(i)} + b > 0$ 对所有属于类别 +1 的样本成立
- $w^T x^{(i)} + b < 0$ 对所有属于类别 −1 的样本成立

## Key Properties 关键性质

- [[Perceptron]] 的收敛**只**在数据 linearly separable 时才得到保证
- 现实中的大部分数据**不是** linearly separable 的
- 应对方法：[[Kernel SVM]]、polynomial features、neural networks

## Exam Usage 考试用法

- 观察 2D 散点图，判断两个类别是否 linearly separable
- 说明 Perceptron 的收敛条件

## Common Traps 易错点

- "Linearly separable" 描述的是数据本身，不是模型
- 添加 nonlinear features 可以让原本不可分的数据变得可分（例如 $x_3 = x_1^2 + x_2^2$）

## Connections 关联概念

- [[Perceptron]] — 要收敛必须要求数据 linearly separable
- [[SVM]] — Hard-margin SVM 也要求线性可分；soft-margin 则不要求
- [[Kernel SVM]] — 通过 high-dimensional mapping 处理非线性的数据

## Source 来源

- [[_Sources/Lec 4 Perception and AdaLine]]
