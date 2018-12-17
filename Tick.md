# Tick

目录

<!-- TOC -->

- [Tick 的概念](#tick-的概念)
- [Tick 的触发](#tick-的触发)

<!-- /TOC -->

***

<a id="markdown-tick-的概念" name="tick-的概念"></a>
## Tick 的概念
Tick 是我们逻辑运行的周期单位。策略中所有的操作都应当在一个 Tick 回调之后。

***

<a id="markdown-tick-的触发" name="tick-的触发"></a>
## Tick 的触发
Tick 并不一定是以时间为周期触发的，根据场景不同和用户的配置也可以是事件触发的，比如深度更新，订单成交等。