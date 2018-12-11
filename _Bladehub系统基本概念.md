## 基本概念
**开发使用前请务必熟悉以下基本概念**，这些概念不会直接指导开发代码，但是理解了这些概念之后，才能正确快速的写出稳定盈利的逻辑。

目前所有的代码都是通过javascript实现，因此您可能需要具备简单的javascript基础。但一切都非常简单，我们也会在我们的策略书写入门中介绍简单的javascript功能。

### Sp/Front/Back/TradeContext
* Sp 是交易所，即ServiceProvider。
* Front是交易对中的Base，比如BTC/USDT中的BTC。
* Back是交易对中的Quote，比如BTC/USDT中的USDT。
* TradeContext 我们用来定义数据源以及交易对象的数据结构。

**绝大多数** 数据获取的方法和交易方法需要TradeContext作为参数。
一个`TradeContext`一般包含以下字段
* sp //ServiceProvider 即交易所名称
* front
* back
* name // `{{sp}}_{{front}}_{{back}}{{meta}}`
* meta // 自定义字段，用于合约交易对、期权交易对的注释

### ExchangeRuntime
我们通过ExchangeRuntime来跟交易所进行交互，一般来说初始化一个ExchangeRuntime我们需要一个TradeContext，以及对应的APICredential

### APICredental
交易所的APIkey等信息一般为如下格式
```javascript
{
    key:"string of api key",
    secret: "string of api secret"
}
```
部分交易所比如bitstamp会需要不同的格式，我们会单独说明。


### Price/Amount/Volume
在Bladehub中，这三个词有特定的含义。针对一个交易对`TradeContext` BTC/USDT, `Price` 为购买一个BTC所需要的USDT数量，比如6850。`Amount`指的是我们想买或者卖的BTC数量，比如`-0.5`,其中**负数代表卖**。Volume则指`Price * Amount`即所对应的USDT消耗(买)/获得（卖）量。

在各个不同的语境下，只要是关乎某个TradeContext，Price/Amount/Volume，都表示上述含义。

### 买卖
把back转换成front的过程叫做买。
把front转换成back的过程叫做卖。

### 正负数
系统中所有涉及amount的，正数位买，负数为卖。
所有数据总结中，不论名称如何，正数位盈利，负数为亏损。
比如手续费的总结中，如果为负数，表示支付手续费，如果为正数表示赚取手续费。

### PNL
Profit & Loss

### 时间
系统中所有出现时间相关的，单位全部是毫秒ms。
如果是日期则为`unix timestamp`的毫秒数

## 数据概念
### Shot
`Shot` 包含买一卖一信息。
* buy1
* sell1

### Aggregation
`Aggregation` 表示聚合信息，一般包含一个时间段内的统计信息，不同的场景下拿到的Aggregation可能会有出入。目前包含
* begin // 开始价格
* end   // 结束价格
* max   // 最高价格
* min   // 最低价格

### DepthLevelData
`DepthLevelData` 是深度信息中的一层信息，形式为一个数组，[Price,Amount,Time,Count]。区中price和amount是确定有的。time和count则根据具体情况提供。

### PositionInfo
`PositionInfo` 是对某一类`MyOrder`（订单）的聚合包含一下信息
* front
* back
* position // 平均成交价，price
* amount   // 仓位，持仓量
* closed   // boolean，是否平仓了，如果平仓了，position为0，amount为0
* realizedPNL // PNL实际产生的利润（亏损）

### BalanceList/UniversalBalanceList
`BalanceList`是从currency到金额的键值对比如
```
{
  "usdt":6000,
  "btc":-1
}
```
UniversalBalanceList是从sp到`BalanceList`的键值对比如
```
{
  "bitfinex":{
     "usdt":6000,
     "btc":5
  },
  "huobi":{
     "usdt":3000,
     "btc":2
  }
}
```


### MyOrder
`MyOrder`即用户创建的Order包含以下字段,
* sp
* front
* back
* price
* amount
* pid        // 本地订单号
* id         // 远程订单号
* intentAt   // 创建时间（pending）
* createdAt  // 创建时间（book）
* postOnly   // boolean. Maker only 否则取消，不同的平台不一定支持。
* market     // boolean. 市价单，默认为限价单。
* state      // 状态，标志着订单当前的情况
* transferedPrice // 实际发生的价格
* transferedAmount // 实际发生的量
* situation  // 对当前订单状态的解释，人类可读
* reason     // 如果当前状态是error的话，对错误的描述，人类可读
* execution  // 如果本次订单是分批完成的，那么包含了每一次的信息，大部分交易所不可用。
* fee        // 手续费，部分交易所未提供。
* reverse    // 该交易对是否被点到

订单状态为一下几种
* pending   // 已在本地同步创建，但是还未被服务器确认
* book      // 已被服务器确认
* closed    // 订单结束，并且至少有一部分成交了。
* error     // 某种无法处理的错误发生了，并且完全没有任何成交的迹象
* partial   // 订单部分成交了
* canceled  // 订单因为某种明确的原因被取消了，这种原因一般符合用户的期待。（比如PostOnly或者用户主动取消）

大部分订单查询等操作，都是用pid作为标识，因为所有的订单操作都是异步。当订单创建时会立即返回，这个时候订单并未到达交易所，我们依然可以让算法进行下去，也会返回一个本地订单作为后续分析的依据。那么订单中的pid，就是建立起本地订单和未来交易所订单的桥梁。

Bladehub的操作模式基本上都是，异步创建订单，并且在下一个tick进行状态检查、计算、处理等操作。tick并不简单的是字面的时钟周期，在部分情况下，用户可以指定tick的触发规则为检测到某种变化，比如订单状态变化，深度更新等等。但目前tick主要是固定的时钟周期。

## 策略概念
### Bucket/Decider/Executor
总的来说，我们往Bucket添加一个或若干个Decider，Decider会根据自己的参数，主动的或者被动的添加一个或多个Executor，而Executor具体执行对应的策略。Bucket-Decider-Executor的抽象是为了应对所有可能的策略类型而设计的通用模型。不同的策略可能侧重的不一样，但从逻辑上来说我们可以肯定他们是包含关系，即Bucket拥有多个Decider，每个Decider拥有多个Executor。

Bucket是一个用来归档和计量的单元组, 即存放Decider/Executor的容器。被放在一个Bucket中的策略会被一Bucket为单位进行统计。我们可以组合不同的Bucket来观察不同策略组的结果，而不用人工的去把几个不同的策略加和。

Decider和Executor则是用来实现相对复杂的策略和交互的工具。Decider会通过触发Ignate事件，来释放一个Executor，Executor会从属于这个Decider。

策略可能非常复杂，也非常简单。比如简单的定时下单也可以被称之为一个策略。复杂的人工智能网络预测涨跌从而指导买卖也可能被称之为一个策略。我们在此枚举几种不同的策略，以及如何用Bucket/Decider/Executor来很好的组织他们。

#### 涨跌判断器 + 买卖执行器
假设我们通过人工智能算法能很好的预测市场的涨幅，那么我们可以编写一个Decider，实现这个人工智能算法。然后在涨、跌的时候触发Executor进行买卖。Executor可以选择，用TWAP实现的购买逻辑，如果效果不好也可以换成VWAP实现的购买逻辑。

#### 追涨杀跌
我们可以实现一个Executor，当观测到涨幅的时候，主动做多，当观测到跌幅的时候主动做空。这个Executor不需要Decider配合，因此我们可以使用OnceDecider。OnceDecider是启动时自动释放一个所选类型和参数的Executor，并且保证总有一个在运行。

#### Alpha套利
我们可以通过Decider实现大局的判断，然后每一次通过释放若干个个Executor，分为两组，一个组负责正面做Beta，另外一组负责等额反向做Alpha。

#### 多策略混合对冲
我们可以把上述策略（Decider）中取一些放到同一个Bucket中去做对冲，最终观测整体的收益。


### Tick
所有的操作都应当在一个Tick回调之后。Tick使我们逻辑运行的周期单位。Tick并不一定是以时间为周期触发的，根据场景不同和用户的配置也可以是事件触发的，比如深度更新，订单成交等。

### Requirement
策略中所有的数据都是被动获取的。即通过声明和赋值特定的requirement结构，然后由框架去获取，更新对应的数据再传递给算法。常见的Requirements有这几种：
* shot           // 这一瞬间的shot
* shots          // 最近一段时间的shots
* aggregation    // 最近一瞬间的aggregation
* aggregations   // 最近一段时间的aggregations
* depth          // 当前市场深度
* runtime        // ExchangeRuntime
* trades         // 最近一段时间的成交记录

### 状态机
策略的实施采用状态机的模式。这里状态机并不是指的状态矩阵，而是更为简单和常见的，类似状态跳转图。入手时状态机虽然看起来不太简洁。但是通过使用状态机的编程模式，我们可以轻松的拥有下面几个优势。

* 更新代码后/重启后，从断点初恢复。
* 随时暂停、启动策略。
* 出错后，如果纠正代码，能够直接继续运行，保存原来的状态。
* 将来可以，可视化的编程，模块化的对接。
* 调试方便，即使不添加额外的log，也可以知道当前策略处于什么状态。

### OptionDefinition
`OptionDefinition` 是Bladehub内置的一套用来创建UI和数据转换的格式，我们可以通过这种格式为某种数据书写通用UI。比如我们在后端定义策略的时候，可能希望某些参数是创建时前端选择的（比如交易所账号和APISecret），那么可以通过这个结构定一个数据，系统会自动为这个数据提供适合的UI给前段进行交互。



