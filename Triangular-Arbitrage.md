# 三角套利策略 入门篇


前面我们通过编写简单的策略详细说明了系统的策略使用步骤，下面我们通过之前的步骤编写稍稍复杂的量化交易策略。

## 三角套利策略

三角套利是通过多个币种在不同交易所存在价差而产生的一种套利空间，这篇入门教程选择单个交易所的三个币种进行套利。

假设，在 `okex` 交易所中

`ETHBTC` 交易对报价为0.037，

`ETHUSDT` 交易对报价为150，

`BTCUSDT` 交易对报价为4000,

* 在 `ETHBTC` 交易对买一个 `ETH` ，花费约0.037个 `BTC` （当然，在实际交易过程中，要考虑交易滑点和交易手续费等问题，实际会花费更多的 `BTC` ）
* 在 `ETHUSDT` 交易对卖一个 `ETH` ，获得约150个 `USDT` 
* 在 `BTCUSDT` 交易对买0.037个 `BTC` ，花费约0.037*4000=148个 `USDT` 。

此时获得的150个 `USDT` 大于花费的148个 `USDT` ， `ETH` 和 `BTC `数量均保持不变，盈利约2个 `USDT` 。

以上交易行为称为正循环三角套利，还有逆循环三角套利过程在稍后策略编写时再进行说明。


## 创建策略文件

在**策略管理**中创建名为 `triangular` 的策略文件。

打开创建好的文件，初始代码为 `module.exports={isExecutor:true}`

之后我们在 **{ }** 内编写策略代码。

## 代码编写

### 初始化

`tickInterval` 每次tick的时间间隔

`initialState` **executor**状态机的初始状态

`feeRate` 交易手续费率（每个交易所的手续费率可能都不同，为方便起见，这里统一为`0.001`）

`OptionDefinition` 为策略所需的外部参数表单（该类型定义参考 [type.d.ts](https://github.com/bladehubdocs/bladehub-doc-cn/blob/master/type.d.ts#L966) 文件）。该策略中，需要一个交易所的三种不同交易对，并形成封闭的三个交易币种**base**、**quote**和**middle**， 如 `okex-ETHBTC` 、 `okex-ETHUSDT` 、 `okex-BTCUSDT` , **base**为 `ETH` , **quote**为 `BTC` ，**middle**为 `USDT` 。需要三个相应交易所的API密钥，以及每次下单的交易数量。

```
module.exports = {
    isExecutor: true,
    tickInterval: 1000 * 5,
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
            displayName: "base-middle",
            key: "tradeContextB",
            value: {
                type: "tradeContext"
            }
        }, {
            displayName: "quote-middle",
            key: "tradeContextC",
            value: {
                type: "tradeContext"
            }
        }, {
            displayName: "API Credential",
            key: "credential",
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

### 参数校验

这里需要较多的外部参数，对各个参数也有相应的规定，很有可能传入错误的参数。当参数有误时，策略不会正常运行，提示用户进行参数修正。

校验条件如下：

* 三个交易对必须形成封闭的三个交易币种，并严格按照**base-quote**、**base-middle**、**quote-middle**方式选择交易对
* API密钥必须与交易对的交易所一致

```
module.exports = {
	...
	checkOption() {
        let flag = true
        let contexts = [this.option.tradeContextA, this.option.tradeContextB, this.option.tradeContextC]
        if (contexts[1].front != contexts[0].front || contexts[2].front != contexts[0].back || contexts[1].back != contexts[2].back) {
            this.log("Invalid triangular context.")
            flag = false
        }
        
        let credential = this.option.credential
        for (let context of contexts) {
            if (!credential || credential.sp != context.sp) {
                this.log(`Invalid sp ${context.sp}.`)
                flag = false
                break
            }
        }
        return flag
    },
	...
}
```

### 数据配置

通过`setup()`方法配置所需数据，主要配置 `Requirement` 数据（类型定义参考 [type.d.ts](https://github.com/bladehubdocs/bladehub-doc-cn/blob/master/type.d.ts#L173) ）。

为获取各个交易对的实时报价信息，我们需要 `Requirement` 的 `shot` （买一卖一价格）数据以及下单所需的 `runtime` 结构。并保存参数校验结果。

```
module.exports = {
	...
    data: {
        isValidOption: false,
    },
    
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
            runtimeA: {
                type: "runtime",
                context: this.option.tradeContextA,
                credential: this.option.credential
            },
            runtimeB: {
                type: "runtime",
                context: this.option.tradeContextB,
                credential: this.option.credential
            },
            runtimeC: {
                type: "runtime",
                context: this.option.tradeContextC,
                credential: this.option.credential
            }
        }
        this.data.isValidOption = this.checkOption()
        this.log("option ~~~~~~", this.option)
        this.log("data ~~~~~", this.data)
    },
	...
}

```

### 套利条件

获取所需的买一卖一数据：

```
let shots = [this.requirements.shotA, this.requirements.shotB, this.requirements.shotC]
```

定义下单价格：

```
let prices = []
```

**正循环套利**：

* 买入1个**base-quote**，计算价格及**quote**减少量

```
prices[0] = shots[0].shot.sell1
let quote = prices[0] * (1 + this.feeRate)
```

* 卖出等量的**base-middle**，计算价格及**middle**增加量

```
prices[1] = shots[1].shot.buy1
let profit = prices[1] * (1 - this.feeRate)
```

* 买入**quote**减少量相同的**quote-middle**，计算价格及**middle**减少量

```
prices[2] = shots[2].shot.sell1
let loss = quote * prices[2] * (1 + this.feeRate)
```

* 计算盈利率

```
let rate = profit / loss - 1
```

**逆循环套利**：

* 卖出1个**base-quote**，计算价格及**quote**增加量

```
prices[0] = shots[0].shot.buy1
let quote = price[0] * (1 - this.feeRate)
```

* 买入等量的**quote-middle**，计算价格及**middle**减少量

```
prices[1] = shots[1].shot.sell1
loss = price[1] * (1 + this.feeRate)
```

* 卖出**quote**减少量相同的**quote-middle**，计算价格及**middle**增加量

```
let prices[2] = shots[2].shot.buy1
let profit = quote * prices[2] * (1 - this.feeRate)
```

* 计算盈利率

```
let rate = profit / loss - 1
```

**比较盈利率**：

* 若正循环盈利率和逆循环盈利率都小于0，则表示没有套利空间，返回初始状态

```
this.setState("watch")
```

* 若正循环盈利较大，则使用正循环下单信息下单，否则使用逆循环下单信息下单



### 创建订单

使用之前定义的`reqirements`配置项的`runtime`类型下单，调用其`createOrder`方法。

> 注意
> 
> 该策略中，由于使用了三种不同的交易对，所以需要用对应的`runtime`下单。
> 
> 为方便起见，我们让三种交易对同时下单，在之后的进阶篇会讲解等待订单完成后再下其余的订单。


* 设置下单价格

```
let price = (shot.buy1 + shot.sell1) / 2
```

* 设置下单数量

```
let amount = this.option.amount
```

> 注意
> 
> 在该策略中，实际的下单价格和下单数量应更为复杂，
> 
> 下单价格不是简单的买一卖一平均值，下单数量应根据市场深度数量的上次下单的成交量决定，
> 
> 这也会在之后的进阶篇讲解


```
...
atCreateOrders(stale, direction) {
    let shots = [this.requirements.shotA.shot, this.requirements.shotB.shot, this.requirements.shotC.shot]
    let runtimes = [this.requirements.runtimeA.runtime, this.requirements.runtimeB.runtime, this.requirements.runtimeC.runtime]
    let sides = this.getTradeSides(direction)
    shots.forEach((shot, i) => {
        let runtime = runtimes[i]
        let price = (shot.buy1 + shot.sell1) / 2
        let amount = this.option.amount
        if (i == 2) {
                amount *= (shots[0].buy1 + shots[0].sell1) / 2 * (1 + this.feeRate)
        }
        runtime.createOrder({
            price, amount: sides[i] * amount
        })
    })
    this.setState("watch")
},

getTradeSides(direction) {
    if (direction) {
        return [1, -1, 1]
    } else {
        return [-1, 1, -1]
    }
}
...
```


### [完整实现](https://github.com/bladehubdocs/bladehub-doc-cn/blob/master/strategies/triangular.executor.js)
