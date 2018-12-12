# OptionDefinition

## OptionDefinition 的用途
`OptionDefinition` 是 BladeHub 定义的一套构建用户界面的数据格式，可以方便生成表单界面等用于输入数据。

当我们编写策略过程中，希望在策略初始化时再根据当时的情况来输入某些信息（比如交易所账号信息等），就可以使用 `OptionDefinition` 来定义包含输入信息的数据结构，系统将根据定义提供合适的用户输入界面。

***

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

### `OptionDefinition` 字段
####`type`
类型

`type: "object"`，即 `OptionDefinition`自身的类型定义为 `object`


#### `fields` 
子项

`Array` 类型

用于定义不同类型的子项


### `fields` 数组元素字段
#### `key`
键

`String` 类型

即子项在代码中的名称。代码中通过 `key` 字段来获取子项对应的数据，通常使用[驼峰](https://en.wikipedia.org/wiki/Camel_case)格式的英文名称，且同一个 `OptionDefinition` 中 `key` 取值应该唯一

#### `value`
值


子项的定义。不同类型的子项通过不同的 `value` 来定义

#### `displayName`
显示名称

`String` 类型

界面显示的名称


*** 

## `fields` 支持的类型

### 


***

## 在 Executor 中使用 OptionDefinition 数据


