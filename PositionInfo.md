## 定义
`PositionInfo` 表示某一类 `MyOrder`（用户订单）的聚合信息。

## 数据类型
`Object`

## 字段
`PositionInfo`包含以下字段：
* `front` 交易对 front
* `back` 交易对 back
* `averagePrice` 平均价格
* `closed` `Boolean` 类型。表示是否平仓，如果平仓，position 为 0，amount 为 0
* `realizedPNL` 实际产生的利润或亏损