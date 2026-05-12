
----
Direct Evaluation 太慢
↓
想用 Lecture 2 的 Bellman / Policy Evaluation
↓
但 RL 不知道 T 和 R
↓
所以用 sample 来近似 Bellman update
↓
得到 Temporal Difference Learning

---

## RL Basic Idea
![[Pasted image 20260507150612.png]]
~~~
Agent --action a--> Environment
Agent <--state s, reward r-- Environment
~~~
agent 要通过尝试和反馈学习，不是提前知道答案。
- agent 收到的是 **reward feedback**
- utility 由 reward function 定义
- 目标是最大化 **expected rewards**
- 所有学习都来自 **observed samples of outcome**

### MDP & RL？
- 依旧assume MDP 和 寻找policy
- new: 不知道 trainsition pr 和 reward 《- 因为不知道actions的实际作用
- 要自个尝试actions 来得出自己的⌚

## offline = MDP,  online  =  R L
offline = agent还行动，就可以用模型想清楚后果
online = agent 要真的试错才能知道actions

## Model Based  Learning
虽然不知道MDP， 但可以用过去的经验估计一个MDP
步骤
	Step 1: Learn empirical MDP model
	Step 2: Solve learned MDP
T_pred (s,a,s') = count(s,a,s') / count(s,a)

遇到 Model-Based Learning 题：

```
1. 固定一个 (s,a)2. 数它一共出现几次3. 数每个 s' 出现几次4. T̂ = 次数 / 总次数5. R̂ = 对应 transition 的 reward
```

# Model Free Learning

```
Model-Based:先学 T̂ 和 R̂，再解 MDP
Model-Free:不显式学 T̂ / R̂，直接从经验里估 V 或 Q
```

## Passive RL
|Lecture 2 Policy Evaluation|Passive RL|
|---|---|
|已知 T 和 R|不知道 T 和 R|
|用 Bellman equation 算|通过实际 sample 学|
|offline planning|online experience|
## Direct Evaluation
给定一个 fixed policy π  
不知道 transition T  
不知道 reward R  
目标：估计 Vπ(s)
> 如果我一直按照这个 policy π 走，从每个 state 出发，长期平均能拿到多少 reward？

## page 18 例子
### Page 18：Direct Evaluation 例子

给定 policy 和 4 个 episodes，`γ = 1.0`。

### Episode 1

```
B → C reward -1C → D reward -1D → exit reward +10
```

所以：

```
Return(B) = -1 -1 + 10 = 8Return(C) = -1 + 10 = 9Return(D) = 10
```

Episode 1 给出：

```
B: 8C: 9D: 10
```

---

### Episode 2

和 Episode 1 一样：

```
B: 8C: 9D: 10
```

---

### Episode 3

```
E → C reward -1C → D reward -1D → exit reward +10
```

所以：

```
Return(E) = -1 -1 + 10 = 8Return(C) = -1 + 10 = 9Return(D) = 10
```

---

### Episode 4

```
E → C reward -1C → A reward -1A → exit reward -10
```

所以：

```
Return(E) = -1 -1 -10 = -12Return(C) = -1 -10 = -11Return(A) = -10
```

---

### Page 18 输出 values 怎么来的

把每个 state 的 observed returns 平均：

```
A: only -10B: 8, 8C: 9, 9, 9, -11D: 10, 10, 10E: 8, -12
```

所以：

```
V(A) = -10V(B) = 8V(C) = (9 + 9 + 9 - 11) / 4 = 4V(D) = 10V(E) = (8 - 12) / 2 = -2
```

这就得到 slide 上的结果：

```
A = -10B = 8C = 4D = 10E = -2
```


## pros and cons with Direct Evaluation

### Pros

**1. Simple / easy to understand**  
就是：
```
Vπ(s) = average observed return from s
```
每次看到 state `s`，记录从 `s` 开始到 episode 结束的 return，然后平均。
**2. Model-free**  
不需要知道：
```
T(s,a,s') 或 R(s,a,s')
```
所以适合 RL setting：环境模型未知，只靠 samples 学。
**3. Eventually correct**  
如果每个 state 被访问足够多次，sample average 会趋近真实 expected return。

---
### Cons
**1. Does not use state connections**  
不会利用：
```
B -> CE -> C
```
这种结构关系。
它不会自动用：
```
V(B) ≈ r + γV(C)
```
来更新 B。
**2. Each state learned separately**  
B、C、E 都各自靠自己的 complete returns 平均，信息不会从 C 传回 B/E。
**3. Slow / sample inefficient**  
必须等完整 episode 结束，而且每个 state 都要很多 samples，所以学习慢。

## Policy Evalution 能用 在direct eval上吗

fixed policy bellman:V_{k+1}^π(s)
= Σ_{s'} T(s, π(s), s') [ R(s, π(s), s') + γ V_k^π(s') ]

他exploit了 s --π(s)--> s'
### 关键动机

比如上一页的例子里：

```
B -> C 
E -> C
```

Direct Evaluation 会把它们分开学：

```
B 靠 B 自己的 returns 平均E 靠 E 自己的 returns 平均C 靠 C 自己的 returns 平均
```

但 policy evaluation 会说：

```
V(B) 应该和 V(C) 有关V(E) 应该和 V(C) 有关
```

也就是用 Bellman backup：

```
V(s) ← expected [ r + γV(s') ]
```

这比 Direct Evaluation 更聪明，因为它可以把 successor state 的信息往前传。

***但是Policy Eval 需要 Model 而我们没有***


## Sample based policy Evaluation
既然不知道真的Trainsition  -》 可以 average （sample 1 ...n)  然后assign 给 Vpi(s)
但是在RL 很多时候不能无条件的回退到前置条件， 很多时候变了就是变了

## Temporal Difference Learning
Idea： Learn from every thing
fixed policy想学的东西：Vπ(s) = 从 state s 出发，按照 π 走，未来能拿到的 expected discounted reward
Sampler: r + γVπ(s'). // one-step return estimate 一步真实 reward + 后面用当前 value estimate 代替”

### TD 的function和 原bell man的关系
原Bellman
	Vπ(s) = Σ_s' T(s,π(s),s') [ R(s,π(s),s') + γVπ(s') ]
	>对所有可能的下一状态 `s'`，按概率加权平均。
TD:
	Vπ(s)←(1−α)Vπ(s)+α(r+γVπ(s′))
	>不知道T 分布，只能做 one sample-based approx：
	>	实际只发生了一个s’ 那就用这个此发生的做一次sample：
	>	实际上还是一个 expectation
HOW it work：
	IF某个 `s'` 很可能发生，它自然会在经验里出现很多次；  
	如果某个 `s'` 不常发生，它出现次数少。
	所以长期来看，很多 TD sample 的平均会接近 Bellman expectation。
## TD Value learning 的限制
本质是上是个 model free policy evaluation
但是  不能得到 policy 因为 pi(s) = argmax Q(s,a)， which 也许要知道 T 和 R
idea:  learn Q-values, 而不是value

## TD和 Direct Evaluation 区别

```
Direct Evaluation:等 episode 结束，算完整 return，再平均TD Learning:每一步就更新，用 r + γV(s') 做 sample target
```

### 为什么从 V 转向 Q？

```
V(s) 只告诉你 state 好不好Q(s,a) 直接告诉你在 s 做 action a 好不好
```

# Active learning
passive learning 是给定 pi， 只需学习 V_pi(s)
active learning 是 policy都不给，agent要自己学选action

因为 V只告诉了这state好不好， 要怎么调action还是需要知道Qvalue

## Q-value iteration
现在改成直接算 action value：

```
Q_{k+1}(s,a)= Σ_{s'} T(s,a,s') [R(s,a,s') + γ max_{a'} Q_k(s',a')]
```

直觉：
= 我现在在 s 做 a  +  s' 后，以后继续选最好的 action //max_{a'} -》 假设之后都是optimal action 

## Q-learning
sampled-based Q-val-iteration
也不用完整的T和R， 只靠实际看到的sample，每看到一个transition update 一次Q(s,a)
- 接受一个sample  =  s,a,s,r'
- Old estimate = Q(s,a)
- new sample estimate = R + gamma * maxQ(s',a')
- Q = (1 - α)Q(s,a) + α Sample estimate //也是个 convex combination
~~~
Q(s,a) ← (1 - α)Q(s,a) + α [r + γ max_{a'} Q(s',a')] //也是个 convex combination
~~~

## Q learning 性质
Q-learning converges to optimal policy even if you are acting suboptimally.
你实际采取的行为 policy 不一定是 optimal 但你学到的 Q 可以收敛到 optimal Q*

**收敛，但是有条件**
1. You have to explore enough.
2. Learning rate α eventually becomes small enough.
3. But α cannot decrease too quickly.  

## Exploration vs Exploitation

利用 ： a = argmax_a Q(s,a)
探索： 先试错

## e-greedy
也就是
with probability ε:
    random action

with probability 1 - ε:
    choose current best action
但问题是，学好了以后，因为有 epislon， 还是会乱探索 =》 解决方案： exploration fucntion

## exploration function
不固定乱走， 先探索不确定的地方
f(x,y): x 是current value estimate；， y是visit count
y -》 inf，f = x； y smaller. => f has more bounus 没试够的 action：给 exploration bonus
试够了的 action：用真实估计值
![[Pasted image 20260507202319.png]]


## Regret
> 学习过程中因为非最优行为造成的累计损失

就算你最后学到了 optimal policy，你学习过程中也会犯错。
Regret 衡量：

```
你实际拿到的 reward和如果一开始就用 optimal policy 能拿到的 reward之间的差距
Regret = optimal expected reward - actual expected reward during learning
```
如：
Algorithm A: 前期乱试很多，亏很多 reward
Algorithm B: 探索更聪明，亏得少   
=》 prefer B

## Approx Q-learning
Q-learning 要存一张 Q(s,a)表， 状态一多就哇但

Idea： 从少量见过的state中学习， 推广到类似的新state

## Feature-based representation
解决方法：不用 exact state 表示，而是用 **features** 描述 state。
例如 Pacman state 可以变成一组特征：

```
f1 = distance to closest ghost
f2 = distance to closest dot
f3 = number of ghosts
f4 = 1 / (distance to dot)^2
f5 = is Pacman in a tunnel? 0/1...
```

## Linear Q func
![[Pasted image 20260507202941.png]]

| 方法                     | 存什么                   | 优点      | 缺点              |
| ---------------------- | --------------------- | ------- | --------------- |
| Exact Q-learning       | 每个 `(s,a)` 一个 Q-value | 精确      | state 太多，不能泛化   |
| Approximate Q-learning | 一组 weights            | 能泛化，省内存 | feature 设计不好会误判 |
|                        |                       |         |                 |
|                        |                       |         |                 |
|                        |                       |         |                 |
### 有个arppoximate q-learning计算例子还没搞定，记住
