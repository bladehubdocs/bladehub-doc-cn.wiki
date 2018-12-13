# OptionDefinition

<!-- TOC -->

- [OptionDefinition 的用途](#optiondefinition-的用途)
- [基本用法](#基本用法)
    - [`OptionDefinition` 字段](#optiondefinition-字段)
        - [`type`](#type)
        - [`fields`](#fields)
    - [`fields` 数组元素字段](#fields-数组元素字段)
        - [`key`](#key)
        - [`value`](#value)
        - [`displayName`](#displayname)
- [`fields` 支持的类型](#fields-支持的类型)
- [在 Executor 中使用 OptionDefinition 数据](#在-executor-中使用-optiondefinition-数据)

<!-- /TOC -->

<a id="markdown-optiondefinition-的用途" name="optiondefinition-的用途"></a>
## OptionDefinition 的用途
`OptionDefinition` 是 BladeHub 定义的一套构建用户界面的数据格式，可以方便生成表单界面用于输入数据。

当我们编写策略过程中，希望在策略初始化时再根据当时的情况来输入某些信息（比如交易所账号信息等），就可以使用 `OptionDefinition` 来定义包含输入信息的数据结构，系统将根据定义提供合适的用户输入界面。

***

<a id="markdown-基本用法" name="基本用法"></a>
## 基本用法
直接在策略文件中，声明 `OptionDefinition`。`OptionDefinition` 自身的类型为 `object`，通过 `fields` 字段（数组类型），可以由每个数组元素定义不同子类型的数据，系统会根据定义的数据类型构建对应的用户输入界面。

代码示例：
```
module.exports = {
    OptionDefinition: {
        type: "object",
        fields: [
            {
                key: "tradeContext",
                value: {
                    type: "duration"
                }
            }
        ]
    }
}
```

<a id="markdown-optiondefinition-字段" name="optiondefinition-字段"></a>
### `OptionDefinition` 字段
<a id="markdown-type" name="type"></a>
####`type`
类型

`type: "object"`，即 `OptionDefinition`自身的类型定义为 `object`


<a id="markdown-fields" name="fields"></a>
#### `fields` 
子项

`Array` 类型

用于定义不同类型的子项


<a id="markdown-fields-数组元素字段" name="fields-数组元素字段"></a>
### `fields` 数组元素字段
<a id="markdown-key" name="key"></a>
#### `key`
键

`String` 类型

即子项在代码中的名称。代码中通过 `key` 字段来获取子项对应的数据，通常使用[驼峰](https://en.wikipedia.org/wiki/Camel_case)格式的英文名称，且同一个 `OptionDefinition` 中 `key` 取值应该唯一

<a id="markdown-value" name="value"></a>
#### `value`
值

子项的具体定义。不同类型的子项对应的 `value` 参考[`fields` 支持的类型](#fields-支持的类型)


<a id="markdown-displayname" name="displayname"></a>
#### `displayName`
显示名称

`String` 类型

界面显示的名称


*** 

<a id="markdown-fields-支持的类型" name="fields-支持的类型"></a>
## `fields` 支持的类型



***

<a id="markdown-在-executor-中使用-optiondefinition-数据" name="在-executor-中使用-optiondefinition-数据"></a>
## 在 Executor 中使用 OptionDefinition 数据


