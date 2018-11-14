## 基本概念
策略中的大部分数据都是由框架获取并传递给用户,我们可以先声明特定的requirment,以获取到对应的数据

## requirement的结构
每个requirement都含有type和context两个字段.
* type是我们将要使用的requirement的类型
* context是我们要获取信息的交易对.
* 同时,每个requirement还含有两个部分,分别是声明部分以及框架依据声明返回的数据
* 不同requirement的声明字段和返回数据字段不同

## requirement基本使用
在策略中的setup中,使用`this.requirements={
  用户自定义名称:requirement的声明结构
}`
来声明需要使用的requiremnt,
在具体的策略代码中我们可以通过this.requirements.`用户自定义的名称`.`对应的数据字段`来获得返回的数据

比如我们要获得huobi的买卖价格数据,我们需要声明一个type为`shot`的requirement
```javascript
this.requirements={
  huobiShot:{
    type:"shot",
    context:context,  
  }
}
```
* shot类型的requirement没有特别的声明字段,因此声明时,只有`type`,`context`两个字段
* shot类型的数据会放在shot字段中返回
因此在具体策略代码中,我们可以使用`this.requirements.huobiShot.shot`来获取到返回的数据.

如果我们还要获取近一段时间的huobi买卖价格数据,那么我们需要声明一个type为`shots`的requirement
```javascript
this.requirements={
  huobiShot:{
    type:"shot",
    context:context
  },
  huobiShots:{
    type:"shots",
    context:context,
    duration:1000*60*60,
  }
}
```
`shots`类型的requirement有特有的声明字段`duration`,其值应该是毫秒为单位的时间长度
,`shots`其返回的数据字段是datas
那么在策略代码中可以使用`this.requirements.huobiShots.datas`来获得数据

### Requirement的Type
* shot // 这一瞬间的shot
* shots // 最近一段时间的shots
* aggregation // 最近一瞬间的aggregation
* aggregations // 最近一段时间的aggregations
* depth // 当前市场深度
* runtime // ExchangeRuntime
* trades // 最近一段时间的成交记录

#### shot
* 获取当前的买卖单价信息
* 声明
* 返回
```javascript
shot:{
  buy1:number
  //买入价格
  sell1:numner
  //卖出价格
  time
  //该shot的时间戳
  st
  //服务器时间,并不重要
}
```
#### shots
* 获取近一段时间的买卖价格信息
* 声明
```javascript
duration:Time
//以毫秒为单位,最长不超过24小时
```
* 返回
```javascript
datas:Shot[]
//shot类型的requirement的返回数据的数组
```

#### aggregation
* 获取最近的数据聚合信息
* 声明
```javascript
width:Time
//采样宽度
rate:Time
//采样频率
//采样频率和采样宽度为了避免一些错误,我们进行了组合限制,相见本文档的`支持的采样组合`
//后文中的采样频率和采样宽度一样处理,不再另行描述
```
* 返回数据
```javascript
aggregation:{
  begin
  //开始价格
  end
  //结束价格
  max
  //最高价格
  min
  //最低价格
  r
  //rate 采样频率
  w
  //width 采样宽度
  time
  //时间戳
  average
  //平均价格
  buyAmount
  //购买总数量
  sellAmount
  //卖出总数量
  totalAmount
  //sellAmount+buyAmount
  buyVolume
  //购买总价
  sellVolume
  //卖出总价
  totalVolume
  //sellVolume+buyVolume
}
```

#### aggregations
* 最近一段时间的聚合数据
* 声明
```javascript
width
//采样宽度
rate
//采样频率
duration
//以毫秒为单位的时间长度,不得大于24小时
```
* 返回
```javascript
aggregations:Aggregation[]
//aggregation类型的requirement返回的aggregation的数组
```

#### depth
* 获取市场的深度信息
* 声明
* 返回
```javascript
depth:Depth[]
//一个Depth的数组
//Depth是一个[Price,Amount,Time,Count]格式的数组,
```

#### runtime
* runtime会返回和交易所进行交互的方法,调用对应的方法可以完成订单操作,并且返回订单信息
* 订单信息的数据结构详见[Bladehub系统基本入门](https://github.com/NStal/bladehub-doc-cn/wiki/%E7%AD%96%E7%95%A5%E4%B9%A6%E5%86%99%E5%85%A5%E9%97%A8)中的`MyOrder`
* 声明
```javascript
key
//交易所的key
secret
//交易所的secret
```
* 返回
```javascript
runtime:{
  createOrder:(option:{price,amount,marketOnly,postOnly})=>MyOrder,
//创建订单的函数
  cancelOrder:(option:{pid})=>MyOrder
//取消订单的函数
  updateOrder:(option:{pid,price,amount})=>MyOrder
//更新订单的函数
  getOrder:(option:{pid})=>MyOrder
//获取订单的函数
  getOrders:()=>MyOrder[]    
//获取所有订单的函数
}
```

#### trades
* 获取最近一段时间的订单信息
* 声明
```javascript
duration:number
//以毫秒为单位的时间长度,不得大于24小时
```
* 返回
```javascript
datas:Trades[]
//Trade的数据结构如下
{
//id?: number
//price: number
//订单的单价
//amount: number
//定价的数量
//time: number
//时间戳
//st: number
//服务器时间
}
```

### 支持的采样组合
为了避免`采样频率`和`采样宽度`任意组合引起的不可控问题,我们预置了一些组合,用户仅可在这些组合中使用
```javascript
{
    rate: 1,
    width: 1
}, {
    rate: 2,
    width: 2
}, {
    rate: 3,
    width: 3
}, {
    rate: 4,
    width: 4
}, {
    rate: 5,
    width: 5
}, {
    rate: 6,
    width: 6
}, {
    rate: 0,
    width: 2
}, {
    rate: 0,
    width: 3
}, {
    rate: 0,
    width: 4
}, {
    rate: 0,
    width: 5 
}, {
    rate: 0,
    width: 7 
}
//数值和具体时间长度的映射
0:10秒
1:1分钟
2:5分钟
3:15分钟
4:30分钟
5:1小时
6:6小时
7:24小时
8:1周
```
