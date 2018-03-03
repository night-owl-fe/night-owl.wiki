### 安装
npm install debug

### 启动使用

debug支持命名空间，可以根据命名空间在启动项目时，判断是否需要开启日志
```js
const debug = require('debug')('app')

debug('hello')
```
项目启动需要添加环境变量，DEBUG=app node index.js, 其中DEBUG=app就是启动app模块，DEBUG的规则是

```
* DEBUG=app ：启动app模块
* DEBUG=app,api ：启动app和api模块
* DEBUG=* ：启动所有模块
* DEBUG=a* ：启动所有以a开头的模块
* DEBUG=*,-a*：启动所有除了以a开头模块，"-" 用于排除一个模块
```

### 格式化

* %O：输出一个对象，多行打印
* %o：输出一个对象，一行打印
* %s：字符串输出
* %n：数字输出
* %j：json输出
* %%：输出%号

### 自定义输出格式
```js
const debugFactory = require('debug')
debugFactory.formatters.u = function(v) {
  return v.toUpperCase()
}
const debug = debugFactory('app')

debug('debug全部大写是u%', 'debug')
```
