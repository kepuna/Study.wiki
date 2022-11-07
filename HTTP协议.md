
## ✅ HTTP协议包含哪些内容

http协议报文包含：**http协议的请求报文** 和**http协议的响应报文**。

### 请求报文包含:
* 请求行
    * 请求方法字段 / `URL`字段/ `HTTP`协议版本 (1.0, 1.1…) ,  例如：`GET /index.html HTTP/1.1`
* 请求头
    *  `User-Agent`：产生请求的浏览器类型。
    *  `Accept`：客户端可识别的内容类型列表。
    *  `Host`：主机地址
* 一个空行
    * 发送回车符和换行符，通知服务器以下不再有请求头
* 请求体
    * `GET`没有请求体
    * `POST`会把请求体以`key-value`形式发送请求

```shell
1 GET/sample.jspHTTP/1.1
2 Accept:image/gif.image/jpeg,*/*
3 Accept-Language:zh-cn
4 Connection:Keep-Alive
5 Host:localhost
6 User-Agent:Mozila/4.0(compatible;MSIE5.01;Window NT5.0)
7 Accept-Encoding:gzip,deflate
8
9 username=jinqiao&password=1234
```
* 第一行为`http`请求行。包含`方法`、`URI`和`http`版本
* 2-7为请求头，包含浏览器，主机，接受的编码方式和压缩方式
* 第8行表示一个空行 表示请求头结束 这个空行是必须的
* 第9行是数据体，比如是需要查询的信息
* `Header`的每行最后要加`\r\n`
* `Header`与`Body`之间要用`\r\n`隔开
* `Body`后无需加`\r\n`

 ### 响应报文包含:

* 状态行
    * 状态行是由：`HTTP-Version+Status-Code+Reason-Phrase`  (比如：`HTTP/1.1 200 ok` 分别表示http版本 + 状态码 + 状态代码的文本描述)
* 状态码
<img width="643" alt="image" src="https://user-images.githubusercontent.com/9129983/200242751-a2ee1598-4393-46c7-93e4-135edd8f5d8f.png">
* 响应头
    * 包含服务器类型，日期，长度，内容类型等
* 响应正文
    * 响应正文就是服务器返回的`HTML`页面或者`json`数据

### 常用的HTTP请求头
<img width="854" alt="FB8F42D5-6FC7-4B01-A7F9-B628347A0CDD" src="https://user-images.githubusercontent.com/9129983/200243109-6f3c8f30-8486-4ccd-88f9-6f22692c8987.png">
<img width="857" alt="73A28EB9-90BA-43DE-BB7D-F61680AD0395" src="https://user-images.githubusercontent.com/9129983/200243163-14f0de52-9878-4066-a4fa-cd1c8a3c16a9.png">
<img width="853" alt="BEFB4E17-2FF5-444F-B589-B8FEAC631ABD" src="https://user-images.githubusercontent.com/9129983/200243184-dd3d0b0e-d28a-47b8-8628-a5f3b46595d2.png">

### 常用的HTTP响应头
<img width="1024" alt="image" src="https://user-images.githubusercontent.com/9129983/200243433-dc56d11a-e48a-4f2e-8d7e-64c70bca5c82.png">
<img width="1025" alt="image" src="https://user-images.githubusercontent.com/9129983/200243504-4581f903-79f3-427a-8ffe-7a31d3b20c0d.png">
<img width="877" alt="image" src="https://user-images.githubusercontent.com/9129983/200244103-92a00514-b284-439f-a8ec-0fad83b8b6df.png">

## ✅ HTTP1.0 HTTP 1.1主要区别

### 1、长链接
 `HTTP1.0`使用`keep-alive`参数来告知服务器端要建立一个长连接，而`HTTP1.1`默认支持长连接。
 HTTP是基于`TCP/IP`协议的，创建一个TCP连接是需要经过三次握手的,有一定的开销，如果每次通讯都要重新建立连接的话，对性能有影响。因此最好能维持一个长连接，可以用个长连接来发多个请求。
### 2、节约带宽
`HTTP1.0`中存在一些浪费带宽的现象。例如客户端只是需要某个对象的一部分，而服务器却将整个对象送过来了，并且不支持断点续传功能。`HTTP1.1`则在请求头引入了`range`头域，它允许只请求资源的某个部分，即返回码是`206`（Partial Content），这样就方便了开发者自由的选择以便于充分利用带宽和连接。
3、 缓存处理
在`HTTP1.0`中主要使用`header`里的`If-Modified-Since`,`Expires`来做为缓存判断的标准。`HTTP1.1`则引入了更多的缓存控制策略例如`Entity tag，If-Unmodified-Since, If-Match, If-None-Match`等更多可供选择的缓存头来控制缓存策略。
    
### 4、HOST域
现在可以`web serve`r例如tomat，设置虚拟站点是非常常见的。也即是说，`web server`上的多个虚拟站点可以共享同一个ip和端口。
` HTTP1.0`是没有host域的，HTTP1.1才支持这个参数。
在`HTTP1.0`中认为每台服务器都绑定一个唯一的IP地址，因此，请求消息中的`URL`并没有传递主机名（hostname）。但随着虚拟主机技术的发展，在一台物理服务器上可以存在多个虚拟主机（Multi-homed Web Servers），并且它们共享一个IP地址。`HTTP1.1`的请求消息和响应消息都应支持Host头域，且请求消息中如果没有Host头域会报告一个错误（`400 Bad Request`）。

### 5、 错误通知的管理
在`HTTP1.1`中新增了24个错误状态响应码，如409（Conflict）表示请求的资源与资源的当前状态发生冲突；410（Gone）表示服务器上的某个资源被永久性的删除。

## ✅ HTTP 1.1和HTTP2.0区别

### 1、多路复用
`HTTP2.0`使用了多路复用的技术，做到同一个连接并发处理多个请求，而且并发请求的数量比`HTTP1.1`大了好几个数量级。当然`HTTP1.1`也可以多建立几个`TCP`连接，来支持处理更多并发的请求，但是创建TCP连接本身也是有开销的。
TCP连接有一个预热和保护的过程，先检查数据是否传送成功，一旦成功过，则慢慢加大传输速度。因此对应瞬时并发的连接，服务器的响应就会变慢。所以最好能使用一个建立好的连接，并且这个连接可以支持瞬时并发的请求。

### 2、 数据压缩
`HTTP1.1`不支持header数据的压缩，`HTTP2.0`使用`HPACK`算法对header的数据进行压缩，这样数据体积小了，在网络上传输就会更快。

### 3、 服务器推送
当我们对支持`HTTP2.0`的web server请求数据的时候，服务器会顺便把一些客户端需要的资源一起推送到客户端，免得客户端再次创建连接发送请求到服务器端获取。这种方式非常合适加载静态资源。

服务器端推送的这些资源其实存在客户端的某处地方，客户端直接从本地加载这些资源就可以了，不用走网络，速度自然是快很多的。