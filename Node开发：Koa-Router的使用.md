### path-to-regexp

### 路由的基本使用
```
import Koa from 'koa'
import Router from 'koa-router'

const app = new Koa()
const router = new Router()
router.get('/app', handler)
// routes是所有配置的路由中间件，allowedMethods是处理options请求
app.use(router.routes()).use(router.allowedMethods())
```
### 路由基本匹配
* /app ：匹配xxx.com/app
* /app/:id ：匹配xxx.com/app/123，其中ctx.params.id === '123'
* /app/:id? ：匹配xxx.com/app/123或xxx.com/app，?的意思是可以省略
* /app/(.*) ：匹配xxx.com/app、xxx.com/app/123、xxx.com/app/123/456等等

路由按照声明的顺序进行匹配，在处理函数中接受ctx和next两个函数，如果在处理函数中调用next将继续执行后续匹配的函数。路由的中间件use和express的路由不一样，use('/app')也只会拦截/app，不会拦截所有以/app开头的请求，可以使用use('/app/(.*)')进行匹配拦截所有以/app开头的请求
