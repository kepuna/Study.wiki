Runloop常见问题

* 什么是runloop?
* runloop的数据结构?
* runloop的内部实现 (runloop事件循环机制的实现 ?) runloop是怎么响应用户操作的, 具体流程是怎么样的 ?
* runloop和线程的关系 ?
* runloop和`NSTimer`的关系 ?
* 程序中添加没3秒响应一次的`NSTimer`, 当拖动`tableView`时timer可能无法响应怎么解决?
* 说说runloop的几种状态
* runloop的`mode`的作用是什么?

## ✅ Runloop的基本作用
* 保持程序的持续运行
* 处理App的各种事件(比如触摸事件、定时器事件等)
* 节省CPU资源、提高程序性能: 该做事时做事,该休息时休息
* Runloop不提供创建的方法,只能获取
    * Foundation
        * [NSRunloop currentRunloop];
        * [NSRunloop mainRunloop];
    * Core Foundation
        * CFRunLoopGetCurrent();
        * CFRunLoopGetMain();
[CFRunloop源码](https://opensource.apple.com/tarballs/CF/)


## ✅ 什么是runloop?

Runloop是通过内部维护的**事件循环**来对**事件/消息进行管理**的一个对象。
* 没有消息需要处理时，休眠以避免资源占用
* 有消息处理时，立即被唤醒
* 以上两点都是通过事件循环实现的

当没有消息处理时**线程进入休眠状态**避免资源占用，而进入休眠状态的过度, 相当于**把当前线程的控制权由用户态转移给了内核态**。
<img width="773" alt="image" src="https://user-images.githubusercontent.com/9129983/199670013-109dfdde-6760-447b-8aff-968dd9286798.png">

**有消息时要处理时立刻被唤醒**，实际上就是线程完成由内核态到用户态的一个切换。
<img width="1053" alt="image" src="https://user-images.githubusercontent.com/9129983/199670208-c2039560-3534-419b-b314-bb8570ec1c0f.png">

我们**编写的绝大部分App程序使用的API都是用户层面的**，都发生在用户态。 当我们调用操作系统底层内核相关的一些API时，有些API就会发生状态空间的切换，会从用户态切换到内核态。

**发生状态的切换**是回答什么是Runloop的关键点。
<img width="854" alt="BADC9E90-2B9E-4BCD-8388-E74A196B466B" src="https://user-images.githubusercontent.com/9129983/199677225-8e2a21fa-8bb2-43b3-976f-6f13b27aacca.png">


## ✅ main函数为什么能保持不退出？

因为`main`函数内部会调用一个`UIApplicationMain`这样一个函数,这个函数会启动一个`runloop` , 这个`runloop` 可以不断去接受一些消息 。比如点击
屏幕触发的事件消息、滑动触发的事件消息、处理网络返回的消息等, runloop处理完相应的消息之后,会进入休眠状态,继续等待下一个消息的到来。

## ✅ 数据结构

runloop 它又是怎么维护这样一套事件循环机制的那 ? 要想搞清楚runloop的事件循环机制, 首先必须要清楚**runloop的基本数据结构**。

** 在 CoreFoundation 里面和RunLoop有关的有5个类**
* CFRunLoopRef
* CFRunLoopModeRef
* CFRunLoopSourceRef
* CFRunLoopTimerRef
* CFRunLoopObserverRef

下面看看各个数据结构，它们又是怎样结合起来构成我们的runloop的 ?

### 1、CFRunLoopRef

`CFRunLoop`是[开源](https://github.com/opensource-apple/CF/blob/master/CFRunLoop.c)的，`NSRunLoop`就是对CFRunLoop的封装，提供了面向对象的API。`CFRunLoopRef`类型就是`__CFRunLoop` 结构体

```c++
struct __CFRunLoop {
    // ....
    pthread_mutex_t _lock;			/* locked for accessing mode list */
    pthread_t _pthread;  // pthread线程 和 RunLoop一一对应
    uint32_t _winthread;
    CFMutableSetRef _commonModes; // 类似NSMutableSet<NSString*>
    CFMutableSetRef _commonModeItems; // 该集合又放着各种Observers、Timers、Sources集合对象，类似NSMutableSet<NSMutableSet*>
    CFRunLoopModeRef _currentMode;
    CFMutableSetRef _modes; // 类似NSMutableSet<CFRunLoopMode*>
    // ....
    CFAbsoluteTime _runTime;
    CFAbsoluteTime _sleepTime;
    CFTypeRef _counterpart;
};
```
* `modes`代表的是当前runloop的多个模式
* `_commonModeItems`这个集合里放的是各种`Observers`、`Timers`、`Sources`集合对象。
    * Observers这个集合里放的就是`CFRunloopObserverRef`这种类型的对象
    * Timers这个集合里放的就是CFRunloopTimerRef这种类型的对象
<img width="933" alt="87DDA8A0-2E48-4AA8-9DB6-3294D76FF1DE" src="https://user-images.githubusercontent.com/9129983/199683144-9554aa09-4116-4972-97a0-3610a5c6cb97.png">

### 2、CFRunloopModeRef

```c++
typedef struct __CFRunLoopMode *CFRunLoopModeRef;

struct __CFRunLoopMode {
    // ...
    pthread_mutex_t _lock;	/* must have the run loop locked before locking this */
    CFStringRef _name;
    //...
    CFMutableSetRef _sources0; // source0需要手动唤醒线程
    CFMutableSetRef _sources1; // source1具备唤醒线程的能力
    CFMutableArrayRef _observers;
    CFMutableArrayRef _timers;
    //...
};
```
* CFRunLoopModeRef代表Runloop的模式
* 一个Runloop包含若干个Mode, 每个Mode又包含若干个Source0/Source1/Timer/Observer
    * source0包括：触摸事件的处理、performSelector:onThread
    * source1包括：基于Port的线程间通信、系统事件捕捉
    * timers包括：NSTimer、performSelector:withObject:afterDelay:
    * observers 包括：用于监听Runloop的状态、UI刷新、Autorelease pool;
* Runloop启动时只能选择其中一个Mode, 作为currentMode
    * 如果需要切换Mode, 只能退出当前Loop,在重新选择一个Mode进入
    * 目的是把不同组的`Source0/Source1/Timer /Observer`分隔开,互不影响
* 如果Mode里没有任何`Source0/Source1/Timer /Observer`, Runloop会立马退出

当我们添加一个`source0`到对应的runloop当中时，它并不会主动唤醒当前线程。 我们需要手动去唤醒当前线程，把当前线程从内核态切换到用户态，**这也是source0 和 source1 的本质区别**（即：source0需要手动唤醒线程，source1具备唤醒线程的能力）。 

### 3、CFRunloopSourceRef
```c++
struct __CFRunLoopSource {
    CFRuntimeBase _base;
    uint32_t _bits;
    pthread_mutex_t _lock;
    CFIndex _order;			/* immutable */
    CFMutableBagRef _runLoops;
    union {
	CFRunLoopSourceContext version0;	/* immutable, except invalidation */
        CFRunLoopSourceContext1 version1;	/* immutable, except invalidation */
    } _context;
};
```
### 4、CFRunloopTimer

基于事件的定时器，CFRunloopTimer和日常使用的NSTimer是可以免费桥接转换的。

```c++
struct __CFRunLoopTimer {
    CFRuntimeBase _base;
    uint16_t _bits;
    pthread_mutex_t _lock;
    CFRunLoopRef _runLoop;
    CFMutableSetRef _rlModes;
    CFAbsoluteTime _nextFireDate;
    CFTimeInterval _interval;		/* immutable */
    CFTimeInterval _tolerance;          /* mutable */
    uint64_t _fireTSR;			/* TSR units */
    CFIndex _order;			/* immutable */
    CFRunLoopTimerCallBack _callout;	/* immutable */
    CFRunLoopTimerContext _context;	/* immutable, except invalidation */
};
```

### 5、CFRunloopObserver

我们可以通过注册一些Observer, 来完成对runloop一些**相关时间点的监测**,  那runloop都有哪些时间点可以监测？ 一共有6个时间点可以监测：
```objc
kCFRunLoopEntry  // 即将进入loop
kCFRunLoopBeforeTimers  // 即将处理timer
kCFRunLoopBeforeSources  // 即将处理Source
kCFRunLoopBeforeWaiting  // 即将进入休眠
kCFRunLoopAfterWaiting  // 刚从休眠中唤醒 (内核态-》用户态)
kCFRunLoopExit  // 即将退出loop
```

在runloop即将进入休眠时会发送`kCFRunLoopBeforWaiting`这个通知, 当runloop发送这个通知的时候,即将要发生用户态到内核态的切换 

### 6、各数据结构间的关系
<img width="877" alt="9892E040-7F8F-41C0-AE45-9361E205A9ED" src="https://user-images.githubusercontent.com/9129983/199693631-624ae375-296f-4afa-b2d0-7613da7d1325.png">

## ✅ Runloop的Mode

系统默认注册了5个Mode, 你可以在[这里](http://iphonedevwiki.net/index.php/CFRunLoop)看到更多的苹果内部的 Mode，但那些 Mode 在开发中就很难遇到了:
* `kCFRunloopDefaultMode` : App的默认mode, 通常主线程是在这个Mode下运行的
* `UITrackingRunloopMode` : 界面跟踪的Mode, 用ScrollView追踪触摸滑动, 保证界面滑动时不受其他Mode影响
* `UIInitializationRunloopMode` : 在刚启动App时进入的第一个mode, 启动完成后就不在使用.
* `GSEventReceiveRunloopMode`: 接收系统事件的内部Mode, 通常用不到
* `kCFRunloopCommonModes` : 不是实际存在的一种Mode，只是同步`Source/Observer/Timer`到多个Mode中的一种技术方案

苹果公开提供的Mode有两个：`kCFRunLoopDefaultMode` (NSDefaultRunLoopMode) 和` UITrackingRunLoopMode`，你可以用这两个 modeName 来操作其对应的Mode。

**kCFRunloopCommonModes的特殊性**

这个`kCFRunloopCommonModes`的概念 。一个mode可以将自己标记为 “common”属性(通过将其modeName添加到`CFRunLoop`的`_commonModes`中) ,每当Runloop的内容发生变化时, Runloop都会自动将`_commonModeItems`里的`Source/Observer/Timer` 同步到具有“common” 标记的所有mode里。
`kCFRunloopCommonModes`不是实际存在的一种Mode，只是同步`Source/Observer/Timer`到多个Mode中的一种技术方案。

<img width="1027" alt="image" src="https://user-images.githubusercontent.com/9129983/199695438-3baf940c-95ef-4cc5-8237-877d50c63cb7.png">

当我们的runloop允许在某个mode上时, 比如说允许在`mode1`上时, 这个时候`mode2`上的某个source事件或者timter事件、observer事件回调了, 这个时候是没办法接收到`mode2`中所回调的事件的, 这也是runloop之所以有多个`mode`的原因,其实就是起了一个屏蔽的效果。 当我们运行到`mode1`上时就只能处理`mode1`上的sources、timers、obeservers事件, 而此时`mode2`、`mode3`回调回来的事件是接受不到，不能处理的。

## ✅ Runloop对Timer事件的处理
**NSTimer事件**

<img width="983" alt="image" src="https://user-images.githubusercontent.com/9129983/199697787-5539b01f-7693-444c-8c31-5edc898b1eb6.png">

## ✅ Runloop事件循环机制
```c++
void CFRunLoopRun() // 内部实现事件循环机制
```
**程序从点击App图标, 到程序启动, 到最终程序被杀死,  整个过程当中系统是怎么实现的 ?**

<img width="811" alt="D225E0A1-2B59-41FF-8B1C-B6A2A30C4BAE" src="https://user-images.githubusercontent.com/9129983/199699181-8bbbc535-7257-410d-8aed-1178db0b0669.png">

当点击App图标启动程序，最终会走到main函数然后调用`UIApplicationMain` 创建主线程，启动主线程的Runloop:

* 1 当Runloop启动后,会发送一个`kCFRunloopEntry`的通知, 告知当前Observer观察者即将进入Runloop,
* 2、3 之后,又会发送`kCFRunLoopBeforeTimers`、` kCFRunLoopBeforeSources` 通知观察者即将处理Timers/Source0 事件
* 4然后就会进入Source0事件的正式处理
* 5 此时,如果有Source1需要处理, 会通过goto语句跳转过去, 处理唤醒时收到的消息。如果没有Source1 要处理, 处理完Source0后, 当前线程的Runloop将要进行休眠状态,。此时会发送一个`kCFRunLoopBeforeWaiting`的通知, 告知观察者, 然后当前线程会发生由用户态到内核态的切换，正式进入休眠等待唤醒， 唤醒当前线程Runloop大致有3种方法: 
    * 通过Source1 唤醒
    * Timer事件回调时间到了会唤醒
    * 外部手动唤醒
* 8 当前线程Runloop被唤醒后, 发送`kCFRunloopAfterWaiting` 通知告诉观察者
* 9  然后发送内核态到用户态的切换, 然后处理唤醒时收到的消息, 消息处理完之后,又会回到将要处理Timer/Source0事件的逻辑, 然后通知Observer, 又继续向下循环执行….
* 10 之后,当我们`kill`掉App时, 会发送`kCFRunLoopExit`的通知告诉观察者Runloop将要退出, 然后Runloop退出, 线程接着也会销毁

## ✅ Runloop的核心
<img width="1017" alt="image" src="https://user-images.githubusercontent.com/9129983/199701056-6dd668f6-eed8-494a-9158-a8c3eba232ab.png">

main函数经过一系列处理后, 内部最终会调用一个系统函数 `mach_msg`, 这个系统调用会触发内核态切换。内核态的 `mach_msg ` 函数完成实际的工作, 当基于 `Port `的 `Source1 ` 有消息时就会触发回调, 发送内核态到用户态的切换, 而Source0 要手动标记为待处理, 和手动唤醒Runloop。

## ✅ RunLoop与多线程

* 线程和RunLoop一一对应
* 自己创建的线程默认是没有RunLoop的

## ✅ 怎样实现一个常驻线程

* 为当前线程开启一个RunLoop
* 向该RunLoop中添加一个Port/Source等维持RunLoop的事件循环。因为runloop对应的线程如果没有source等事件源需要处理时是无法维持一个事件循环的，所以这里需要添加一个Port来维持RunLoop的事件循环
* 启动该RunLoop

<img width="953" alt="53F833AA-61A8-427A-8202-0F99566055CB" src="https://user-images.githubusercontent.com/9129983/199719708-af75acc4-1c7d-4046-83f1-bdc4b1d5c15f.png">

当调用`start`方法启动线程, 就会调用到`runRequest`方法：
<img width="601" alt="B3E04443-000E-4BCA-AA88-75000B7F2C65" src="https://user-images.githubusercontent.com/9129983/199719800-c61851e7-cd05-4d9c-a3e9-73c9b2e47924.png">
<img width="611" alt="8D0D795C-81FC-4CBE-B312-12CF1218718B" src="https://user-images.githubusercontent.com/9129983/199719844-75792ea0-f6b1-4cd2-8c04-3a287e3c02b6.png">

`CFRunloopAddSource` 这个函数有两个含义: 第一就是创建当前线程的runloop, 第二就向当前runloop的defaultMode下添加一个Source

当调用`CGRunLoopGetCurrent()`时, 如果是在主线程中调用的,那就会返回当前的主线程的runloop , 如果是在自定义线程中,系统就会为当前自定义线程创建一个runloop

## ✅ RunLoop的原理去监控卡顿
[ios 利用RunLoop的原理去监控卡顿](https://www.cnblogs.com/qiyiyifan/p/11089735.html)
