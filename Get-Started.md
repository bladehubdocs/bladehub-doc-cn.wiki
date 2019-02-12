# 第一个 BladeHub 量化交易策略


<a id="markdown-开始之前" name="开始之前"></a>
## 开始之前
这篇教程会使用 BladeHub 量化策略平台来实现一个 SMA （Simple Moving Average，简单移动平均线）量化交易策略，并在 BladeHub 提供的回测系统中尝试运行该策略。

我们可以同时参考：
* [BladeHub 使用手册](User-Guide)
* [BladeHub 基本概念](Concepts)

实际在 [BladeHub系统]() 中编写和运行我们的第一个 BladeHub 量化交易策略。

这篇策略教程将包含：

<!-- TOC -->

- [开始之前](#开始之前)
- [创建策略文件](#创建策略文件)
    - [进入策略平台](#进入策略平台)
    - [创建一个新的策略文件](#创建一个新的策略文件)
    - [使用 JavaScript 语言](#使用-javascript-语言)
    - [使用状态机](#使用状态机)
- [编写策略代码](#编写策略代码)
    - [SMA 策略交易方法](#sma-策略交易方法)
    - [Executor 文件基本结构](#executor-文件基本结构)
    - [在 `setup()` 方法中定义 `TradeContext`](#在-setup-方法中定义-tradecontext)
    - [通过 `Requirement` 获取数据](#通过-requirement-获取数据)
    - [在 `nextTick()` 方法中计算平均价格](#在-nexttick-方法中计算平均价格)
    - [通过 `OptionDefinition` 实现可视化配置](#通过-optiondefinition-实现可视化配置)
    - [使用 `ExchangeRuntime` 实现订单交易](#使用-exchangeruntime-实现订单交易)
    - [使用 `setState()` 方法触发 `createOrder`](#使用-setstate-方法触发-createorder)
    - [完整实现](#完整实现)
- [运行策略回测](#运行策略回测)
    - [创建回测 `Bucket`](#创建回测-bucket)
    - [创建 `Decider`](#创建-decider)
    - [选择并运行 `Executor`](#选择并运行-executor)
    - [查看运行状态](#查看运行状态)
    - [打印运行日志调试策略](#打印运行日志调试策略)
    - [编辑并重启策略](#编辑并重启策略)
    - [查看运行结果](#查看运行结果)
    - [查看回测结果](#查看回测结果)

<!-- /TOC -->

***

<a id="markdown-创建策略文件" name="创建策略文件"></a>
## 创建策略文件
<a id="markdown-进入策略平台" name="进入策略平台"></a>
### 进入策略平台
浏览器打开 [策略平台](http://terminal.bladehub.io/bucket)，然后选择一个 [连接点]() 来连接至该连接点。 

<a id="markdown-创建一个新的策略文件" name="创建一个新的策略文件"></a>
### 创建一个新的策略文件
在 BladeHub 系统中，策略以 [Executor]() 的方式来定义。编写好的 Executor 可以配合 [Bucket]() 和 [Decider]() 来运行策略。

点击**打开策略管理**，从文件树创建一个新的策略文件。输入策略名称，比如 `sma`，系统会创建对应的 `sma.executor.js` 文件。

文件创建成功后，会自动在策略代码编辑器中打开。

<a id="markdown-使用-javascript-语言" name="使用-javascript-语言"></a>
### 使用 JavaScript 语言
在 BladeHub 系统中，量化策略使用  [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) 语言来编写。没有使用过 JS 语言也不用担心，它足够简单，我们可以边实现策略边熟悉一些基本语法。

<a id="markdown-使用状态机" name="使用状态机"></a>
### 使用状态机
Executor 使用[状态机]()的方式来维护运行状态，我们可以通过实际代码逐步了解状态机的使用方式。

***

<a id="markdown-编写策略代码" name="编写策略代码"></a>
## 编写策略代码
<a id="markdown-sma-策略交易方法" name="sma-策略交易方法"></a>
### SMA 策略交易方法
运用 SMA 可以有不同的交易方法，这里我们实现最简单的一种：
1. 构建两条价格均线，我们分别称为短期均线和长期均线
2. 两条价格均线相交时，如果短期价格大于长期价格则买进，反之卖出

下面我们开始编写策略代码。

<a id="markdown-executor-文件基本结构" name="executor-文件基本结构"></a>
### Executor 文件基本结构
[[Executor]] 通常包含：
* `isExecutor` 指明为 Executor 文件，值为 `true`
* `initialState` 初始状态 ，这里我们定义为 `"watch"` （监听）状态
* `tickInterval` 两个 [tick](Tick) 之间的时间间隔，默认为`1000`（毫秒）
* `setup()` 初始化方法
* `atSomeState()` 状态处理方法，比如可以通过添加 `atWatch()` 方法来定义 `watch` 状态，和该状态下的策略行为


代码示例：
```
module.exports = {
    isExecutor: true,
    initialState: "watch",
    tickInterval: 1000,
    setup() {

    }
    atWatch() {

    }
}
```


<a id="markdown-在-setup-方法中定义-tradecontext" name="在-setup-方法中定义-tradecontext"></a>
### 在 `setup()` 方法中定义 `TradeContext`
[TradeContext]()  用于数据源和交易对象，通常作为获取系统数据的方法的参数。Executor 的 [setup() 方法]() 用于定义策略的初始化操作

我们先在 Executor 的 `setup()` 方法里定义一个 `TradeContext`：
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

<a id="markdown-通过-requirement-获取数据" name="通过-requirement-获取数据"></a>
### 通过 `Requirement` 获取数据
在 BladeHub 系统中，我们可以通过 [Requirement]() 来获取系统提供的各种系统数据。这里我们获取 [trades]()（最近时段的交易订单）数据，用于后续计算平均价格。

`Requirement` 需要用到之前定义的 `TradeContext`。同时我们为长期均线、短期均线分别定义两个 `Requirement`，分别为 `longTrades` 和 `shortTrades`。通过设置不同的 `duration` （时段）来获取不同时段内的交易订单，这里我们分别设置为 30 分钟和10 分钟。 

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

<a id="markdown-在-nexttick-方法中计算平均价格" name="在-nexttick-方法中计算平均价格"></a>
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

<a id="markdown-通过-optiondefinition-实现可视化配置" name="通过-optiondefinition-实现可视化配置"></a>
### 通过 `OptionDefinition` 实现可视化配置
前面我们通过代码在定义了策略`Requirement` 需要的 `TradeContext` 参数，这样更换交易所或者交易对时，只能重新修改 Executor 文件。

为此，BladeHub 系统提供了 [OptionDefinition]() ，我们可以通过定义 `OptionDefinition` 来生成可视化的表单。`OptionDefinition` 可以定义一个或者多个不同类型 [Definition]() ，每个 `Definition` 将生成一个相应类型的表单项。

策略初始化之前会显示对应表单，从而通过填写表单的形式将需要用到的数据（比如 `TradeContext`）传递给 Executor。


除了 `TradeContext` 之外，我们可以同时配置好每次订单的交易数量 `amount` 以及短/长期均价时段`shortPeriod`、`longPeriod`，以及发起交易订单需要用到的交易所 [APICredential]() ：
* `OptionDefinition`使用 [object]() 类型来定义整个表单， `fields` 字段里可以定义各个表单项
* 使用 [tradeContext]() 类型定义 `TradeContext` 
* 使用 [APICredential]() 类型定义 `APICredential` 
* 使用 [number]() 类型定义 `amount`、`shortPeriod`、`longPeriod`
* 将 `setup()` 中的 `context`、`shortTrades.duration`、`longTrades.duration` 的值分别替换为 `this.option.tradeContext`、`this.option.shortPeriod`、`this.option.longPeriod`
* 使用 `this.option.apiCredential.key` 、`this.option.apiCredential.secret` 定义一个新的 [runtime]() 类型 `Requirement`，命名为`market`

代码示例：
```
// ...
OptionDefinition: {
    type: "object",
    fields: [
        {
            displayName: "TradeContext",
            key: "tradeContext",
            value: {
                type: "tradeContext"
            }
        },
        {
            displayName: "APICredential",
            key: "apiCredential",
            value: {
                type: "apiCredential"
            }
        },
        {
            displayName: "Trade Amount",
            key: "amount",
            value: {
                type: "number"
            }
        },
        {
            displayName: "Short Period(min)",
            key: "shortPeriod",
            value: {
                type: "number"
            }
        },
        {
            displayName: "Long Period(min)",
            key: "longPeriod",
            value: {
                type: "number"
            }
        },
    ]
},
setup() {
    let context = this.option.tradeContext
    this.requirements = {    
        shortTrades: {
            type: "trades",
            context: context,
            duration: this.option.shortPeriod * 60 * 1000
        },
            
        longTrades: {
            type: "trades",
            context: context,
            duration: this.option.longPeriod * 60 * 1000
        },
        market: {
            type: "runtime",
            context: context,
            key: this.option.apiCredential.key,
            secret: this.option.apiCredential.secret
        },
        //...
    }
    // ...
},
// ...
```


<a id="markdown-使用-exchangeruntime-实现订单交易" name="使用-exchangeruntime-实现订单交易"></a>
### 使用 `ExchangeRuntime` 实现订单交易
在 BladeHub 系统中，我们可以使用  [ExchangeRuntime]() 提供的 API 来实现订单交易。`ExchangeRuntime` 将[各交易所]()参差不齐的 API 进行封装，使[交易 API]() 对调用者透明。

这里我们通过前面定义的`this.requirements.market.runtime` 获取需要的 `ExchangeRuntime`，然后增加一个 `createOrder` 状态来发起订单交易：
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
状态处理方法的第一个参数为 `stale`，这里我们使用第二个参数 `info` 来传递订单信息。

<a id="markdown-使用-setstate-方法触发-createorder" name="使用-setstate-方法触发-createorder"></a>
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
                amount: this.option.amount,
                marketOnly: true
            })
        } else if (shortAvg <= longAvg && this.shortAvg >this.longAvg) {
            this.setState("createOrder", {
                price: this.requirements.shot.shot.buy1,
                amount: -this.option.amount,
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


<a id="markdown-完整实现" name="完整实现"></a>
### [完整实现](https://github.com/bladehubdocs/bladehub-doc-cn/blob/master/strategies/sma.executor.js)
```
module.exports={
    isExecutor:true,
    tickInterval: 1000,
    initialState: "watch",
    OptionDefinition: {
        type: "object",
        fields: [
            {
                displayName: "TradeContext",
                key: "tradeContext",
                value: {
                    type: "tradeContext"
                }
            },
            {
                displayName: "APICredential",
                key: "apiCredential",
                value: {
                    type: "apiCredential"
                }
            },
            {
                displayName: "Trade Amount",
                key: "amount",
                value: {
                    type: "number"
                }
            },
            {
                displayName: "Short Period(min)",
                key: "shortPeriod",
                value: {
                    type: "number"
                }
            },
            {
                displayName: "Long Period(min)",
                key: "longPeriod",
                value: {
                    type: "number"
                }
            },
        ]
    },
    setup() {
        let context = this.option.tradeContext
        this.requirements = {
            shortTrades: {
                type: "trades",
                context: context,
                duration: this.option.shortPeriod * 60 * 1000
            },
            
            longTrades: {
                type: "trades",
                context: context,
                duration: this.option.longPeriod * 60 * 1000
            },
            market: {
                type: "runtime",
                context: context,
                key: this.option.apiCredential.key,
                secret: this.option.apiCredential.secret
            },
            shot: {
                type: "shot",
                context: context,
            }
            
        }
    },
    getAvg(numbers) {
        let sum = 0
        for (let i = 0; i<numbers.length; i++) {
            sum = sum + numbers[i]
        }
        return sum/numbers.length
    },
    shortAvg: 0,
    longAvg: 0,
    atWatch() {
        this.nextTick(() => {
            let longTrades =  this.requirements.longTrades
            let longPrices = longTrades.datas.map((trade)=>{
                return trade.price
            })
            let longAvg = this.getAvg(longPrices)
            
            let shortTrades =  this.requirements.shortTrades
            let shortPrices = shortTrades.datas.map((trade)=>{
                return trade.price
            })
            let shortAvg = this.getAvg(shortPrices)
                        
           
            if (shortAvg >= longAvg && this.data.shortAvg < this.data.longAvg) {
                this.setState("createOrder", {
                    price: this.requirements.shot.shot.sell1,
                    amount: this.option.amount,
                    marketOnly: true
                })
            } else if (shortAvg <= longAvg && this.data.shortAvg >this.data.longAvg) {
                this.setState("createOrder", {
                    price: this.requirements.shot.shot.buy1,
                    amount: -this.option.amount,
                    maketOnly: true
                })
            } else {
                this.setState("watch")
            }
            
            this.data.shortAvg = shortAvg
            this.data.longAvg = longAvg
            
            
        }) 
    },
    atCreateOrder(stale, info) {
        let order = this.requirements.market.runtime.createOrder(info)
        this.log("order", order)
        this.setState("watch")
    }
}
```
***

<a id="markdown-运行策略回测" name="运行策略回测"></a>
## 运行策略回测
<a id="markdown-创建回测-bucket" name="创建回测-bucket"></a>
### 创建回测 `Bucket`
* 点击**保存**保存编写好的策略文件
* 点击右上角**关闭**按钮来关闭**策略管理**，回到 **策略平台首页**
* 点击**创建Bucket**按钮，填写 Bucket  名称，比如 `sma-backtest-1`
* 选择 Bucket 类型，这里我们选择回测类型 `BackTest`
* 选择回测的开始和结束时间
* 点击**确认**按钮，完成创建


<a id="markdown-创建-decider" name="创建-decider"></a>
### 创建 `Decider`
* 点击刚刚创建好的 Bucket
* 点击**添加 Decider**按钮
* 选择 Decider 类型，这里我们选择会立即执行策略的 `OnceDecider`


<a id="markdown-选择并运行-executor" name="选择并运行-executor"></a>
### 选择并运行 `Executor`
* 选择好 Decider 后，可以直接继续选择 Executor，这里我们选择刚刚编写好的 `sma`
* 填写我们在 Executor 的 OptionDefinition 中定义好的表单项
* 点击**确认按钮**

<a id="markdown-查看运行状态" name="查看运行状态"></a>
### 查看运行状态
* 点击 Bucket 下 Decider 列表中刚刚创建好的 `OnceDecider` 展开详细信息
* 点击 `sma` 策略下的**编辑**按钮，打开策略管理
* 点击顶部回测工具栏的**继续**按钮，运行回测


<a id="markdown-打印运行日志调试策略" name="打印运行日志调试策略"></a>
### 打印运行日志调试策略
* 我们可以在策略代码中用 [log() 方法]()打印日志信息，比如[完整实现]()中我们在 `atCreateOrder()` 中添加了 `this.log("order", order)` 来打印订单数据 
* 在代码编辑器右边的[调试工具]()中，我们可以查看打印出来的运行日志
* 我们也可以自行修改策略文件，在其他地方打印运行信息


<a id="markdown-编辑并重启策略" name="编辑并重启策略"></a>
### 编辑并重启策略
* 编辑策略文件之后，我们可以点击**保存并重载**按钮来保存策略文件并重启策略

<a id="markdown-查看运行结果" name="查看运行结果"></a>
### 查看运行结果
* 我们可以在代码编辑器右边的[策略调试工具]()中查看运行结果
* **运行日志**会显示系统和 `log()` 方法打印出来的日志结果
* **订单**会显示策略运行中创建的交易订单列表

<a id="markdown-查看回测结果" name="查看回测结果"></a>
### 查看回测结果
* 关闭策略管理后，我们可以在 Decider 列表项中查看 Decider 和 Executor（即当前的`sma`策略）的交易信息，如：订单数量、平均价格、实现盈亏等
* 回到策略平台首页，我们可以在 Bucket 列表项中查看整个回测 Bucket 运行的统计信息，如：订单数量统计、订单状态统计、盈亏统计等

