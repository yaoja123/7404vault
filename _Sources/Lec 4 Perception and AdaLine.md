它们都是**线性分类器 linear classifier**，也就是学一个类似： w^Tx+b=0 的 decision boundary，把两个类别分开。

这章的作用不是让你觉得它们多强，而是让你理解：
> 一个机器学习分类器到底是怎么从 data 里 update weights 的。
### Notation
 上标Sample 下标 features
 feature matrix: X in R of 150*4 => 150 个samples (row) 和 4个features(cols)
 
 
###  Adaline 和 Perceptron 最大区别：

|模型|用什么更新权重|最终预测|
|---|---|---|
|Perceptron|threshold 后的 predicted label|threshold|
|Adaline|linear activation 的连续输出|threshold|
## ML 一般 road map
![[Pasted image 20260508120930.png]]
- preprocessing: Feature selection / extraction / scaling; Feature extraction (比如图像分类里，raw pixels 不一定直接好用，可以提取 edges、textures、embeddings。); Dimensionality reduction; Sampling：Train / Test split
- Learning: 
	- Model selction(eg svm vs logistic regression)
	- Cross-validation: training set 分出一部分来 validate
	- Performance metric acc/precision/recall/f1/auc
	- Hyper param tuning
-  Evaluation and Prediction：
	- test eror：generalization error
### Note：
> **所有 preprocessing 学出来的东西，只能从 training set 学，不能从 test set 学。然后把同一套东西用到 test data 和 future new data 上。**

这一页说的例子包括 **feature scaling** 和 **dimensionality reduction**。

|Procedure|从 training set 学到的 parameter|
|---|---|
|Standardization|training mean (\mu_{\text{train}}), training std (\sigma_{\text{train}})|
|Min-max scaling|training min, training max|
|PCA / dimensionality reduction|training data 学出来的 principal components|
|Feature normalization|training set 的 normalization rule|
Step 1: 只用 training set 计算 mean/std
标准化公式是：

 $$x' = \frac{x - \mu}{\sigma}​$$

关键问题是：

>$μ$ 和 σ 从哪里来？

正确做法：

```
Step 1: 只用 training set 计算 mean/stdμ_train, σ_trainStep 2: 用 μ_train, σ_train 标准化 training setStep 3: 用同一个 μ_train, σ_train 标准化 test setStep 4: 以后来了 new data，也继续用 μ_train, σ_train
```

也就是说：$x_{\text{test}}' = \frac{x_{\text{test}} - \mu_{\text{train}}}{\sigma_{\text{train}}}$

而不是：$x_{\text{test}}' = \frac{x_{\text{test}} - \mu_{\text{test}}}{\sigma_{\text{test}}}$

---
## Perceptron Biological intituion
```
inputs → weighted sum → threshold → class output
```
类比：
- neuron 接收 input signals
- signals 被整合
- 如果累积信号超过某个 threshold，就产生 output signal
- 信号强度 由weight来决定
-
## Neuron 经历
关键区别是：
> MCP neuron 只是固定规则 （类似一个gate）；Perceptron 可以从 data 自动学习 weights。


## artificial neurons
Binary classification： z=w1​x1​+w2​x2​+⋯+wm​xm​ = > z = w^T X
 $Z >= \theta <=> Z - \theta >= 0$ // ø 就是Bias
### 做题技巧
> 画Truth table

## Perceptron Learning Rule / Weight Update
Perceptron 的训练流程：

```
1. Initialize weights
2. For each training sample x^(i):   
   a. Compute predicted output y_hat   
   b. Compare y_hat with true label y   
   c. Update weights
```
wj​:=wj​+Δwj​
Δwj​=η(y(i)−y_pred(i))x_j^(i)​ // yi - y_pred_i 是一个indicator标function

### Page 17 强调：

> 所有 weights 要同时更新，不能更新一个 weight 后马上重新算 prediction。也就是vector 运算
![[Pasted image 20260508124246.png]]
因为bias X_0  =1

## 直观感受
## 情况 3：真实 1，预测 −1

预测错了，而且应该把 sample 推向 positive class

直觉：

> 这个点本来应该是 positive，但模型分成 negative，所以我们增加 weights，让下次 $w^Tx$  更大，更容易判成 +1。 Gradient 是 2*eta x_j （positive的）
> 

## Update 和 x_j​ 成比例
>  $\Delta_w  = 2*\eta x_j$
如果某个 feature value x_j​ 很大，那么对应的 weight update 也会更大。
这也是为什么后面会讲 **feature scaling**：
如果一个 feature scale 很大，它可能会主导 update。

## Linearly Separable
### 什么叫 linearly separable？

> 如果两个 class 可以被一条直线分开，就叫 **linearly separable**。
> 	2d 一条线。 3d ->Hyperplane

> Perceptron convergence is only guaranteed if the two classes are linearly separable and the learning rate is sufficiently small.

也就是说，Perceptron 不是对所有数据都能稳定学到一个最终解。
它保证收敛需要两个条件：

```
1. 数据线性可分2. learning rate η 足够小
```
### 如果perceptron 不是 现行可分：
那就用强制加一个max epochs or torlarte # of missclassifed

## Perceptron 结构
![[Pasted image 20260508161347.png]]

## AdaLine
Adaline=ADAptive LInear NEuron

### 和 Perceptron 区别
Perceptron: 用 threshold 后的分类结果更新
Adaline: 用 threshold 前的 linear activation 更新，并最小化 SSE

## Feature Scaling

很多 ML algorithm 都需要 feature scaling，尤其是 gradient descent；如果数据服从 standard distribution，gradient descent 通常收敛更快。Standardization 之后，每个 feature 的 mean 是 0，standard deviation 是 1。
理解：
	假设两个 feature：
	
	```
	x1: 0 到 1x2: 0 到 10000
	```
	
	那么 cost surface 可能会很“狭长”：
	
	```
	w2 方向变化特别敏感w1 方向变化比较慢
	```

## 权重更新对比with perceptron
### Perceptron

$\Delta w_j = \eta(y^{(i)}-\hat y^{(i)})x_j^{(i)}$
​
它是 **每个 sample 立刻更新**，而且用的是 threshold 后的 $\hat y$​。

---

### Adaline Batch GD

$\Delta w_j = \eta \sum_i (y^{(i)}-\phi(z^{(i)}))x_j^{(i)}​$

它是 **先看完所有 training samples，把误差累加起来，再统一更新一次**。

这就是 Page 37 说的 **Batch Gradient Descent**：weight update 是 based on all samples in the training set，而不是每个 sample 后马上更新。

| 点                      | Perceptron     | Adaline Batch GD |
| ---------------------- | -------------- | ---------------- |
| error                  | (y-$\hat y$)   | (y-$\phi(z)$)    |
| output used for update | threshold 后    | threshold 前      |
| update timing          | 每个 sample 后更新  | 每个 epoch 累加后更新   |
| objective function     | 没有显式 SSE cost  | 有 SSE cost       |
| optimization           | mistake-driven | gradient descent |

## 再次声明standardization 
	可以只标准化特定feature:

![[Pasted image 20260508164722.png]]​​

----- 
剩下的就是SGD mini batch之类的
详情看这个
https://chatgpt.com/share/69fda516-5278-83ea-8ccb-92d5f442b0fa