# ExchangeRuntime

目录
<!-- TOC -->

- [概念](#概念)
    - [TradeContext](#tradecontext)
    - [OrderManager](#ordermanager)
    - [BalanceManager](#balancemanager)
- [交易](#交易)
    - [createOrder](#createorder)
    - [createOrders](#createorders)
    - [cancelOrder](#cancelorder)
    - [cancelOrders](#cancelorders)
    - [orders&balance](#ordersbalance)
    - [代理](#代理)
- [API](#api)
    - [各交易所API支持情况表格](#各交易所api支持情况表格)

<!-- /TOC -->

***

<a id="markdown-概念" name="概念"></a>
## 概念
ExchangeRuntime使将系统能够与各大交易所进行实时交互，我们通过ExchangeRuntime将交易所层次不齐的API统一起来以实现内部一致的功能。其主要功能是对接交易所API进行实时交易并获取用户交易相关数据，如订单数据和当前用户余额等。每个交易所都有各自的ExchangeRuntime通过基类实现统一的接口，下面就ExchangeRuntime相关概念进行简单的说明。

<a id="markdown-tradecontext" name="tradecontext"></a>
### TradeContext
TradeContext是一个交易上下文，包含交易所名称(*sp*)、Base货币(*front*)、Quote货币(*back*)等信息。

<a id="markdown-ordermanager" name="ordermanager"></a>
### OrderManager
OrderManager用于管理用户订单，这里的用户订单是已经将交易所内部订单数据转化为系统订单数据[MyOrder](https://github.com/NStal/bladehub-doc-cn/wiki/Bladehub%E7%B3%BB%E7%BB%9F%E5%9F%BA%E6%9C%AC%E6%A6%82%E5%BF%B5#myorder)。
ExchangeRuntime会在每次订单发生变化时(不管是通过API造成的订单变化还是远程推送来的订单)都会对订单进行及时更新并发出事件。
* 属性
```
public orders: OrderManager = new OrderManager()
```

<a id="markdown-balancemanager" name="balancemanager"></a>
### BalanceManager
与OrderManager类似，BalanceManager负责管理用户虚拟货币余额数据，包括可用余额和全部余额。这里需要注意的是，由于各交易所币种名称可能各不相同，系统用户币种会与交易所显示币种名称会有所不同。我们在内部维护了一个所有币种的列表和币种映射列表，如bitfinex的usd对应系统的usdt。
* 属性
```
// 全部余额
balance: BalanceManager = new BalanceManager()
// 可用余额
usableBalance: BalanceManager = new BalanceManager()
```

<a id="markdown-交易" name="交易"></a>
## 交易
<a id="markdown-createorder" name="createorder"></a>
### createOrder
```
createOrder(option: {
        price: number,
        amount: number,
        marketOnly?: boolean
        postOnly?: boolean
    }, callback: Callback<MyOrder> = () => { }): MyOrder
```
createOrder方法通过调用原生交易所api生成MyOrder对象并更新OrderManager相应的订单，目前支持以下参数：
* price: 必选参数，下单价格。
* amount： 必选参数，下单数量，表示用户买或卖的货币数量而非交易总额。
* marketOnly：可选参数，true表示市价单，false表示限价单，默认false。
* postOnly：可选参数，true表示创建postOnly订单，false为普通订单。

postOnly: 部分交易所(如[bitmex](https://www.bitmex.com/))支持的订单类型，表示一种只接受无法立即成交的限价单，保证用户能够赚取差价，若该订单会立即成交会被交易所取消。

部分交易所如[kucoin](https://www.kucoin.com/)不支持市价单以及大部分交易所不支持postOnly订单，若相应的值设为true，该方法会作相应的错误提示。
* 创建订单实例
```
// runtime: MarketCoreService.ExchangeRuntime
// sp: okex  front: btc  back: usdt
// return: MarketCoreService.MyOrder
let order = runtime.createOrder({
    price: 6000,
    amount: -1,
    marketOnly: false,
    postOnly: false
}, (err, result) => {
// do something
})
```
<a id="markdown-createorders" name="createorders"></a>
### createOrders
```
createOrders(options: {
        price: number,
        amount: number,
        marketOnly?: boolean,
        postOnly?: boolean
    }[], callback: Callback<MyOrder[]> = () => { }): MyOrder[]
```
批量创建订单，若交易所原生api不支持批量创建，则由**createOrder**模拟所得。
* 创建多个订单实例
```
// runtime: MarketCoreService.ExchangeRuntime
// sp: okex  front: btc  back: usdt
// return: MarketCoreService.MyOrder[]
let orders = runtime.createOrders([{
    price: 6000,
    amount: -1,
    marketOnly: false,
    postOnly: false
}, {
    price: 6000,
    amount: 1,
    marketOnly: false,
    postOnly: false
}], (err, result) => {
// do something
})
```

<a id="markdown-cancelorder" name="cancelorder"></a>
### cancelOrder
```
cancelOrder(option: {
        pid: string
    }, callback: Callback<MyOrder> = () => { }): MyOrder
```
cancelOrder方法通过调用原生交易所api取消用户订单。订单取消成功后，该订单状态设为“canceled”，否则为“error”，然后更新订单。
* 取消订单实例
```
// return: MarketCoreService.MyOrder
let order = runtime.cancelOrder({
    pid: c989629f-feca-4bda-8040-bada98a04216
}, (err, result) => {
// do something
})
```

<a id="markdown-cancelorders" name="cancelorders"></a>
### cancelOrders
```
// return: MarketCoreService.MyOrder[]
cancelOrders(options: {
        pid: string
    }[], callback: Callback<MyOrder[]> = () => { }): MyOrder[]
```
批量取消订单，若交易所原生api不支持批量取消，则由**cancelOrder**模拟所得。

* 取消多个订单实例
```
// return: MarketCoreService.MyOrder[]
let orders = runtime.cancelOrders([{
    pid: "fec2595b-b82a-491c-8ad1-bd0b1fe8d9e2"
}, {
    pid: "f0063f0c-1804-44d9-b7d6-6230040b4980"
}], (err, result) => {
// do something
})
```

<a id="markdown-ordersbalance" name="ordersbalance"></a>
### orders&balance
系统通过websocket订阅用户orders和balance数据或者轮询调用API的方式实时更新用户订单列表和余额数据。
* 更新订单
```
// order: MarketCoreService.MyOrder
this.orders.update(order)
```
* 发送订单事件
```
this.orders.emit("order", order)
this.orders.emit("orders", this.orders.orders.slice())
```

* 更新余额
```
// runtime: MarketCoreService.ExchangeRuntime
// all, available: MarketCoreService.BalanceList
runtime.balance.sync(all)
runtime.balance.sync(available)
```
* 发送余额事件
```
// runtime: MarketCoreService.ExchangeRuntime
runtime.events.emit("balance", {
    available,
    all
})
```

<a id="markdown-代理" name="代理"></a>
### 代理

在runtime环境下设置科学上网：
```
// runtime: MarketCoreService.ExchangeRuntime
// proxy: `socks://${host}:${port}`
// host: IP地址，如0.0.0.0
// port: 端口号，如8080
runtime.setProxy(proxy)
```

<a id="markdown-api" name="api"></a>
## API
<a id="markdown-各交易所api支持情况表格" name="各交易所api支持情况表格"></a>
### 各交易所API支持情况表格

|      ex/api     | A1 | A2 | A3 | A4 | A5 | A6 | A7 | A8 |
|:-----------:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
|   **bitfinex**  |  Y |  Y |  S |  S |  N |  N |  N |  N |
|     **okex**    |  Y |  Y |  S |  S |  N |  N |  N |  N |
|    **huobi**    |  Y |  Y |  S |  S |  N |  N |  N |  N |
|    **coinex**   |  Y |  Y |  S |  S |  N |  N |  N |  N |
|   **binance**   |  Y |  Y |  S |  S |  N |  N |  N |  N |
|    **fcoin**    |  Y |  Y |  S |  S |  N |  N |  N |  N |
|    **kucoin**   |  Y |  Y |  S |  S |  Y |  N |  N |  N |
|    **bitmex**   |  Y |  Y |  Y |  Y |  Y |  Y |  Y |  Y |
|   **ethfinex**  |  Y |  Y |  S |  S |  N |  N |  N |  N |
|    **hadax**    |  Y |  Y |  S |  S |  N |  N |  N |  N |
|   **bitstamp**  |  N |  N |  N |  N |  N |  N |  N |  N |
|    **lbank**    |  Y |  Y |  S |  S |  N |  N |  N |  N |
|     **bcex**    |  Y |  Y |  S |  S |  N |  N |  N |  N |
|    **kraken**   |  N |  N |  N |  N |  N |  N |  N |  N |
| **coinbasePro** |  N |  N |  N |  N |  N |  N |  N |  N |

表格说明：

行（api）- api名称

列（ex）- 系统支持的交易所名称，接入的交易所至少支持数据展示，如depth、trade等

A1 - `createOrder`：创建单个订单

A2 - `cancelOrder`：取消单个订单

A3 - `createOrders`：批量创建订单

A4 - `cancelOrders`：批量取消订单

A5 - `cancelAll(option: { side?: "buy" | "sell" }, callback: Callback<MyOrder[]>)`：默认取消所有订单，传入**side**取消所有买入/卖出订单

A6 - `setLeverage(option: { leverage: number }, callback: Callback<number>)`：设置杠杆，回调返回成功设置杠杆的数值

A7 - `appendMargin(option: { amount: number }, callback: Callback<null>)`：追加保证金

A8 - `closePosition(option: { price?: number }, callback: Callback<MyOrder>)`：不传**price**表示以市价单关闭仓位

S  - 交易所本身不支持该api，由其对应api模拟所得。如**createOrders**是由**createOrder**异步模拟的

Y  - 系统支持该api并调用交易所原生api

N  - 系统不支持该api
