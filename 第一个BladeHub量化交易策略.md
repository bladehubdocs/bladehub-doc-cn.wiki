# 第一个 BladeHub 量化交易策略

## 开始之前
这篇教程会使用 BladeHub 量化策略平台来实现一个 SMA （Simple Moving Average，简单移动平均线）量化交易策略，并在 BladeHub 提供的回测系统中尝试运行该策略。

我们可以同时参考：
* [BladeHub 使用手册]()
* [BladeHub 基本概念]()

实际在 [BladeHub]() 系统中编写和运行我们的第一个 BladeHub 量化交易策略。

***

## 创建策略文件
### 进入量化策略平台
浏览器打开 [量化策略平台](http://terminal.bladehub.io/bucket)，然后选择一个 [连接点]() 来连接至该连接点。 

### 创建一个新的策略文件
在 BladeHub 系统中，策略以 [Executor]() 的方式来定义。编写好的 Executor 可以配合 [Bucket]() 和 [Decider]() 来运行策略。

点击**打开策略管理**，从文件树创建一个新的策略文件。输入策略名称，比如 `sma`，系统会创建对应的 `sma.executor.js` 文件。

文件创建成功后，会自动在策略代码编辑器中打开。

### 使用 JavaScript 语言
在 BladeHub 系统中，量化策略使用  [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) 语言来书写。没有使用过 JS 语言也不用担心，它足够简单，我们可以边实现策略边熟悉一些基本语法。

### 使用状态机
Executor 使用[状态机]()的方式来维护运行状态，我们可以通过实际代码逐步了解状态机的使用方式。

***

## 编写策略代码
### SMA 策略交易方法
运用 SMA 可以有不同的交易方法，这里我们实现最简单的一种：
1. 构建两条价格均线，我们分别称为短期均线和长期均线
2. 两条价格均线相交时，如果短期价格大于长期价格则买进，反之卖出

下面我们开始编写策略代码。

### Executor 文件基本结构
[Executor]() 通常包含：
* `isExecutor` 指明为 Executor 文件，值为 `true`
* `initialState` 初始[状态]() ，通常定义为 `watch` （监听）状态
* `tickInterval` 两个 [tick]() 之间的时间间隔，默认为`1000`（毫秒）
* `setup()` 初始化方法
* `atSomeState()` 状态处理方法，比如可以定义 `atWatch()` 方法来处理 `watch` 状态


代码示例：
```
module.export = {
    isExecutor: true,
    initialState: "watch",
    tickInterval: 1000,
    setup() {

    }
    atWatch() {

    }
}
```


### 在 `setup()` 方法中声明 `TradeContext`
[TradeContext]()  用于数据源和交易对象，通常作为获取系统数据的方法的参数。Executor 的 [setup() 方法]() 用于定义策略的初始化操作

我们先在 Executor 的 `setup()` 方法里声明一个 `TradeContext`：
```
// ...
setup() {
    let context = {
        sp: "huobi",
        front: "btc",
        back: "usdt",
        name: "huobi_btc_usdt",        
    }
}
// ...

```

`TradeContext` 定义了以下信息：
* 交易所为 `huobi`
* 交易对为 `btc/usdt`

### 通过 `Requirement` 获取数据
在 BladeHub 系统中，我们可以通过 [Requirement]() 来获取系统提供的各种系统数据。这里我们获取 [trades]()（最近时段的交易订单）数据，用于后续计算平均价格。

`Requirement` 需要用到之前声明的 `TradeContext`。同时我们为长期均线、短期均线分别定义两个 `Requirement`，分别为 `longTrades` 和 `shortTrades`。通过设置不同的 `duration` （时段）来获取不同时段内的交易订单，这里我们分别设置为 30 分钟和10 分钟。 

代码示例：
```

// ...
setup() {
    let context = {
        sp: "huobi",
        front: "btc",
        back: "usdt",
        name: "huobi_btc_usdt",        
    }
    let longPeriod = 30 * 60 * 1000
    let shortPeriod = 10 * 60 * 1000 
    this.requirements = {
        longTrades: {
            type: "trades",
            context: context,
            duration: longPeriod,
        },
        shortTrades: {
            type: "trades",
            context: context,
            duration: shortPeriod,
        },
    }
}
// ...

```

### 在 `nextTick()` 方法中计算平均价格
为了计算每个 `tick` 的平均价格`longPrices` 和 `shortPrices`，我们需要用到：
* `atWatch()` [状态]() 处理方法，在 `watch` 状态时执行
* [nextTick()]() 方法，定义下一个 `tick` 时执行的回调函数
* `trades` 数据上的 `price` 字段

代码示例：
```
// ...
setup() {
    // ...
}
atWatch() {
    this.nextTick(() => {
        let longTrades =  this.requirements.longTrades
        let longPrices = longTrades.datas.map((trade)=>{
            return trade.price
        })
        
        let shortTrades =  this.requirements.shortTrades
        let shortPrices = shortTrades.datas.map((trade)=>{
            return trade.price
        })
    })
}

// ...
```

这里我们可以实现一个简单的 `getAvg()` 方法来计算均价 `longAvg` 和 `shortAvg`。然后在 `nextTick()` 方法里计算当前 tick 的均价。

这里我们可以使用 [this.data]() 来把均价数据存下来，这样就可以通过 `this.data.longAvg` 和 `this.data.longAvg` 获取上一个 tick 的均价数据。

代码示例：
```
// ...
setup() {
    // ...
}
getAvg(numbers) {
    let sum = 0
    for (let i = 0; i<numbers.length; i++) {
        sum = sum + numbers[i]
    }
    return sum/numbers.length
}
atWatch() {
    this.nextTick(() => {
        // ...
        let longAvg = this.getAvg(longPrices)  
        let shortAvg = this.getAvg(shortPrices)
        
        this.data.longAvg = longAvg
        this.data.shortAvg = shortAvg
    })   
}
// ...
```

### 通过 `OptionDefinition` 实现可视化配置



### 使用 `ExchangeRuntime` 实现订单交易
在 BladeHub 系统中，我们可以使用  [ExchangeRuntime]() 提供的 API 来实现订单交易。`ExchangeRuntime` 将[各交易所]()参差不齐的 API 进行封装，使[交易 API]() 对调用者透明。

这里我们可以声明一个 [runtime]() 类型的`Requirement` 获取需要的 `ExchangeRuntime`，然后增加一个 `createOrder` 状态来发起订单交易：
* 添一个新的 `runtime` 类型`Requirement` 到 `this.requirements`，命名为 `market`
* 增加 `atCreateOrder()` 状态处理方法，接受订单信息作为参数
* 使用 `this.requirements.market.runtime.createOrder()` 方法并传入订单信息发起交易

代码示例：
```
// ...
setup() {
    //...
    this.requirements = {
        // ...
        market: {
            type: "runtime",
            context: context,
            key: this.option.targetCredential.key,
            secret: this.option.targetCredential.secret
        },
    }
    // ...
}
atCreateOrder(stale, info) {
    this.requirements.market.runtime.createOrder(info)
}
// ...
```

*状态处理方法参数的说明*
状态处理方法的第一个参数为 [stale]()，这里我们使用第二个参数 `info` 来传递订单信息。

### 使用 `setState()` 方法触发 `createOrder`

现在我们可以在 `atWatch()` 中判断均价触发 `createOrder` 来发起交易，或者继续 `watch`：
* 如果 `shortAvg >= longAvg` 且上一 tick 均价`this.data.shortAvg < this.data.longAvg` 时，触发 `createOrder` 下买单（`amount` 为负数）
* 如果 `shortAvg <= longAvg` 且上一 tick 均价`this.data.shortAvg > this.data.longAvg` 时，触发 `createOrder` 下卖单（`amount` 为负数）
* 否则回到 `watch` 状态
* 保存当前 tick 的均价

代码示例：
```
// ...
atWatch() {
    this.nextTick(() => {
        // ...
        if (shortAvg >= longAvg && this.shortAvg < this.longAvg) {
            this.setState("createOrder", {
                price: this.requirements.shot.shot.sell1,
                amount: this.amount,
                marketOnly: true
            })
        } else if (shortAvg <= longAvg && this.shortAvg >this.longAvg) {
            this.setState("createOrder", {
                price: this.requirements.shot.shot.buy1,
                amount: -this.amount,
                maketOnly: true
            })
        } else {
            this.setState("watch")
        }
                        
        this.shortAvg = shortAvg
        this.longAvg = longAvg
    })
}

//...
```

*订单价格的说明*
`ExchangeRuntime` 的 `createOrder()` 方法的参数**总是**要包含价格（期望价格）字段 `price` 。保证总是可以计算出订单[滑点（Slippage）]()。即使是市价单（`marketOnly: true`）。

通常可以使用 [shot]() 类型的 `Requirement` 获取到的买一卖一信息计算合适的 `price`。这里我们直接使用 `shot.sell1` 作为买单价格， `shot.buy1` 作为卖单价格。

代码示例：
```
// ...
setup() {
    // ...
    this.requirements = {
        //...
        shot: {
            type: "shot",
            context: context,
        },
    }
    // ...
}
// ...
```


最后我们需要在 `createOrder` 完成后回到 `watch` 状态。

代码示例：
```
atCreateOrder(stale, info) {
    this.requirements.market.runtime.createOrder(info)
    this.setState("watch")
}
```


### 完整实现
```

```
***

## 运行策略

