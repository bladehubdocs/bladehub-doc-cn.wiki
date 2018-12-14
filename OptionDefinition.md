# OptionDefinition

<!-- TOC -->

- [OptionDefinition 的用途](#optiondefinition-的用途)
- [基本用法](#基本用法)
    - [`OptionDefinition` 字段](#optiondefinition-字段)
    - [`fields` 子项的字段](#fields-子项的字段)
- [`fields` 子项支持的类型](#fields-子项支持的类型)
    - [`String` 类型](#string-类型)
    - [`Number` 类型](#number-类型)
    - [`Password` 类型](#password-类型)
    - [`APICredential` 类型](#apicredential-类型)
    - [`TradeContext` 类型](#tradecontext-类型)
    - [`Decider` 类型](#decider-类型)
    - [`Executor` 类型](#executor-类型)
- [在 Executor 中使用 OptionDefinition 数据](#在-executor-中使用-optiondefinition-数据)

<!-- /TOC -->

<a id="markdown-optiondefinition-的用途" name="optiondefinition-的用途"></a>
## OptionDefinition 的用途
`OptionDefinition` 是 BladeHub 定义的一套构建用户界面的数据格式，可以方便生成表单界面用于输入数据。

当我们编写策略过程中，希望在策略初始化时再根据当时的情况来输入某些信息（比如交易所账号信息等），就可以使用 `OptionDefinition` 来定义包含输入信息的数据结构，系统将根据定义提供合适的用户输入界面。

***

<a id="markdown-基本用法" name="基本用法"></a>
## 基本用法
直接在策略文件中，声明 `OptionDefinition`。`OptionDefinition` 自身的类型为 `object`，通过 `fields` 字段（数组类型），可以通过每个数组元素定义不同子类型的数据，系统会根据定义的数据类型构建对应的用户输入界面。


<a id="markdown-optiondefinition-字段" name="optiondefinition-字段"></a>
### `OptionDefinition` 字段
* `type`
类型

`type: "object"`，即 `OptionDefinition`自身的类型定义为 `object`


* `fields` 
子项

`Array` 类型

用于定义不同类型的子项


代码示例：
```
module.exports = {
    OptionDefinition: {
        type: "object",
        fields: [
            {
                displayName: "交易上下文",
                key: "tradeContext",
                value: {
                    type: "tradeContext"
                }
            }
        ]
    }
}
```


<a id="markdown-fields-子项的字段" name="fields-子项的字段"></a>
### `fields` 子项的字段
* `key`
键


即子项在代码中的名称。代码中通过 `key` 字段来获取子项对应的数据，通常使用[驼峰](https://en.wikipedia.org/wiki/Camel_case)格式的英文名称，且同一个 `OptionDefinition` 中 `key` 取值应该唯一

* `value`
值

子项的具体定义。不同类型的子项对应的 `value` 取值参考[子项支持的类型](#fields-子项支持的类型)


* `displayName`
显示名称


子项在界面上显示的名称，可以使用中文字符



*** 

<a id="markdown-fields-子项支持的类型" name="fields-子项支持的类型"></a>
## `fields` 子项支持的类型


<a id="markdown-string-类型" name="string-类型"></a>
### `String` 类型
字符串数据

包含字段：
* `type`
类型

`type: "string"`

* `default`
默认值

字段

设置并显示默认值

* `readonly`
只读

`Boolean` 类型

可选字段

`readonly: true` 显示为只读，不可修改

代码示例：
```
// ...
fields: [
    {
        displayName: "只读文字",
        key: "stringField",
        value: {
            type: "string",
            default: "只读文字",
            readonly: true
        }
    }
]
```


<a id="markdown-number-类型" name="number-类型"></a>
### `Number` 类型
数字数据

字段：
* `type`
类型

`type: "number"`

* `default`
默认值

可选字段

设置并显示默认值

* `readonly`
只读

`Boolean` 类型

可选字段

`readonly: true` 显示为只读，不可修改

<a id="markdown-password-类型" name="password-类型"></a>
### `Password` 类型
密码数据

字段：

<a id="markdown-apicredential-类型" name="apicredential-类型"></a>
### `APICredential` 类型
[[APICredential]] 数据

<a id="markdown-tradecontext-类型" name="tradecontext-类型"></a>
### `TradeContext` 类型
[[TradeContext]] 数据

<a id="markdown-decider-类型" name="decider-类型"></a>
### `Decider` 类型
[Decider]() 数据

<a id="markdown-executor-类型" name="executor-类型"></a>
### `Executor` 类型
[[Executor]] 数据


***

<a id="markdown-在-executor-中使用-optiondefinition-数据" name="在-executor-中使用-optiondefinition-数据"></a>
## 在 Executor 中使用 OptionDefinition 数据


