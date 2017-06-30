* * JS是区分大小写的；
* * JS中每一条语句，以分号结束；
* * 变量的数据类型：数值型、字符型、布尔型、未定义型、空型、数组、对象、函数；
* * 所有的JavaScript代码都应该使用strict模式，变量必须声明后才能使用；
* * 模板字符串：${name},采用list中方法arr[1][1]取值；
* * 常用函数：
* * splice()：删除返回元素；
* * concat()：追加元素；
* * slice():截取字符串；
* * pop()
* * push()
* # 对象
* * 由一系列的键值对构成；
* * parseFloat():将字符转化为浮点型数值；
* * 流程控制语句
* * for循环、for....in、for .....of：
* * for....in 遍历的实际上是对象的属性名称；
* *   for....of 只循环集合本身的元素；
* * while循环 do.....while
* * map、set和iterable
* * var m = new Map([['Michael', 95], ['Bob', 75], ['Tracy', 85]]);
* * map键值对，查询速度很快；
* * 一个key只能对应一个value；
* * set不能存储相同的key，所以多次对一个key赋值，后面的值会把前面的值覆盖掉；
* * set没有索引

* # 函数
* * 返回值
* * 变量作用域：
* * window是全局变量；
* ## 常量：
* const；
* 给对象绑定函数：
* `var xiaoming={`
* `name:'小明'；`
*   `birth=1990;`
*   `age:function(){ `
*   `var y=new Date().getFullYear();`
*   `return y-this.birth;`
* `};`
* `}`
* * 高阶函数：相当于函数的调用；
* * map: arr.map(function callback(currentValue, index, array) 
* * Number:仅接受一个参数；
* * ParseInt：接受两个参数；一个是字符串，一个是进制类型；
* * filter:过滤器把传入的函数依次作用于每个元素,返回值是true 或者false，true保留元素，false过滤掉；
* * 判断素数，定义一个flag，最后返回这个flag（true or false）
* * reduce:把数组的前两个元素的操作结果，同下一个元素继续操作；
* * sort：字符串或者对象之间的比较；
* * 按照ASCII码的大小进行排序，如果是数字，会转化成string类型，再根据ASCII码去排序；
* * 闭包：
* * 把函数当做返回值返回，因为对象可以绑定函数
* `     function lazy_sum(arr){`
* `var sum=funciton(){`
* `return arr.reduce(function(x,y){`
* `return x+y;`
* `});`
* `}`
* `return sum;`
* `}`
* 箭头函数：
* 类似于函数；同C#中的=>
* (x)=>x+6;相当于`function(x){return x=x+6;}`
*  生成器：
* a、generator和函数类似，除了return返回，还可以用yield,function关键字后多个“*”;
* b、函数只能返回一次，生成器可以一次返回一个数，多次返回；
* c、直接调用生成器，不会返回值，仅创建了一个对象；还没有执行
* 调用方法：一个是创建对象，调用对象的next()方法；一个是利用（for...of）;
* d、把异步回调代码变成“同步”代码；

* 装饰器 
* 所有的对象都是动态的，即可以指向新的函数；

