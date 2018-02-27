### 基础
WebSocket的教程可以参考阮一峰老师的[这篇博客](http://www.ruanyifeng.com/blog/2017/05/websocket.html)。本文主要讲解一下WebSocket的通信原理，以及如何对WebSocket客户端进行封装

WebSocket的通信原理[https://www.zhihu.com/question/20215561]这些回答的太好了，总结一下。

客户端：

通过http请求携带一些头部信息，进行协议切换主要是

* Connection：Upgrade
* Upgrade：websocket
* Sec-WebSocket-Extensions: permessage-deflate; client_max_window_bits
* Sec-WebSocket-Key: q29GtD4DAGJvsbBOx1st1w==
* Sec-WebSocket-Protocol: chat, superchat
* Sec-WebSocket-Version: 13

Connection，Upgrade用于表示升级协议为websocket， Key是浏览器随机生成的Base64 encode的值，用于验证是不是websocket，Protocol是具体的协议

服务端：
 
* Connection:Upgrade
* Sec-WebSocket-Accept:PwkZWc3QCNuqIdsBk7mVvDy0ckE=
* Sec-WebSocket-Protocol:chat
* Upgrade:websocket

服务端Accept的意思是经过服务器确认，并且加密过后的 Sec-WebSocket-Key，就是本次socket的ID

### 客户端封装

客户端封装主要解决一下问题
* 添加一个发布订阅者模式，方便消息通知
* 添加连接超时设置
* 连接失败后会自动尝试连接，监听onclose，如果不是用户手动关闭，会尝试自动连接，尝试时间会随着次数的增加逐渐延长
* 对数据格式进行规范，便于数据处理，{type: 'chat', payload: {}}
* 对数据进行缓存，主要是因为websocket需要等到打开才可以发送数据，这样所有的数据需要在onopen函数里处理，不太方便，现在解决的办法是用户可以直接发送数据，如果此时websocket没有打开，先缓存起来，等打开了再发送出去。
* 添加日志监听，方便查看数据

[https://github.com/wanglei8381/websocket](https://github.com/wanglei8381/websocket)
