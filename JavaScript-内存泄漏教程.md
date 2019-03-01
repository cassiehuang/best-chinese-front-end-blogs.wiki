http://www.ruanyifeng.com/blog/2017/04/memory-leak.html
### 垃圾回收机制
垃圾收集器会按照固定的时间间隔（或代码执行中预定的收集时间）， 周期性地执行这一操作：找出那些不再继续使用的变量，然后释放其占用的内存。
* 引用计数（ie8及之前浏览器因为BOM和DOM不是原生的js对象，垃圾回收采用的引用计数策略）
* 标记清除 标记进入环境和离开环境
```javascript
function add(num) {
    let a = num + 10; //进入环境
    return num; //离开环境
  }
let a = {};  //进入环境
a = null; //离开环境
```

