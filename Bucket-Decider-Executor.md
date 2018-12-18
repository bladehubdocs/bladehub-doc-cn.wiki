# Bucket/Decider/Executor

## 三者的作用和关系
总的来说，我们可以往 Bucket 添加一个或若干个 Decider，Decider 会根据自己的参数，主动的或者被动的添加一个或多个 Executor，由 Executor 具体执行对应的策略。Bucket/Decider/Executor 的抽象是为了应对所有可能的策略类型而设计的通用模型。不同的策略可能侧重的不一样，但从逻辑上来说我们可以肯定他们是包含关系，即 Bucket 拥有多个 Decider，每个 Decider 拥有多个 Executor。

Bucket 是一个用来归档和计量的单元组, 即存放 Decider/Executor 的容器。被放在一个 Bucket 中的策略会被一 Bucket 为单位进行统计。我们可以组合不同的 Bucket 来观察不同策略组的结果，而不用人工的去把几个不同的策略加和。

Decider 和 Executor 则是用来实现相对复杂的策略和交互的工具。Decider 会通过触发 Ignate 事件，来触发一个 Executor，Executor 会从属于这个 Decider。


## 在常见策略中的应用
策略可能非常复杂，也非常简单。比如简单的定时下单也可以被称之为一个策略。复杂的人工智能网络预测涨跌从而指导买卖也可能被称之为一个策略。我们在此枚举几种不同的常见策略，以及如何用 Bucket/Decider/Executor 来很好的组织他们。


#### 涨跌判断器 + 买卖执行器
假设我们通过人工智能算法能很好的预测市场的涨幅，那么我们可以编写一个Decider，实现这个人工智能算法。然后在涨、跌的时候触发 Executor 进行买卖。Executor 可以选择，用 TWAP 实现的购买逻辑，如果效果不好也可以换成 VWAP 实现的购买逻辑。

#### 追涨杀跌
我们可以实现一个 Executor，当观测到涨幅的时候，主动做多，当观测到跌幅的时候主动做空。这个 Executor 不需要 Decider配合，因此我们可以使用 OnceDecider。OnceDecider 是启动时自动触发一个所选类型和参数的 Executor，并且保证总有一个在运行。

#### Alpha 套利
我们可以通过 Decider 实现大局的判断，然后每一次通过触发若干个 Executor，分为两组，一个组负责正面做 Beta，另外一组负责等额反向做 Alpha。

#### 多策略混合对冲
我们可以把上述策略（Decider）中取一些放到同一个 Bucket 中去做对冲，最终观测整体的收益。
