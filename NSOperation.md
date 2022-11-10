## ✅ NSOperation 

```objc
@interface NSOperation : NSObject

- (void)start;
- (void)main;

@property (readonly, getter=isCancelled) BOOL cancelled;
- (void)cancel;

@property (readonly, getter=isExecuting) BOOL executing;
@property (readonly, getter=isFinished) BOOL finished;
@property (readonly, getter=isConcurrent) BOOL concurrent; // To be deprecated; use and override 'asynchronous' below
@property (readonly, getter=isAsynchronous) BOOL asynchronous;
@property (readonly, getter=isReady) BOOL ready;

- (void)addDependency:(NSOperation *)op;
- (void)removeDependency:(NSOperation *)op;

@property (readonly, copy) NSArray<NSOperation *> *dependencies;

typedef NS_ENUM(NSInteger, NSOperationQueuePriority) {
	NSOperationQueuePriorityVeryLow = -8L,
	NSOperationQueuePriorityLow = -4L,
	NSOperationQueuePriorityNormal = 0,
	NSOperationQueuePriorityHigh = 4,
	NSOperationQueuePriorityVeryHigh = 8
};

@property NSOperationQueuePriority queuePriority; //优先级
@property (nullable, copy) void (^completionBlock)(void);
@property NSQualityOfService qualityOfService;
@property (nullable, copy) NSString *name;

@end
```

`NSOperation`叫操作。它是个抽象类，使用其子类`NSInvocationOperation`、`NSBlockOperation`，或者自定义`NSOperation`。 `NSOperation`一般需要配合`NSOperationQueue`来实现多线程。

（优先级）属性`queuePriority`适用于同一操作队列中的操作，不适用于不同操作队列中的操作。默认情况下，所有新创建的`operation对象`优先级都是`NSOperationQueuePriorityNormal`。可以通过`setQueuePriority:`方法来改变当前操作在同一队列中的执行优先级。

## ✅ NSOperationQueue
```objc
@interface NSOperationQueue : NSObject <NSProgressReporting>

@property (readonly, strong) NSProgress *progress;

- (void)addOperations:(NSArray<NSOperation *> *)ops waitUntilFinished:(BOOL)wait NS_SWIFT_UNAVAILABLE_FROM_ASYNC("Use addBarrierBlock or a dependent Operations instead");
- (void)addOperationWithBlock:(void (^)(void))block;

/// @method addBarrierBlock:
/// @param barrier      A block to execute
/// @discussion         The `addBarrierBlock:` method executes the block when the NSOperationQueue has finished all enqueued operations and
/// prevents any subsequent operations to be executed until the barrier has been completed. This acts similarly to the
/// `dispatch_barrier_async` function.
- (void)addBarrierBlock:(void (^)(void))barrier;

@property NSInteger maxConcurrentOperationCount; // 最大并发操作数 来控制并发、串行

@property (getter=isSuspended) BOOL suspended;

@property (nullable, copy) NSString *name ;

@property NSQualityOfService qualityOfService;

@property (nullable, assign /* actually retain */) dispatch_queue_t underlyingQueue;

- (void)cancelAllOperations;
@property (class, readonly, strong, nullable) NSOperationQueue *currentQueue;
@property (class, readonly, strong) NSOperationQueue *mainQueue;
@end
```

`NSOperationQueue`叫操作队列。`NSOperationQueue`为我们提供了两种不同类型的队列：**主队列**和**自定义队列**。其中自定义队列同时包含了`串行、并发`功能。（串行、并发并不能决定能不能开线程，只能决定operation是一个个执行，还是同时执行）

* 主队列运行在主线程上
* 自定义队列在子线程上
* 通过属性 `maxConcurrentOperationCount` 控制`串行、并发`，⚠️ 该属性控制的**不是线程的数量**，而是同时执行`operation`的数量
    * 该属性默认为`-1`，表示不进行限制，系统是情况而定
    * 该属性为`1`时，表示为串行queue，只能一个一个执行operation
    * 该属性大于`1`时，表示为并发queue，可以同时执行多个operation。但该值不应设置的太大，即使设置一个很大的值，系统也会自动调整为系统可接受的最大值。

```objc
// 主队列: 凡是添加到主队列中的operation，都会放到主线程中执行
NSOperationQueue *queue = [NSOperationQueue mainQueue];

// 自定义队列（非主队列）: 添加到该队列中的operation，会自动放到子线程中执行
NSOperationQueue *queue = [[NSOperationQueue alloc] init];

// 将operation加入到队列中有2种方式：
// 方式一：先创建operation对象，再将创建好的operation加入到queue
- (void)addOperation:(NSOperation *)op;
// 方式二：无需先创建operation，在 block 中创建operation即可
- (void)addOperationWithBlock:(void (^)(void))block;
```

## ✅ NSOperation实现多线程

`NSOperation`实现多线程分为三步：

* 创建操作：先将需要执行的操作封装到一个 `NSOperation`子类对象中。
* 创建队列：创建 NSOperationQueue 对象。
* 将操作加入到队列：将`NSOperation`子类对象添加到 `NSOperationQueue` 对象中。

然后系统会自动将` NSOperationQueue` 中的 `operation`对象取出来，在相应线程中执行操作。

## ✅ 自定义NSOperation

可以通过重写 `main` 或者 `start` 方法来自定义 `NSOperation` 对象。重写`main`方法比较简单，我们不需要管理操作的状态属性 `isExecuting` 和 `isFinished`。当 `main`方法执行完返回的时候，这个操作就结束了。

### 自定义非并发的NSOperation

```objc
/*
 一：自定义非并发的NSOperation比较简单
    1.实现main方法，在main方法中执行自定义的任务
    2.正确的响应取消事件
 */

@interface ZZNoCocurrentOperation : NSOperation
@end

@implementation ZZNoCocurrentOperation
// 注意两点 1.创建释放池 2.正确响应取消事件
- (void)main {
    @try {
        //在这里我们要创建自己的释放池，因为这里我们拿不到主线程的释放池
        @autoreleasepool {
            BOOL isDone = NO;
            //正确的响应取消事件
            while(![self isCancelled] && !isDone)
            {
                //在这里执行自己的任务操作
                NSLog(@"执行自定义非并发NSOperation");
                NSThread *thread = [NSThread currentThread];
                NSLog(@"%@",thread); // <_NSMainThread: 0x280420bc0>{number = 1, name = main}
                
                //任务执行完成后将isDone设为YES
                isDone = YES;
            } 
        }
    } @catch (NSException *exception) {
        
    } @finally {
        
    }
}
@end

- (void)viewDidLoad {
    [super viewDidLoad];
    ZZNoCocurrentOperation *operation = [[ZZNoCocurrentOperation alloc] init];
    [operation start];
}
```
默认情况下，该`operation`在当前调用`start`的线程中执行。其实如果我们创建`operation`对象并放入`NSOperationQueue`中，这些`operation`也是并发执行的，只不过因为我们没有处理并发情况下线程执行完，KVO等操作。因此**不建议在只实现main函数的情况下将其加入NSOperationQueue**，只实现`main`一般只适合自定义非并发的情况。

### 自定义并发的NSOperation
```objc
/*
 自定义并发的NSOperation需要以下步骤
 
1.start方法：该方法必须实现
2.main:该方法可选，如果你在start方法中定义了你的任务，则这个方法就可以不实现，但通常为了代码逻辑清晰，通常会在该方法中定义自己的任务
3.isExecuting isFinished 主要作用是在线程状态改变时，产生适当的KVO通知
4.isConcurrent 必须覆盖并返回YES
 */
@interface ZZCocurrentOperation : NSOperation {
    BOOL executing; // 是否执行中  默认是NO
    BOOL finished; // 是否执行完毕 默认是NO
}
@end

@implementation ZZCocurrentOperation
- (instancetype)init {
    self = [super init];
    if (self) {
        executing = NO;
        finished = NO;
    }
    return self;
}

- (BOOL)isConcurrent {
    return YES;
}

- (BOOL)isExecuting { 
    return executing;
}

- (BOOL)isFinished {
    return finished;
}

- (void)start {
    //第一步就要检测是否被取消了，如果取消了，要实现相应的KVO
    if ([self isCancelled]) {
        [self willChangeValueForKey:@"isFinished"];
        finished = YES;
        [self didChangeValueForKey:@"isFinished"];
        return;
    }
    
    //如果没被取消，开始执行任务
    [self willChangeValueForKey:@"isExecuting"];
    //执行任务
    [NSThread detachNewThreadSelector:@selector(main) toTarget:self withObject:nil];
    executing = YES;
    [self didChangeValueForKey:@"isExecuting"];
}

- (void)main {
    @try {
        @autoreleasepool {
            //在这里定义自己的并发任务
            NSLog(@"name=%@,%@",self.name, [NSThread currentThread]);
            [NSThread sleepForTimeInterval:2]; // 模拟耗时操作
             //任务执行完成后要实现相应的KVO
            [self willChangeValueForKey:@"isFinished"];
            [self willChangeValueForKey:@"isExecuting"];
            executing = NO;
            finished = YES;
            [self didChangeValueForKey:@"isExecuting"];
            [self didChangeValueForKey:@"isFinished"];  
        }
    } @catch (NSException *exception) {
        
    } @finally {
        
    }
}
@end

- (void)viewDidLoad {
    [super viewDidLoad];
    
    NSOperationQueue *opQueue = [[NSOperationQueue alloc] init];
//    opQueue.maxConcurrentOperationCount = 1;
//    opQueue.maxConcurrentOperationCount = 2;
    ZZCocurrentOperation *operation1 = [[ZZCocurrentOperation alloc] init];
    ZZCocurrentOperation *operation2 = [[ZZCocurrentOperation alloc] init];
    ZZCocurrentOperation *operation3 = [[ZZCocurrentOperation alloc] init];
    
    operation1.name = @"op1";
    operation2.name = @"op2";
    operation3.name = @"op3";
    
    [opQueue addOperation:operation1];
    [opQueue addOperation:operation2];
    [opQueue addOperation:operation3];
}
// Log打印结果
// name=op1,<NSThread: 0x282145340>{number = 8, name = (null)}
// name=op2,<NSThread: 0x282159840>{number = 9, name = (null)}
// name=op3,<NSThread: 0x28215cf40>{number = 10, name = (null)}
```

`maxConcurrentOperationCount`不设置时，三个operation同时执行。
`maxConcurrentOperationCount`设置为1时，operation一个一个执行。
`maxConcurrentOperationCount`设置为2时，`operation1，2`先同时执行，再执行`operation3`。

## ✅ NSOperation优先级

```objc
- (void)viewDidLoad {
    [super viewDidLoad];
    
    NSOperationQueue *opQueue = [[NSOperationQueue alloc] init];
    ZZCocurrentOperation *operation1 = [[ZZCocurrentOperation alloc] init];
    ZZCocurrentOperation *operation2 = [[ZZCocurrentOperation alloc] init];
    ZZCocurrentOperation *operation3 = [[ZZCocurrentOperation alloc] init];
    
    operation1.name = @"op1";
    operation2.name = @"op2";
    operation3.name = @"op3";
    
    operation1.queuePriority = NSOperationQueuePriorityLow;
    operation3.queuePriority = NSOperationQueuePriorityVeryHigh;

    [opQueue addOperation:operation1];
    [opQueue addOperation:operation2];
    [opQueue addOperation:operation3];
}
// 多次运行Log结果
name=op2,<NSThread: 0x2836cc0c0>{number = 7, name = (null)}
name=op3,<NSThread: 0x2836c7d00>{number = 9, name = (null)}
name=op1,<NSThread: 0x283683080>{number = 8, name = (null)}

name=op3,<NSThread: 0x28083d040>{number = 10, name = (null)}
name=op2,<NSThread: 0x28083d100>{number = 9, name = (null)}
name=op1,<NSThread: 0x280838000>{number = 8, name = (null)}

name=op1,<NSThread: 0x280781140>{number = 8, name = (null)}
name=op3,<NSThread: 0x28078a640>{number = 10, name = (null)}
name=op2,<NSThread: 0x28078ce40>{number = 9, name = (null)}

name=op2,<NSThread: 0x281569400>{number = 8, name = (null)}
name=op3,<NSThread: 0x28156d7c0>{number = 9, name = (null)}
name=op1,<NSThread: 0x281572d40>{number = 7, name = (null)}
```
通过打印结果可知，我个人理解是设置了高优先级只是代表优先执行的概率会更高，但是并不代表一定会优先执行。
