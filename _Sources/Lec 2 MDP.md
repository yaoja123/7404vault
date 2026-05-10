## page 1 MDP

action 有随机性。 reward + -。 agent 要做decsion => 最优解是要给policy instead of 一个固定路线

## Sequential Decsison
Agent utility 由一串action决定，而不是单一次
optimal behavior 平衡了reward 和 risk

## Grid World
unreliable actions，撞墙就留在原地
receives reward for each action
goal states: only action available is exit
目标：maximize sum of rewards
### transition probability
T(s,a,s') = P(s'|s,a)
有 markovian ，不依赖更前的hist
### utiltiy
Utility 是 一整条actionsequence的 结果， 而不是单步reward

## MDP 
> fully observable （Chess observable, Markov ） + stochastic + Markovian transition + additive rewards 的 sequential decision problem。


### 和上一讲对比
Search Problem：state + action + path cost + goal test
MDP： state + action + transition probability + reward
Search 找 path。MDP 找policy

## Policy
π(s) = 在s你要作甚， 一个map

## Optimal Policy
π* yield highest **expected** utility
living reward 越负，agent 越急着结束；
living reward 越接近 0，agent 越愿意绕路避险；
如果 living reward 是正的，agent 可能不想结束。

## MDP Search Tree
```
MDP 也可以像 expectimax 一样展开成树
```

![[Pasted image 20260506114534.png]]

## Qstate
已经决定要做action a了 但是环境还没给outcome

## Page 21 是一个好的Notion quiz

## Discount
我们想让agent那reward，而不是被画大饼， 所以总reward有discount（折价）Namely, 现在的reward更值钱，未来的更不值钱
-> 引入 gamma， gamma 越小 agent越短视

## Stationary Preference
(r,s1​,s2​,…)≻(r,s1′​,s2′​,…) <=> (s1​,s2​,…)≻(s1′​,s2′​,…)
Stationarity: 如果两个 sequence 前面加了同一个开头 state，那么它们之间的偏好顺序不应该改变。
### utility sequence 能保证stationary preference 的两种形式
1. Additive rewards：U=r0​+r1​+r2​+⋯
2. Discounted rewards： =r_0​+γr_1​+γ^2*r_2​+⋯
 additive 有个坏处： 当环境没有terminal state,或者agent 没有尝试， 因为没有折扣， utility会趋近于无穷
 换成 Discoutned 有， uitlity不会无穷， 因为, coeff * 1*/(1-gamma）
 
 ## Quiz:
如果把一个 sequence 的 utility 定义成这个 sequence 中出现过的最大 reward，这是不是 stationary preference？
不是， 不满足LHS 相同的不算这个条件了

## Optimal Quantities
**optimal value、optimal Q-value、optimal policy**
```
V*(s) =  我现在站在 state s，从这里开始每一步都最优行动，最后期望能拿多少 reward。
```
```
Q∗(s,a) = 我现在在 state s，并且已经决定先做 action a，然后之后再最优行动，期望能拿多少 reward。

```
~~~
π∗(s)=argamax​Q∗(s,a) Optimal Policy
Example
~~~

![[Pasted image 20260506183947.png]]
加粗的就是 V*(s) 加粗的方向 就是π*(s)

## Bellman Equation
~~~
```
Step 1: 对每个 action a 算 Q(s,a)Q(s,a) = Σ probability × (reward + γ × next value)
Step 2: 取最大值V(s) = max_a Q(s,a)
Step 3: 最大的那个 action 就是 policyπ(s) = argmax_a Q(s,a)
```
~~~

## MDP & Expectimax Tree
l理论上是可以展开成一个 expectmax like search tree， 但是他展开太慢，因为state会重复出现，也可能go on for ever

解决方案：
>做 depth-limited computation 后逐渐增加 depth 直到 value 的变化很小


## Time-limited Values:
```
V_k(s) = depth-k expectimax 从 state s 算出来的值
```
如果游戏还剩 k 步 / k 个 reward，从 state s 出发能得到的 optimal value。
- v_0(s) 一定等于0，还剩 0 步，没有机会拿 reward
- v_1(s)， 一步以内有reward
- k越大 agent 看的越远

## Value Iteration
Vk+1​(s)=max_a​∑_s′​T(s,a,s′)(R(s,a,s′)+γVk​(s′))

Complexity : O(S^2A)
~~~
每个 state
  每个 action
    可能看所有 next states
~~~

## Evolution of utility and  iterations v s Gamma
![[Pasted image 20260506205537.png]]
左图：不同 state 的 utility estimates 随着 iteration 增加逐渐稳定。 左边的column一开始往下掉，是因为agent一开始还没看到（v_k,k小）  有reachable stte
右图：γ\gammaγ 越接近 1，需要的 iterations 越多。Slide 右图展示的是 discount factor γ\gammaγ 越大，达到给定误差界所需的迭代次数会快速上升

## Bellman Equation vs Value iteration
```
Bellman Equation：告诉你最优值应该满足什么关系
Value Iteration：用反复更新的方法把这些值算出来
```

# Value iteration 怎么算
## 这一段考试重点

```
Value Iteration update:V_{k+1}(s)=max_a Σ T(s,a,s')[R+γV_k(s')]做题时：1. 固定 state2. 分 action 算 Q3. 每个 Q 里面按 probability 加权4. 取 max 得 V5. argmax 得 policyγ 越接近 1，收敛越慢。
```
# Policy Method
- policy Evaluation
- policy extraction
- policy iteration
## Policy Evaluation
![[Pasted image 20260506211304.png]]
**Policy Evaluation** 的问题是：
> 给定一个固定 policy π，我想知道如果一直 follow 这个 policy，每个 state 的 value 是多少。
> ![[Pasted image 20260506211153.png]]

**Policy Evaluation 不是找最优 action；**  
**它只是评价一个给定 policy 到底值多少钱。**

## 怎么算Policy Eval V^π
- 对每个 state：
	  只看 policy 指定的 action π(s)
	  不比较其他 action
	  用上一轮 V_k 算下一轮 V_{k+1}
- Linear System 

### Sum on policy Evaluation
	Policy Evaluation:
	给定 π，只评价 follow π 的 value。
	
	和 Value Iteration 的区别：
	Value Iteration: max over actions
	Policy Evaluation: use π(s), no max
	
	Policy Evaluation update:
	V_{k+1}^π(s)=Σ T(s,π(s),s')(R+γV_k^π(s'))
到达 reward state 不一定自动结束；
如果模型设定需要 exit action，那必须做 exit 才拿 reward。

Note： 从 V 提取 policy 时，不是简单看最大邻居；
stochastic MDP 里必须算 expected value。
> π(s)=argmax_a Σ_s' T(s,a,s')（R+γV(s')）

### Value evaluation 能变得更快吗？

发现 Max at each state rarely change， policy usually converges before value

## Policy Iteration
分两步
- policy eval： 计算 V_π_i(s), 如果一直follow policy π_i 每个state的value是多少
- policy improvement：有了V_πi后，再做一个onestep lookahead
> πi+1​(s)=argamax​s′∑​T(s,a,s′)(R(s,a,s′)+γVπi​(s′))
如果πi = πi+1 结束

## Policy iteration vs value iteration![[Pasted image 20260506222611.png]]

## Sum
|你想做什么|用什么算法|
|---|---|
|求 optimal values (V^*)|Value Iteration / Policy Iteration|
|求某个固定 policy 的 value (V^\pi)|Policy Evaluation|
|从 values 得到 policy|Policy Extraction|
|改进当前 policy|Policy Improvement|
|循环 evaluation + improvement|Policy Iteration|
## 这段考试重点

```
Value Iteration:  V_{k+1}(s)=max over actions
Policy Evaluation:  V^π(s)=follow fixed π, no max
Policy Extraction / Improvement:  π(s)=argmax one-step lookaheadPolicy Iteration:  evaluate π -> improve π -> repeat
```

# RL
MDP 默认知道 transition reward， 但现实中很多时候你根本不知道 transition / reward，只能自己试。这就进入 **Reinforcement Learning**。
### offline planning
MDP planning 是离线规划：
你已经知道模型 T 和 R，
所以你可以在纸上/程序里算，
不需要真的去环境里试。

|方面|MDP / Planning|RL / Learning|
|---|---|---|
|是否知道 (T)|知道|不知道或不完全知道|
|是否知道 (R)|知道|不知道或通过 experience 观察|
|是否需要实际行动|不需要|需要|
|方法|Value Iteration / Policy Iteration|TD Learning / Q-Learning 等|
|目标|计算 optimal policy|通过 interaction 学到 good policy|

## Exploration vs exploitation
```
try unknown actions to get information 探索
```
~~~
use what you know 利用
~~~
----
![[Pasted image 20260506224043.png]]