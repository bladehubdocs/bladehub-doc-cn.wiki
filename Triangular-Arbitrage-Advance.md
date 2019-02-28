# 三角套利策略 进阶篇

在[入门篇](Triangular-Arbitrage)中我们通过编写简单的三角套利策略代码了解了三角套利原理与策略编入门，这篇教程我们会讲解较复杂的三角套利策略并编写策略代码，让策略编写者充分了解**BladeHub**编写策略的过程，并学会编写自己的策略代码。

通过分析[入门篇](Triangular-Arbitrage)的回测数据，我们了解到单交易所的三角套利的套利空间并不大，但其优点是易操作、限制小。进阶版的三角套利使用多交易所进行套利，这就要求套利者各个交易所的交易账户的相应币种都有可用的余额，才能保证套利的正常进行。


## 三角套利策略-进阶版

假设，

`bitfinex` 的 `ETHBTC` 交易对报价为0.037

`okex` 的 `ETHUSDT` 交易对报价为150

`huobi` 的 `BTCUSDT` 交易对报价为4000

同样的，通过正循环三角套利花费约148个 `USDT`，获得约150个 `USDT`。


## 创建策略文件

在**策略管理**中创建名为 `triangular_advance` 的策略文件。

## 代码编写

### 初始化

`tickInterval` 每次tick的时间间隔

`initialState` **executor**状态机的初始状态

`feeRate` 交易手续费率

`OptionDefinition` 为策略所需的外部参数表单（该类型定义参考 [type.d.ts](https://github.com/bladehubdocs/bladehub-doc-cn/blob/master/type.d.ts#L966) 文件）。该策略中，需要三个交易所的三种不同交易对，并形成封闭的三个交易币种**base**、**quote**和**middle**， 如 `bitfinex-ETHBTC` 、 `okex-ETHUSDT` 、 `huobi-BTCUSDT` , **base**为 `ETH` , **quote**为 `BTC` ，**middle**为 `USDT` 。需要三个相应交易所的API密钥，以及每次下单的交易数量。

```
module.exports = {
    isExecutor: true,
    isReadonly: false,
    initialState: "watch",
    feeRate: 0.001,
    OptionDefinition: {
        type: "object",
        fields: [{
            displayName: "base-quote",
            key: "tradeContextA",
            value: {
                type: "tradeContext"
            }
        }, {
            displayName: "API Credential",
            key: "credentialA",
            value: {
                type: "apiCredential"
            }
        }, {
            displayName: "base-middle",
            key: "tradeContextB",
            value: {
                type: "tradeContext"
            }
        }, {
            displayName: "API Credential",
            key: "credentialB",
            value: {
                type: "apiCredential"
            }
        }, {
            displayName: "quote-middle",
            key: "tradeContextC",
            value: {
                type: "tradeContext"
            }
        }, {
            displayName: "API Credential",
            key: "credentialC",
            value: {
                type: "apiCredential"
            }
        }, {
            displayName: "trade amount",
            key: "amount",
            value: {
                type: "number"
            }
        }]
    },
    ...
}
```

### 数据配置

与[入门篇](Triangular-Arbitrage)不同的是，我们需要三个不同的交易所进行交易，故 `runtime` 结构也需要三个。

为使我们的订单能够快速成交，我们需要 `depth` 结构来获取每次下单的数量。

```
module.exports = {
    ...
    setup() {
        this.requirements = {
            shotA: {
                type: "shot",
                context: this.option.tradeContextA
            },
            shotB: {
                type: "shot",
                context: this.option.tradeContextB
            },
            shotC: {
                type: "shot",
                context: this.option.tradeContextC
            },
            depthA: {
                type: "depth",
                context: this.option.tradeContextA
            },
            depthB: {
                type: "depth",
                context: this.option.tradeContextB
            },
            depthC: {
                type: "depth",
                context: this.option.tradeContextC
            },
            marketA: {
                type: "runtime",
                context: this.option.tradeContextA,
                credential: this.option.credentialA
            },
            marketB: {
                type: "runtime",
                context: this.option.tradeContextB,
                credential: this.option.credentialB
            },
            marketC: {
                type: "runtime",
                context: this.option.tradeContextC,
                credential: this.option.credentialC
            }
        }
        this.log("option ~~~~~~", this.option)
    },
    ...
}
```

### 套利条件

与[入门篇](Triangular-Arbitrage)一致

```
module.exports = {
    ...
    getPositiveProfitRate() {
        /* 正循环套利
         * base-quote下买单，base增加，quote减少
         * base-middle下卖单，base减少，middle增加
         * quote-middle下买单，quote增加，middle减少
         * 套利条件为增加的middle大于减少的middle
        */
        let shots = [this.requirements.shotA, this.requirements.shotB, this.requirements.shotC]
        let prices = []
        prices[0] = shots[0].shot.sell1
        let quote = prices[0] * (1 + this.feeRate)
        prices[1] = shots[1].shot.buy1
        let profit = prices[1] * (1 - this.feeRate)
        prices[2] = shots[2].shot.sell1
        let loss = quote * prices[2] * (1 + this.feeRate)
        this.log("+pl ~~~", profit, loss, profit-loss)
        let rate = profit / loss - 1
        return rate
    },
    
    getReverseProfitRate() {
        /* 逆循环套利
         * base-quote下卖单，base减少，quote增加
         * base-middle下买单，base增加，middle减少
         * quote-middle下卖单，quote减少，middle增加
         * 套利条件为减少的middle小于增加的middle
        */
        let shots = [this.requirements.shotA, this.requirements.shotB, this.requirements.shotC]
        let prices = []
        prices[0] = shots[0].shot.buy1
        let quote = prices[0] * (1 - this.feeRate)
        prices[1] = shots[1].shot.sell1
        let loss = prices[1] * (1 + this.feeRate)
        prices[2] = shots[2].shot.buy1
        let profit = quote * prices[2] * (1 - this.feeRate)
        this.log("-pl ~~~", profit, loss, profit - loss)
        let rate = profit / loss - 1
        return rate
    },
    ...
}
```


### 创建订单

通过套利套件可以知道套利的方向和套利的大致盈利，这时我们可以开始下订单了。

通过 `shot` 获取 `base-quote` 交易对的下单价格，而下单数量不可随意取值。可以通过 `depth` 数据分析得出当前交易对的下单数量，方法是将同一个交易方向的所有 `depth` 价格进行排序，得到买入最大价格和卖出最小价格相应的交易数量。使用价格和数量下单后，等待订单完成后，根据该交易对的成交量，同时在其他两个交易对进行交易对冲。

> 若 `base-quote` 交易对的订单状态在一定时间内始终没有发生预期的变化，则应视为放弃本次套利机会。
> 

```
module.exports = {
	...
	atCreateOrder(stale, direction) {
        let shot = this.requirements.shotA.shot
        let depth = this.requirements.depthA.depth
        let runtime = this.requirements.marketA.runtime
        let side = direction && 1 || -1
        let price = 0
        let amount = 0
        let datas = depth.filter(data => data[1] * side > 0).sort((a, b) => (b[0] - a[0]) * side) || []
        if (!datas.length) {
            this.setState("watch")
        } else {
            price = (shot.buy1 + shot.sell1) / 2
            amount = datas[0][1]
        }
        let order = runtime.createOrder({price, amount})
        this.setState("waitOrder", order, runtime)
    },
    
    atWaitOrder(stale, order, runtime) {
        this.nextTick(() => {
            order = runtime.getOrder({ pid: order.pid })
            if (order.state == "closed" || order.state == "partial") {
                this.log("order closed ~~~", order)
                let dealtAmount = order.transferedAmount
                let shots = [this.requirements.shotB.shot, this.requirements.shotC.shot]
                let runtimes = [this.requirements.marketB.runtime, this.requirements.marketC.runtime]
                let side = dealtAmount > 0 && 1 || -1
                shots.forEach((shot, i) => {
                    let aRuntime = runtimes[i]
                    let price = (shot.buy1 + shot.sell1) / 2
                    let amount = dealtAmount * -1
                    if (i == 1) {
                        amount = dealtAmount * order.price * (1 + this.feeRate * side)
                    }
                    this.log(price, amount)
                    aRuntime.createOrder({ price, amount })
                })
                this.setState("watch")
            } else if (order.state == "error" || order.state == "canceled") {
                this.setState("watch")
            } else {
                if (order.state == "book" || order.state == "pending" && this.now - order.intentAt > this.maxWaitInterval) {
                    this.log("order passed ...")
                    runtime.cancelOrder({ pid: order.pid })
                    this.setState("watch")
                    return
                }
                this.setState("waitOrder", order, runtime)
            }
        })
    },
	...
}
```

### [完整实现](https://github.com/bladehubdocs/bladehub-doc-cn/blob/master/strategies/triangular_advance.executor.js)
