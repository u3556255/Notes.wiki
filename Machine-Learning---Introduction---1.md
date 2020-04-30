### 机器学习的编程语言
用Octave/Matlab做prototype，再用其他语言（C++, Jave, Python构建正式工程）。Octave的特点是快且对于机器学习而言语法方便。<br/>
Octave和Matlab专门被优化来实现快速矢量化计算，这对机器学习非常有用。

### 机器学习的定义
#### 机器学习并没有公认定义，只有比较广泛流行的少数定义，如下
#### 定义一：
Arthur Samuel<br/>

塞缪尔（Samuel）在1959年发明了“机器学习”一词<br/>

1952 年，IBM 的 Arthur Samuel（被誉为“机器学习之父”）设计了一款可以学习的西洋跳棋程序，塞缪尔跳棋游戏计划是世界上第一个成功的自学程序。它能通过观察棋子的走位来构建新的模型，并用其提高自己的下棋技巧。Samuel 和这个程序进行多场对弈后发现，随着时间的推移，程序的棋艺变得越来越好。<br/>

Samuel 用这个程序推翻了以往“机器无法超越人类，不能像人一样写代码和学习”这一传统认识。而他对“机器学习”的定义是：<br/>

不需要确定性编程就可以赋予机器某项技能的研究领域<br/>

#### 定义二：
Tom Mitchell 1998年提出一种机器学习的定义：<br/>
A computer program is said to learn from experience E with respect to some task T and some performance measure P, if its performance on T, as measured by P, improves with experience E.<br/>

Mitchell长期从事机器学习、认知神经学科等研究，全世界最经典应用最广的机器学习教材，就出自他之手。在全球机器学习领域，Mitchell教授是公认的行业“教父”，Machine Learning第一人。<br/>

这些还不够——Mitchell还担任全球高校AI领域排名第一的卡内基梅隆大学（CMU）计算机科学学院院长（而他的前任院长Andrew Moore ，正是刚刚到谷歌任职AI负责人代替李飞飞的人）。1997年，他在CMU联合创立了自动化学习和探索中心，该中心是全球的高校中首个机器学习系，也是首个开设机器学习博士课程的机构。从1997年至2016年，Mitchell一直是该系的负责人。

### 机器学习算法的分类
1. Supervised Learning (监督学习)<br/>
2. Unsupervised Learning (无监督学习)<br/>
3. 其他：强化学习，推荐系统等

### 监督学习
"In **supervised learning**, we are given a data set and already know what our correct output should look like, having the idea that there is a relationship between the input and the output."<br/>

"Supervised learning problems are categorized into **"regression"** and **"classification"** problems. In a regression problem, we are trying to predict results within a **continuous output**, meaning that we are trying to map input variables to some **continuous function**. In a classification problem, we are instead trying to predict results in a **discrete output**. In other words, we are trying to map input variables into discrete categories."<br/><br/>
在**有监督学习**中，我们得到了一个数据集，并且已经知道正确的输出应该是什么样的，我们认为输入和输出之间是有关系的。<br/><br/>
监督学习问题分为**回归问题**和**分类问题**。在回归问题中，我们试图在**连续输出**中预测结果，这意味着我们试图将输入变量映射到某个**连续函数**。在分类问题中，我们试图预测**离散输出**的结果。换句话说，我们试图将输入变量映射到离散的类别中。<br/>
#### 1. Regression (回归)
预测**连续输出值**问题
#### 2. Classification (分类)
预测**离散输出值**问题

### 无监督学习
"Unsupervised learning allows us to approach problems with little or no idea what our results should look like. We can derive structure from data where we don't necessarily know the effect of the variables.<br/>

We can derive this structure by clustering the data based on relationships among the variables in the data.<br/>

With unsupervised learning there is no feedback based on the prediction results."<br/>

无监督学习使我们能够在不知道结果应该是什么的情况下处理问题。我们可以从不一定知道变量影响的数据中导出结构。<br/>

我们可以根据数据中变量之间的关系对数据进行聚类，从而得出这种结构。<br/>

对于无监督学习，没有基于预测结果的反馈。<br/>

#### 无监督学习的常见方法
##### 聚类(Clustering)
收集1000000个不同的基因，并找到一种方法，自动将这些基因分组，这些分组以某种方式相似或由不同变量（如寿命、位置、角色等）相关。
##### 非聚类(Non-clustering)
“鸡尾酒会算法”，让你在混乱的环境中找到结构。（即在鸡尾酒会上从一堆声音中识别出个人声音和音乐）。

#### 应用
- 谷歌新闻：把类似主题新闻放到一处展示<br/>
- Organize computing clusters<br/>
- Social network analysis<br/>
- Market segmentation<br/>
- Astronomical data analysis<br/>
- 鸡尾酒聚会算法（在嘈杂坏境中分辨特定声音）
