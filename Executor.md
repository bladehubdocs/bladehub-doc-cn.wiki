# Executor

目录

<!-- TOC -->

- [概念](#概念)
    - [Executor 文件](#executor-文件)
    - [Executor 实例](#executor-实例)
    - [Executor 文件作为模块输出](#executor-文件作为模块输出)
    - [Executor 文件基本结构](#executor-文件基本结构)
- [状态机](#状态机)
    - [BladeHub 系统中的状态机](#bladehub-系统中的状态机)
    - [状态机的基本用法](#状态机的基本用法)
        - [`this.setState()`](#thissetstate)
        - [`atSomeState()`](#atsomestate)
    - [实现一个简单的状态机](#实现一个简单的状态机)
    - [状态机的好处](#状态机的好处)
- [Executor 运行状态](#executor-运行状态)
    - [`panic` 状态](#panic-状态)
    - [`halt` 状态](#halt-状态)
- [设置代理](#设置代理)
    - [在 ExchangeRuntime 环境下单独设置代理](#在-exchangeruntime-环境下单独设置代理)
    - [在 Executor 环境下设置全局代理](#在-executor-环境下设置全局代理)

<!-- /TOC -->

***

<a id="markdown-概念" name="概念"></a>
## 概念
Executor 是具体执行策略的工具。在 BladeHub 中，我们可以通过 Executor 和 Bucket 结合的方式，来完成策略的开发、执行、测试和统计等。

<a id="markdown-executor-文件" name="executor-文件"></a>
### Executor 文件
在 BladeHub 系统中，我们的策略以策略文件（即 Executor 文件）的方式编写和保存。

Executor 文件目前支持用 [JavaScript] (https://developer.mozilla.org/en-US/docs/Web/JavaScript) 语言编写。


<a id="markdown-executor-实例" name="executor-实例"></a>
### Executor 实例
编写好的 Executor 文件，可以被添加至 Bucket 来在系统中执行。为了区分 Executor 文件，我们把在系统中执行的 Executor 称作 Executor 实例。

自然地，可以从一个 Executor 文件创建和执行多个 Executor 实例。


<a id="markdown-executor-文件作为模块输出" name="executor-文件作为模块输出"></a>
### Executor 文件作为模块输出
BladeHub 系统使用了模块化方式来组织代码。一个 Executor 会被封装为一个单独的模块（Module）。

我们可以通过简单的模块输出语法 `module.exports = {}` 来定义 Executor 模块的输出接口，这样编写好的 Executor 文件就能够以模块的形式由系统的其他模块（比如 Decider 等）加载和使用。

一个最简单的 Executor 文件：
```
module.exports = {
    isExecutor: true
}
```

<a id="markdown-executor-文件基本结构" name="executor-文件基本结构"></a>
### Executor 文件基本结构
Executor 包含以下属性和方法：
* `isExecutor` 属性
    * 指明为 Executor 文件，值为 `true`
* `initialState` 属性
    * 初始[状态](#状态机)
    * 值为状态名称，使用[驼峰](https://en.wikipedia.org/wiki/Camel_case)格式命名
    * 比如可以将初始状态设置为`"watch"`（监听）状态
* `tickInterval` 属性
    * 两个 [[Tick]] 之间的时间间隔，默认为`1000`（毫秒）
* `setup()` 方法
    * 初始化方法，Executor 实例初始化的时候调用该方法，同来用来设置运行时所需要
* 一组 `atSomeState()` 方法
    * 状态处理方法
    * 方法名中的 `SomeState` 定义了状态的名称为 `"someState"`
    * 方法名使用驼峰命名，即状态名首字母大写
    * 状态处理方法用来定义该状态下策略的行为，以及跳转到其他状态
    * 比如可以通过 `atWatch()` 方法来定义 `watch` 状态，和该状态下的策略行为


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

***

<a id="markdown-状态机" name="状态机"></a>
## 状态机

<a id="markdown-bladehub-系统中的状态机" name="bladehub-系统中的状态机"></a>
### BladeHub 系统中的状态机
BladeHub 使用了状态机机制。

BladeHub 系统里的状态机比通常所说的 [FSM](https://en.wikipedia.org/wiki/Finite-state_machine) （有限状态机）使用起来简单许多，状态的定义、触发、处理更加简洁直观。

<a id="markdown-状态机的基本用法" name="状态机的基本用法"></a>
### 状态机的基本用法

<a id="markdown-thissetstate" name="thissetstate"></a>
#### `this.setState()`
通过 `this.setState()` 方法可以跳转到指定状态。

参数
* `stateName`
    * 第一个参数为跳转到的状态的名称
* `...options`
    * 可以传入更多参数，来给[状态处理方法](#atsomestate)传递数据
    * 可选参数

比如可以通过 `this.setState("watch")` 跳转到 `watch` 状态；也可以通过 `this.setState("watch", Date.now())` 将当前时间传给 `atWatch()` 方法



<a id="markdown-atsomestate" name="atsomestate"></a>
#### `atSomeState()`
通过 `atSomeState()` 方法定义状态和该状态下的行为。

参数
* `this.setState()`方法第一个参数（状态名称 `"someState"`）之外的参数传给`atSomeState`

比如`this.setState("someState", arg1, arg2)` 可以将参数 arg1、 arg2 传给`atSomeState(arg1, arg2)`

<a id="markdown-实现一个简单的状态机" name="实现一个简单的状态机"></a>
### 实现一个简单的状态机

我们定义两个状态分别为 `watch` 和 `log`：
* `watch` 状态下总是在下一个 tick 跳转到 `log` 状态，并将当前时间作为参数传给 `atLog()`
* `log` 状态下将接收到参数作为日志打印出来（`this.log`），然后回到 `state` 状态



代码示例：
```
module.exports = {
    isExecutor: true,
    initialState: "watch",
    tickInterval: 1000,
    atWatch() {
        this.nextTick(() => {
            this.setState("log", Date.now())
        })
    }
    atLog(time) {
        this.log(time)
        this.setState("watch")
    }
}
```


<a id="markdown-状态机的好处" name="状态机的好处"></a>
### 状态机的好处

状态机为策略的编写和调试带来了很多好处：

* 随时暂停、启动策略
* 更新代码文件后重启实例，可以从中断状态处恢复运行，保存原来的运行状态和数据
* 调试方便，即使不添加额外的运行日志，也可以知道当前策略的运行状态信息
* 为可视化编程，模块化部署等扩展功能提供基础

***

<a id="markdown-executor-运行状态" name="executor-运行状态"></a>
## Executor 运行状态

<a id="markdown-panic-状态" name="panic-状态"></a>
### `panic` 状态
异常状态。

当策略运行遇到不可恢复的错误状态时，策略会进入 `panic` 状态。

可以在策略平台进行重置状态（Recover）操作，将策略恢复至指定状态来重新运行策略。


<a id="markdown-halt-状态" name="halt-状态"></a>
### `halt` 状态
暂停状态。

可以在策略平台进行暂停（Halt）操作，让策略进入 `halt` 状态。进行继续（Continue）操作，可以让策略从 `halt` 状态恢复至 `halt` 前的状态并继续运行。


***

<a id="markdown-设置代理" name="设置代理"></a>
## 设置代理

设置自定义代理运行 Executor，有以下两种方式：

<a id="markdown-在-exchangeruntime-环境下单独设置代理" name="在-exchangeruntime-环境下单独设置代理"></a>
### 在 ExchangeRuntime 环境下单独设置代理
具体设置参考 [ExchangeRuntime 代理](ExchangeRuntime#代理)

<a id="markdown-在-executor-环境下设置全局代理" name="在-executor-环境下设置全局代理"></a>
### 在 Executor 环境下设置全局代理
暂不支持