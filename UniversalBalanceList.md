## 定义
`UniversalBalanceList` 表示多个交易所的账户信息。表示为 `交易所名称: BalanceList` 的键值对，比如：

```
{
  "bitfinex": {
    "usdt": 6000,
    "btc": 5
  },
  "huobi": {
    "usdt": 3000,
    "btc": 2
  }
}
```

## 数据类型
`Object`