## 定义
`DepthLevelData` 表示市场深度信息中的一层信息。

## 数据类型
`Array`

## 字段
`DepthLevelData`数据通过数组来表示： `[{price}, {amount}...]`。目前确定包含的字段有：
* `price` 价格
* `amount` 数量

根据交易所数据标准化情况，后续可能提供更多其他字段。