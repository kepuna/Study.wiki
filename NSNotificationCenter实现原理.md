`NSNotification` 和 `NSNotificationCenter` 是使用 *观察者模式**来实现的**用于跨层传递消息**。通知实现由三个类组成：`NSNotificationCenter`、`NSNotification`、`NSObserverModel`。

##  ✅ NSNotificationCenter

`NSNotificationCenter`是一个通知中心。它可以向App任何地方发送和接收通知。在通知中心注册观察者，发送者使用通知中心广播时，以NSNotification的name和object来**确定需要发送给哪个观察者**。为保证观察者能接收到通知，应先向通知中心注册观察者，再发送通知这样才能在通知中心调度表中查找到相应的观察者进行通知。

```objc
// 向通知中心注册观察者
- (void)addObserver:(id)observer selector:(SEL)aSelector name:(nullable NSNotificationName)aName object:(nullable id)anObject;

- (id <NSObject>)addObserverForName:(nullable NSNotificationName)name object:(nullable id)obj queue:(nullable NSOperationQueue *)queue usingBlock:(void (^)(NSNotification *note))block NS_AVAILABLE(10_6, 4_0);
    // The return value is retained by the system, and should be held onto by the caller in
    // order to remove the observer with removeObserver: later, to stop observation.
```
这里需要注意的是如果使用第二种的方式创建观察者需要弱引用可能引起循环引用的对象,避免内存泄漏。

在对象被释放前需要移除掉观察者，避免已经被释放的对象还接收到通知导致崩溃。
```objc
// 移除观察者
- (void)removeObserver:(id)observer;
- (void)removeObserver:(id)observer name:(nullable NSNotificationName)aName object:(nullable id)anObject;
```
**iOS9开始不需要在观察者对象释放之前从通知中心移除观察者**了。但是如果使用`-[NSNotificationCenter addObserverForName:object:queue:usingBlock:]`方法还是需要手动释放。因为`NSNotificationCenter`依旧对它们强引用。

发送通知时，发送的是一个NSNotification对象:
```objc
- (void)postNotification:(NSNotification *)notification;
- (void)postNotificationName:(NSNotificationName)aName object:(nullable id)anObject;
- (void)postNotificationName:(NSNotificationName)aName object:(nullable id)anObject userInfo:(nullable NSDictionary *)aUserInfo;
```

## ✅ NSNotification
`NSNotification`里面包含发通知需要传递的内容：
```objc
@interface NSNotification : NSObject <NSCopying, NSCoding>
@property (readonly, copy) NSNotificationName name; // 通知的字符串
@property (nullable, readonly, retain) id object; // 发送通知的对象
@property (nullable, readonly, copy) NSDictionary *userInfo; // 需要传递的参数
```
object是要通知的对象可以为nil,字典用来存储发送通知时附带的信息，也可以为nil


## ✅ NSObserverModel

`NSObserverModel`是注册通知时需要保持的参数：

* observer（观察者对象）
* selector 执行的方法
* notificationName （通知名字）
* object（携带参数）
* operationQueue（队列）
* block（回调）

## ✅ NSNotificationCenter使用注意点：

* 每次调用`addObserver`时，都会在通知中心重新注册一次，即使是同一对象，监听同一个消息，而不是去覆盖原来的监听。这样，当通知中心转发某一消息时，如果同一对象多次注册了这个通知的观察者，则会收到多个通知。
* `observer` 观察者（不能为`nil`，通知中心会弱引用，ARC是iOS9之前是`unsafe_unretained`，iOS9及以后是`weak`，MRC是`assign`，所以这也是MRC不移除会crash，ARC不移除不会crash的原因）

## ✅ 仿照写一个通知中心

<img width="676" alt="497DD512-35EB-444B-8463-CC68248E936C" src="https://user-images.githubusercontent.com/9129983/199659407-c8c6a789-1d0c-4372-8f68-73d38eeaf076.png">

### 1、WYObserverModel
<img width="545" alt="B1CD3F7E-F7A8-417A-8C1A-603009696C36" src="https://user-images.githubusercontent.com/9129983/199659081-96803449-1529-42ee-84b0-d90dde5c1c74.png">

### 2、WYNotification

```objc
@interface WYNotification : NSObject
@property (readonly, copy) NSNotificationName name;
@property (nullable, readonly, retain) id object;
@property (nullable, readonly, copy) NSDictionary *userInfo;

- (instancetype)initWithName:(NSNotificationName)name object:(nullable id)object userInfo:(nullable NSDictionary *)userInfo;

@end

@implementation WYNotification
- (instancetype)initWithName:(NSString *)name object:(nullable id)object userInfo:(nullable NSDictionary *)userInfo {
    self = [super init];
    if (self) {
        _name = name;
        _object = object;
        _userInfo = userInfo;
    }
    return self;
}
@end
```
### 3、WYNotificationCenter

```objc
@interface WYNotificationCenter()
@property(nonatomic,strong)NSMutableDictionary *obsetvers;
@end

@implementation WYNotificationCenter
+ (WYNotificationCenter *)defaultCenter {
    static WYNotificationCenter *instance;
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        instance = [[self alloc] init];
        instance.obsetvers = [NSMutableDictionary dictionary];
    });
    return instance;
}

- (void)addObserver:(id)observer selector:(SEL)aSelector name:(nullable NSString*)aName object:(nullable id)anObject
{
    // 创建数据模型
    WYObserverModel *observerModel = [[WYObserverModel alloc] init];
    observerModel.observer = observer;
    observerModel.selector = aSelector;
    observerModel.notificationName = aName;
    observerModel.object = anObject;
     
    // 如果不存在,才创建
    if (![self.obsetvers objectForKey:aName]) {
        NSMutableArray *arrays = [NSMutableArray array];
         
        [arrays addObject:observerModel];
         
        // 添加进 json 中
        [self.obsetvers setObject:arrays forKey:aName];
    } else {
        // 如果存在,取出来,继续添加进对应数组即可
        NSMutableArray *arrays = (NSMutableArray *)[self.obsetvers objectForKey:aName];
         
        [arrays addObject:observerModel];
    }
     
}

- (id <NSObject>)addObserverForName:(nullable NSString *)name object:(nullable id)obj queue:(nullable NSOperationQueue *)queue usingBlock:(void (^)(WYNotification *note))block
{
    WYObserverModel *observerModel = [[WYObserverModel alloc] init];
    observerModel.block = block;
    observerModel.notificationName = name;
    observerModel.object = obj;
    observerModel.operationQueue = queue;
     
    //如果不存在，那么即创建
    if (![self.obsetvers objectForKey:name]) {
         
        NSMutableArray *arrays = [[NSMutableArray alloc]init];
        [arrays addObject:observerModel];
        //填充进入数组
        [self.obsetvers setObject:arrays forKey:name];
         
    }else{
        //如果存在，取出来，继续添加即可
        NSMutableArray *arrays = (NSMutableArray*)[self.obsetvers objectForKey:name];
        [arrays addObject:observerModel];
    }
    return nil;
}

- (void)postNotificationName:(nonnull NSString *)name object:(nullable id)objec {
    [self postNotificationName:name object:objec userInfo:nil];
};

- (void)postNotificationName:(nonnull NSString *)name object:(nullable id)object userInfo:(nullable NSDictionary *)userInfo {
    WYNotification *notification = [[WYNotification alloc] initWithName:name object:object userInfo:userInfo];
    [self postNotification:notification];
}

- (void)postNotification:(WYNotification *)notification
{
    //name 取出来对应观察者数组，执行任务
    NSMutableArray *arrays = (NSMutableArray*)[self.obsetvers objectForKey:notification.name];
    NSLog(@"%@",arrays);
    [arrays enumerateObjectsUsingBlock:^(id  _Nonnull obj, NSUInteger idx, BOOL * _Nonnull stop) {
         
        //取出数据模型
        WYObserverModel *observerModel = obj;
        id observer = observerModel.observer;
        SEL secector = observerModel.selector;
         
        if (!observerModel.operationQueue) {
#pragma clang diagnostic push
#pragma clang diagnostic ignored "-Warc-performSelector-leaks"
            [observer performSelector:secector withObject:notification];
#pragma clang diagnostic pop
        }else{
             
            //创建任务
            NSBlockOperation *operation = [NSBlockOperation blockOperationWithBlock:^{
                 
                //这里用block回调出去
                observerModel.block(notification);
                 
            }];
             
            // 如果添加观察者 传入 队列，那么就任务放在队列中执行(子线程异步执行)
            NSOperationQueue *operationQueue = observerModel.operationQueue;
            [operationQueue addOperation:operation];
        }
    }];  
}

#pragma mark - 移除通知
- (void)removeObserver:(nonnull id)observer {
    [self removeObserver:observer name:nil object:nil];
}

- (void)removeObserver:(nonnull id)observer name:(nullable NSString *)name object:(nullable id)object {
    // 移除观察者 - 当有 name 参数时
    if (name.length > 0 && [self.obsetvers objectForKey:name]) {
        NSMutableArray *arrays = (NSMutableArray *)[self.obsetvers objectForKey:name];
        [arrays removeObject:observer];
    } else {
        // 移除观察者 - 当没有 name 参数时
        if (self.obsetvers.allKeys.count > 0 && self.obsetvers.allValues.count > 0) {
            NSArray *allKeys = self.obsetvers.allKeys;
             
            for (int i = 0; i < allKeys.count; i++) {
                NSMutableArray *keyOfAllObservers = [self.obsetvers objectForKey:allKeys[i]];
                 
                BOOL isStop = NO;   // 如果找到后就不再遍历后面的数据了
                 
                for (int j = 0; j < keyOfAllObservers.count; j++) {
                    // 取出数据模型
                    WYObserverModel *observerModel = keyOfAllObservers[j];
                     
                    if (observerModel.observer == observer) {
                        [keyOfAllObservers removeObject:observerModel];
                        isStop = YES;
                        break;
                    }
                }
                 
                if (isStop) {   // 找到了,退出循环
                    break;
                }
            }
        } else {
            NSAssert(false, @"当前通知中心没有观察者");
        }
    }
}
@end
```
