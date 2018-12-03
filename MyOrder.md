## 定义
`MyOrder` 表示由用户创建的订单。

## 数据类型
`Object`

## 字段
`MyOrder` 包含以下字段：

### `sp`
交易所名称

### `front`
交易对 front

* `back` 交易对 back
* `price` 价格
* `amount` 数量
* `pid` 本地订单号
* `id` 远程订单号
* `intentAt` 本地创建时间（本地创建成功，未被服务器确认，订单状态为 `pending`）
* `createAt` 服务器创建时间（服务器确认创建成功，订单状态为 `book`）
* `postOnly` 可选字段。`Boolean`类型。`postOnly: true` 表示只挂单（maker），否则取消该订单。部分交易所不支持
* `market` 可选字段。`Boolean`类型。`market: true` 表示市价单（market order）。默认为限价单（limit order）
* `state` 订单状态。有