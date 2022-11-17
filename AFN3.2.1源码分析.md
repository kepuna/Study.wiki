
## ✅ 代码结构

从AFN代码结构来看主要分了5部分：

* 文件夹 $\color{red}{NSURLSession}$ :负责网络请求
    * AFCompatibilityMacros.h
    * AFHTTPSessionManager.h/m （HTTP请求）
    * AFURLSessionManager.h/m （核心类）
* 文件夹 $\color{red}{Reachability}$ :负责网络状态监听
    * AFNetworkReachabilityManager.h/m
* 文件夹 $\color{red}{Security}$ :负责网络通信安全策略（HTTPS）
    * AFSecurityPolicy.h/m
* 文件夹 $\color{red}{Serialization}$ :负责序列化/反序列化
    * AFURLRequestSerialization.h/m
    * AFURLResponseSerialization.h/m
* 文件夹 $\color{red}{UIKit}$ :一些分类
    * AFAutoPurgingImageCache.h/m
    * AFImageDownloader.h/m
    * AFNetworkActivityIndicatorManager.h/m
    * UIActivityIndicatorView+AFNetworking.h/m
    * UIButton+AFNetworking.h/m
    * UIImageView+AFNetworking.h/m
    * UIProgressView+AFNetworking.h/m
    * UIRefreshControl+AFNetworking.h/m
    * UIWebView+AFNetworking.h/m
    * UIImage+AFNetworking.h

`AFNetworking`的核心模块是网络通信模块，有两个类`AFURLSessionManager` 和它的子类`AFHTTPSessionManager`。

## ✅ 核心类AFURLSessionManager

其中`AFURLSessionManager`负责创建并管理着`NSURLSession` 这个对象，,通过session对象来建立和管理各种Task对象（dataTask、uploadTask、downloadTask），实现了`NSURLSession`的4个协议。

### 1、头文件
```objc
@interface AFURLSessionManager : NSObject <NSURLSessionDelegate, NSURLSessionTaskDelegate, NSURLSessionDataDelegate, NSURLSessionDownloadDelegate, NSSecureCoding, NSCopying>

@property (readonly, nonatomic, strong) NSURLSession *session;
/**
 The operation queue on which delegate callbacks are run.
 */
@property (readonly, nonatomic, strong) NSOperationQueue *operationQueue;
// @warning `responseSerializer` must not be `nil`
@property (nonatomic, strong) id <AFURLResponseSerialization> responseSerializer;
@property (nonatomic, strong) AFSecurityPolicy *securityPolicy;
@property (readwrite, nonatomic, strong) AFNetworkReachabilityManager *reachabilityManager;

///----------------------------
/// @name Getting Session Tasks
///----------------------------

/**
 The data, upload, and download tasks currently run by the managed session.
 */
@property (readonly, nonatomic, strong) NSArray <NSURLSessionTask *> *tasks;

/**
 The data tasks currently run by the managed session.
 */
@property (readonly, nonatomic, strong) NSArray <NSURLSessionDataTask *> *dataTasks;

/**
 The upload tasks currently run by the managed session.
 */
@property (readonly, nonatomic, strong) NSArray <NSURLSessionUploadTask *> *uploadTasks;

/**
 The download tasks currently run by the managed session.
 */
@property (readonly, nonatomic, strong) NSArray <NSURLSessionDownloadTask *> *downloadTasks;

///-------------------------------
/// @name Managing Callback Queues
///-------------------------------

/**
 The dispatch queue for `completionBlock`. If `NULL` (default), the main queue is used.
 */
@property (nonatomic, strong, nullable) dispatch_queue_t completionQueue;

/**
 The dispatch group for `completionBlock`. If `NULL` (default), a private dispatch group is used.
 */
@property (nonatomic, strong, nullable) dispatch_group_t completionGroup;

- (instancetype)initWithSessionConfiguration:(nullable NSURLSessionConfiguration *)configuration NS_DESIGNATED_INITIALIZER;

- (void)invalidateSessionCancelingTasks:(BOOL)cancelPendingTasks;
///-------------------------
/// @name Running Data Tasks
///-------------------------

- (NSURLSessionDataTask *)dataTaskWithRequest:(NSURLRequest *)request
                               uploadProgress:(nullable void (^)(NSProgress *uploadProgress))uploadProgressBlock
                             downloadProgress:(nullable void (^)(NSProgress *downloadProgress))downloadProgressBlock
                            completionHandler:(nullable void (^)(NSURLResponse *response, id _Nullable responseObject,  NSError * _Nullable error))completionHandler;

///---------------------------
/// @name Running Upload Tasks
///---------------------------

- (NSURLSessionUploadTask *)uploadTaskWithRequest:(NSURLRequest *)request
                                         fromFile:(NSURL *)fileURL
                                         progress:(nullable void (^)(NSProgress *uploadProgress))uploadProgressBlock
                                completionHandler:(nullable void (^)(NSURLResponse *response, id _Nullable responseObject, NSError  * _Nullable error))completionHandler;

- (NSURLSessionUploadTask *)uploadTaskWithRequest:(NSURLRequest *)request
                                         fromData:(nullable NSData *)bodyData
                                         progress:(nullable void (^)(NSProgress *uploadProgress))uploadProgressBlock
                                completionHandler:(nullable void (^)(NSURLResponse *response, id _Nullable responseObject, NSError * _Nullable error))completionHandler;
                                
- (NSURLSessionUploadTask *)uploadTaskWithStreamedRequest:(NSURLRequest *)request
                                                 progress:(nullable void (^)(NSProgress *uploadProgress))uploadProgressBlock
                                        completionHandler:(nullable void (^)(NSURLResponse *response, id _Nullable responseObject, NSError * _Nullable error))completionHandler;
                                        
///-----------------------------
/// @name Running Download Tasks
///-----------------------------
- (NSURLSessionDownloadTask *)downloadTaskWithRequest:(NSURLRequest *)request
                                             progress:(nullable void (^)(NSProgress *downloadProgress))downloadProgressBlock
                                          destination:(nullable NSURL * (^)(NSURL *targetPath, NSURLResponse *response))destination
                                    completionHandler:(nullable void (^)(NSURLResponse *response, NSURL * _Nullable filePath, NSError * _Nullable error))completionHandler;
// ...省略部分方法

///---------------------------------
/// @name Getting Progress for Tasks
///---------------------------------
- (nullable NSProgress *)uploadProgressForTask:(NSURLSessionTask *)task;
- (nullable NSProgress *)downloadProgressForTask:(NSURLSessionTask *)task;

///-----------------------------------------
/// @name Setting Session Delegate Callbacks
///-----------------------------------------

// ...省略部分方法

///--------------------
/// @name Notifications
///--------------------
// ...
@end
```

### 2、封装NSURLSession
```objc
- (instancetype)initWithSessionConfiguration:(NSURLSessionConfiguration *)configuration {
    // ...
    // 创建配置对象
    if (!configuration) {
        configuration = [NSURLSessionConfiguration defaultSessionConfiguration];
    }
    self.sessionConfiguration = configuration;
 
    self.operationQueue = [[NSOperationQueue alloc] init];
    self.operationQueue.maxConcurrentOperationCount = 1; // 串行队列
    // NSURLSession代理的回调方法会在该串行队列所在线程中回调
    self.session = [NSURLSession sessionWithConfiguration:self.sessionConfiguration delegate:self delegateQueue:self.operationQueue];

    self.responseSerializer = [AFJSONResponseSerializer serializer]; // 序列化方式
    self.securityPolicy = [AFSecurityPolicy defaultPolicy]; // 安全策略

#if !TARGET_OS_WATCH
    self.reachabilityManager = [AFNetworkReachabilityManager sharedManager];
#endif
    // 将task和delegate一一对应的字典
    self.mutableTaskDelegatesKeyedByTaskIdentifier = [[NSMutableDictionary alloc] init];
    self.lock = [[NSLock alloc] init];
    self.lock.name = AFURLSessionManagerLockName;

    // 将未完成的task的相关一系列回调置为nil
    [self.session getTasksWithCompletionHandler:^(NSArray *dataTasks, NSArray *uploadTasks, NSArray *downloadTasks) {
        for (NSURLSessionDataTask *task in dataTasks) {
            [self addDelegateForDataTask:task uploadProgress:nil downloadProgress:nil completionHandler:nil];
        }

        for (NSURLSessionUploadTask *uploadTask in uploadTasks) {
            [self addDelegateForUploadTask:uploadTask progress:nil completionHandler:nil];
        }

        for (NSURLSessionDownloadTask *downloadTask in downloadTasks) {
            [self addDelegateForDownloadTask:downloadTask progress:nil destination:nil completionHandler:nil];
        }
    }];
    return self;
}
```
* 设置好`Configuration`对象
* 创建好 `NSURLSession`对象，并设置好session的代理对象
* 设置了`AFN`序列化对象和安全策略对象、网路监听对象

这个`getTasksWithCompletionHandler:^`方法用来**异步的获取当前session的所有未完成的task**。其实讲道理来说在初始化中调用这个方法应该里面一个task都不会有。我们打断点去看，也确实如此，里面的数组都是空的。
但是想想AFN作者不会把一段没用的代码放在这吧。所以大胆猜测，可能是当我们重复去初始化session的时候（当然我们实际也不会这么做），会有新的session指向旧的有未完成task的session。为了排除这种不确定性因素，所以在初始化的时候把里面task相关的回调等都置为`nil`了。或许这就是**防御性编程思想**的一种体现吧。


## ✅ 核心类 AFHTTPSessionManager

`HTTP/1.1`协议规定的HTTP请求方法有`OPTIONS、GET、HEAD、POST、PUT、DELETE、TRACE、CONNECT` 这几种。

`AFHTTPSessionManager` 是对HTTP请求方式的封装，涉及 `GET`,`POST`,`PUT`,`DELETE` 等[HTTP Mehtod]((https://www.cnblogs.com/machao/p/5788425.html))，都是通过调用`dataTaskWithHTTPMethod:…` 方法发出HTTP请求。

开发中我们使用`AFHTTPSessionManager`进行网络请求，它只是把HTTP的GET、POST等请求逻辑封装了一下，实际很多重要功能都是其它类完成的 。

* 真正构建`NSMutableURLRequest *request`对象的是 `AFHTTPRequestSerializer`
* 真正构建`NSURLSessionDataTask *dataTask`对象的是父类`AFURLSessionManager`
* 然后它自己拿到task后执行下 `[task resume];` 就完事了

### 1、头文件

```objc
@interface AFHTTPSessionManager : AFURLSessionManager <NSSecureCoding, NSCopying>

@property (readonly, nonatomic, strong, nullable) NSURL *baseURL;
// @warning `requestSerializer` must not be `nil`.
@property (nonatomic, strong) AFHTTPRequestSerializer <AFURLRequestSerialization> * requestSerializer;
// @warning `responseSerializer` must not be `nil`.
@property (nonatomic, strong) AFHTTPResponseSerializer <AFURLResponseSerialization> * responseSerializer;

///-------------------------------
/// @name Managing Security Policy
///-------------------------------
@property (nonatomic, strong) AFSecurityPolicy *securityPolicy;

///---------------------
/// @name Initialization
///---------------------
+ (instancetype)manager; // 单例类

/**
 Initializes an `AFHTTPSessionManager` object with the specified base URL.

 This is the designated initializer.

 @param url The base URL for the HTTP client.
 @param configuration The configuration used to create the managed session.

 @return The newly-initialized HTTP client
 */
- (instancetype)initWithBaseURL:(nullable NSURL *)url;
- (instancetype)initWithBaseURL:(nullable NSURL *)url
           sessionConfiguration:(nullable NSURLSessionConfiguration *)configuration;
           
///---------------------------
/// @name Making HTTP Requests
///---------------------------

- (nullable NSURLSessionDataTask *)GET:(NSString *)URLString
                            parameters:(nullable id)parameters
                              progress:(nullable void (^)(NSProgress *downloadProgress))downloadProgress
                               success:(nullable void (^)(NSURLSessionDataTask *task, id _Nullable responseObject))success
                               failure:(nullable void (^)(NSURLSessionDataTask * _Nullable task, NSError *error))failure;
                 
- (nullable NSURLSessionDataTask *)HEAD:(NSString *)URLString
                    parameters:(nullable id)parameters
                       success:(nullable void (^)(NSURLSessionDataTask *task))success
                       failure:(nullable void (^)(NSURLSessionDataTask * _Nullable task, NSError *error))failure;

- (nullable NSURLSessionDataTask *)POST:(NSString *)URLString
                             parameters:(nullable id)parameters
                               progress:(nullable void (^)(NSProgress *uploadProgress))uploadProgress
                                success:(nullable void (^)(NSURLSessionDataTask *task, id _Nullable responseObject))success
                                failure:(nullable void (^)(NSURLSessionDataTask * _Nullable task, NSError *error))failure;

- (nullable NSURLSessionDataTask *)POST:(NSString *)URLString
                             parameters:(nullable id)parameters
              constructingBodyWithBlock:(nullable void (^)(id <AFMultipartFormData> formData))block
                               progress:(nullable void (^)(NSProgress *uploadProgress))uploadProgress
                                success:(nullable void (^)(NSURLSessionDataTask *task, id _Nullable responseObject))success
                                failure:(nullable void (^)(NSURLSessionDataTask * _Nullable task, NSError *error))failure;
                                
// ... 省略 PUT、PATCH、DELETE 方法
@end
```
### 2、初始化方法
```objc
//...
- (instancetype)initWithBaseURL:(NSURL *)url {
    return [self initWithBaseURL:url sessionConfiguration:nil];
}
- (instancetype)initWithSessionConfiguration:(NSURLSessionConfiguration *)configuration {
    return [self initWithBaseURL:nil sessionConfiguration:configuration];
}
- (instancetype)initWithBaseURL:(NSURL *)url
           sessionConfiguration:(NSURLSessionConfiguration *)configuration {
    //...
    self.baseURL = url;
    self.requestSerializer = [AFHTTPRequestSerializer serializer];
    self.responseSerializer = [AFJSONResponseSerializer serializer];
    return self;
}
```
**看看`AFHTTPSessionManager`内部初始化方法的函数调用栈**:
```objc
- [AFHTTPSessionManager initWithBaseURL:]
    - [AFHTTPSessionManager initWithBaseURL:sessionConfiguration:] 
        - [AFURLSessionManager initWithSessionConfiguration:] // 注1
            - [NSURLSession sessionWithConfiguration:delegate:delegateQueue:] // 注2
            - [AFJSONResponseSerializer serializer] 
            - [AFSecurityPolicy defaultPolicy] 
            - [AFNetworkReachabilityManager sharedManager] 
        - [AFHTTPRequestSerializer serializer] 
        - [AFJSONResponseSerializer serializer] 
```
* 注1：调用了父类AFURLSessionManager的初始化方法
* 注2：调用了原生类NSURLSession的初始化方法

从函数调用栈可见`AFNetworking`从根本上只是对 `NSURLSession`做了封装操作: **封装了一些序列化、通信安全等策略，提供简洁的API，方便用户使用**。

### 3、网络请求过程
`AFHTTPSessionManager`进行网络请求大致分为了两步:

```objc
AFHTTPSessionManager *manager = [[AFHTTPSessionManager alloc] initWithBaseURL:[[NSURL alloc] initWithString:@"http://www.xxx"]];
[manager GET:@"https://www.xxx.com/xxx" parameters:nil progress:nil
    success:^(NSURLSessionDataTask * _Nonnull task, id  _Nullable responseObject) {
      // Success
    } failure:^(NSURLSessionDataTask * _Nullable task, NSError * _Nonnull error) {
      // error
}];
```
### 4、GET请求的调用栈

```objc
// AFHTTPSessionManager.m
- (NSURLSessionDataTask *)GET:(NSString *)URLString
                   parameters:(id)parameters
                     progress:(void (^)(NSProgress * _Nonnull))downloadProgress
                      success:(void (^)(NSURLSessionDataTask * _Nonnull, id _Nullable))success
                      failure:(void (^)(NSURLSessionDataTask * _Nullable, NSError * _Nonnull))failure {

    NSURLSessionDataTask *dataTask = [self dataTaskWithHTTPMethod:@"GET"
                                                        URLString:URLString
                                                       parameters:parameters
                                                   uploadProgress:nil
                                                 downloadProgress:downloadProgress
                                                          success:success
                                                          failure:failure];

    [dataTask resume];
    return dataTask;
}

- (NSURLSessionDataTask *)dataTaskWithHTTPMethod:(NSString *)method
                                       URLString:(NSString *)URLString
                                      parameters:(id)parameters
                                  uploadProgress:(nullable void (^)(NSProgress *uploadProgress)) uploadProgress
                                downloadProgress:(nullable void (^)(NSProgress *downloadProgress)) downloadProgress
                                         success:(void (^)(NSURLSessionDataTask *, id))success
                                         failure:(void (^)(NSURLSessionDataTask *, NSError *))failure {
     
    // ... 省略处理error情况，return nil

    __block NSURLSessionDataTask *dataTask = nil;
    dataTask = [self dataTaskWithRequest:request
                          uploadProgress:uploadProgress
                        downloadProgress:downloadProgress
                       completionHandler:^(NSURLResponse * __unused response, id responseObject, NSError *error) {
        if (error) {
            if (failure) {
                failure(dataTask, error);
            }
        } else {
            if (success) {
                success(dataTask, responseObject);
            }
        }
    }];
    return dataTask;
}
```
* 创建了`NSURLRequest`，可见AFN内部是通过request的方式创建的task，而不是URL的方式
* 可见底层其实是调用父类`AFURLSessionManager`的 `dataTaskWithRequest...` 方法

接着看下父类`AFURLSessionManager`的 `dataTaskWithRequest...` 方法： 
```objc
// AFURLSessionManager.m
- (NSURLSessionDataTask *)dataTaskWithRequest:(NSURLRequest *)request
                               uploadProgress:(nullable void (^)(NSProgress *uploadProgress)) uploadProgressBlock
                             downloadProgress:(nullable void (^)(NSProgress *downloadProgress)) downloadProgressBlock
                            completionHandler:(nullable void (^)(NSURLResponse *response, id _Nullable responseObject,  NSError * _Nullable error))completionHandler {

    __block NSURLSessionDataTask *dataTask = nil;
    url_session_manager_create_task_safely(^{
        // NSURLSession 的dataTaskWithRequest
        dataTask = [self.session dataTaskWithRequest:request];
    });
    // 为task对象添加delegate
    [self addDelegateForDataTask:dataTask uploadProgress:uploadProgressBlock downloadProgress:downloadProgressBlock completionHandler:completionHandler];

    return dataTask;
}

- (void)addDelegateForDataTask:(NSURLSessionDataTask *)dataTask
                uploadProgress:(nullable void (^)(NSProgress *uploadProgress)) uploadProgressBlock
              downloadProgress:(nullable void (^)(NSProgress *downloadProgress)) downloadProgressBlock
             completionHandler:(void (^)(NSURLResponse *response, id responseObject, NSError *error))completionHandler {
    // 创建task的代理对象
    AFURLSessionManagerTaskDelegate *delegate = [[AFURLSessionManagerTaskDelegate alloc] initWithTask:dataTask];
    delegate.manager = self;
    delegate.completionHandler = completionHandler;

    dataTask.taskDescription = self.taskDescriptionForSessionTasks;
    // 为task对象设置delegate对象
    [self setDelegate:delegate forTask:dataTask];

    delegate.uploadProgressBlock = uploadProgressBlock;
    delegate.downloadProgressBlock = downloadProgressBlock;
}
 - (void)setDelegate:(AFURLSessionManagerTaskDelegate *)delegate
            forTask:(NSURLSessionTask *)task {
    [self.lock lock]; // 加锁保证线程安全
    // AFN是用字典将delegate和task一一对应的
    self.mutableTaskDelegatesKeyedByTaskIdentifier[@(task.taskIdentifier)] = delegate; // &2
    [delegate setupProgressForTask:task];
    [self addNotificationObserverForTask:task];
    [self.lock unlock];
}
```

* 底层通过`NSURLSession` 的 `dataTaskWithRequest`来创建`task`对象并`return`
* 此时就明白关于`NSURLSessionDataTask`对象是如何被封装并`return`的
* AFN是用字典将delegate和task一一对应的
    * key：用task对象的`taskIdentifier`属性作为key
    * value：用delegate对象作为value


<img width="998" alt="image" src="https://user-images.githubusercontent.com/9129983/202369690-2fd9d02c-fb1c-490a-a445-fdb217738661.png">

