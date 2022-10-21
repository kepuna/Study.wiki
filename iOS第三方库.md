## ✅ AFNetworking

框架图 
![image](https://user-images.githubusercontent.com/9129983/197136556-7d881251-1c5a-480f-8b0b-f6ae2cd429ec.png)
主要类关系图
![image](https://user-images.githubusercontent.com/9129983/197136637-130f1dbf-450a-48a3-82ad-bfaec36760d3.png)

核心类`AFURLSessionManager`，子类AFHTTPSessionManager 使用频率最高的类，主要包含了几部分内容：

* `AFURLRequestSerialzation` 主要用来负责根据我们传进来的一些参数进行拼接，最终转换出一个`NSMutableURLReqeust`
* `AFURLResponseSerialzation` 主要负责对网络返回的内容进行解析， 比如返回一个JSON字符串，就会调用系统关于JSON解析的方法完成解析，比如返回的是一个图片的data数据, 最终会通过`imageWithData`来生成`UIImage`

**`AFURLSessionManager`既然作为核心类,那么它主要都做了什么那 ?**

* 第一部分 创建和管理`NSURLSession`、`NSURLSessionTask`（一个task代表一个请求任务），实现`NSURLSessionDelegate`等协议的代理方法
* 第二部分 `AFSecurityPolicy` 进行网络安全的处理，保证请求安全，涉及到`https`证书的校验、公钥的验证等操作 
* 第三部分 `AFNetworkReachabilityManager`关于网络链接状态监听的操作，它的功能第三方库`Reachability`基本上是一样的

## ✅ SDWebImage

架构简图
![image](https://user-images.githubusercontent.com/9129983/197138772-4b3f4467-6419-4a6f-a68d-653141e9c4e2.png)

## ✅ AsyncDisplayKit

主要处理问题
![image](https://user-images.githubusercontent.com/9129983/197139088-7dd21974-2349-460a-b9ec-cbd2825bf4d5.png)

基本原理
![image](https://user-images.githubusercontent.com/9129983/197139194-0f9c4561-cbd0-4c75-8559-c29176ac0eca.png)

正常的情况下的实现是：UIView作为CALayer的一个delegate,  而CALayer作为UIView的一个成员变量来负责视图的展示工作。

AsyncDisplayKit 这个框架在此基础上封装了一个ASNode的类, 把我们之前关于文本计算, UI布局等处理都通过后台线程操作ASNode来实现。ASNode类中有一个view的成员变量，可以生成一个UIView，同时每一个UIView都有一个node的成员变量,可以获取到它对应的节点。

ASNode是可以放到后台线程中去处理的，是线程安全的。 而系统UIKit中UIView和CALayer都必须在主线程中处理，并且不是线程安全的。

针对ASNode的修改和提交，会对其进行封装并提交到一个全局容器当中。
AsyncDisplayKit 也在Runloop中注册一个Observer，当Runloop进入休眠前，AsyncDisplayKit执行该loop内提交的所有任务。

## ✅ YYAsynLayer

`YYAsyncLayer`是一个异步绘制与显示的工具。在日常开发中我们经常用`UIView`及其子类`UILabel`、`UIImageView`等控件来做展示。我们也知道内容都是绘制在`CALayer`上展示的，整个绘制及展示过程都是在主线程中完成的。假如视图比较复杂时，就会阻塞主线程，导致APP卡顿。

`YYAsyncLayer` 是继承自 `CALayer` 的子类，实现了简单的异步绘制，将文本、布局等计算、绘制、渲染等操作放到异步中去执行，避免阻塞主线程，以使APP达到更好的流畅度。

> 简单一句话，YYAsyncLayer就是CALayer的一个子类，用来展示UI内容的。


**`YYAsynclayer` 绘制时为什么要 “判断绘制任务是否已经被取消” ？**

例如：当 `TableView` 快速滑动时，会有大量异步绘制任务提交到后台线程去执行。但是有时滑动速度过快时，绘制任务还没有完成就可能已经被取消了。如果这时仍然继续绘制，就会造成大量的 CPU 资源浪费，甚至阻塞线程并造成后续的绘制任务迟迟无法完成。
所以要判断绘制任务是否已经被取消。YYAsynclayer的做法是尽量快速、提前判断当前绘制任务是否已经被取消；在绘制每一行文本前，都会调用 `isCancelled()` 来进行判断，保证被取消的任务能及时退出，不至于影响后续操作。
