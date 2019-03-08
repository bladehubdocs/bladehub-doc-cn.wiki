# Mark
## 为什么需要mark
在阅读本章前,请确保已阅读了[Plots](https://github.com/bladehubdocs/bladehub-doc-cn/wiki/Plots).
在plots中,采样数据量太大时,为了性能考虑,会进行降采样处理.但用户希望有些数据获得较为精确的数值显示,为了解决这个问题,我们引入了`mark`机制.
## 如何使用
mark是plots的补充数据,是一种特殊的plot.其使用和plot的使用有很多类似的地方.
### 属性
* **chart**:string

可选

缺省值为"defaul"

* **mark**:boolean

必填

必须为`true`

* **type**:"point"|"line"

可选

缺省值为point

### 声明
```javascript
let mark={
  markOne:{
     chart:"",
     mark:true
  }
}
this.plots.markOne=mark.markOne
```
### 赋值
调用方法 
```javascript
this.mark({data:number,name:string})
```
data是数值

name是自定义的mark名称(例如上文中的markOne)

如果name参数没有声明,那么该数据将保存,但不会显示在图表中,直到进行了声明.
 