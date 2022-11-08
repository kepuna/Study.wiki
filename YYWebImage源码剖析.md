
YYWebImage源码剖析

`YYWebImage` 是一个异步图片加载框架。它底层用 `YYCache` 实现了内存和磁盘缓存, 用`YYImage` 实现了 `WebP/APNG/GIF` 动图的解码和播放。

## ✅ 框架结构

```objc
// 源码版本：1.0.5
//包含所有文件的头文件
YYWebImage.h
//缓存相关
YYImageCache.h (.m)
//请求任务预处理类
_YYWebImageSetter.h (.m)
//请求任务管理类
YYWebImageManager.h (.m)
//自定义请求类（继承自NSOperation）
YYWebImageOperation.h (.m)
//方便业务调用的分类
CALayer+YYWebImage.h (.m)
MKAnnotationView+YYWebImage.h (.m)
UIButton+YYWebImage.h (.m)
UIImage+YYWebImage.h (.m)
UIImageView+YYWebImage.h (.m)
```
上面这些方便业务调用的分类，它们的实现大同小异，使用最多的是`UIImageView+YYWebImage.h`，完全可以以其为入口探究框架的原理。

**该框架的核心就是异步下载网络图片**。

* 既然是异步下载，就涉及到线程的高效调度问题，由于在业务场景中下载图片的任务可能是繁重的，所以线程处理的性能至关重要
* 图片下载成功过后，为了避免显示图片时在主线程解压，框架做了异步解码。对于`gif、APNG、WebP`等都有支持，这部分功能是基于作者的另一个框架`YYImage`
* 为了不重复下载和重复解码，框架做了缓存优化，至于是否缓存解压过后的图片，可以由开发者选择。当然，缓存分内存缓存和磁盘缓存，读写速度一般也是内存大于磁盘，这部分功能是基于作者的另一个框架 `YYCache`

## ✅ 重复下载请求处理

该处理主要是基于`_YYWebImageSetter.h`下的一个属性：
```objc
@property (nonatomic, readonly) int32_t sentinel; // 标记
```

从`UIImageView+YYWebImage.h`的一个方法看起：
```objc
- (void)yy_setImageWithURL:(NSURL *)imageURL
               placeholder:(UIImage *)placeholder
                   options:(YYWebImageOptions)options
                   manager:(YYWebImageManager *)manager
                  progress:(YYWebImageProgressBlock)progress
                 transform:(YYWebImageTransformBlock)transform
                completion:(YYWebImageCompletionBlock)completion {
    ...
    //第一步：为 UIImageView 绑定一个 _YYWebImageSetter 对象
    _YYWebImageSetter *setter = objc_getAssociatedObject(self, &_YYWebImageSetterKey);
    if (!setter) {
        setter = [_YYWebImageSetter new];
        objc_setAssociatedObject(self, &_YYWebImageSetterKey, setter, OBJC_ASSOCIATION_RETAIN_NONATOMIC);
    }
    int32_t sentinel = [setter cancelWithNewURL:imageURL];
    
    _yy_dispatch_sync_on_main_queue(^{
        ...
        __weak typeof(self) _self = self;
        dispatch_async([_YYWebImageSetter setterQueue], ^{
            ...
    //第二步：开始下载任务
            newSentinel = [setter setOperationWithSentinel:sentinel url:imageURL options:options manager:manager progress:_progress transform:transform completion:_completion];
            weakSetter = setter;
        });
    });
}
```
省略了大部分代码，现在只关注重复请求的处理。

在 第一步 中，利用 runtime 为`UIImageView`绑定一个`_YYWebImageSetter`对象，然后调用方法`cancelWithNewURL:`：
```objc
- (int32_t)cancelWithNewURL:(NSURL *)imageURL {
    int32_t sentinel;
    dispatch_semaphore_wait(_lock, DISPATCH_TIME_FOREVER);
    if (_operation) {
        [_operation cancel];//取消操作
        _operation = nil;
    }
    _imageURL = imageURL;
    sentinel = OSAtomicIncrement32(&_sentinel);
    dispatch_semaphore_signal(_lock);
    return sentinel;
}
```
对于同一个`UIImageView`的重复请求时，取消`_operation`任务也就是取消上一次请求的任务。

然后有一句至关重要的代码：`sentinel = OSAtomicIncrement32(&_sentinel);`，使用原子自增保证全局变量`_sentinel`的线程安全和读取性能。也就是说，对于同一个`UIImageView`每次调用`yy_setImageWithURL: ...`方法都会取消上次的请求并且将其`_sentinel`加一。这么做的意义，往下面看。

在 第二步 中，调用了`_YYWebImageSetter`的`setOperationWithSentinel: ...`方法：

```objc
- (int32_t)setOperationWithSentinel:(int32_t)sentinel
                                url:(NSURL *)imageURL
                            options:(YYWebImageOptions)options
                            manager:(YYWebImageManager *)manager
                           progress:(YYWebImageProgressBlock)progress
                          transform:(YYWebImageTransformBlock)transform
                         completion:(YYWebImageCompletionBlock)completion {
//1、判断当前请求是否是最新请求
    if (sentinel != _sentinel) {
        if (completion) completion(nil, imageURL, YYWebImageFromNone, YYWebImageStageCancelled, nil);
        return _sentinel;
    }
    
    NSOperation *operation = ... //省略实际网络请求逻辑
    
//2、判断当前请求是否是最新请求
    dispatch_semaphore_wait(_lock, DISPATCH_TIME_FOREVER);
    if (sentinel == _sentinel) {
        if (_operation) [_operation cancel];
        _operation = operation;
        sentinel = OSAtomicIncrement32(&_sentinel);
    } else {
        [operation cancel];
    }
    dispatch_semaphore_signal(_lock);
    return sentinel;
}
```

可以看到两个地方都有**判断当前请求是否是最新请求** 的逻辑。对于第 1 个地方，因为在该方法入栈的时候，可能该`UIImageView`的下一次`yy_setImageWithURL: ...`又一次入栈，也就是说`_sentinel`可能已经加一了，那么这里就没有必要继续下面的网络请求逻辑了（代码已省略）；

对于第 2 个地方，也是同样的考虑，若此刻`_sentinel`已经加一了，就取消掉当前已经创建好的`NSOperation`，若此刻`_sentinel`没变，就取消掉上一次的`_operation`，然后`_sentinel`自增。
值得注意的是，这里的信号量使用是为了保证`_operation`读写安全，而不是为了保护`_sentinel`（因为原子自增本身就是线程安全的）。

## ✅ 线程的处理

### 1、下载任务的预处理

同样是在`UIImageView+YYWebImage.h`下的入口方法：
```objc
- (void)yy_setImageWithURL:(NSURL *)imageURL
               placeholder:(UIImage *)placeholder
                   options:(YYWebImageOptions)options
                   manager:(YYWebImageManager *)manager
                  progress:(YYWebImageProgressBlock)progress
                 transform:(YYWebImageTransformBlock)transform
                completion:(YYWebImageCompletionBlock)completion {
    ...
    
    _yy_dispatch_sync_on_main_queue(^{
        ...
//第一步：在主线程读取内存缓存
        // get the image from memory as quickly as possible
        UIImage *imageFromMemory = nil;
        if (manager.cache &&
            !(options & YYWebImageOptionUseNSURLCache) &&
            !(options & YYWebImageOptionRefreshImageCache)) {
            imageFromMemory = [manager.cache getImageForKey:[manager cacheKeyForURL:imageURL] withType:YYImageCacheTypeMemory];
        }
        if (imageFromMemory) {
            if (!(options & YYWebImageOptionAvoidSetImage)) {
                self.image = imageFromMemory;
            }
            if(completion) completion(imageFromMemory, imageURL, YYWebImageFromMemoryCacheFast, YYWebImageStageFinished, nil);
            return;
        }
        ...
        __weak typeof(self) _self = self;
//第二步：在异步线程做下载任务的预处理
        dispatch_async([_YYWebImageSetter setterQueue], ^{
            ...
            newSentinel = [setter setOperationWithSentinel:sentinel url:imageURL options:options manager:manager progress:_progress transform:transform completion:_completion];
            weakSetter = setter;
        });
    });
}
```

`YYCache` 是使用 **双向链表+hash** 的方式实现的内存缓存，直接查找的开销比切换后台线程查找而后返回主线程的开销要小。

下载任务的预处理是在一个`[_YYWebImageSetter setterQueue]`队列，代码如下：
```objc
+ (dispatch_queue_t)setterQueue {
    static dispatch_queue_t queue;
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        queue = dispatch_queue_create("com.ibireme.webimage.setter", DISPATCH_QUEUE_SERIAL);
        dispatch_set_target_queue(queue, dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0));
    });
    return queue;
}
```
可以看到这是一个串行的队列，优先级为`DISPATCH_QUEUE_PRIORITY_DEFAULT`，小于主队列。

可能有朋友会疑问，下载任务在异步队列？那岂不是同一时刻只有一个下载任务执行？
注意看清笔者的描述：**下载任务的预处理**。这里面包含了任务的创建、重复请求处理等逻辑，并没有耗时过多的操作，使用一个异步的线程来处理也是为了减轻主线程的压力。下载任务的线程处理后面会讲到，并不是此处的串行队列。

### 2、下载任务的处理

该框架使用了`NSURLConnection`处理下载任务，姑且不谈它的用法，毕竟已经淘汰了。它的代理线程是如此创建的：
```objc
/// Network thread entry point.
+ (void)_networkThreadMain:(id)object {
    @autoreleasepool {
        [[NSThread currentThread] setName:@"com.ibireme.webimage.request"];
        NSRunLoop *runLoop = [NSRunLoop currentRunLoop];
        [runLoop addPort:[NSMachPort port] forMode:NSDefaultRunLoopMode];
        [runLoop run];
    }
}
/// Global image request network thread, used by NSURLConnection delegate.
+ (NSThread *)_networkThread {
    static NSThread *thread = nil;
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        thread = [[NSThread alloc] initWithTarget:self selector:@selector(_networkThreadMain:) object:nil];
        if ([thread respondsToSelector:@selector(setQualityOfService:)]) {
            thread.qualityOfService = NSQualityOfServiceBackground;
        }
        [thread start];
    });
    return thread;
}
```

这段代码在老版本的 `AFNetwork` 和 `SDWebImage` 里面都出现过，创建一个常驻线程来处理下载任务的回调，通过添加一个 `NSMachPort` 端口保证该线程的 runloop 的正常运行不退出，由于手动创建的线程不包含自动释放池，所以作者加了一个。

这里的亮点其实是这么一句方法：`thread.qualityOfService = NSQualityOfServiceBackground;`。

作者很细心的将线程的优先级设置为`NSQualityOfServiceBackground`，这是一个比较低的优先级，作者希望图片的下载回调相关处理不会和其他线程竞争 `CPU` 的资源（比如操作 UI 的主线程等）。

### 3、图片读取和解压处理

图片从磁盘中读取、写入、解压等操作都是在下面这个队列处理的(图片处理具体原理可看YYImage 源码剖析：图片处理技巧）

```objc
+ (dispatch_queue_t)_imageQueue {
    #define MAX_QUEUE_COUNT 16
    static int queueCount;
    static dispatch_queue_t queues[MAX_QUEUE_COUNT];
    static dispatch_once_t onceToken;
    static int32_t counter = 0;
    dispatch_once(&onceToken, ^{
        queueCount = (int)[NSProcessInfo processInfo].activeProcessorCount;
        queueCount = queueCount < 1 ? 1 : queueCount > MAX_QUEUE_COUNT ? MAX_QUEUE_COUNT : queueCount;
        if ([UIDevice currentDevice].systemVersion.floatValue >= 8.0) {
            for (NSUInteger i = 0; i < queueCount; i++) {
                dispatch_queue_attr_t attr = dispatch_queue_attr_make_with_qos_class(DISPATCH_QUEUE_SERIAL, QOS_CLASS_UTILITY, 0);
                queues[i] = dispatch_queue_create("com.ibireme.image.decode", attr);
            }
        } else {
            for (NSUInteger i = 0; i < queueCount; i++) {
                queues[i] = dispatch_queue_create("com.ibireme.image.decode", DISPATCH_QUEUE_SERIAL);
                dispatch_set_target_queue(queues[i], dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_LOW, 0));
            }
        }
    });
    int32_t cur = OSAtomicIncrement32(&counter);
    if (cur < 0) cur = -cur;
    return queues[(cur) % queueCount];
    #undef MAX_QUEUE_COUNT
}
```

创建与处理器相同的串行队列模拟并发控制，具体的原理分析可以看笔者的一篇文章：YYAsyncLayer 源码剖析：异步绘制 中对线程的讨论，这种并发线程的处理是作者的一个常规思路，不多说。

更多详细内容请看[YYWebImage 源码剖析：线程处理与缓存策略](https://juejin.cn/post/6844903902404411399)