### 遇到的问题
1. 为什么runtimecache有的成功有的失败
2. 如何保持service-worker文件正确更新
3. workbook中各种缓存策略如何使用
4. manifest.json中的start_url有什么用
5. runtimecache如何配置
6. 手机端如何测试
7. workbook的webpack如何配置
8. pwa网站怎么添加到主屏幕
9. 已经添加到主屏幕的文字和图标怎么更新
10. 什么是App Shell
11. 如何使用Notification
12. serviceWorker.register注册的service-worker路径，可以和主域名不相同吗
13. 如何动态设置manifest.json的start_url值
14. 项目初次启动比较慢，怎么办
### 解答

> 为什么runtimecache有的成功有的失败

  runtimecache默认对get请求会缓存，对post不会缓存

> 如何保持service-worker文件正确更新

借助workbox-webpack-plugin当页面内容更新时，service-worker自身也会更新，如果 /sw.js 内容有更新，当访问网站页面时浏览器获取了新的文件，逐字节比对 /sw.js 文件发现不同时它会认为有更新启动 更新算法，于是会安装新的文件并触发 install 事件。但是此时已经处于激活状态的旧的 Service Worker 还在运行，新的 Service Worker 完成安装后会进入 waiting 状态。直到所有已打开的页面都关闭，旧的 Service Worker 自动停止，新的 Service Worker 才会在接下来重新打开的页面里生效。如果希望在有了新版本时，所有的页面都得到及时自动更新怎么办呢？可以在 install 事件中执行 self.skipWaiting() 方法跳过 waiting 状态，然后会直接进入 activate 阶段。接着在 activate 事件发生时，通过执行 self.clients.claim() 方法，更新所有客户端上的 Service Worker。([上面的内容全部摘抄lavas](https://lavas.baidu.com/pwa/offline-and-cache-loading/service-worker/how-to-use-service-worker))

> workbook的webpack如何配置

 可以使用workbox-webpack-plugin快速配置，具体看插件文档 

> workbook中各种缓存策略如何使用
 
  1. precache（预缓存）

  主要是缓存一些静态资源，会对每个资源生成一个url和revision，url对应资源地址，revision资源的版本号，每次数据修改了，revision更新，资源就会重新加载。

  手动添加
  ```
   workboxSW.precache([
  {
    "url": "/index.html",
    "revision": "b4e615ef15a5049eff38b7a6b6246403"
  },
  {
    "url": "/static/css/app.73d51a7c579cd009283cf74ec8cc3675.css",
    "revision": "5ca6ab40ab2d8325a1a82662bef0abb4"
  }
  ])
  ```
  通过webpack插件可以使用正则globPatterns选项快速添加
  ```
    new workboxPlugin(
    {
      globDirectory: config.build.assetsRoot,
      globPatterns: ['**/*.{html,css,js}'],
      swDest: path.join(config.build.assetsRoot, 'sw.js'),
      clientsClaim: true,
      skipWaiting: true
    })
  ```
  2. runtimecache（运行时缓存）
  主要是对一些动态内容的缓存，如请求接口
  workboxSW.router.registerRoute(/http:\/\/localhost:8080\/wx/, workboxSW.strategies.staleWhileRevalidate({}), 'GET')
  
  3. 缓存策略
  * cache-first 缓存优先
  * cache-only 只是用缓存
  * network-first 网络优先
  * network-only 只使用网络
  * stale-while-revalidate 和cache-first类似，但仍会请求接口，获取新的数据更新缓存，下次访问时就可以使用新的

> pwa网站怎么添加到主屏幕，manifest.json中的start_url有什么用

在页面的头部通过添加manifest可以添加的屏幕，但manifest还不成熟，在苹果机上有兼容性问题
`<link rel="manifest" href="/manifest.json">`

manifest有哪些内容呢？

```json
{
    "start_url": "/?utm_source=homescreen",
    "name": "五阿哥小钢店",
    "short_name": "小钢店",
    "icons": [
        {
            "src": "img/icons/android-chrome-512x512.png",
            "type": "image/png",
            "sizes": "512x512"
        },
        {
            "src": "img/icons/android-chrome-192x192.png",
            "type": "image/png",
            "sizes": "192x192"
        },
        {
            "src": "img/icons/apple-touch-icon-180x180.png",
            "type": "image/png",
            "sizes": "180x180"
        },
        {
            "src": "img/icons/apple-touch-icon-152x152.png",
            "type": "image/png",
            "sizes": "152x152"
        }
    ],
    "display": "standalone",
    "background_color": "#000000",
    "theme_color": "#316ccb"
}
```
* 启动页面：start_url
* 自定义名称：name，short_name
* 自定义图标：icons
* 页面启动背景颜色：background_color
* 页面的主题色：theme_color

> 已经添加到主屏幕的文字和图标怎么更新

已经添加到主屏幕的文字和图标，即使修改了manifest也不会更新，需要用户手动删除，重新添加，但是在未来版本的 Chrome 浏览器将支持图标自动更新

> 什么是App Shell模型

自己理解的是页面结构和页面的内容分离，可以快速的初始化HTML页面结构到屏幕上渲染出来

> 如何使用Notification

在使用Notification首先需要获取提醒权限 Notification.requestPermission，授权通过了，可以通过new Notification或者ServiceWorkerRegistration.showNotification方式提醒，ServiceWorkerRegistration可以通过`navigator.serviceWorker.ready.then(registration => {
  registration.showNotification(title, options)
})`
方式获取

> serviceWorker.register注册的service-worker路径，可以和主域名不相同吗

从测试结果来看，还不行，需要和主域名在一起

> 如何动态设置manifest.json的start_url值

```
router.get('/manifest.json', function (ctx) {
  ctx.body = {
    start_url: '/wap/?id=' + ctx.query.id
  }
})
```

> 项目初次启动比较慢，怎么办

页面如果是单页面应用，没有使用服务端渲染，在第一次加载资源时，页面会长时间处于空白阶段，可以引入Skeleton，避免页面空白，按需加载资源，注册service worker在window.onload中

### 参考
[lavas](https://lavas.baidu.com/pwa/engage-retain-users/add-to-home-screen/improved-webapp-experience#%E8%AE%BE%E7%BD%AE%E6%98%BE%E7%A4%BA%E7%B1%BB%E5%9E%8B)

[workbox](https://developers.google.com/web/tools/workbox/)