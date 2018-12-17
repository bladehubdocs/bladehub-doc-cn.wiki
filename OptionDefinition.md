# OptionDefinition

目录
<!-- TOC -->

- [OptionDefinition 的作用](#optiondefinition-的作用)
- [OptionDefinition 的结构](#optiondefinition-的结构)
    - [`OptionDefinition` 的字段](#optiondefinition-的字段)
    - [`fields` 子项的字段](#fields-子项的字段)
- [`fields` 子项支持的类型](#fields-子项支持的类型)
    - [`String` 类型](#string-类型)
    - [`Number` 类型](#number-类型)
    - [`Int` 类型](#int-类型)
    - [`Checkbox` 类型](#checkbox-类型)
    - [`Datetime` 类型](#datetime-类型)
    - [`Duration` 类型](#duration-类型)
    - [`Password` 类型](#password-类型)
    - [`APICredential` 类型](#apicredential-类型)
    - [`TradeContext` 类型](#tradecontext-类型)
- [在 Executor 中使用 `OptionDefinition`](#在-executor-中使用-optiondefinition)
    - [定义 `OptionDefinition`](#定义-optiondefinition)
    - [获取数据](#获取数据)

<!-- /TOC -->

***

<a id="markdown-optiondefinition-的作用" name="optiondefinition-的作用"></a>
## OptionDefinition 的作用
`OptionDefinition` 是 BladeHub 定义的一套构建用户界面的数据格式，可以方便生成表单界面用于输入数据。

例如在[编写策略]()过程中，希望在策略初始化时再根据当时的情况来输入某些信息（比如交易所账号信息等），此时，可以在 [Executor]() 中使用 `OptionDefinition` 来定义输入信息的数据结构，系统将根据 `OptionDefinition` 定义在策略运行前提供对应的用户输入界面。

***

<a id="markdown-optiondefinition-的结构" name="optiondefinition-的结构"></a>
## OptionDefinition 的结构
`OptionDefinition` 自身的类型为 `object`，通过 `fields` 字段（数组类型），可以通过每个数组元素定义不同子类型的数据，系统会根据定义的数据类型构建对应的用户输入界面。


<a id="markdown-optiondefinition-的字段" name="optiondefinition-的字段"></a>
### `OptionDefinition` 的字段
* `type`
    * 类型

    * `type: "object"`，即 `OptionDefinition`自身的类型定义为 `object`


* `fields` 
    * 子项

    * `Array` 类型

    * 用于定义不同类型的子项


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
    * 键


    * 即子项在代码中的名称。代码中通过 `key` 字段来获取子项对应的数据，通常使用[驼峰](https://en.wikipedia.org/wiki/Camel_case)格式的英文名称，且同一个 `OptionDefinition` 中 `key` 取值应该唯一

* `value`
    * 值

    * 子项的具体定义。不同类型的子项对应的 `value` 取值参考[子项支持的类型](#fields-子项支持的类型)


* `displayName`
    * 显示名称


    * 子项在界面上显示的名称，可以使用中文字符



*** 

<a id="markdown-fields-子项支持的类型" name="fields-子项支持的类型"></a>
## `fields` 子项支持的类型


<a id="markdown-string-类型" name="string-类型"></a>
### `String` 类型
字符串

**字段**：
* `type`
    * 类型

    * `type: "string"`

* `default`
    * 默认值

    * 可选字段


* `readonly`
    * 只读

    * `Boolean` 类型

    * 可选字段

    * `readonly: true` 显示为只读，不可修改


代码示例：
```
// ...
fields: [
    {
        displayName: "A Text Field",
        key: "stringField",
        value: {
            type: "string",
            default: "I am readonly",
            readonly: true
        }
    }
]
```


<a id="markdown-number-类型" name="number-类型"></a>
### `Number` 类型
数字

整数或者小数

**字段**：
* `type`
    * 类型

    * `type: "number"`

* `default`
    * 默认值

    * 可选字段


* `readonly`
    * 只读

    * `Boolean` 类型

    * 可选字段

    * `readonly: true` 显示为只读，不可修改


代码示例：
```
// ...
fields: [
    {
        displayName: "A Number Field",
        key: "numberField",
        value: {
            type: "number",
            default: 1.1
        }
    }
]
```


<a id="markdown-int-类型" name="int-类型"></a>
### `Int` 类型
整数

**字段**：
* `type`
    * 类型

    * `type: "int"`

* `default`
    * 默认值

    * 可选字段


代码示例：
```
// ...
fields: [
    {
        displayName: "An Integer Field",
        key: "intField",
        value: {
            type: "int",
            default: 1
        }
    }
]
```


<a id="markdown-checkbox-类型" name="checkbox-类型"></a>
### `Checkbox` 类型
布尔数据

**字段**：
* `type`
    * 类型

    * `type: "checkbox"`

* `default`
    * 默认值

    * 可选字段

    * `Boolean` 类型


**返回值**：

* `Boolean` 类型


代码示例：
```
// ...
fields: [
    {
        displayName: "A Checkbox Field",
        key: "checkboxField",
        value: {
            type: "checkbox",
            default: true
        }
    }
]
```


<a id="markdown-datetime-类型" name="datetime-类型"></a>
### `Datetime` 类型
日期时间数据

**字段**：
* `type`
类型

`type: "datetime"`

* `default`
    * 默认值

    * 可选字段

    * 接受 `Number` 值，[Unix timestamp 毫秒数](Concepts#时间表示)

* `readonly`
    * 只读

    * `Boolean` 类型

    * 可选字段

    * `readonly: true` 显示为只读，不可修改

**返回值**：

* `Number` 类型

* [Unix timestamp 毫秒数](Concepts#时间表示)


代码示例：
```
// ...
fields: [
    {
        displayName: "A Datetime Field",
        key: "datetimeField",
        value: {
            type: "datetime",
        }
    }
]
```


<a id="markdown-duration-类型" name="duration-类型"></a>
### `Duration` 类型
时间间隔数据

**字段**：
* `type`
    * 类型

    * `type: "duration"`

* `default`
    * 默认值

    * 可选字段

    * 接受 `Number` 值，[毫秒数](Concepts#时间表示)

* `readonly`
    * 只读

    * `Boolean` 类型

    * 可选字段

    * `readonly: true` 显示为只读，不可修改

**返回值**：

* `Number` 类型

* [毫秒数](Concepts#时间表示)


代码示例：
```
// ...
fields: [
    {
        displayName: "A Duration Field",
        key: "durationField",
        value: {
            type: "duration",
        }
    }
]
```



<a id="markdown-password-类型" name="password-类型"></a>
### `Password` 类型
密码数据

**字段**：
* `type`
    * 类型

    * `type: "password"`

* `default`
    * 默认值

    * 可选字段


代码示例：
```
// ...
fields: [
    {
        displayName: "A Password Field",
        key: "passwordField",
        value: {
            type: "password",
        }
    }
]
```

<a id="markdown-apicredential-类型" name="apicredential-类型"></a>
### `APICredential` 类型
[[APICredential]] 数据

选择已有或者创建 APICredential

**字段**：
* `type`
    * 类型

    * `type: "apiCredential"`

**返回值**：
* [[APICredential]] 数据

代码示例：
```
// ...
fields: [
    {
        displayName: "An APICredential Field",
        key: "apiCredentialField",
        value: {
            type: "apiCredential",
        }
    }
]
```

<a id="markdown-tradecontext-类型" name="tradecontext-类型"></a>
### `TradeContext` 类型
[[TradeContext]] 数据

选择 TradeContext

**字段**：
* `type`
    * 类型

    * `type: "tradeContext"`

**返回值**：
* [[TradeContext]] 数据

代码示例：
```
// ...
fields: [
    {
        displayName: "An TradeContext Field",
        key: "tradeContextField",
        value: {
            type: "tradeContext",
        }
    }
]
```


***

<a id="markdown-在-executor-中使用-optiondefinition" name="在-executor-中使用-optiondefinition"></a>
## 在 Executor 中使用 `OptionDefinition`
<a id="markdown-定义-optiondefinition" name="定义-optiondefinition"></a>
### 定义 `OptionDefinition`
我们可以直接在策略文件中通过定义[属性](https://developer.mozilla.org/en-US/docs/Glossary/property/JavaScript)的方式来定义 `OptionDefinition`。

这里我们尝试定义一个 `OptionDefinition` 来为 [[Requirement]] 提供数据 ，其中包含了 `TradeContext` 和 `APICredential` 两种策略中常用的数据。

代码示例：
```
module.exports = {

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
            }
    }
}
```

<a id="markdown-获取数据" name="获取数据"></a>
### 获取数据
我们可以使用 `this.option[$key]` 来获取对应 `key` 子项的数据，数据来自于用户通过该子项生成的表单项输入的内容。

这里我们尝试使用 `TradeContext` 和 `APICredential` 数据，来定义一个 [runtime](Requirement#runtime) 类型的 `Requirement`。

代码示例：

```
module.exports = {
    // ...
    setup() {
        let context = this.option.tradeContext
        this.requirements = {
            market: {
                type: "runtime",
                context: context,
                key: this.option.apiCredential.key,
                secret: this.option.apiCredential.secret
            }
        }
    }
}

```




