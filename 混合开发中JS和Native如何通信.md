混合开发就是在APP中内置一个浏览器，好处是用H5代替一些原生功能，可以在不升级APP的下动态更新，因为H5的跨平台，可以同时在IOS和Android运行，快速高效。混合开发和普通的H5相比可以在页面注入一些Native功能，提升页面体验，哪JS怎么和Native进行通信呢？本文主要简单讲解原理，因为我是前端开发，对Native端并不太了解。通信主要有两种，一个是JS调Native端方法，另一个是Native调JS代码，不同平台实现的技术不同

### Android

#### JS调用Native端

> 直接调Native代码

混合开发中，页面运行在webview中，在 webview 实例中可以调用 webview.addJavascriptInterface(new SomeUtil(), 'someUtil')，将某个类注入到js的全局变量里面，在页面中就可以直接通过someUtil.foo进行调用了，但是在Android 4.2一下存在安全漏洞，可以通过Java反射执行类的任意方法，处于安全考虑，在后续的版本中只有添加@JavascriptInterface的方法才可以调用

> 通过Scheme方式进行拦截

就是自定义协议，如weixin://dispatch_message/，通过自定义协议，将数据进行封装，传递到Native端进行解析，如果只是简单的页面跳转还好，如果是唤起一些功能，如拍照，一般来说需要有回调通知，可以在传递的数据中添加一个用于执行回调函数的标识（和JSONP类似），在Native端执行evaluateJavascript('js代码', 参数)就可以了

> 方法劫持

* alert
* prompt
* confirm
* console.log

上面这些方法在执行的时候会触发Native的回调，可以在回调函数中对值进行判断，做出正确的响应

#### Native端调用JS

> evaluateJavascript

> loadUrl("javascript:console.log('hello')")


### IOS

#### JS调用Native端

1. 首先我们在初始化WKWebView的时候 需要添加一个配置项，这里面的配置项，使我们来注册handler的(一会再解释这是干啥的)
2. 注册完后，网页跑了起来，JS需要通过window.webkit.messageHandlers.<name>.postMessage(<messageBody>)调用的触发webView的代理方法
3. Native(原生)通过代理方法，来处理响应的事件

#### Native端调用JS

evaluateJavaScript('function sum(a,b){return a + b};sum(1,2)', cb)直接调用原生js代码字符串，回调函数可以接受返回值


### 参考
https://www.jianshu.com/p/64b4f01ad064
https://75team.com/post/android-webview-and-js.html
https://bxbxbai.github.io/2015/08/16/talk-about-bybird-app/