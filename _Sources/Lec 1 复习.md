# Intro

## page 4

|概念|含义|
|---|---|
|World state|真实世界完整状态|
|Search state|被抽象后的状态，只保留求解需要的信息|

## Page 5：Types of Search 搜索类型

这一页讲搜索的几大类。

### 1. Uninformed Search / Blind Search

没有额外提示，只知道：

- 初始状态
- 后继状态
- 目标测试
- 路径代价

典型算法：

- BFS
- DFS
- UCS

关键词：

> No heuristic.

---

### 2. Informed Search

有启发函数 heuristic。

例如地图里，虽然不知道最短路线，但知道每个城市到 Bucharest 的直线距离。

典型算法：

- Greedy Search
- A*

关键词：

> Use heuristic h(n).

---

### 3. Local Search

不系统展开整棵搜索树，而是从当前状态出发，不断修改当前状态。

适合：

- N-Queens
- optimization problems

比如八皇后中不断移动某个 queen，减少冲突数量。

---

### 4. Constraint Satisfaction Problems, CSP

这类问题不是普通路径搜索，而是找变量赋值，使所有 constraint 满足。

例如：

- Sudoku
- Map coloring
- N-Queens 也可以看成 CSP

---

### 5. Adversarial Search

有对手的搜索。

例如：

- Chess
- Tic-tac-toe
- Pacman with ghost

典型算法：

- Minimax
- Alpha-beta pruning
- Expectimax

---

## Page 6
Search problem 构成

|Component|中文|作用|
|---|---|---|
|States|状态|描述问题中可能出现的配置|
|Initial state|初始状态|agent 从哪里开始|
|Actions|动作|每个状态下能做什么|
|Transition model|转移模型|动作会把状态变成什么|
|Goal test|目标测试|判断是否到达目标|
|Path cost|路径代价|评估一条路径的成本|
Solution： Sequence of actions/ path

## Page 8
同一个问题可以由不同的组成而form a search problem, 而好的构成能减少search space

## Page 10：State Space Graph vs Search Tree
**Search tree** 不是问题本身，而是搜索过程中展开出来的树。同一个 state 可能出现多次

|对比|State Space Graph|Search Tree|
|---|---|---|
|表示什么|问题本身|搜索过程|
|node 代表|state|action sequence / path|
|同一 state 是否重复|不重复|可能重复很多次|
|容易出现什么问题|图本身有限|search tree 可能无限大|
![[Pasted image 20260504192120.png]]

## Page 12：States vs State Sequences

## Page 13–15：Romania Problem 合并讲
过了一遍

## Page 16：Search Strategy
what： 节点按什么顺序被explored
评估方面：

| 指标               | 中文                       | 问什么                         |
| ---------------- | ------------------------ | --------------------------- |
| Completeness     | 完备性                      | 有解时是否一定找到？                  |
| Optimality       | 最优性                      | 是否一定找到 least-cost solution？ |
| Time complexity  | 时间复杂度                    | 生成多少 nodes？                 |
| Space complexity | 空间复杂度                    | 内存里最多存多少 nodes？             |
| 符号               | 含义                       |                             |
| `b`              | maximum branching factor | 每个节点最多有几个 children          |
| `d`              | 从root到最浅solution         | 最浅解的深度                      |
| `m`              | maximum path length      | 状态空间里最长路径长度                 |

------


# Uninformed search
盲搜， 没有info如 1哪个方向更靠近goal 2哪个state更有希望

- BFS：depth related
- DFS： depth related
- UCS： path cost related

# Page 18：Search Algorithms 两种形式
|名称|全称|中文理解|
|---|---|---|
|TSA|Tree Search Algorithm|不记录 explored states|
|GSA|Graph Search Algorithm|记录 explored states|

## TSA 心法 (TSA Node 一般是path)
~~~ pseudo
initialize frontier with initial state

while frontier (BFS DFS UFC 换个就行了) is not empty:
    choose a node and remove it from frontier
    if node is goal:
        return solution
    expand node and add children to frontier
~~~

![[Pasted image 20260504194446.png]]
运行例子
![[Pasted image 20260504194706.png]]
## Page 27 GSA 心法
~~~ pseudo
initialize frontier with initial state
initialize explored set as empty
while frontier (BFS DFS UFC 换个就行了) is not empty:
    choose a node and remove it from frontier
    if node is goal:return solution
    if is not in explored set:
	    add to explore set;
	    explore node and add resultnode to frontier
~~~

## Page 28–29：BFS-GSA Romania 例子

~~~ python
def bfsGsa(stateSpaceGraph, startState, goalState):
    frontier = collections.deque([startState])
    exploredSet = set()

    while frontier:
        node = frontier.popleft()

        if node.endswith(goalState):
            return node

        if node[-1] not in exploredSet:
            exploredSet.add(node[-1])

            for child in stateSpaceGraph[node[-1]]:
                frontier.append(node + child)
~~~


| Property      | BFS                                   |
| ------------- | ------------------------------------- |
| Strategy      | expand shallowest node                |
| Frontier      | FIFO queue                            |
| Complete?     | Yes, if branching factor finite       |
| Optimal?      | NO unless all the path are equal cost |
| Time          | `O(b^d)`d: shallowest solution        |
| Space         | `O(b^d)`                              |
| Main weakness | memory explosion                      |

## DFS
stack instead of queue; pop instead of popleft in deque
所以 BFS popleft, DFS pop
对比 BFS 代码， 真就是只改了一行
>  DFS 找到的 first solution 很依赖 children order，不保证 shallowest，也不保证 lowest cost。
## DFS 分析

| Property      | DFS                                                      |     |
| ------------- | -------------------------------------------------------- | --- |
| Strategy      |                                                          |     |
| Frontier      | stack FILO                                               |     |
| Complete?     | No if inf depth or cycle                                 |     |
| Optimal?      | NO. It returns the first met solutions which can be deep |     |
| Time          | `O(b^d)`d: shallowest solution                           |     |
| Space         | `O(bm)` 一条路走到黑， 然后回到最上层                                  |     |
| Main weakness |                                                          |     |
|               |                                                          |     |

## BFS vs DFS

| Property  | BFS                                    | DFS                           |
| --------- | -------------------------------------- | ----------------------------- |
| Frontier  | Queue / FIFO                           | Stack / LIFO                  |
| Expansion | Shallowest first                       | Deepest first                 |
| Complete? | Usually yes if finite branching factor | Not always                    |
| Optimal?  | Yes if equal step cost                 | No                            |
| Time      | `O(b^d)`                               | `O(b^m)`                      |
| Space     | `O(b^d)`                               | `O(bm)` for tree DFS          |
| Strength  | Finds shallow solution                 | Saves memory                  |
| Weakness  | Memory explosion                       | Can go down bad/infinite path |
什么时候用 BFS：
 solution 离root近
 什么时候用DFS：
solution 深in search tree

## GSA vs TSA对比
GSA 不会有 cycle问题， 变相prune了不需要的路径， 但是memory要求变高 因为exoplroed set
TSA 容易实现， 内存需求较小；

## UCS
把stack/queue改成 Python priority queue
~~~python
from heapq import heappush, heappop

frontier = []

heappush(frontier, (priority, item)) # 因为python先比较第一个ele
heappop(frontier)

node 是一个weight 加上一个 path

def ucsGsa(stateSpaceGraph, startState, goalState):
    frontier = []
    heappush(frontier, (0, startState))
    exploredSet = set()

    while frontier:
        node = heappop(frontier)

        if node[1].endswith(goalState):
            return node

        if node[1][-1] not in exploredSet:
            exploredSet.add(node[1][-1])

            for child in stateSpaceGraph[node[1][-1]]:
                heappush(frontier, (node[0] + child[0], node[1] + child[1]))
~~~

## UCS 性质总结

| Property      | UCS                                          |
| ------------- | -------------------------------------------- |
| Strategy      | expand lowest path-cost node                 |
| Frontier      | priority queue                               |
| Priority      | `g(n)`                                       |
| Complete?     | Yes, if step costs ≥ ε > 0                   |
| Optimal?      | Yes, for non-negative step costs             |
| Time          | exponential in `C*/ε` c是cost of optmial path |
| Space         | exponential in `C*/ε` epsilon 是最小pathcost    |
| Main strength | finds least-cost path                        |
| Main weakness | can explore many cheap but irrelevant paths  |
|               |                                              |


# BFS vs UCS：最重要区别 UCS是带cost的BFS

# Informed Search
h(n) ： heuristic  启发函数，估计当前state离goal有多远（剩余代价）
heurisic 可以大于 or 小于 or 等于 真是cost
就是有一点“方向感”

## Greedy： Best First Search
Frontier 也是priority queue。 但是用的是heurisitc unlike UCS
一般很快，但是会被误导

Greedy 不是optimal（No garuntee find the least cost）的， 他是短视的；TSA 不complete， GSA在有限空间内完备

## A* Search  
结合了 UCS 的稳定 和 Heurisitc 的方向感
Frontier是 PQ， priority变为 g(n)+和h(n)
>我不只看已经走了多少钱，也不只看离终点像不像近；
我要估计：如果经过这个 node，整条路径大概会花多少钱。

UCS 只看backward cost:到当前node花了多少cost, 但是他会把cheap但是没前途的都看一遍， 所以需要方向感；
Greedy只看 forward cost：离goal还有多远，但不关心已经走了的cost
>g(Sad) = cost(S→a) + cost(a→d)
h(d) = estimated cost from d to G

NOTE:::::
搜索算法一般是：

```
pop 出来时检查 goal
```

不是：

```
一生成 goal 就返回
```

所以它继续探索 `Sd`，最后找到了更便宜的：

```
SdbeG, cost 7
```

## A* optimality
 有，但不是无条件地， 若h过大 overestimate了 cost， 会有问题
### # Admissibility of Heuristic
A heuristic h(n) is admissible if:
0 ≤ h(n) ≤ h*(n)，h*(n) = true cost from n to the nearest goal。 

TSA 版本的 A* 只要满足admissible就可以 optimal了

而 GSA 因为会有explore set过早锁死某个state而返回suboptimal
### Consisitency
![[Pasted image 20260504215528.png]]
> 从 a 到 goal 的估计，不能比 “先走到 c 的真实 cost + 从 c 到 goal 的估计” 更大。

# Local Search
从 找路径 到 找满足条件的， 经典：8-Queens

## page: 86 planning & Identification
planning 为了找 path，路径本身就是答案； identification 只是为了找答案，过程不重要

## Local search
维护一个当前状态 然后不断修改他；
只关心solution state 而不是到达的途径；
pros： memory 少，large spaces 也能找到一个可行的方案

## 8-queen
三个组成： State, Successors, Cost Function

## Page 92 Local Search 心法：
~~~ pseudo
1. Randomly initialize currentState

2. If cost(currentState) == 0:
       return currentState

3. If min(cost(getNeighbors(currentState))) > cost(currentState):
       go to step 1
       # reached a local minimum 

4. Select cheapest neighbor as currentState
   go to step 2
~~~

| 对比          | BFS / DFS / UCS / A* | Local Search              |
| ----------- | -------------------- | ------------------------- |
| 目标          | 找 path               | 找 final state             |
| 保存 frontier | 是                    | 否                         |
| 记录路径        | 是                    | 通常不关心                     |
| 内存          | 可能很大                 | 很小                        |
| 是否系统搜索      | 是                    | 否                         |
| 是否保证找到解     | 取决于算法                | 通常不保证                     |
| 典型问题        | path planning        | optimization / assignment |

# Constraint Satisfaction Problmes
和Path页不太一样： state 是一组variables的取值 (factored representation)
目标： 给每个变量赋值； 并满足所有constraints
CSP 有三个部分： X 变量D定义域 C约束

|Component|含义|例子|
|---|---|---|
|Variables `X`|要被赋值的变量|`WA, NT, Q, NSW, V, SA, T`|
|Domains `D`|每个变量可选的值|`{red, green, blue}`|
|Constraints `C`|哪些赋值组合允许 / 不允许|相邻地区颜色不同|
一个state 可以是partial 说的， 也可是complete assignment

### solution要满足的形式
|Term|含义|
|---|---|
|Consistent assignment|当前赋值没有违反任何 constraint|
|Complete assignment|每个 variable 都已经被赋值|
|Solution|同时 consistent + complete|
### Constraint： explicit and implict 
implicit 还有一点计算
Explicit 是直接可以查表
![[Pasted image 20260505123355.png]]
### BFS 不适合 CSP
因为CSP 有给所有变量赋值才行 -》 巨量frontier， 层数高会很慢
### Naive DFS 更快些， 但不能检查early mistake
 - 可以做出改进：每次赋值后，马上检查它是否和已有 assignment 冲突。

### Backtracking Search DFS + CSP
idea 1: > **只扩展一个变量，因为赋值顺序不重要。**
 

## Backtracing 心法

~~~ pseudo
~~~
## 改进 Backtracking
想更早的detact 无可避免的failure
1. Forward checking
2. Constraint Propagation (Ac-3)

### Forward checking
- filtering （大的方法论）：> 对未赋值变量维护当前还能用的 domain，发现不可能的值就划掉。
- forward checking （属于FIlter的一种）：> 每次给一个变量赋值后，从它未赋值的邻居变量 domain 中删掉会违反 constraint 的值。
	- 如 S = Red, domain (neighbour(S)) 强制去掉red

> Note: 并不是检查所有没前途的了， 只检查当权赋值的Variable 和 他没赋值的邻居， no furter detection
> 
### Arc Consistency

![[Pasted image 20260505142525.png]]
X-ray -> Yale  一致 iff 任意 x in Xray 都有 y in Yale 可以对应且不违反constraint

### Constraint Propagation:
不断的enforce constraints
	如果 X 的失去了一个value， X的neighbor要recheck 来make sure 是依旧consistent的


### AC-3心法
~~~ pseudo
Put all arcs into a queue

while queue not empty:
    take arc X → Y
    remove unsupported values from Domain(X)
    if Domain(X) changed:
        add X's neighboring arcs back to queue
~~~

| 方法                     | 做什么                      | 强度  |
| ---------------------- | ------------------------ | --- |
| Forward Checking       | 当前变量赋值后，删邻居 domain 中冲突的值 | 较弱  |
| Arc Consistency / AC-3 | 反复检查变量之间 domain 是否相互支持   | 较强  |
| Backtracking           | 试错 + 回退                  | 基础  |
| Backtracking + FC/AC-3 | 更早剪枝                     | 更高效 |
### AC-3 真流程
~~~ python
queue = all arcs in CSP

while queue not empty:
    take one arc Xi -> Xj

    if revise(Xi, Xj) removes some values from Domain(Xi):
        if Domain(Xi) is empty:
            return failure

        for each neighbor Xk of Xi, **except Xj**:
            add arc Xk -> Xi back to queue

return success

revise（Xi， Xj）：
检查 Xi 的每个值 xi：
    如果在 Xj 的 domain 中找不到任何 xj 使 constraint(Xi, Xj) 成立
    就把 xi 从 Domain(Xi) 删除
~~~

> 为什么要减去 Xj：
> Xi 的 domain 变了，
要通知 Xi 的其他邻居重新检查，
但不用立刻把刚刚导致它变化的 Xj 加回去
### Bt with AC3
普通 BT：
选变量 → 试颜色 → 检查是否合法 → 继续递归

BT and AC-3：
选变量 → 试颜色 → 跑 AC-3 删除不可能的颜色 → 如果没失败再继续
## 进一步优化：
1. which varaible assign next?
	1. MRV： 当前domain 剩余合法值更少的
	2. Degree heuristic：如果MRV tie了，选邻居最多的（degree 高的）
2. which Value try first
	1. LCV: 选最温和的值， 也就是让邻居移出的option 更少

## BT ac3 MRV deg +lcv

~~~ pseudo 
1. 如果 assignment 完整，返回 solution

2. 用 MRV 选择下一个变量
   - 选剩余合法值最少的变量

3. 如果 MRV tie，用 Degree Heuristic
   - 选约束最多其他未赋值变量的变量

4. 用 LCV 排序这个变量的 values
   - 先试限制别人最少的值

5. 每试一个 value：
   - 检查是否 consistent
   - 加入 assignment
   - 运行 AC-3 做 propagation
   - 如果没有 failure，递归继续
   - 如果 failure，撤销并试下一个 value
~~~

# Adversarial Search
之前是单agent 找自己的路/解
Now multiagent：我走一step 对手也走一步
所谓对抗就是multiagent 在环境中对抗

要问： 我下一步走怎么最好
还要问： 如果这么走，对手会如何反击

以前要找到goal state, multi-agent 环境下是为了最大化自己的utility
关键问题是 对手怎么回应

|Component|含义|
|---|---|
|`s`|states，游戏状态|
|`s0`|initial state，初始状态|
|`Player(s)`|当前轮到谁走|
|`Actions(s)`|当前 state 下合法动作|
|`Result(s,a)`|做动作后的新状态|
|`TerminalTest(s)`|游戏是否结束|
|`Utility(s,p)`|如果游戏结束，对 player `p` 的最终收益|
## Minimax
- 到 **MAX(X)** 节点：轮到 X 走，X 会在所有动作里选一个让最终 utility **最大** 的

- 到 **MIN(O)** 节点：轮到 O 走，但 utility 仍然用 X 的分数表示，所以 O 会选一个让 X 的 utility **最小** 的（也就是对 O 最有利）

这就是“对抗”：**我选对我最好，你选让我最惨**。
![[Pasted image 20260505151802.png]]

## Optimality of Minimiax
 Minimax 不会optimal play
 但是会到optimal strategy against opponent
 ，如果对手也是顶尖的 ，那 他就是optimal play;其他情况不一定
## 如果对手不是optimal
![[Pasted image 20260505163319.png]]
minimax会保守的选10，但是 要是对手犯错， 9-> 100, 那就会有极大增益 =》 later expected max

| Property  | Minimax ~ 有点类似DfS                   |
| --------- | ----------------------------------- |
| 场景        | two-player adversarial game         |
| MAX       | 想 maximize utility                  |
| MIN       | 想 minimize utility                  |
| Terminal  | 返回 utility                          |
| MAX node  | 取 children 最大值                      |
| MIN node  | 取 children 最小值                      |
| Complete? | finite game tree 下 yes              |
| Optimal?  | against optimal opponent then yes   |
| Time      | `O(b^m)`                            |
| Space     | `O(bm)` with DFS                    |
| 问题        | large games cannot search to leaves |
## 资源限制
> Minimax 理论上要搜到 terminal leaves，但现实游戏太大，所以只能搜到固定深度，然后用 evaluation function 估分。


### Depth Limit Search;

~~~ pseudo
if terminal:
    return true utility

if depth == limit:
    return Eval(state)

if MAX:
    return max(children)

if MIN:
    return min(children)
~~~

## Evaluate function
 给Non-terminal state 打分。 估计局面对player有多好

evaluation function 可以由多factors/features 组成

## 看多远的trade off
| 方向       | 好处            | 坏处            |
| -------- | ------------- | ------------- |
| 更复杂 Eval | 单个 state 判断更准 | 每个 node 算得慢   |
| 更深搜索     | 看得更远          | 展开 nodes 指数增长 |
## Horizon Effect
- 因为搜索深度有限，AI 只看到“坏事暂时没发生”， 没看到“坏事只是被推迟了，而且还会更惨”。
- horizon = 搜索能看见的最远未来

***棋类游戏太大，minimax 搜不到终局，所以用 DLS：搜到固定深度就用 evaluation function 估分。Eval 越好、搜得越深，效果越好。但因为看不到 horizon 后面的未来，会出现 horizon effect：AI 可能只是把坏事推迟到视野之外，而不是真的解决了。***

## Pruning
如果一个branch不可能被上层选择，就不用展开了

## ab pruning
alpha： max 目前能保证最好的value （max 的 garuntee）， max不会接受比alpha更差的东西

```
β = best explored option along path to root for 
这条路的上层已经找到的最好的选择
MIN 不会接受比 β 更大的东西。
```

## ab pruning 性质
- Pruning has no effect on the minimax value at the root.  
But intermediate node values might be wrong.

所以简单版本的 alpha-beta 更适合用来求 root value；如果要做 action selection，要在实现里明确记录 root 下哪个 action 是当前 best action。slides 也提醒：pruning 不影响 root minimax value，但中间节点值可能错，简单版本不适合直接用中间值做 action selection。
- 如果你在 MAX node 先看到很大的值，α 会很快升高，后面 MIN branches 更容易被剪。如果你在 MIN node 先看到很小的值，β 会很快降低，后面 MAX branches 更容易被剪。
> 好的 move ordering = 更早得到强 α/β bound = 剪更多枝。slides 也明确说 alpha-beta 的效果高度依赖 states examined 的顺序。

- 如果 alpha-beta 有很好的 move ordering，先检查最可能最优的 successors，那么需要看的 nodes 可以降到：O(b^{m/2})，比如原来在同样资源下只能搜 6 层，alpha-beta 好排序后可能接近搜 12 层的效果。
### 看麻了
| Algorithm           | Node types       | 适合场景               | Backup rule                        |
| ------------------- | ---------------- | ------------------ | ---------------------------------- |
| Minimax             | MAX, MIN         | 理性对手、zero-sum game | max / min                          |
| Expectimax          | MAX, CHANCE      | 随机环境或随机对手          | max / expected value               |
| Expectiminimax      | MAX, MIN, CHANCE | 既有对手又有随机事件         | max / min / expected value         |
| Multi-Agent Utility | multiple players | 非零和多智能体            | 每个 player 最大化自己的 utility component |
