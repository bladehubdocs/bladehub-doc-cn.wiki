# BladeHub 使用手册

目录

<!-- TOC -->

- [BladeHub 介绍](#bladehub-介绍)
- [用户账号](#用户账号)
    - [注册登录](#注册登录)
    - [本地安全密码](#本地安全密码)
- [全球分析](#全球分析)
    - [交易所-交易对](#交易所-交易对)
    - [K线图/深度图](#k线图深度图)
    - [全网交易](#全网交易)
- [实时盯盘](#实时盯盘)
    - [标签页](#标签页)
    - [聚合图表](#聚合图表)
    - [统计信息](#统计信息)
    - [行情监控](#行情监控)
- [密钥管理](#密钥管理)
    - [交易所API密钥](#交易所api密钥)
- [量化策略平台](#量化策略平台)
    - [连接 End Point](#连接-end-point)
    - [量化策略基本概念](#量化策略基本概念)
        - [Bucket](#bucket)
        - [Decider](#decider)
        - [Executor](#executor)
    - [编写策略](#编写策略)
        - [Executor 文件](#executor-文件)
        - [Executor 编辑器](#executor-编辑器)
        - [Executor 调试器](#executor-调试器)
    - [运行策略](#运行策略)
- [其他](#其他)
    - [设置](#设置)
    - [通知中心](#通知中心)

<!-- /TOC -->

<a id="markdown-bladehub-介绍" name="bladehub-介绍"></a>
## BladeHub 介绍
BladeHub（倍恒）旨在提供高可用、标准化、智能、可靠的数字货币交易工具及服务；为资管团队、量化交易员、量化策略写手和其他数字货币“掘金者”生产中立、专业的交易中间件。

目前 BladeHub 已经开放“全球分析”、“实时盯盘”、“量化策略平台”等服务。




<a id="markdown-用户账号" name="用户账号"></a>
## 用户账号
<a id="markdown-注册登录" name="注册登录"></a>
### 注册登录
使用邮箱、用户名注册登录。


![注册](https://github.com/NStal/bladehub-doc-cn/blob/master/user-manual/register.png)


<a id="markdown-本地安全密码" name="本地安全密码"></a>
### 本地安全密码
设置“本地安全密码”来加密储存在本地的敏感数据，如交易所密钥等。


![本地密码](https://github.com/NStal/bladehub-doc-cn/blob/master/user-manual/local-password.png)



<a id="markdown-全球分析" name="全球分析"></a>
## 全球分析
<a id="markdown-交易所-交易对" name="交易所-交易对"></a>
### 交易所-交易对
目前已接入多家主流交易所：Bitfinex、BitMEX、OKEx、Huobi、CoinEx、Binance、FCoin、KuCoin、Ethfinex、Hadax、Bitstamp、LBank、BCEK、Kraken、Coinbase。

在交易所-交易对面板选择指定交易所和交易对，来查看对应信息。

 
![选择交易所-交易对](https://github.com/NStal/bladehub-doc-cn/blob/master/user-manual/global-trading/1.png)


<a id="markdown-k线图深度图" name="k线图深度图"></a>
### K线图/深度图
目前支持查看K线图和深度图数据。

点击时间周期选择K线图时间周期。

在深度图上移动鼠标显示深度详细信息。




<a id="markdown-全网交易" name="全网交易"></a>
### 全网交易
选择已经添加的交易所API密钥或者添加新密钥，在对应交易所进行交易。


![添加交易所密钥](https://github.com/NStal/bladehub-doc-cn/blob/master/user-manual/global-trading/2.png)

添加交易所API密钥的详细说明，可以参考[密钥管理](#密钥管理)。




<a id="markdown-实时盯盘" name="实时盯盘"></a>
## 实时盯盘
<a id="markdown-标签页" name="标签页"></a>
### 标签页
盯盘系统以类似网页浏览器的“标签页”的方式来帮助组织盯盘信息，每个标签页可以独立命名和配置盯盘信息，例如多个交易对的比对信息等。

点击新增标签页。


![新增标签页](https://github.com/NStal/bladehub-doc-cn/blob/master/user-manual/realtime-analysis/1.png)


<a id="markdown-聚合图表" name="聚合图表"></a>
### 聚合图表
在交易所-交易对面板选择交易所和交易对，所选交易对会被添加至交易对列表面板。

![选择交易对](https://github.com/NStal/bladehub-doc-cn/blob/master/user-manual/realtime-analysis/2.png)


交易对对比列表面板支持对其中的交易对进行“显示/隐藏”、“删除”、“固定显示”、“跳转至交易所信息图表”等操作。

可以通过选择不同时段来切换图表显示时间区域，可以单独设置时间间隔、按照间隔快速切换时段，也可以选择“实时”来自动更新实时信息。

![选择时段](https://github.com/NStal/bladehub-doc-cn/blob/master/user-manual/realtime-analysis/3.png)


在聚合图表上框选区域可以获取框选区域内的统计信息和交易详情。

![框选统计](https://github.com/NStal/bladehub-doc-cn/blob/master/user-manual/realtime-analysis/4.png)




<a id="markdown-统计信息" name="统计信息"></a>
### 统计信息
统计信息包含所选区域的买/卖交易量比例统计和交易所买/卖交易量比例统计。

交易详情包含所选区域的交易量、交易价格、交易时间等详细信息。




<a id="markdown-行情监控" name="行情监控"></a>
### 行情监控
自动监控行情波动。

鼠标移动到行情列表，聚合图表上会显示对应箭头标注。

波动发生会播放声音提示。


![行情监控](https://github.com/NStal/bladehub-doc-cn/blob/master/user-manual/realtime-analysis/5.png)





<a id="markdown-密钥管理" name="密钥管理"></a>
## 密钥管理
<a id="markdown-交易所api密钥" name="交易所api密钥"></a>
### 交易所API密钥
输入本地密码来访问交易所API密钥管理。

点击添加按钮来添加交易所API密钥，支持输入交易所名称快速搜索。

可以选择显示/隐藏密钥信息。




<a id="markdown-量化策略平台" name="量化策略平台"></a>
## 量化策略平台
<a id="markdown-连接-end-point" name="连接-end-point"></a>
### 连接 End Point
End Point 是一组包含服务提供方信息的接口数据，BladeHub 通过连接到不同的 End Piont 来连接至不同的服务。

普通用户可以选择“下载桌面客户端”，在本地运行客户端后自动连接至本地 End Point；资管团队人员可以输入资产管理员提供的 End Point 信息，连接指定 End Point。

桌面客户端详细说明参考 [BladeHub 客户端使用说明](Desktop-User-Guide)。




<a id="markdown-量化策略基本概念" name="量化策略基本概念"></a>
### 量化策略基本概念
BladeHub 对量化策略建立了一套标准化抽象：Bucket/Decider/Executor。这里可以先对策略相关概念建立初步印象，后续通过编写实际策略来逐步理解这些抽象。

Bucket、Decider、Executor 详细介绍参考 [BladeHub 系统基本概念](Concepts)。




<a id="markdown-bucket" name="bucket"></a>
#### Bucket
Bucket 是用于归档和计量策略的单元，同时也是存放 Decider/Executor 的容器。一个 Bucket 可以拥有多个 Decider。

策略支持创建实盘（`Production`）、回测（`Back Test`）、实测（实盘模拟 `Realtime Test`） 类型的 Bucket 。

选择 Bucket 类型创建指定类型 Bucket。

![创建 Bucket](https://github.com/NStal/bladehub-doc-cn/blob/master/user-manual/strategy-broker/1.png)


<a id="markdown-decider" name="decider"></a>
#### Decider
Decider 可以控制 Executor 的执行时机。不需要 Decider 控制执行 Excutor 的情况，可以选择 `OnceDecider`：在 Decider 创建后立即执行对应的 Executor。

Decider 通过触发事件，来执行 Executor，Executor 从属于这个 Decider。从设计上 Decider 可以拥有多个 Executor，但目前一个 Decider 只支持一个 Executor。

选择 Decider 类型和 Executor 创建 Decider。

![创建 Decider](https://github.com/NStal/bladehub-doc-cn/blob/master/user-manual/strategy-broker/2.png)




<a id="markdown-executor" name="executor"></a>
#### Executor
Executor 负责执行具体策略。

为了区分编写的 Executor 代码和正在执行的 Executor 程序，将编写的 Executor 代码称为 Executor 文件，实际执行策略的 Executor 称为 Executor 实例。

可以直接打开 Executor 编辑器来创建和编辑 Executor 文件。

也可以在创建 Decider 时创建新的 Executor 文件，或者选择编写好的 Executor 文件，来创建 Executor 实例。

![创建 Executor](https://github.com/NStal/bladehub-doc-cn/blob/master/user-manual/strategy-broker/3.png)


<a id="markdown-编写策略" name="编写策略"></a>
### 编写策略
BladeHub 的量化策略通过编写 Executor 文件来实现。目前 Executor 支持使用 JavaScript 语言编写。策略代码的书写和相关示例可以参考[BladeHub 策略书写入门](https://github.com/NStal/bladehub-doc-cn/wiki/%E7%AD%96%E7%95%A5%E4%B9%A6%E5%86%99%E5%85%A5%E9%97%A8)。

BladeHub 提供了 Executor 文件的编辑环境和调试环境。


![Executor编辑环境](https://github.com/NStal/bladehub-doc-cn/blob/master/user-manual/executor-editor.png)


<a id="markdown-executor-文件" name="executor-文件"></a>
#### Executor 文件
Executor 文件会加密储存在本地设备上，从而保证策略的私有性。

创建 Bucket/Decider 时可以选择编写好的 Executor 文件，从而执行 Executor。 




<a id="markdown-executor-编辑器" name="executor-编辑器"></a>
#### Executor 编辑器
可以直接从策略平台页面打开 Executor 编辑器，也可以从已经创建好的 Bucket/Decider 里的操作面板点击编辑对应的 Executor 文件。

Executor 编辑器分为：文件树、代码编辑器。

可以从文件树中选择或者创建 Executor 文件。

代码编辑器支持多标签。


可以对 Executor 文件进行操作：

![Executor 文件编辑操作](https://github.com/NStal/bladehub-doc-cn/blob/master/user-manual/executor-code-editor-toolbar.png)

* **保存**
将编辑结果保存至本地 Executor 文件。

* **保存并重载（`Reload`）**
保存文件结果，并将编辑后的 Executor  文件重载至当前正在调试的 Executor 实例。
Executor 实例重载功能可以参考[Executor 调试器](#executor-调试器)。

* **文本搜索和替换**
代码编辑器支持文本搜索和批量替换功能。




<a id="markdown-executor-调试器" name="executor-调试器"></a>
#### Executor 调试器
Executor 调试器用于调试 Executor 文件和查看指定 Executor 实例的运行情况。

调试器可以通过连接（`Attach`）至当前编辑 Executor 文件对应的 Executor 实例的方式来进行调试：

![Executor 调试](https://github.com/NStal/bladehub-doc-cn/blob/master/user-manual/executor-debugger.png)



**Executor 实例选单**

可以选择一个正在执行当前 Executor 文件的 Executor 实例，通过该实例来调试 Executor。

连接到实例之后可以调试器会显示当前实例的运行日志，并可以支持调试操作：

* **重启（`Respawn`）**
完全重置 Executor 实例状态，并清空订单等全部数据。从 Executor 文件重新创建实例并运行。


* **重载（`Reload`）**
保留 Executor 实例当前状态和全部数据，实例本身会从 Executor 文件重新构造并载入运行。

* **重置状态 (`Recover`)**
可以将 `panic` 状态的 Executor 实例重置为指定状态。


* **重新配置(`Reconfigure`)**
重新配置 Executor 文件定义的设置项，并应用于当前调试的实例。



调试器支持向所连接的 Executor 实例发送 Signal：

**Signal 选单**可以选择当前调试 Executor 里定义好的 Signal 并发送给 Executor 实例。

<a id="markdown-运行策略" name="运行策略"></a>
### 运行策略
BladeHub 可以通过 Bucket/Decider/Executor 来实现策略的回测、实盘模拟和实盘。




<a id="markdown-其他" name="其他"></a>
## 其他
<a id="markdown-设置" name="设置"></a>
### 设置
可以切换用户和界面语言。


<a id="markdown-通知中心" name="通知中心"></a>
### 通知中心
接收到的通知推送会统一显示在通知中心。

