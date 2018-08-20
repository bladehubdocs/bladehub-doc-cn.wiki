## 基本概念
**开发使用前请务必熟悉一下基本概念**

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



## 逻辑