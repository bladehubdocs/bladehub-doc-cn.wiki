## 为什么我们需要signal
在自动的交易策略中增加手动控制的环节,增加策略的灵活性和突发情况时的处理能力
## 如何使用
在策略的`module.export`中,我们需要先进行signal的声明
```javascript
module.export={
    SignalOptionDefinition:{
        用户自定义的signalKey1:signal的声明结构1,
        用户自定义的signalKey2:signal的声明结构2
    }
}
```
* 用户自定义的signalKey不应该重复,且只能是英文开头,不含有特殊字符.
#### signal的声明结构
* 最简单的signal声明,可以是一个空的Object.
我们现在声明一个key为testOne的signal
```javascript
module.export={
    SignalOptionDefinition:{
        testOne:{},
    }
}
```
在调用该signal时,系统会发送给策略一个 `true`的数据
* 复杂的signal声明
复杂的signal声明,包含有`displayName(选填)`和`dataDefinition`
1. `displayName`为signal下拉列表的显示名称,方便用户调用,如果该项不填写,则signal的下拉列表会使用自定义的`key`进行展示
2. dataDefinition可以声明一个表达供用户在发送在调用signal时填写,使得用户可以给策略发送自定数据结构的表单
3. dataDefinition的声明规则详见OptionDefinition
现在我们声明一个key为testTwo的signal
```javascript
module.export={
    SignalOptionDefinition:{
        testOne:{},
        testTwo:{
            displayName:"测试2",
            dataDefinition:{
                type:"object",                                
                fields:[{
                    key:"price",
                    displayName:"单价",
                    value:{
                        type:"string"
                    }
                }]
            },
        }
    }
}
```
在调用该signal时,会弹出声明的结构对应的表单供用户填写

#### 调用signal
* 如何调用
点击日志栏顶端的`signal`会弹出声明的signal列表,在该例中,会显示`testOne`,`测试2`两个选项.

![signal 列表](https://github.com/NStal/bladehub-doc-cn/blob/master/Interface_operation/signalSelectList.png)

点击对应的选项会调用该signal

如果该signal的声明结构是`{}`,则该signal会直接发送`true`,

如果该signal声明了`dataDefinition`,则会弹出对应的表单,下图则是上文我们声明的`testTwo`所生成的表单
![dataDefinition生成的表单](https://github.com/NStal/bladehub-doc-cn/blob/master/Interface_operation/signalDefinitionForm.png)
用户填写完表单后,则会将对应数据发送给策略

#### 获取signal的数据
为了应对不同的场景和需求,我们提供了三种数据的获取方法
1. consume
2. consumeWhenAvailable
3. consumeWhenAvailableMergeToLast

* consume
在策略代码中,通过`this.consume("用户自定义的key")`
在上面的例子中,我们可以通过`this.consume("testOne")`获得一个true,
`this.consume("testTwo")`则可以获得填写的表单数据
```javascript
    let signalResult=this.consume("testOne")
    this.log(signalResult)
```

* consumeWhenAvailable
consumeWhenAvailable是consume的异步的调用模式,接受两个参数,key以及一个回调函数
this.consumeWhenAvailable("用户自定义的key",callback)
```javascript
    this.consumeWhenAvailable("testOne",(res)=>{
        this.log(res)
    })
```
**为了避免一些策略代码的混乱,在使用consumeWhenAvailable时,如果数据返回前发生了策略的状态变动,则该回调函数将无法获得返回数据**

* consumeWhenAvailableMergeToLast
consumeWhenAvailableMergeToLast的使用方法和consumeWhenAvailable一样.

当异步调用signal时,未执行的回调函数会在后台形成一个队列,当使用consumeWhenAvailable时,会逐个执行,当使用consumeWhenAvailableMergeToLast时,则会执行队列的最后一个,并且清空队列.