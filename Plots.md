## 我们为什么需要plots
提供一个用户自定义数据的可视化图表,方便用户对自己策略中数据随时间的变化进行观察

## 如何使用
### plots的结构
plots为key:value结构,其中key为用户自定义的名称,value为plot的相关属性.
```javascript
let plots={
  plotOne:{
    interval:1000,
    chart:"default",
    type:"line"  
  },
  plotTwo:{
    interval:1000,
    chart:"default",
    type:"line"
    }
  },
  plotThree:{
    interval:1000,
    chart:"chartttt",
    type:"line"
  }
```
ps:以上仅为数据结构示例

### 如何使用
#### 属性
* **interval:number**

可选参数,单位为毫秒

缺省值为1000

设置后台对数据的采样间隔
* **chart:string**

可选参数,显示该plot的图表名称,

可以将多个plot显示在同一个图表

缺省值为"default"
* **type:"point"|"line"**

可选参数

是以散点还是折线形式显示数据

缺省值为"line"

#### 声明

```javascript
this.plots=plots
// plots变量请看文章开头
```

#### 赋值
this.plots.{{plotName}}.data={{number}}
```javascript
let a
//每秒会a会自加1
this.plots.plotThree.data=1
this.plots.plotOne.data=a%10
this.plots.plotTwo.data=a%10+2
```
### 界面
![](https://github.com/bladehubdocs/bladehub-doc-cn/blob/master/Interface_operation/plots.png)
左侧是声明要使用的plot列表,列表以用户定义`chart`名称进行分组.
组之间可以拖动排序,右侧图表会实时更新
![](https://github.com/bladehubdocs/bladehub-doc-cn/blob/master/Interface_operation/plots-sortchart.png)
单击plot名称可以隐藏和显示右侧图表中的plot线条
![](https://github.com/bladehubdocs/bladehub-doc-cn/blob/master/Interface_operation/plots-hidePlot.png)
如果一个chat中的所有plot都被隐藏,那么该chat图表也会被隐藏
![](https://github.com/bladehubdocs/bladehub-doc-cn/blob/master/Interface_operation/plots-hiedchart.png)

关闭实时模式可以暂停图表渲染(但是数据依然会更新.)

### 其他
当策略的运行时间较长时,plots中的数据量会很容易的达到百万级以上.
此时出于数据传输和图表渲染的性能考虑,后台会对数据进行`缩减采样(downSampling)`处理.一定程度上会影响数据精度.
如果有关键数据不希望被处理,可以使用`mark` 
详见 [Mark](https://github.com/bladehubdocs/bladehub-doc-cn/wiki/Plot-Mark)