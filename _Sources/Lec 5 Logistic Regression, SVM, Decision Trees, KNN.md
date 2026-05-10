 这一讲主要讲四类 classifier：
1. **Logistic Regression**
2. **Support Vector Machine**
3. **Decision Tree**
4. **KNN**

## Train test split：
~~~python
X_train, X_test, y_train, y_test = train_test_split(  
X, y,  
test_size=0.3,  
random_state=1,  
stratify=y  
)
~~~

### Stratification
	 `stratify=y`
	这个最重要。
	它保证 train/test 里面的 class proportion 跟原始 dataset 一样。
	Iris 原始数据是：
		```
		class 0: 50class 1: 50class 2: 50
		```
	因为 test size 是 30%，所以 test set 里应该是：
		```
		class 0: 15class 1: 15class 2: 15
		```
	training set 里就是：
		```
		class 0: 35class 1: 35class 2: 35
		```

## One vs ALL
OvR 把多分类拆成多个“一类 vs 其他所有类”的二分类器，最后选 confidence 最大的那个类。（page 10 sk default）

## sklearn 算 acc
| 写法                               | 特点                     |
| -------------------------------- | ---------------------- |
| `accuracy_score(y_test, y_pred)` | 先手动 predict，再算 metric  |
| `ppn.score(X_test_std, y_test)`  | 直接让 model 自己算 accuracy |
| (y_test != y_pred).sum()/total   | Old School             |

## decision region ploting 看课本

## Perceptron的缺点
Perceptron only converges if the data is linearly separable.
If classes overlap or cannot be separated by a linear boundary, it may not converge.

# Logistics Regression
二分类；非回归
logit： 赔率的对数
赔率 = p / (1-p) 如0.8/0.2 = 4 -> class1的可能性是 class 0 的四倍
logit 函数作用 将 0-1 scale到 R
![[Pasted image 20260509145236.png]]
## Sigmoid ： Inverse of logit
![[Pasted image 20260509145331.png]]
将实数压到Probability

## 逻辑回归
> Logistic regression 假设 features 和 **log-odds** 之间是 linear relationship。

![[Pasted image 20260509145726.png]]

## Adaline Vs Losgitic regresion

都算了 W^T X
activation: ada 用了 linear activation || Log‘ 用了 sigmoid
output：  连续的score || probab.
Cost func: SSE || negative/ log loss

## Sigmoid output meaning:
Prob of a sample i belongs to a specific class label, say class 1;
如果是binary class的话:
p(y|x,w) = 1- p(y'|x,w);
最后pred的时候再看 threshold

## Sigmoid 的权重学习
Cost function
P(y∣x;w)=ϕ(z)^y(1−ϕ(z))^1−y; y in {0,1} 
=> Loss Function  = ∏ P(y_i|x:w)
=> 不好算 用log likely hood （这个也叫log loss/ binary cross-entropy）
![[Pasted image 20260509151847.png]]


> Logistic Regression 虽然输出 probability，但它本质上仍然是 linear classifier，除非你加 nonlinear features / kernel-like transformation。

## logistic regression code-wise
| Method             | Output         | Example              |
| ------------------ | -------------- | -------------------- |
| `predict_proba(X)` | 每个 class 的概率   | `[0.01, 0.20, 0.79]` |
| `predict(X)`       | 最终 class label | `2`                  |
>axis=0: column-wise
axis=1: row-wise

## high var and high bias
overfit -》 high var too complex
underfit -》high bias too simple

|情况|Training error|Validation/Test error|问题|
|---|--:|--:|---|
|Good fit|low|low|合理|
|Overfitting|low|high|model too complex|
|Underfitting|high|high|model too simple|
## Regularization： compensate for overfit
惩罚exrtreme weights regularization 可以：
1. reduce overfitting
2. handle collinearity
3. filter noise
4. make model simpler / more stable
*NOTE:* ```
~~~
regularization + gradient-based model 通常都需要 standardization
make sure everyone is comparable on the same scale
~~~
##  L2 regularization
 u know

## Sklearn , C
C = 1/$\lambda$ 

|       (C) |       ($\lambda$) | Regularization | Model        |
| --------: | ----------------: | -------------- | ------------ |
| large (C) | small ($\lambda$) | weak           | more complex |
| small (C) | large ($\lambda$) | strong         | simpler      |

# SVM
SVM 是一个很经典、很强的 classifier。

| Model      | 核心目标                              |
| ---------- | --------------------------------- |
| Perceptron | minimize misclassification errors |
| SVM        | maximize margin                   |
**Margin** 是：
> separating hyperplane 和离它最近的 training samples 之间的距离。
> 这些点叫support vector： 支撑了 decision boundary
~~~
positive class 在街道一边
negative class 在街道另一边
街道中间线 = decision boundary
街道边缘上的点 = support vectors
~~~
Margin 越大说明模型月robsut； 太近的话说明模型对noise敏感

## Large Margin Classification
只有 support vectors 决定 boundary  
远离 margin 的点不会改变 boundary

## SVM 中间的推导略

## SVM Optimization
> maximizing $2/\lVert w\rVert$ is equivalent to minimizing ||w||.

![[Pasted image 20260509160949.png]]

这个constraint确保了正确分类
## SVM的scaling problem
因为是margin bases： sensitive to feature scale

## Hard vs Soft svm
### Soft 多了一个 slack variable
Hard只允许linear separable，有outlier就会很受影响
### SK 的 C of SVM
![[Pasted image 20260509161606.png]]
C控制有多在意violation； C越大，惩罚越高

|比较|Hard Margin SVM|Soft Margin SVM|
|---|---|---|
|是否允许错误|不允许|允许一些 violation|
|是否需要线性可分|需要|不需要完全线性可分|
|对 outlier|很敏感|更 robust|
|Constraint|(y^{(i)}(w^Tx^{(i)}+w_0)\ge 1)|(y^{(i)}(w^Tx^{(i)}+w_0)\ge 1-\xi^{(i)})|
|新参数|无|(C), (\xi)|

## Kernel SVM

> 把原始数据映射到更高维空间，在高维空间里可能就线性可分了。
详见7013

# Decision Tree
Decision Tree 的核心特点：
> **Interpretability 很强。**

它会不断问一系列问题，把数据一步步分开。

## DT 怎么learn
Decision Tree 学习的过程就是：
> 找一个 feature 和 threshold，让 split 后的子节点尽量 “pure”。
~~~
At each node:  
	try possible splits  
	compute impurity reduction  
	choose split with maximum information gain  
	repeat until stopping condition
~~~
### 何为pure
node里面label全是一类
反之就是 ***Impure**
## 如何决定 **问** ** 什么问题
- measure impurity of a node
- measure 多少 impurity 减少了 after splitt
### Impurity
一个node有多, Usual Measurement: Gini Impurity/ entropy/ classification error
### Info gain

## Gini Impurity
I_G(Nod) = 1 - (freq of class label )^2

## Info gain 
 = I_parent - (N_leftChild/N_parent)* I_leftChild - (N_rghtChild/N_parent)* I_rightChild

# DT split 套路
1. 数 parent node 每个 class 有几个
2. 算 parent Gini
3. 按某个 split 分成 left/right child
4. 分别算 child Gini
5. 算 weighted child impurity
6. IG = parent impurity - weighted child impurity
7. 选 IG 最大的 split

## Classification Error： 另一种 Impurity
I = 1 - max（freq）
Pruning 挺好用，但是growth的试手不太好用，因为对class probability 的变化不够敏感

# RF
> 很多棵 Decision Trees 的 ensemble。

单树： high var， overfit

Random Forest 的想法是：

```
训练很多棵不同的 deep trees
让它们投票用，平均效果降低 variance
```


### With Replacement
就是有放回的

### RF训练

for k times:
	bootstrap size n的数据集
	对这个bootstrp sample 生成一个DT with 有一层随机性：
>	不是每次都在所有 features 里找最佳 split  
	而是先随机挑一小部分 features  
	再在这部分里面找 best split
Vote

### 核心思想
每棵树都有差异了，组合起来更稳定

### 抽象大小
smaller bootstrap sample → more diversity, less overfitting, but possibly lower performance
larger bootstrap sample → trees more similar, may overfit more
# KNN
1. Choose k and a distance metric
2. For a new sample, find its k nearest training samples
3. Use majority vote to assign class label
- Memory Based algo
- prediction 慢， train块
- store cost高

## chosing K
K小： 容易overfit， train error低，test高
k大： 容易underfit ： local structure 被抹平   boundary 太 smooth   high bias
## Scaling
KNN特别需要 Scaling；因为distance 很有差距


## Curse of Dimension
### 直觉解释

在低维空间，比如 2D：

```
点之间还比较近nearest neighbor 真的可能是相似样本
```

但在高维空间，比如 1000D：

```
所有点都变得很远“最近”的 neighbor 也不一定真的相似
```

所以 KNN 在高维数据上容易 overfit / 表现变差。

|点|KNN|
|---|---|
|训练方式|lazy / memory-based|
|预测方式|找最近 (k) 个 neighbors，多数投票|
|关键参数|`n_neighbors`, distance metric, `p`|
|需要 scaling 吗|需要，尤其 Euclidean distance|
|(k) 小|high variance / overfitting|
|(k) 大|high bias / underfitting|
|优点|简单，加入新数据很方便|
|缺点|预测慢，存储大，高维下受 curse of dimensionality 影响|

---
## Lecture 5 总结：考试版总复习

这一讲主线是：从 sklearn workflow 开始，依次讲 **Logistic Regression、SVM、Decision Tree、Random Forest、KNN**。Lecture 的 outline 一开始就说明这章目标是用 sklearn 学更 robust 的 classifiers，并比较它们的 strengths / weaknesses。

---

# 1. sklearn 标准流程

几乎所有 classifier 都是这个套路：

```python
model = Classifier(...)
model.fit(X_train, y_train)
y_pred = model.predict(X_test)
acc = model.score(X_test, y_test)
```

完整 pipeline：

```text
load data
→ choose X, y
→ train_test_split(..., stratify=y)
→ StandardScaler fit on train only
→ fit model
→ predict test
→ accuracy_score / score
```

考试容易问：

```text
fit      = train model
predict  = output predicted labels
score    = default accuracy for classifiers
stratify = preserve class proportions
```

---

# 2. Logistic Regression

## 核心直觉

虽然名字叫 regression，但它是 classification model。

它做的是：

```text
linear score z = w^T x + b
→ sigmoid(z)
→ probability P(y=1|x)
→ threshold / argmax
```

必须记公式：

[  
\phi(z)=\frac{1}{1+e^{-z}}  
]

[  
\log\frac{p}{1-p}=w^Tx+b  
]

所以 logistic regression 其实是：

> features 和 **log-odds** 之间是 linear relationship。

---

## Cost function

Logistic Regression 最大化 likelihood，等价于最小化 negative log-likelihood / log loss：

[  
J(w)=-  
\sum_i  
\left[  
y^{(i)}\log(\phi(z^{(i)}))  
+  
(1-y^{(i)})\log(1-\phi(z^{(i)}))  
\right]  
]

直觉：

```text
真实 y=1，但预测概率接近 0 → huge loss
真实 y=0，但预测概率接近 1 → huge loss
```

---

## `predict_proba`

```python
lr.predict_proba(X_test_std)
```

输出：

```text
n_samples × n_classes probability matrix
```

每一行加起来是 1。最终 prediction 等价于：

```python
np.argmax(lr.predict_proba(X), axis=1)
```

---

## Regularization 和 C

L2 regularization：

[  
J(w)=\text{log loss}+\frac{\lambda}{2}\lVert w\rVert^2  
]

sklearn 里用 (C)，而且：

[  
C=\frac{1}{\lambda}  
]

所以：

```text
C 大 → regularization 弱 → model 更复杂 → 容易 overfit
C 小 → regularization 强 → model 更简单 → bias 更高
```

Lecture 也强调 LogisticRegression 里的 (C) 是 regularization parameter (\lambda) 的 inverse。

---

# 3. SVM

## 核心直觉

Perceptron 只想分对：

```text
minimize misclassification
```

SVM 想分对的同时 margin 最大：

```text
maximize margin
```

Support vectors 是离 decision boundary 最近的点，它们决定最终 hyperplane。Lecture 明确说 SVM 的 margin 是 separating hyperplane 和最近 training samples 的距离，这些最近点就是 support vectors。

---

## Hard-margin SVM

Decision boundary：

[  
w^Tx+w_0=0  
]

Decision rule：

[  
w^Tx+w_0\ge 0 \Rightarrow positive  
]

Hard-margin constraint：

[  
y^{(i)}(w^Tx^{(i)}+w_0)\ge 1  
]

Margin width：

[  
\frac{2}{\lVert w\rVert}  
]

所以 maximize margin 等价于：

[  
\min \frac{1}{2}\lVert w\rVert^2  
]

---

## Hard margin 的问题

```text
1. only works if data is linearly separable
2. sensitive to outliers
```

Lecture 在 hard vs soft margin 部分明确列出这两个问题。

---

## Soft-margin SVM

引入 slack variable：

[  
\xi^{(i)}\ge 0  
]

constraint 变成：

[  
y^{(i)}(w^Tx^{(i)}+w_0)\ge 1-\xi^{(i)}  
]

objective：

[  
\min_{w,\xi}  
\frac{1}{2}\lVert w\rVert^2+C\sum_i\xi^{(i)}  
]

(C) 控制 penalty：

```text
C 大 → mistake penalty 大 → 更努力 fit training data → variance 高
C 小 → mistake penalty 小 → margin 更宽 → bias 高，variance 低
```

Lecture 也说 decreasing (C) increases bias and lowers variance。

---

## Kernel SVM

Linear SVM 只能线性分割。Kernel SVM 的核心是：

```text
原空间非线性不可分
→ 映射到高维空间
→ 高维空间线性可分
→ 投回原空间就是 nonlinear boundary
```

Lecture 写的是通过 nonlinear combinations / mapping function (\phi) 把数据投影到更高维空间，使其变得 linearly separable。

考试说法：

> Kernel SVM handles nonlinear classification by implicitly mapping data into a higher-dimensional feature space.

---

# 4. Decision Tree

## 核心直觉

Decision Tree 是一系列 questions：

```text
Is petal width <= 0.75?
Is diameter >= 3?
Is color == yellow?
```

优点是 **interpretable**。Lecture 明确说 decision tree attractive when we care about interpretability，并通过一系列 questions 分类。

---

## 怎么 split？

每个 node 选择让 **Information Gain 最大** 的 split。

流程：

```text
1. 算 parent impurity
2. split 成 children
3. 算 child impurity
4. 加权平均 child impurity
5. IG = parent impurity - weighted child impurity
6. 选 IG 最大的 split
```

---

## Gini impurity

[  
Gini(t)=1-\sum_i p(i|t)^2  
]

直觉：

```text
Gini = 0 → pure node
Gini 越大 → 越 mixed
```

Lecture 的水果例子里，`diameter >= 3` 的 split 最后 Information Gain 是 0.376。

---

## Information Gain

[  
IG(D_p,f)=I(D_p)-\sum_j\frac{N_j}{N_p}I(D_j)  
]

Binary tree：

## [  
IG=  
I(D_p)

## \frac{N_L}{N_p}I(D_L)

\frac{N_R}{N_p}I(D_R)  
]

---

## Classification Error

[  
I_E(t)=1-\max_i p(i|t)  
]

考试重点：

```text
classification error useful for pruning
but not recommended for growing tree
because less sensitive to class probability changes
```

Lecture 原话就是这个意思。

---

## Overfitting

Decision Tree 如果一直 split 到 leaves pure，会很容易 overfit。

常见控制方法：

```python
DecisionTreeClassifier(max_depth=4)
```

记：

```text
max_depth 小 → simpler tree → less overfitting
max_depth 大 → more complex tree → possible overfitting
```

---

# 5. Random Forest

Random Forest = many decision trees ensemble。

Lecture 说 random forest 是多个 high-variance decision trees 的 average，用来获得更 robust model、更好 generalization，并减少 overfitting。

---

## Random Forest 创建流程

```text
1. Bootstrap sample with replacement
2. Grow one decision tree
3. At each node, randomly select d features
4. Choose best split among those d features
5. Repeat k times
6. Majority vote
```

Lecture 的 Random Forest Creation slide 正是这个流程。

---

## Bootstrap size

```text
bootstrap size 小：
trees diversity ↑
overfitting ↓
but overall performance may drop

bootstrap size 大：
trees more similar
may fit original training set too closely
overfitting ↑
```

---

# 6. KNN

## 核心算法

KNN 三步：

```text
1. choose k and distance metric
2. find k nearest neighbors
3. majority vote
```

Lecture 的 KNN Algorithm slide 就是这三步。

---

## KNN 特点

KNN 是：

```text
memory-based
lazy learning
instance-based
```

它没有真正训练 weights，而是存下 training data。

优点：

```text
新 training data 来了，直接加入即可
```

缺点：

```text
prediction cost grows with training set size
storage cost high
```

Lecture 也明确说 KNN 的 prediction complexity 在 worst case 下随 training samples 线性增长，而且不能 discard training samples。

---

## k 的影响

```text
k 小 → high variance → overfitting
k 大 → high bias → underfitting
```

所以 (k) 是 KNN 最重要的 hyperparameter。

---

## Distance metric

Minkowski distance：

[  
d(x,x')=  
\left(  
\sum_j |x_j-x'_j|^p  
\right)^{1/p}  
]

```text
p = 2 → Euclidean distance
p = 1 → Manhattan distance
```

Lecture 也说 Minkowski 是 Euclidean 和 Manhattan 的 generalization。

---

## Curse of Dimensionality

KNN 在高维下容易出问题：

```text
dimension 增加
feature space becomes sparse
nearest neighbors may still be far away
prediction unreliable
```

解决：

```text
feature selection
dimensionality reduction
```

Lecture 也明确提到 KNN susceptible to overfitting due to curse of dimensionality，并建议 feature selection / dimensionality reduction。

---

# 7. Classifier 横向对比

|Model|Boundary|Scaling?|主要优点|主要缺点|
|---|---|---|---|---|
|Perceptron|linear|yes|simple|non-separable 时不收敛|
|Logistic Regression|linear|yes|probability output, interpretable weights|linear boundary|
|SVM linear|linear|yes|max margin, robust|参数 (C) 要调|
|Kernel SVM|nonlinear|yes|handles nonlinear data|slower, harder to interpret|
|Decision Tree|nonlinear piecewise|usually no|interpretable|overfitting|
|Random Forest|nonlinear ensemble|usually no|reduces variance|less interpretable|
|KNN|nonlinear local|yes|simple, no real training|slow prediction, high-dimensional bad|

---

# 8. 最可能考试题型

## A. sklearn code 题

会让你写或解释：

```python
train_test_split(..., stratify=y)
StandardScaler()
fit()
predict()
score()
accuracy_score()
```

重点：

```text
StandardScaler 只 fit training set
然后 transform train 和 test
```

---

## B. Logistic Regression 题

可能问：

```text
sigmoid 是什么？
logit 是什么？
predict_proba 输出什么？
C 变大/变小有什么影响？
```

必背：

```text
C small = stronger regularization
C large = weaker regularization
```

---

## C. SVM 题

可能问：

```text
support vectors 是什么？
margin 是什么？
hard margin vs soft margin
slack variable 是什么？
C 怎么影响 bias/variance？
```

必背：

[  
\text{margin}=\frac{2}{\lVert w\rVert}  
]

---

## D. Decision Tree 手算题

最可能考：

```text
Gini
Information Gain
选哪个 split
```

模板：

```text
parent Gini
→ left/right Gini
→ weighted child impurity
→ IG
→ choose max IG
```

---

## E. KNN 概念题

可能问：

```text
k 小 vs k 大
为什么要 standardization
curse of dimensionality
Minkowski p=1/p=2
```

必背：

```text
k small → overfit
k large → underfit
Euclidean distance needs scaling
```

---

# 最后压缩版

```text
Logistic Regression:
linear score + sigmoid probability + log loss + regularization C

SVM:
maximum margin; support vectors determine boundary; soft margin uses slack; C controls penalty

Decision Tree:
ask questions; split by max information gain; Gini measures impurity; deep trees overfit

Random Forest:
many bootstrapped trees + random feature subsets + majority vote; reduces variance

KNN:
store data; classify by nearest-neighbor vote; k and distance matter; scaling and dimensionality are critical
```

Lecture 5 到这里就过完了。下一个最有效的复习方式是做一轮 **Lecture 5 exam-style questions**，尤其是 SVM 参数判断、Gini/IG 手算、sklearn pipeline code。