## 定义
交易上下文（TradeContext）用于描述数据源和交易对象。

**绝大多数**获取数据方法和交易方法都需要传入 TradeContext 作为参数。

## 字段
一个 TradeContext 包含以下字段：

* `sp` 交易所（Service Provider）名称
* `front` 交易对 Front
* `back` 交易对 Back
* `name` TradeContext 的名称。格式为`{{sp}}_{{front}}_{{back}{{meta}}`
