## ✅iOS中的多线程

* GCD
* NSOperstion\NSOperstionQueue
* NSThread
* pthread
* 多线程与锁

在Mac或者iPhone上，每一个APP都是一个进程。每个进程又是有一个或多个线程构成，每个线程都代表一个代码的执行路径。
每个应用程序启动时候都是一个线程，它执行程序的 main 函数（主线程）。 应用程序可以生成额外的线程，其中每个线程执行一个特定功能的代码（子线程）。
* **每个线程都拥有它自己的执行堆栈**，由内核调度独立的运行时间片。
* 一个线程可以和其他线程或其他进程通信，执行 I/O 操作，执行任何你想要它完成的任务。
* 每个线程都需要**分配一定的内核内存和应用程序内存空间**的内存。

## ✅GCD

开发者只需要定义要执行的任务并追加到适当的`dispatch queue`队列中，GCD就能**生成必要的线程**执行任务，GCD会**自动管理线程的生命周期**(创建线程、调度任务、销毁线程等)，这样就比以前的线程更有效率。

### 同步/异步 和 串行/并发

**同步、异步**并不能决定任务是同时执行,还是一个一个执行, 它**只能决定任务是在当前线程执行, 还是子线程执行**.

**串行、并发**并不能决定能不能开线程, **只能决定任务是一个个执行, 还是同时执行**.

同步和异步的区别
* 同步: 只能在当前线程中执行任务，不具备开启新线程的功能
* 异步：可以在新的线程中执行任务，具备开启新线程的功能

**⚠️注意：** 
同步一定不会开启新线程吗？ 一定不会 但是会阻塞当前线程
异步一定会开启新线程吗 ？ 不一定  但是不会阻塞当前线程

### Dispatch Queue

#### 串行队列(Serial Dispatch Queue)

让任务一个接一个地按顺序执行，执行完一个，再执行下一个

#### 并发队列(Cocurrent Dispatch Queue)

可以让多个任务并发(同时)执行，GCD会帮我们自动开启多条线程执行任务。需要说明的是，**并发执行只有在异步函数(`dispatch_async`)下才有效**，因为如果是同步函数`dispatch_sync`的话，只是在当前一条线程中执行任务，就不涉及并发的问题了。因为并发是**让多个线程同时**执行各自的任务，同步的情况中就一条线程，谈不上并发。

比较这两种`Dispatch Queue`:

在`dispatch_async`中追加多个任务
```
    dispatch_async(queue, block1);
    dispatch_async(queue, block2);
    dispatch_async(queue, block3);
    dispatch_async(queue, block4);
    dispatch_async(queue, block5);
    dispatch_async(queue, block6);
```

如果queue队列是**串行队列**，因为要等待当前的任务执行结束，所以首先执行block1，block1执行结束，执行block2，然后block3...,同时执行的任务只有1个。

如果queue队列是**并发队列**，因为不需要等待当前任务执行结束，所以首先执行block1，不管block1是否执行完毕就开始执行block2，不管block2是否执行结束就执行block3. 如此执行下去。

虽然不用等待任务执行结束，就可以并发执行多个任务，但是并发执行任务的数量取决于当前系统的状态，比如CPU的核数以及CPU负荷等当前系统的状态来决定并发队列中并发执行的数量。

#### 关于队列Dispatch Queue的一些操作

##### 1、创建队列

```
//创建一个Serial Dispatch Queue
dispatch_queue_t myserialDispatchQueue =
    dispatch_queue_create("com.zj.gcd.MyserialDispatchQueue", NULL);

//创建一个Concurrent Dispatch Queue
dispatch_queue_t myConcurrentDispatchQueue =
    dispatch_queue_create("com.zj.gcd.MyConcurrentDispatchQueue", DISPATCH_QUEUE_CONCURRENT);
```
⭕️ 第一个参数指定`Dispatch Queue的名称`，该名称在`Xcode`和`Instruments`的调试器中作为`Dispatch Queue名称`表示，另外，该名称也出现在程序崩溃时所生成的`CrashLog`中。当然如果嫌命名麻烦可以将该参数设置为`NULL`，但是当我们要调试的时候那就要后悔了.

##### 2、队列的内存管理

**MRC：**
同OC利用引用计数的方式来进行内存管理一样，`Dispatch Queue`需要通过`dispatch_retain `和 `dispatch_release`函数的引用计数来管理内存

**ARC下不在需要我们手动管理Dispatch Queue的内存**

##### 3、Global Dispatch Queue的优先级

`Global Dispatch Queue` 有4个执行优先级:

* 默认优先级（Default Priority）
* 高优先级（High Priority）
* 低优先级（Low Priority）
* 后台优先级（Background Priority)

通过**XNU内核**管理用于`Global Dispatch Queue`的线程。将各自使用的优先级作为线程执行的优先级。在向`Global Dispatch Queue`中追加任务的时候，应选择与“任务执行优先级”对应的 `Global Dispatch Queue`优先级。

即高优先级的任务应该选择High Priority Queue，低优先级的任务选择Low Priority Queue。但是通过XNU内核用于Global Dispatch Queue的线程并不能保证实时性，**因此执行`优先级只是大致的判断`**。

##### 4、在任务queue中使用大量OC对象

每个`Dispatch Queue`都自动维护自己的`autorelease pool`确保释放`autorelease`对象，**但是`Dispatch Queue`不保证这些对象实际释放的时间**。
如果应用消耗大量内存，并创建大量`autorelease`对象，**你需要创建自己的`autorelease pool`**，用来及时地释放不在使用的对象。

### Dispatch Source

`Dispatch source`是基础数据类型，协调特定底层系统事件的处理。GCD支持以下 `dispatch source`：

* Timer dispatch source 定期产生通知
* Signal dispatch source UINX信号到达时产生通知
* Descriptor dispatch source 各种文件和socket操作的通知
		
			数据可读、可写； 文件在文件系统中被删除、移动、重命名；文件元数据信息改变
* Process dispatch source 进程相关的事件通知
 
			当进程退出时；当进程发起fork 或exec等调用；信号被递送到进程
* Mach port dispatch source：Mach相关事件的通知
* Custom dispatch source ：你自己定义并自己触发

`Dispatch source` 代替了异步回调函数，来处理系统相关的事件，当你配置一个`dispatch source`时，你指定要监测的事件、dispatch queue、以及处理事件的代码（block或者函数），当事件发生时，`dispatch source`会提交你的block或函数到指定的queue去执行。
			
#### 1、创建Dispatch Source

创建dispatch source 需要同时创建事件源和dispatch source 本身。
事件源是处理事件所需要的native数据结构，例如基于描述符的dispatch source，你需要打开描述符；
基于进程的事件，你需要获得目标程序的进程ID。

有了事件源之后就可以创建dispatch source

* 使用`dispatch_source_create`函数来创建dispatch source对象 
* 配置dispatch source对象
    * 为dispatch source设置一个事件处理器
    * 对于timer source类型的事件，使用`dispatch_source_set_timer`函数来设置timer信息
* 为dispatch source对象赋予一个取消处理器 （可选）
* 调用`dispatch_resume` 函数开始处理事件
由于dispatch source 必须进行额外的配置才能被使用，`dispatch_source_create`函数返回的dispatch source将处于挂起状态。**此时dispatch source会接收事件，但是不会进行处理**，这时候你可以安**装事件处理器**，并进行额外的配置才能处理事件。

### dispatch_once

该函数是保证在应用程序中只执行一个指定的处理。`dispatch_once`函数经常在生成单利对象时使用。并且`dispatch_once`是线程安全的。

[玩转dispatch_once](https://www.jianshu.com/p/b25535a7403e)


### GCD死锁

#### 1、同步串行死锁
![image](https://user-images.githubusercontent.com/9129983/195023661-b402060e-02c3-4d63-ba88-9a11a28b57d0.png)
**为什么会产生死锁?**
> 死锁是由队列引起的循环, 而并不是线程引起的.

#### 2、死锁的原因

![image](https://user-images.githubusercontent.com/9129983/195023936-5fc09b54-fb59-4c0c-8fce-0756ef468b2a.png)
我们在**主队列**中提交了一个`viewDidload任务`, 接着又在**主队列**中提交了一个`Block任务`, 这两个最终**都要分派的`主线程`上去执行**, 首先viewDidLoad任务在主线程开始执行,  这个任务内部要等到Block这个任务执行完毕, viewDidload任务才能继续向下走; 而`Block任务`又要等待主队列中上一个任务处理完成后(上一个任务就是`viewDidLoad任务`), Block任务才能被执行;  因此, Block要想执行,依赖于viewDidLoad任务的完成,而viewDidLoad任务又依赖于Block的完成,由此就产生了相互等待的情况,就导致了死锁,  这就是队列引起的循环等待,而造成的死锁. 

#### 3、同步串行非死锁
**举例**
![image](https://user-images.githubusercontent.com/9129983/195024192-20c3b0c2-6347-4669-b962-a29dd2d2bc60.png)
首先`viewDidLoad`任务是在`主队列`中,然后是在`主线程`中去执行, 当`viewDidLoad`任务执行的某一时刻时,需要同步提交一个doSomething的`Block任务`到自定义的串行队列中, 由于是同步提交,所以`Block任务`会在当前线程执行(即Block任务也会在主线程执行),  当`Block任务`在主线程执行完毕后,  再去执行主队列中`viewDidLoad`任务后续的一些代码逻辑。

可见,我们的任务是同步**分派到不同的串行队列**中, 所以不会造成`队列任务的循环等待`,就不会导致死锁。

#### 4、同步并发非死锁
**举例**
![image](https://user-images.githubusercontent.com/9129983/195024680-7ac8b4ec-f3a1-4c04-9f9e-750ee0f6bb01.png)

这道题, 正确答案是 1 2 3 4 5

首先打印1, 然后将`block1`任务添加到并发队列上, 由于`block1`是同步的,所以会阻塞线程, 进入`block1`之后打印2, 然后又讲`block2`任务添加到并发队列中, 由于`block2`也是同步的,所以会阻塞线程, 但是由于是并发队列, 所以`block2`任务不用等到`block1`任务结束, 所以进入`block2`,打印3, `block2`指向完,`block1`继续向下执行打印4, `block1`执行完, 继续向下执行打印5

如果, 把`global_queue`换成串行队列, 就会造成死锁, 死锁的原因和上面说的原因是一样的. 

**举例**
```objc
dispatch_queue_t serialQueue = dispatch_queue_create("test", DISPATCH_QUEUE_SERIAL);
    
NSLog(@"1");
    
dispatch_async(serialQueue, ^{
        
  NSLog(@"2");
});
    
 NSLog(@"3");
    
dispatch_sync(serialQueue, ^{
        
   NSLog(@"4");
});   
NSLog(@"5");

```

打印顺序是13245 原因是:

首先先打印1,接下来将任务2其添加至串行队列上，由于任务2是异步，不会阻塞线程，继续向下执行，打印3,然后是任务4,将任务4添加至串行队列上，因为任务4和任务2在同一串行队列，根据队列先进先出原则，任务4必须等任务2执行后才能执行，又因为任务4是同步任务，会阻塞线程，只有执行完任务4才能继续向下执行打印5, 所以最终顺序就是13245。
这里的任务4在主线程中执行，而任务2在子线程中执行。
如果任务4是添加到另一个串行队列或者并行队列，则任务2和任务4无序执行(可以添加多个任务看效果)

#### 5、异步串行的死锁问题

再看下面的例子，虽然dispatch_async开启了一条子线程，但是在子线程上block1任务和block2任务互相等待造成死锁问题

```
dispatch_queue_t queue = dispatch_queue_create(“gcd.name", DISPATCH_QUEUE_SERIAL);
dispatch_async(queue, ^{ // 任务1
  NSLog(@"begin");
   dispatch_sync(queue, ^{  // 任务2
      NSLog(@"死锁了");
    });
   NSLog(@"end");
});
```
外面的函数无论是同步还是异步都会造成死锁。
这是因为里面的任务和外面的任务都在同一个`serialQueue`队列内，又是同步，这就和上边主队列同步的例子一样造成了`死锁`
解决方法也和上边一样，将里面的同步改成异步`dispatch_async`,或者将`serialQueue`换成**其他串行**或**并行队列**，都可以解决


分析代码可知：任务1执行完之后,才能开始执行任务2, 但是又需要任务2执行完，任务1才能继续执行然后结束. (即 任务2等待任务1结束以便开始, 而任务1又等待任务2的结束以便结束),所以互相等待造成了死锁的问题.

⚠️ 提示: 在编程过程中，需要考虑好我们要达到什么目的之后，再决定是否使用dispatch_sync函数等同步执行的API，因为这中API稍有不慎就会导致死锁问题。

### 异步并发的一个问题

![image](https://user-images.githubusercontent.com/9129983/195025773-f779b6b3-03ef-44e0-9eb8-aee21f0acac7.png)

首先,我们看到它是通过异步的方式,分派任务到全局队列中的, 实际上这里是一个障眼法,  异步分配任务到全局队列之后, 这个block会在GCD底层维护的线程池中的某一个线程上面去执行任务, 而关于GCD底层所分派的这些线程,  **`默认情况下是没有开启对应的runloop`的.**

#### 1、PerformSelector 的实现原理？

当调用 `NSObject` 的 `performSelecter:afterDelay:` 后，实际上其内部会创建一个 `Timer` 并添加到当前线程的` RunLoop` 中。所以**如果当前线程没有 RunLoop，则这个方法会失效**。

当调用` performSelector:onThread:` 时，实际上其会创建一个` Timer 加到对应的线程`去，同样的，如果对应**线程没有 RunLoop 该方法也会失效**。

所以这个题的答案会打印 1 和 3, 而2不会打印

![image](https://user-images.githubusercontent.com/9129983/195026577-59b65714-deb8-4f30-ae9e-5f8ab5bc3b9c.png)

#### 2、RunLoop和线程的关系

* RunLoop 的作用就是来管理线程的，当线程的 RunLoop开启后，线程就会在执行完任务后，处于休眠状态，随时等待接受新的任务，而不是退出
* 只有主线程的RunLoop是默认开启的，所以程序在开启后，会一直运行，不会退出。其他线程的RunLoop如果需要开启，就手动开启

#### 3、RunLoop内部是如何实现的

* 有一个判断循环的条件，满足条件，就一直循环
* 线程得到唤醒事件被唤醒，事件处理完毕以后，回到睡眠状态，等待下次唤醒

### `dispatch_barrier_sync` 和 `dispatch_barrier_async`区别

> 需求:有6个任务{1,2,3,4,5,6},执行完前3个,再执行后3个

这里我们用到栅栏函数`dispatch_barrier_(a)sync`,(也可以用队列组),我们要注意的是不能使用全局并发队列(系统提供给我们的)否则会散失栅栏函数的意义

**dispatch_barrier_sync**: Submits a barrier block object for execution and waits until that block completes.(提交一个栅栏函数在同步执行中,它会等待栅栏函数执行完)

**dispatch_barrier_async**: Submits a barrier block for asynchronous execution and returns immediately.(提交一个栅栏函数在异步执行中,它会立马返回)
而dispatch_barrier_sync和dispatch_barrier_async的区别也就在于会不会阻塞当前线程

```objc
dispatch_queue_t concurrentQueue = dispatch_queue_create("test", DISPATCH_QUEUE_CONCURRENT);
    
    for (NSInteger i = 1; i < 4; i++) {
        dispatch_async(concurrentQueue, ^{
            sleep(1);
            NSLog(@"%zd",i);
        });
    }
    
//    dispatch_barrier_sync(concurrentQueue, ^{
    dispatch_barrier_async(concurrentQueue, ^{
        sleep(1);
        NSLog(@"barrier");
    });
    
    for (NSInteger i = 4; i < 7; i++) {
        dispatch_async(concurrentQueue, ^{
            sleep(1);
            NSLog(@"%zd",i);
        });
    }
```
打印结果:
![image](https://user-images.githubusercontent.com/9129983/195028289-87071e9c-b0fc-4d60-ba1a-29a5d56301d4.png)

我们发现,不论是用`dispatch_barrier_async` ,还是用`dispatch_barrier_sync` , 最终的执行结果都是先同时打印出前3个 ; 然后打印barrier , 之后同时打印出后3个; 既然`dispatch_barrier_(a)sync`效果一样,那苹果为什么会设计两个那 ??? 它们是有区别的

```objc
dispatch_queue_t concurrentQueue = dispatch_queue_create("test", DISPATCH_QUEUE_CONCURRENT);
    
    for (NSInteger i = 1; i < 4; i++) {
        dispatch_async(concurrentQueue, ^{
            sleep(1);
            NSLog(@"%zd",i);
        });
    }
    
//    dispatch_barrier_async(concurrentQueue, ^{
    dispatch_barrier_sync(concurrentQueue, ^{
        sleep(1);
        NSLog(@"barrier");
    });
    NSLog(@"-- start --");
    for (NSInteger i = 4; i < 7; i++) {
        dispatch_async(concurrentQueue, ^{
            sleep(1);
            NSLog(@"%zd",i);
        });
    }
    NSLog(@"-- end --");
```
我们修改下代码, 在barrier 函数后加两个start和end的打印:

`dispatch_barrier_sync` 的打印结果:

![image](https://user-images.githubusercontent.com/9129983/195028907-70514d46-4128-4e80-b402-f513bee27738.png)
![image](https://user-images.githubusercontent.com/9129983/195029031-5d8234fa-f16e-4665-b20c-f27a3bda1bbc.png)

可见运行多次, 始终都是先打印前3个任务, 在执行barrier, 之后 打印start、end, 最后打印后3个任务

`dispatch_barrier_async` 的打印结果:

![image](https://user-images.githubusercontent.com/9129983/195029327-97a7ffa5-fba0-4c62-9ee5-bfc814c6ff22.png)

可见运行多次, 始终都是先打印start、end, 然后打印前3个任务, 在执行barrier, 最后打印后3个任务

### dispatch_barrier_async 多读单写 

![image](https://user-images.githubusercontent.com/9129983/195030028-a8b84584-ca11-4fe9-a46e-7c9131f43f68.png)

多读单写实现方案 （dispatch_barrier_async 运用场景）

![image](https://user-images.githubusercontent.com/9129983/195030372-f9872cd5-5381-4832-9b98-8fddbe166f97.png)

```objc
/// 多读单写模型
@interface UserCenter : NSObject {
    // 定义一个并发队列
    dispatch_queue_t concurrent_queue;
    // 用户数据中心, 可以多个线程需要数据访问
    NSMutableDictionary *userCenterDict;
}

@implementation UserCenter
- (instancetype)init{
    self = [super init];
    if (self) {
        concurrent_queue = dispatch_queue_create("read.write.queue", DISPATCH_QUEUE_CONCURRENT);
        // 创建数据容器
        userCenterDict = [NSMutableDictionary dictionary];
    }
    return self;
}

// 多读
// 允许A线程和B线程同时来 并发读取同一个key时, 由于并发队列的性质, 不会进行等待, A、B线程会同时并发读取这个key所对应的值
- (id)objectFor:(NSString *)key {
    __block id obj;
    // 同步读取指定数据 , 如果使用dispatch_async,就会直接进行return obj, 此时obj仍为空, 所以必须用dispatch_sync
    dispatch_sync(concurrent_queue, ^{
        obj = [userCenterDict objectForKey:key];
    });
    return obj;
}

// 写
- (void)setObject:(id)obj forKey:(NSString *)key {
    // 异步栅栏调用 设置数据
    dispatch_barrier_async(concurrent_queue, ^{
        [userCenterDict setObject:obj forKey:key];
    });
}

@end

```


### displatch_group

group 提供了一个**非常有用的同步机制**，dispatch group用来阻塞一个线程，直到一个或多个任务完成执行。

**基本流程：**
* 设置一个group
* dispatch任务到queue，然后等待结果
* 需要使用`dispatch_group_async`函数关联任务到相关的组合queue
* 使用`dispatch_group_wait等待`一组任务完成

#### 1、displatch_group运用场景

场景：在n个耗时并发任务都完成后，再去执行接下来的任务。比如，在n个网络请求完成后去刷新UI页面。

```objc
dispatch_queue_t queue = dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0);
    dispatch_group_t group = dispatch_group_create();
   
    dispatch_group_async(group, queue, ^{ NSLog(@"任务1"); });
    dispatch_group_async(group, queue, ^{ NSLog(@"任务2"); });
    dispatch_group_async(group, queue, ^{ NSLog(@"任务3"); });
    dispatch_group_notify(group, dispatch_get_main_queue(), ^{
        NSLog(@"更新UI");
    });
```

因为向Global Dispatch Queue（全局并发队列）追加任务，多个线程并发执行，所以执行任务顺序不确定。
即 “任务1”、“任务2”、“任务3”的执行顺序不定，但是“更新UI”的一定是最后执行的。

无论是向串行队列、还是并发队列中追加任务，使用Dispatch Group都可以监视这些任务执行的结束。一旦检测到所有的任务执行结束，就可以将 “结束后要做的处理” 追加到指定的队列，放入同一个group中执行。

#### 2、dispatch_group_wait函数

在Dispatch Group中也可以使用dispatch_group_wait 函数仅“等待”全部任务执行结束。
这里的`“等待”`是什么意思那？是说**一旦调用dispatch_group_wait函数，在函数中指定的时间内，该函数就处于`调用状态而不`返回**。即执行dispatch_group_wait函数的`当前线程被阻塞`。

```objc
dispatch_queue_t queue = dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0);
    dispatch_group_t group = dispatch_group_create();
   
    dispatch_group_async(group, queue, ^{ NSLog(@"任务1"); });
    dispatch_group_async(group, queue, ^{ NSLog(@"任务2"); });
    dispatch_group_async(group, queue, ^{ NSLog(@"任务3"); });
    dispatch_group_wait(group, DISPATCH_TIME_FOREVER);
```

`dispatch_group_wait`第二个参数**指定等待的时间**，它属于dispatch_time_t 类型的值，上面代码使用的DISPATCH_TIME_FOREVER,`意味着永远等待`。**只要属于dispatch group的任务没有执行结束，就会一直等待，中途不能取消**。

#### 3、dispatch_group_enter 和 leave

美会app的实践**多图发布**

```objc
/// 点击发布
- (void)sendButtonClick {

    NSMutableArray *imagesURLArray = [NSMutableArray array];
    for (NSInteger i = 0; i < imageArray.count; i++) {
        __block UIImage *image = imageArray[i];
        // 任务放到group组, 并发执行多张图片的uplaod操作
        // 因为uplaod任务时异步的, dispatch_group_enter 和 leave的目的是保证多个异步任务执行完再执行后dispatch_group_notify
        dispatch_group_async(_group, dispatch_get_global_queue(0, 0), ^{
            
            [self uploadImage:image index:[NSString stringWithFormat:@"%@",@(i)] success:^(NSString *imageURL,NSString *index) {
                // 上传成功将图片的url,width等信息返回了
                [imagesURLArray addObject:@{@"src":[NSString stringWithFormat:@"%@",imageURL],@"width":[NSString stringWithFormat:@"%f",image.size.width],@"height":[NSString stringWithFormat:@"%f",image.size.height],@"index":index}];
                dispatch_group_leave(_group); //出组
            } failure:^(NSError *error) {
                dispatch_group_leave(_group); //出组
            }];
        });
    }
    
    // 当所有图片都上传成功 返回的图片信息与text文本一同发布
    dispatch_group_notify(_group, dispatch_get_global_queue(0, 0), ^{
        [[MHHTTPRequestHelper manager] POST:@"URL" parameters:postDict success:^(NSDictionary *responseDic) {
            [hud hideAnimated:YES];
            if ([responseDic[@"result"] integerValue] == 1) {
                // ....
                // 发布成功
            } else {
               // 发布失败
            }
        } failure:^(NSError *error) {
            // 发布失败
        }];
    });
    
}
- (void)uploadImage:(UIImage *)image index:(NSString *)index success:(void(^)(NSString *imageURL,NSString *index))success {
    
    NSDictionary *userDict = [[NSUserDefaults standardUserDefaults]objectForKey:@"userInfo"];
    NSData *jpgData = UIImageJPEGRepresentation(image, 0.1);
    NSData *pressedData = jpgData;
    NSDateFormatter *formatter = [[NSDateFormatter alloc]init];
    formatter.dateFormat = @"YYYYMMddHHmmss";
    
    NSString *imageName = [formatter stringFromDate:[NSDate date]];
    NSString *imgName = [userDict[@"mid"] stringByAppendingString:[NSString stringWithFormat:@"%@.jpg",imageName]]; // 上传头像到服务器,使用AFN
    NSDictionary *dic = @{@"mid":userDict[@"mid"],@"index":index};
    NSString *jsonStr = [dic JSONRepresentation]; // 字典转json
    
    NSDictionary *userDic = [[NSUserDefaults standardUserDefaults] objectForKey:@"userInfo"];
    NSDictionary *sendDic = @{@"s":userDic[@"session_id"],
                              @"p":jsonStr};
    
    AFHTTPSessionManager *manager = [AFHTTPSessionManager manager];
    manager.responseSerializer = [AFHTTPResponseSerializer serializer];
    manager.requestSerializer = [AFHTTPRequestSerializer serializer];

    dispatch_group_enter(_group); //入组
    [manager POST:@"url" parameters:sendDic constructingBodyWithBlock:^(id<AFMultipartFormData>  _Nonnull formData) {
        
        [formData appendPartWithFileData:pressedData name:@"filedata" fileName:imgName mimeType:@"image/jpg"];
        
    } progress:nil success:^(NSURLSessionDataTask * _Nonnull task, id  _Nullable responseObject) {
        
        SBJsonParser *parser = [SBJsonParser new];
        NSDictionary *dic = [parser objectWithData:responseObject];
        NSString *photoURL = dic[@"data"][@"img"];
        success(photoURL,dic[@"data"][@"index"]);
        NSLog(@"上传成功,返回图片的http的url %@", dic);
        
    } failure:^(NSURLSessionDataTask * _Nullable task, NSError * _Nonnull error) {
        NSLog(@"上传失败 error:%@", error);
    }];
}

```


### 延时函数(dispatch_after)

`dispatch_after`能让我们添加进队列的任务延时执行，该函数并不是在指定时间后执行处理，而**只是在指定时间追加处理到`dispatch_queue`**

```objc
//第一个参数是time，第二个参数是dispatch_queue，第三个参数是要执行的block
    dispatch_after(dispatch_time(DISPATCH_TIME_NOW, (int64_t)(2 * NSEC_PER_SEC)), dispatch_get_main_queue(), ^{
        
        NSLog(@"dispatch_after");
    });
```

由于其内部使用的是`dispatch_time_t管理时间`，而不是NSTimer。
所以如果在子线程中调用，相比performSelector:afterDelay,`不用关心runloop`是否开启

```objc
dispatch_queue_t queue = dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0);
    dispatch_group_t group = dispatch_group_create();
   
    dispatch_group_async(group, queue, ^{ NSLog(@"任务1"); });
    dispatch_group_async(group, queue, ^{ NSLog(@"任务2"); });
    dispatch_group_async(group, queue, ^{ NSLog(@"任务3"); });
   
// 指定等待间隔为1秒
    dispatch_time_t time = dispatch_time(DISPATCH_TIME_NOW, 1ull * NSEC_PER_SEC);
    long result = dispatch_group_wait(group, time);
   
    if (result == 0) {
        // group 的全部任务执行结束
    }else{
        // group 的某一个处理还在执行中
    }

```

如果`dispatch_group_wait函数`的返回值不为0，就意味着虽然经过了指定的时间(这里是1秒)，但是属于group的某一个任务还在执行中，即，任务1，2，3有的任务还没有执行结束。

如果`返回0`，则说明属于`group`的任务**全部执行结束**。当指定等待时间为`DISPATCH_TIME_FOREVER`，由`dispatch_group_wait`函数返回时，由于属于group的任务必定全部执行结束，因此返回值永远为0

## ✅ NSOperation

https://github.com/kepuna/Study/wiki/NSOperation%E5%92%8CNSOperationQueue

## ✅ NSThread

![image](https://user-images.githubusercontent.com/9129983/195035646-d2fd4ecc-b8da-486c-917b-78826d364f6c.png)

### NSThread整体启动流程

* 首先,当我们创建一个`NSThread`之后, 会调用它的`start方法`启动线程
* start方法内部会创建一个`pthread线程`, 然后指定ptreaad线程的`启动函数` , 在启动函数内部会**调用NSThread的main函数**
* 然后在main函数当中会通过`target performSelector`的形式去调用, 我们在创建NSThread时指定的`@selector`方法, 之后会调用`pthread线程的exit()` 函数来结束线程

### NSThread线程的start方法内部实现原理
基于 [gnustep-base-1.24.9 源码分析] start方法内部实现:

```c
- (void) start
{
  pthread_attr_t    attr;

  if (_active == YES){
     // 异常处理
    }
  if (_cancelled == YES){
        // 异常处理
    }
  if (_finished == YES) {
        // 异常处理
    }

  /* Make sure the notification is posted BEFORE the new thread starts.
   */
  gnustep_base_thread_callback();

  /* The thread must persist until it finishes executing.
   */
  RETAIN(self);

  /* Mark the thread as active while it's running.
   */
  _active = YES;

  errno = 0;
  pthread_attr_init(&attr);
  /* Create this thread detached, because we never use the return state from
   * threads.
   */
  pthread_attr_setdetachstate(&attr, PTHREAD_CREATE_DETACHED);
  /* Set the stack size when the thread is created.  Unlike the old setrlimit
   * code, this actually works.
   */
  if (_stackSize > 0)
    {
      pthread_attr_setstacksize(&attr, _stackSize);
    }
  if (pthread_create(&pthreadID, &attr, nsthreadLauncher, self))
    {
      DESTROY(self);
       // 异常处理
    }
}

```

从上面代码可以看出，前面也是一些异常判断，然后紧接着会通过pthread_create`创建一个pthread`，同时会设置一个启动函数`nsthreadLauncher`, 接着分析这个启动函数

```c
static void *
nsthreadLauncher(void *thread)
{
  NSThread *t = (NSThread*)thread;

  setThreadForCurrentThread(t);

  /*
   * Let observers know a new thread is starting.
   */
  if (nc == nil)
    {
      nc = RETAIN([NSNotificationCenter defaultCenter]);
    }
  [nc postNotificationName: NSThreadDidStartNotification
            object: t
          userInfo: nil];

  [t _setName: [t name]];

  [t main];

  [NSThread exit];
  // Not reached
  return NULL;
}
```

首先会获取到启动线程t, 然后发送一个通知, 通知观察者当前线程已经启动了, 然后设置线程的名称, 调用线程的main函数, 最后调用线程exit函数来关闭线程.

我们看一下`main函数`的系统实现:

```c
- (void) main
{
  if (_active == NO)
    {
      [NSException raise: NSInternalInconsistencyException
                  format: @"[%@-%@] called on inactive thread",
        NSStringFromClass([self class]),
        NSStringFromSelector(_cmd)];
    }

  [_target performSelector: _selector withObject: _arg];
}
```
`main函数`的处理很简单,显示做一写异常判断,然后会通过 target去调用我们在创建`NSThread`时指定的`@selecter`方法。

可见,如果我们再`main函数`中什么都不做的话, 我们的线程在`start`启动之后,执行完`@selecter`方法逻辑之后,就`exit`退出结束了 。

所以我们要想实现常驻线程的效果, 就需要在main函数中去执行一些操作, 做一个runloop的循环, 保证不让线程去执行`exit`退出。

所以如果我们想实现常驻线程,就可以在`@selecter`方法中去维护一个runloop的循环就可以实现了, 瞬间豁然开朗？

### NSThread + runloop实现常驻线程

NSThread在实际开发中比较常用到的场景就是去**实现常驻线程**

* 由于**每次开辟子线程都会消耗cpu**，在需要频繁使用子线程的情况下，**频繁开辟子线程**会消耗大量的cpu，而且创建线程都是任务执行完成之后也就释放了，**不能再次利用**;
 
**那么如何创建一个线程可以让它可以再次工作呢？**

答: 那也就是创建一个常驻线程。

可以用GCD实现一个单例来保存NSThread

```objc
+ (NSThread *)shareThread {
    
    static NSThread *shareThread = nil;
    
    static dispatch_once_t oncePredicate;
    
    dispatch_once(&oncePredicate, ^{
        
        shareThread = [[NSThread alloc] initWithTarget:self selector:@selector(threadTest) object:nil];

        [shareThread setName:@"threadTest"];
        
        [shareThread start];
    });
    
    return shareThread;
}

```
这样创建的thread就不会销毁了吗？

```objc
[self performSelector:@selector(test) onThread:[ViewController shareThread] withObject:nil waitUntilDone:NO];

- (void)test
{
    NSLog(@"test:%@", [NSThread currentThread]);
}
```
并没有打印，说明test方法没有被调用。那么可以用runloop来让线程常驻。

## ✅ 多线程和锁

**自旋锁：**

是一种用于保护多线程共享资源的锁，与一般互斥锁（mutex）不同之处在于当自旋锁尝试获取锁时以忙等待（busy waiting）的形式不断地循环检查锁是否可用。当上一个线程的任务没有执行完毕的时候（被锁住），那么下一个线程会一直等待（不会睡眠），当上一个线程的任务执行完毕，下一个线程会立即执行。
在多CPU的环境中，对持有锁较短的程序来说，使用自旋锁代替一般的互斥锁往往能够提高程序的性能。

**互斥锁：**

当上一个线程的任务没有执行完毕的时候（被锁住），那么下一个线程会进入睡眠状态等待任务执行完毕，当上一个线程的任务执行完毕，下一个线程会自动唤醒然后执行任务。

总结：

自旋锁会忙等: 所谓忙等，即在访问被锁资源时，调用者线程不会休眠，而是不停循环在那里，直到被锁资源释放锁。
　　互斥锁会休眠: 所谓休眠，即在访问被锁资源时，调用者线程会休眠，此时cpu可以调度其他线程工作。直到被锁资源释放锁。此时会唤醒休眠线程。

优缺点：
自旋锁的优点在于，因为自旋锁不会引起调用者睡眠，所以不会进行线程调度，CPU时间片轮转等耗时操作。所有如果能在很短的时间内获得锁，自旋锁的效率远高于互斥锁。

缺点在于，自旋锁一直占用CPU，他在未获得锁的情况下，一直运行－－自旋，所以占用着CPU，如果不能在很短的时 间内获得锁，这无疑会使CPU效率降低。自旋锁不能实现递归调用。

## ✅ 总结

![image](https://user-images.githubusercontent.com/9129983/195037300-7291ddd7-5b6b-4800-80b5-e1345b2d49c2.png)
