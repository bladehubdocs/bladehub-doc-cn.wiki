## 基本概念
**开发使用前请务必熟悉以下基本概念**

### Sp/Front/Back/TradeContext
* Sp 是交易所，即ServiceProvider。
* Front是交易对中的Base，比如BTC/USDT中的BTC。
* Back是交易对中的Quote，比如BTC/USDT中的USDT。

一个`TradeContext`一般包含以下字段
* sp //ServiceProvider 即交易所名称
* front
* back
* name // `{{sp}}_{{front}}_{{back}}{{meta}}`
* meta // 自定义字段，用于合约交易对、期权交易对的注释

我们通过TradeContext来定义数据源以及交易对象。**绝大多数** 数据获取的方法和交易方法需要TradeContext作为参数。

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

### MyOrder
`MyOrder`即用户创建的Order包含以下字段,
* sp
* front
* back
* price
* amount
* pid        // 本地订单号
* id         // 远程订单含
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


