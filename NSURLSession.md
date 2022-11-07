
## NSURLConnection和NSURLSession比较

![](https://upload-images.jianshu.io/upload_images/1862021-a6156f10c766b77f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1000)

相比较`NSURLConnection`，`NSURLSession`提供了配置会话缓存、协议、cookie和证书能力，这使得网络架构和应用程序可以独立工作、互不干扰。

![](http://images.cnitblog.com/blog/62046/201410/220832293088389.png)

`NSURLConnection`完成的三个主要任务：获取数据（通常是JSON、XML等）、文件上传、文件下载。其实在NSURLSession时代，他们分别由三个任务来完成：NSURLSessionDataTask、NSURLSessionUploadTask、NSURLSessionDownloadTask,相比直接使用NSURLConnection,NSURLSessionTask支持任务的暂停、取消和恢复，并且默认任务运行在其他非主线程中

![](http://images.cnitblog.com/blog/62046/201410/220832307307388.png)

## NSURLSession 有如下优势：

* NSURLSession 支持 http2.0 协议
* 在处理下载任务的时候可以直接把数据下载到磁盘（通过配置）
* 支持后台下载|上传（通过配置）
* 使用NSURLSession API能够暂停，停止，恢复所有的网络任务，再也完全不需要子类化NSOperation
* 改进了授权处理机制 丰富的代理模式：在处理认证的时候，NSURLConnection有一些基于异步的block方法，但是它的代理方法就不能处理认证，不管请求是成功或是失败。在NSURLSession中，可以混合使用代理和block方法处理认证。
* 可以子类化并且可以设置私有存储方式。可以修改数据的存储方式和存储位置
* 同一个 session 发送多个请求，只需要建立一次连接（复用了TCP）
* 提供了全局的 session 并且可以统一配置，使用更加方便
* 下载的时候是多线程异步处理，效率更高
* 此外，它还可以实现 NSURLConnection 不能完成的任务，例如实现私密浏览。
* 实现后台下载、断点下载、断点续传等
* 可配置的容器：对于NSURLSession里面的requests来说，每个NSURLSession都是可配置的容器。举个例来说，假如你需要设置HTTP header选项，你只用做一次，session里面的每个request就会有同样的配置。
* 提高认证处理：认证是在一个指定的连接基础上完成的。在使用NSURLConnection时，如果发出一个访问，会返回一个任意的request。此时，你就不能确切的知道哪个request收到了访问。而在NSURLSession中，就能用代理处理认证。
* 上传和下载通过文件系统:它鼓励将数据(文件内容)从元数据(URL和settings)中分离出来

## NSURLSession的介绍

NSURLSession对象是一个会话，你可以把他当成是生产网络请求任务的工厂
**NSURLSession创建方式有下面3种方法**

```objc
// 创建全局共享单例session，该会话使用全局的Cache，Cookie和证书,有一定的局限性
[NSURLSession sharedSession]

// 下面两种方法都是根据Configuration配置对象来创建session，比较灵活
// 可以根据不同的需求和场景配置不同的Configuration对象，也是我们常用的创建session的方式
+ (NSURLSession *)sessionWithConfiguration:(NSURLSessionConfiguration *)configuration;
//通过设置配置、代理、队列来创建会话对象
+ (NSURLSession *)sessionWithConfiguration:(NSURLSessionConfiguration *)configuration delegate:(nullable id <NSURLSessionDelegate>)delegate delegateQueue:(nullable NSOperationQueue *)queue;

```

后两种方式可以创建一个新会话并定制其会话类型。该方式中指定了`session的委托`和委托所处的队列。当不再需要连接时，可以调用`Session`的`invalidateAndCancel`直接关闭，或者`调用finishTasksAndInvalidate`等待`当前Task`结束后关闭。这时`Delegate`会收到`URLSession:didBecomeInvalidWithError:`这个事件。`Delegate`收到这个事件之后会被解引用。

**SessionConfiguration有下面三种工作模式**

* 默认会话模式（default）：工作模式类似于原来的NSURLConnection，使用的是基于磁盘缓存的持久化策略，使用用户keychain中保存的证书进行认证授权。

* 瞬时会话模式（ephemeral）：该模式不使用磁盘保存任何数据。所有和会话相关的caches，证书，cookies等都被保存在RAM中，因此当程序使会话无效，这些缓存的数据就会被自动清空。（可以实现私密浏览）

* 后台会话模式（background）：该模式在后台完成上传和下载（在系统的一个单独的进程中执行），在创建Configuration对象的时候需要提供一个NSString类型的ID用于标识完成工作的后台会话


**分别对应下面三种方法创建三种不同工作模式的SessionConfiguration**

```objc
+ (NSURLSessionConfiguration *)defaultSessionConfiguration;  
+ (NSURLSessionConfiguration *)ephemeralSessionConfiguration;  
+ (NSURLSessionConfiguration *)backgroundSessionConfiguration:(NSString *)identifier; 
```


**因此session是怎样的工作方式完全由其内部的NSURLSessionConfiguration配置对象而定** 。可以通过这个配置对象去配置`NSURLSession的请求超时时间`最大并发HTTP请求数目、`缓存策略`、是否允许蜂窝网络、 请求缓存策略、cookies/证书存储策略、`连接请求`以及`其它类型`的信息。

**简单点理解**，就是不同的工作模式用来解决不同的网络请求场景，当你需要缓存会话相关的caches，证书，cookies等是就使用默认会话模式，不需要就用瞬时会话模式，需要在后台进行上传下载就用后台会话模式。


看一下NSURLSession中各类之前的关系
![](https://images2018.cnblogs.com/blog/739006/201805/739006-20180509113737112-970024871.png)


## NSURLSession 头文件主要属性

```objc
@property (class, readonly, strong) NSURLSession * sharedSession;

// 下面这三个都是只读属性，意义明确
@property (readonly, retain) NSOperationQueue *delegateQueue;
@property (nullable, readonly, retain) id <NSURLSessionDelegate> delegate;
@property (readonly, copy) NSURLSessionConfiguration *configuration;
// 该方法是给session添加一个描述信息
@property (nullable, copy) NSString *sessionDescription;

// 这个方法是任务完成之后调用会释放session
   这里涉及到的是session和代理之间相互的强引用可能会造成内存泄漏的问题，了解一下！
- (void)finishTasksAndInvalidate;

// 这个是取消任务释放session 和前面的任务完成之后是有区别的，上面的注释又给我们解释说让我们注意任务的状态
   可能会给一些结束的任务发送cancel消息
// NOTE:当对 session invalidate 后，就不能再创建新的 task 了，两个方法的不同之处是，- finishTasksAndInvalidate会等到正在执行的 task 执行完成，调用完所有回调或 delegate 后，释放对 delegate 的强引用，而- invalidateAndCancel方法则是直接取消所有正在执行的 task。
- (void)invalidateAndCancel;

// 清空所有的 cookie、缓存、证书等，传入的 completionHandler 在上述操作完成后执行
- (void)resetWithCompletionHandler:(void (^)(void))completionHandler;
// 将内存中的 cookie、证书等写到硬盘，之后的请求会使用新的 TCP 连接，传入的 completionHandler 在上述操作完成后执行。
// storage to disk 存储到磁盘
- (void)flushWithCompletionHandler:(void (^)(void))completionHandler;

// 获取 session 中的 task，在获取完 task 列表后会执行传入的 completionHandler 参数，而 task 列表则作为 block 的参数传入
- (void)getTasksWithCompletionHandler:(void (^)(NSArray<NSURLSessionDataTask *> *dataTasks, NSArray<NSURLSessionUploadTask *> *uploadTasks, NSArray<NSURLSessionDownloadTask *> *downloadTasks))completionHandler;

// 更多详情的关于NSURLSession的方法和属性 可以进入头文件查看
```
#### 了解下NSURLSessionConfiguration的常见属性

[更多NSURLSessionConfiguration属性解释看这里](https://blog.csdn.net/zhangdalang/article/details/51499112)

```objc
// 如果在后台任务正在传输时程序退出，可以使用这个identifier在程序重新启动时创建一个新的configuration和session关联之前传输。
// identifier属性是后台session配置对象的唯一标识（只读）
// 这个属性的赋值只有在使用backgroundSessionConfigurationWithIdentifier:方法创建配置对象的时候。这个字符串唯一标识后台session对象
@property(readonly, copy) NSString  *identifier;


//默认为空，NSURLRequest附件的请求头。
//这个属性会给所有使用该configuration的session生成的tasks中的NSURLRequest添加额外的请求头。
//如果这里添加的请求头跟NSURLRequest中重复了，则优先使用NSURLRequest中的
// 这个属性指定添加到所有任务的基础上此配置的附加头中。例如，你可以设置UserAgent头，通过使用基于这个配置的session，你的应用将会自动包含在每次请求中。
@property(copy) NSDictionary  *HTTPAdditionalHeaders;

//是否使用蜂窝网络，默认是yes.
@property BOOL allowsCellularAccess;

//给request指定每次接收数据超时间隔
//如果下一次接受新数据用时超过该值，则发送一个请求超时给该request。默认为60s
// 这个属性决定了基于这个配置的session的所有任务请求的超时时间间隔。请求超时间隔控制一个任务在放弃之前应该等待额外数据到达的时间长度（单位为秒）。当新数据到达时，与这个值相关联的定时器将会被复位。当请求定时器达到指定时间间隔没有收到任何新的数据，就会触发超时。
@property NSTimeInterval  timeoutIntervalForRequest;

//属性表示一个资源请求应该被允许的最长请求时间,默认是7天
//这个属性决定了基于这个配置的session的所有任务的资源超时间隔。资源超时间隔控制了在资源被放弃之前需要等待的时间长度（单位为秒）。当请求初始化时资源定时器开始并且计数，知道请求王城或达到超时间隔，以先到者为资源计时器开始。
@property NSTimeInterval  timeoutIntervalForResource;

//discretionary属性为YES时表示当程序在后台运作时由系统自己选择最佳的网络连接配置，该属性可以节省通过蜂窝连接的带宽。
//在使用后台传输数据的时候，建议使用discretionary属性，而不是allowsCellularAccess属性，因为它会把WiFi和电源可用性考虑在内。
@property (getter=isDiscretionary) BOOL discretionary;

//表示当后台传输结束时，是否启动app.这个属性只对使用backgroundSessionConfigurationWithIdentifier:方法创建的配置对象生效，其他configuration类型会自动忽略该值。默认值是YES。
@property BOOL sessionSendsLaunchEvents;

//是否启动通道，可以用于加快网络请求，默认是NO
@property BOOL HTTPShouldUsePipelining;

/===========储存的相关属性=============/

//存储cookie，清除存储，直接set为nil即可。
//对于默认和后台的session，使用sharedHTTPCookieStorage。
//对于短暂的session，cookie仅仅储存到内存，session失效时会自动清除。
@property(retain) NSHTTPCookieStorage  *HTTPCookieStorage;

//默认为yes,是否提供来自shareCookieStorge的cookie
//如果想要自己提供cookie，可以使用HTTPAdditionalHeaders来提供。
@property BOOL  HTTPShouldSetCookies;

//证书存储，如果不使用，可set为nil.
//默认和后台session，默认使用的sharedCredentialStorage.
//短暂的session使用一个私有存储在内存中。session失效会自动清除。
@property(retain) NSURLCredentialStorage *URLCredentialStorage;

//缓存NSURLRequest的response。
//默认的configuration，默认值的是sharedURLCache。
//后台的configuration，默认值是nil
//短暂的configuration，默认一个私有的cache于内存，session失效，cache自动清除。
@property(retain) NSURLCache  *URLCache;

//缓存策略，用于设置该会话中的Request的cachePolicy，如果Request有单独设置的话，以Request为准。
//默认值是NSURLRequestUseProtocolCachePolicy
@property NSURLRequestCachePolicy requestCachePolicy;

```

<hr>
## NSURLSession支持的任务

之前提到`NSURLSession对象`是生产网络`【请求任务】`的工厂。
它能生产出三种类型的任务：`加载数据`，`下载`和`上传`。

这个任务类就是`NSURLSessionTask`，它是一个抽象类，我们只能使用它的子类来完成任务。

![](https://images2018.cnblogs.com/blog/739006/201805/739006-20180509113846275-423992942.png)

**session task类型分为 :**

* NSURLSessionTask -》 Task的抽象基类
* NSURLSessionDataTask -》 以NSData的形式接收一个URLRequest的内容,可以用来处理一般的网络请求，如 GET | POST 请求等
* NSURLSessionUploadTask -》上传NSData或者本地磁盘中的文件, 完成后以NSData的形式接收一个URLRequest的响应
* NSURLSessionDownloadTask -》 下载完成后返回临时文件在本地磁盘的URL路径
* NSURLSessionStreamTask -》用于建立一个TCP/IP连接

#### 从最基本的【NSURLSessionTask】的API开始

NSURLSessionTask头文件

```objc

@interface NSURLSessionTask : NSObject <NSCopying, NSProgressReporting>

// 任务的唯一标识符
@property (readonly) NSUInteger    taskIdentifier;    
// may be nil if this is a stream task
@property (nullable, readonly, copy) NSURLRequest  *originalRequest;
// may differ from originalRequest due to http server redirection  
@property (nullable, readonly, copy) NSURLRequest  *currentRequest;   
c服务器对当前活动请求的响应 may be nil if no response has been received
@property (nullable, readonly, copy) NSURLResponse *response;          
// 进度
@property (readonly, strong) NSProgress *progress API_AVAILABLE(macos(10.13), ios(11.0), watchos(4.0), tvos(11.0));
// 只适用于后台NSURLSession  网络负载应该开始的最早日期
 @property (nullable, copy) NSDate * earliestBeginDate API_AVAILABLE(macos(10.13), ios(11.0), watchos(4.0), tvos(11.0));
 
 // 实际发送和接受的字节
@property (readonly) int64_t countOfBytesReceived;
@property (readonly) int64_t countOfBytesSent;

//预计发生的数据，和 Content-Length of the HTTP request 有关
@property (readonly) int64_t countOfBytesExpectedToSend;
//预计接收，通常来自HTTP响应的内容长度标题。
@property (readonly) int64_t countOfBytesExpectedToReceive;
// 该任务描述
@property (nullable, copy) NSString *taskDescription;
// 当前任务的状态
typedef NS_ENUM(NSInteger, NSURLSessionTaskState) {
    NSURLSessionTaskStateRunning = 0,  该任务目前由会话提供服务。处于此状态的任务受会话配置对象中指定的请求和资源超时的限制。
    NSURLSessionTaskStateSuspended = 1,  应用程序暂停了该任务。在任务恢复之前不会进行进一步的处理。此状态下的任务不受超时的限制。
    NSURLSessionTaskStateCanceling = 2,    任务已收到取消消息。
委托可能已经或还没有收URLSession:task:didCompleteWithError: message。此状态下的任务不受超时的限制。
    NSURLSessionTaskStateCompleted = 3,   任务已经完成(没有被取消)，任务的委托没有收到进一步的回调。如果任务成功完成，则任务的错误属性为nil。否则，它将提供一个错误对象来告诉出错的地方。此状态下的任务不受超时的限制。
} NS_ENUM_AVAILABLE(NSURLSESSION_AVAILABLE, 7_0);
@property (readonly) NSURLSessionTaskState state;
//  错误
@property (nullable, readonly, copy) NSError *error;

// 将任务标记为取消/暂停/恢复
- (void)cancel;
- (void)suspend;
- (void)resume;

// 任务优先级
@property float priority API_AVAILABLE(macos(10.10), ios(8.0), watchos(2.0), tvos(9.0));

// 下面就是前面说的优先级的值
FOUNDATION_EXPORT const float NSURLSessionTaskPriorityDefault;
FOUNDATION_EXPORT const float NSURLSessionTaskPriorityLow;
FOUNDATION_EXPORT const float NSURLSessionTaskPriorityHigh;
```

#### 详细介绍下三种任务：

① **`NSURLSessionDataTask`**
> 可以通过request对象或url【创建NSURLSessionDataTask对象】<br>
> 可以选择用代理或者Block来【接收数据】

```objc
//这两个方法需要设置代理来接收数据
- (NSURLSessionDataTask *)dataTaskWithRequest:(NSURLRequest *)request;
- (NSURLSessionDataTask *)dataTaskWithURL:(NSURL *)url;

//这两个方法在completionHandler来接收数据
- (NSURLSessionDataTask *)dataTaskWithRequest:(NSURLRequest *)request completionHandler:(void (^)(NSData * _Nullable data, NSURLResponse * _Nullable response, NSError * _Nullable error))completionHandler;

- (NSURLSessionDataTask *)dataTaskWithURL:(NSURL *)url completionHandler:(void (^)(NSData * _Nullable data, NSURLResponse * _Nullable response, NSError * _Nullable error))completionHandler;
```

使用Block的回调接收数据的方法比较简洁，通过代理获取数据更加灵活。

**以下就分别举两个例子来说明（代理和Block）：**

**（1）代理的方式：**

* 设置代理对象 <br>
* 遵守协议，说到协议，几个类都有对应的协议
 
	> 比如`NSURLSessionDataTask`就对应`NSURLSessionDataDelegate`协议,该协议主要用来处理dataTask的数据处理（比如接收到响应，接收到数据，是否缓存数据）；`NSURLSessionDownloadTask` 对应` NSURLSessionDownloadDelegate` 等<br>
	另外，也经常需要遵守公共的协议:`NSURLSessionDelegate`和`NSURLSessionTaskDelegate`<br>
	>NSURLSessionDelegate主要关于会话的，比如会话关闭，会话收到挑战<br>
	NSURLSessionTaskDelegate主要关于任务的，可以理解为任务共用的协议，比如任务完成或失败，任务收到挑战，任务将要执行HTTP重定向

![](https://upload-images.jianshu.io/upload_images/1862021-0fed1266eddaa64f.png)

session管理的一组tasks共享一个代理, 不想实现代理方法时, 代理传nil即可.

```objc
- (void)sendRequestDemo1 {
    
    NSURL *url = [NSURL URLWithString:@"http://httpbin.org/get"];
    NSMutableURLRequest *request = [NSMutableURLRequest requestWithURL:url];
    //设置request的缓存策略（决定该request是否要从缓存中获取）
    request.cachePolicy = NSURLRequestReturnCacheDataElseLoad;
    
    //创建配置（决定要不要将数据和响应缓存在磁盘）
    NSURLSessionConfiguration *configuration = [NSURLSessionConfiguration defaultSessionConfiguration];
    //创建会话
    NSURLSession *session = [NSURLSession sessionWithConfiguration:configuration delegate:self delegateQueue:nil];
    //生成任务
    NSURLSessionDataTask *task = [session dataTaskWithRequest:request];
    //创建的task是停止状态，需要我们去启动
    [task resume];
}

//1.接收到服务器响应的时候调用
- (void)URLSession:(NSURLSession *)session dataTask:(NSURLSessionDataTask *)dataTask didReceiveResponse:(NSURLResponse *)response completionHandler:(void (^)(NSURLSessionResponseDisposition))completionHandler {
    NSLog(@"接收响应");
    //必须告诉系统是否接收服务器返回的数据
    //默认是completionHandler(NSURLSessionResponseAllow)
    //可以再这边通过响应的statusCode来判断否接收服务器返回的数据
    completionHandler(NSURLSessionResponseAllow);
}

//2.接受到服务器返回数据的时候调用,可能被调用多次
- (void)URLSession:(NSURLSession *)session dataTask:(NSURLSessionDataTask *)dataTask didReceiveData:(NSData *)data {
    NSLog(@"接收到数据");
    //一般在这边进行数据的拼接，在方法3才将完整数据回调
}

//3.请求完成或者是失败的时候调用
- (void)URLSession:(NSURLSession *)session task:(NSURLSessionTask *)task didCompleteWithError:(NSError *)error {
    NSLog(@"请求完成或者是失败");
    //在这边进行完整数据的解析，回调
}

//4.将要缓存响应的时候调用（必须是默认会话模式，GET请求才可以）
- (void)URLSession:(NSURLSession *)session dataTask:(NSURLSessionDataTask *)dataTask willCacheResponse:(NSCachedURLResponse *)proposedResponse completionHandler:(void (^)(NSCachedURLResponse * _Nullable))completionHandler {
    //可以在这边更改是否缓存，默认的话是completionHandler(proposedResponse)
    //不想缓存的话可以设置completionHandler(nil)
    completionHandler(proposedResponse);
}

```

<hr>

**② NSURLSessionUploadTask**

`NSURLSessionUploadTask`继承自`NSURLSessionDataTask`
> 因为UploadTask只不过在Http请求的时候，把数据放到Http Body中。所以，用UploadTask来做的事情，通常直接用DataTask也可以实现<br>
> 
> `NSURLSessionUploadTask`通过request创建，在上传时指定`文件源`或`数据源`，可以用`代理或Block`指定任务完成后的回调代码

```objc
/=========代理方式===========/
//通过文件url来上传
- (NSURLSessionUploadTask *)uploadTaskWithRequest:(NSURLRequest *)request fromFile:(NSURL *)fileURL;  
//通过文件data来上传
- (NSURLSessionUploadTask *)uploadTaskWithRequest:(NSURLRequest *)request fromData:(NSData *)bodyData;  
//通过文件流来上传
- (NSURLSessionUploadTask *)uploadTaskWithStreamedRequest:(NSURLRequest *)request;

/=========Block方式===========/
- (NSURLSessionUploadTask *)uploadTaskWithRequest:(NSURLRequest *)request fromFile:(NSURL *)fileURL completionHandler:(void (^)(NSData *data, NSURLResponse *response, NSError *error))completionHandler;  
- (NSURLSessionUploadTask *)uploadTaskWithRequest:(NSURLRequest *)request fromData:(NSData *)bodyData completionHandler:(void (^)(NSData *data, NSURLResponse *response, NSError *error))completionHandler;
```
**这三种上传方式分别针对什么应用场景呢？**

* NSData：如果对象已经在内存里
* File：如果对象在磁盘上，这样做有助于降低内存使用
* Stream：通过流对象，你可以不用一次性将所有的流数据加载到内存中
不过使用Stream一定要实现`URLSession:task:needNewBodyStream:`，因为Session没办法在重新尝试发送Stream的时候找到数据源

**举个上传图片的例子：**

```objc
- (void)uploadRequest{
    //创建请求
    NSMutableURLRequest * request = [NSMutableURLRequest requestWithURL:[NSURL URLWithString:@"http://www.freeimagehosting.net/upload.php"]];
    //如果是上传文字就是@"application/json"
    [request addValue:@"image/jpeg" forHTTPHeaderField:@"Content-Type"];
    [request addValue:@"text/html" forHTTPHeaderField:@"Accept"];
    [request setHTTPMethod:@"POST"];
    [request setCachePolicy:NSURLRequestReloadIgnoringCacheData];
    [request setTimeoutInterval:20];
    NSData * imagedata = UIImageJPEGRepresentation([UIImage imageNamed:@"person"],1.0);
    
    //创建配置（决定要不要将数据和响应缓存在磁盘）
    NSURLSessionConfiguration *configuration = [NSURLSessionConfiguration defaultSessionConfiguration];
    //创建会话
    NSURLSession *session = [NSURLSession sessionWithConfiguration:configuration delegate:self delegateQueue:nil];
    
    NSURLSessionUploadTask * uploadtask = [session uploadTaskWithRequest:request fromData:imagedata completionHandler:^(NSData *data, NSURLResponse *response, NSError *error) {
        //发送完成的回调
        
    }];
    [uploadtask resume];
}
//发送数据过程中会执行(执行多次)
-(void)URLSession:(NSURLSession *)session task:(NSURLSessionTask *)task didSendBodyData:(int64_t)bytesSent totalBytesSent:(int64_t)totalBytesSent totalBytesExpectedToSend:(int64_t)totalBytesExpectedToSend{
    NSLog(@"发送数据中");
    //在这边监听发送的进度
    //progress = totalBytesSent/(float)totalBytesExpectedToSend
}

```
<hr>

**③ NSURLSessionDownloadTask**

前面请求数据就相当于一个简单的下载过程，所以说`NSURLSessionDataTask`也能做到简单下载，比如下载图片（请求回图片数据），但是对比普通请求，`NSURLSessionDownloadTask`的功能更为强大，它继承自`NSURLSessionTask`其功能如下：

* 下载文件可以实现断点下载
* 内部已经完成了【边接收数据边写入沙盒】的操作（直接下载到磁盘）
* 支持BackgroundSession（后台下载）


了解一下`NSURLSession`下载有关的API,除了通过url或request下载外，还可以通过之前已经下载的数据来创建下载任务（也就是我们说的断点续传）。同样地可以通过completionHandler指定任务完成后的回调代码块。

```objc
/=========代理方式===========/
- (NSURLSessionDownloadTask *)downloadTaskWithRequest:(NSURLRequest *)request;  
- (NSURLSessionDownloadTask *)downloadTaskWithURL:(NSURL *)url;  
//通过之前已经下载的数据来创建下载任务
- (NSURLSessionDownloadTask *)downloadTaskWithResumeData:(NSData *)resumeData;  

/=========Block方式===========/
- (NSURLSessionDownloadTask *)downloadTaskWithRequest:(NSURLRequest *)request completionHandler:(void (^)(NSURL *location, NSURLResponse *response, NSError *error))completionHandler;  
- (NSURLSessionDownloadTask *)downloadTaskWithURL:(NSURL *)url completionHandler:(void (^)(NSURL *location, NSURLResponse *response, NSError *error))completionHandler;  
- (NSURLSessionDownloadTask *)downloadTaskWithResumeData:(NSData *)resumeData completionHandler:(void (^)(NSURL *location, NSURLResponse *response, NSError *error))completionHandler;  
```

**关于断点续传，使用到的其他方法如下（断点续传的前提是服务器也支持断点续传）：**

```objc
// 使用这种方式取消下载可以得到将来用来恢复的数据,保存起来
[self.task cancelByProducingResumeData:^(NSData *resumeData) {
    self.resumeData = resumeData;
}];

// 由于下载失败导致的下载中断会进入此协议方法,也可以得到用来恢复的数据
- (void)URLSession:(NSURLSession *)session task:(NSURLSessionTask *)task didCompleteWithError:(NSError *)error
{
    // 保存恢复数据
    self.resumeData = error.userInfo[NSURLSessionDownloadTaskResumeData];
}

// 恢复下载时接过保存的恢复数据
self.task = [self.session downloadTaskWithResumeData:self.resumeData];
// 启动任务
[self.task resume];
```

**举个例子来认识一下普通下载过程（代理方式，需要遵守NSURLSessionDelegate,NSURLSessionDownloadDelegate）：**

```objc
- (void)downloadRequest{
    //创建请求
    NSMutableURLRequest * request = [NSMutableURLRequest requestWithURL:[NSURL URLWithString:@"http://httpbin.org/image/jpeg"]];
    
    //创建配置（决定要不要将数据和响应缓存在磁盘）
    NSURLSessionConfiguration *configuration = [NSURLSessionConfiguration defaultSessionConfiguration];
    //创建会话
    NSURLSession *session = [NSURLSession sessionWithConfiguration:configuration delegate:self delegateQueue:nil];
    
    NSURLSessionDownloadTask * downloadtask = [session downloadTaskWithRequest:request];
    [downloadtask resume];
}

//1. downloadTask下载过程中会执行
- (void)URLSession:(NSURLSession *)session downloadTask:(NSURLSessionDownloadTask *)downloadTask didWriteData:(int64_t)bytesWritten totalBytesWritten:(int64_t)totalBytesWritten totalBytesExpectedToWrite:(int64_t)totalBytesExpectedToWrite{
    NSLog(@"下载中...");
    NSLog(@"写入数据大小%lld，总写入数据大小%lld，总期望数据大小%lld",bytesWritten,totalBytesWritten,totalBytesExpectedToWrite);
    //监听下载的进度
}
//2.downloadTask下载完成的时候会执行
- (void)URLSession:(NSURLSession *)session downloadTask:(NSURLSessionDownloadTask *)downloadTask didFinishDownloadingToURL:(NSURL *)location{
    NSLog(@"下载完成");
       //该方法内部已经完成了边接收数据边写沙盒的操作，解决了内存飙升的问题
    //对数据进行使用，或者保存（默认存储到临时文件夹 tmp 中，需要剪切文件到 cache）
    
    //保存
    NSString *filePath = [[NSSearchPathForDirectoriesInDomains(NSCachesDirectory, NSUserDomainMask, YES) lastObject] stringByAppendingPathComponent:downloadTask.response.suggestedFilename];
    [[NSFileManager defaultManager] moveItemAtURL:location toURL:[NSURL fileURLWithPath:filePath] error:nil];

    //使用
    NSData * data = [NSData dataWithContentsOfURL:location.filePathURL];
    UIImage * image = [UIImage imageWithData:data];
    UIImageWriteToSavedPhotosAlbum(image, nil,nil,nil);
}
//3.请求完成或者是失败的时候调用(Session层次的Task完成的事件)
- (void)URLSession:(NSURLSession *)session task:(NSURLSessionTask *)task
didCompleteWithError:(nullable NSError *)error{
    NSLog(@"请求完成或者是失败");
}

```

想了解后台下载可以看下这篇文章[iOS7 Networking with NSURLSession](https://blog.csdn.net/hmt20130412/article/details/29416391)

## 参考文章
* [NSURLSession苹果官方文档](https://developer.apple.com/documentation/foundation/nsurlsession)
* [【iOS小结】NSURLSession](https://www.jianshu.com/p/a8fc22afb739)
* [深入了解NSURLSession](https://www.jianshu.com/p/94d214129d4d)
* [NSURLSession官方文档阅读](https://www.jianshu.com/p/b29dd24ec752)
* [NSURLSession实战](https://www.cnblogs.com/JackieHoo/p/5001588.html)
