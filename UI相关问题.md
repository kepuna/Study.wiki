* UIView和CALayer
* 图像显示原理
* UI卡顿、掉帧
* UI绘制原理 / 异步绘制
* 离屏渲染

## ✅ UIView 和CALayer

UIView和CALayer是一个**平行的层级关系**，每一个UIView都有一个CALayer实例的图层属性，也就是所谓的backing layer，视图的职责就是创建并管理这个图层，Layer图层才是真正用来在屏幕上显示和做动画。

* CALayer是UIView的一个属性,CALayer主要负责显示内容contents
* UIView为CALayer提供内容, 并负责处理触摸等事件,参与响应链
* CALayer ==> NSObject
* UIView==>UIResponder==>NSObject

![image](https://user-images.githubusercontent.com/9129983/170966928-131f1add-67a9-41e5-bead-d844f7d6e56b.png)
* UIView显示在屏幕上归功于`CALayer`，通过调用`drawRect方法`来渲染自身的内容，调节CALayer属性可以调整UIView的外观
* 访问UIView的绘图和坐标有关的属性，如frame，bounds等，实际上内部都是访问它所在CALayer的相关属性。`CABasicAnimation，CAAnimation，CAKeyframeAnimation`等动画类都要加到CALayer上

**苹果为什么这么设计那？？**
* 单一职责设计思想
* Core Animation是iOS和Mac公用的，Mac和iOS设备用户交互的方式不一样，要怎么做到兼容那？ 这也是分开设计的一个原因

### CALayer你可能不知道的事情

CALayer维护着三个`layer tree` 分别是：

* `PresentLayer Tree` : 呈现出来的layer，也就是我们做动画时你看到的那个layer，可以通过layer.presentationLayer获得
* `ModeLayer Tree`: 也就是我们通常所说的UIView的layer
* `Render Tree`: 私有，无法访问。主要是对Presentation Tree数据进行渲染，并且不会阻塞线程

在**做动画的时**，修改动画的属性，其实是修改**presentLayer**的属性值,但最终**展示在界面上**的其实是`modelLayer`

### 什么时候会发生「隐式动画」？

当改变CALayer的一个可做动画的属性，它并不能立刻在屏幕上体现出来.相反，它是从先前的值平滑过渡到新的值。这一切都是默认的行为，你不需要做额外的操作,这就是隐式动画。所以,当改变CALayer的可做动画的属性时,就会发生**隐式动画**。

## ✅ 图像显示原理

理解图像显示原理是为了`理解UI卡顿、掉帧`原因的必要知识

![image](https://user-images.githubusercontent.com/9129983/170968319-6ec69381-7092-43df-a8bf-9fea97835b62.png)

**图像显示原理:**

关于`CPU和GPU`都是通过总线链接起来的, **CPU输出的是一个位图**, 由总线在**合适的时机**将位图**交给GPU**。
GPU拿到这个**位图**之后,会做位图的渲染以及纹理的合成等处理, 然后**将处理结果放到帧缓冲区中**,  由视频控制器根据VSync信号, 在指定时间之前, 提取帧缓冲区中对应的屏幕显示内容,  然后最终将内容显示到手机屏幕上。

### CPU 和GPU都做了哪些事
在这个整体的过程中,我们看下CPU 和GPU都做了哪些事?

![image](https://user-images.githubusercontent.com/9129983/170971204-366abc06-bfd5-44ba-b985-947cac0aa421.png)

首先,当我们创建了一个UI控件之后.

* 它的显示部分是由CALayer的负责的, CAlayer中的一个contents属性其实就是我们最终要绘制到屏幕上的一个位图
比如,创建了一个UILabel,它的text是“Hello world”,  那么contents中最终放置的就是一个关于 “Hello world” 的一个文字位图

* 接着,系统会在合适的时间回调给我们一个drawRect:方法, 然后我们可以在此基础之上, 绘制一些自己想要自定义绘制的内容; 绘制好的内容最终会交由Core Animation这个框架提交给OpenGL ES 渲染管线, 完成位图的渲染以及纹理的合成,然后显示到屏幕上

* 这就是一个UI视图怎样显示到屏幕上的一个大概的流程

### CPU做的工作

可以看出OpenGL左边的流程都是发生在CPU中的, CPU和GPU在整个图像显示过程中都具体做了哪些工作那?
![image](https://user-images.githubusercontent.com/9129983/170971683-6bc384a6-fead-4e61-bfd9-05e18e046127.png)
CPU大概会做下面几个工作:
1. 完成UI的布局 (其实就是设置控件的frame、size等计算)
2. 完成UI的绘制(比如调用:drawRect方法)
3. 做一些准备工作(比如: UIImage图片的解码工作)
4. 将位图提交到总线 交给GPU(比如由 Core Animation框架完成提交) 

### GPU做的工作

![image](https://user-images.githubusercontent.com/9129983/170971916-4defd94a-ee03-4745-8bdc-6407248bff54.png)

**GPU渲染管线**其实就是OpenGL 管线的操作

我们常说的`FPS=60` ,就是每秒钟会有60帧的画面更新,  相当于每隔60分之1 秒,也就是`16.7ms毫秒`就要产生一帧画面, 这16.7毫秒内就要由**CPU和GPU协同合作来完成最终的一帧画面**,  CPU花一定的时间做`UI的布局,文本的绘制、图片的解码,位图的提交`等工作, GPU花时间做`位图的渲染,纹理的处理`等工作。

## ✅ UI掉帧、卡顿原因

![image](https://user-images.githubusercontent.com/9129983/195061821-46edc4cc-0c2f-4bbb-995b-8dd320313ccc.png)
假如,`CPU`完成工作的时间比较长, 然后留给GPU的时间就比较少了, `GPU`要完成最终的一帧画面时,就超过了`16.7`毫秒, 这样的话在下一帧`VSync信号`到来的时候, 我们没有准备好当下这一帧要显示的画面,  由此发生了掉帧,我们在屏幕上看到的效果就是卡顿, 这就是UI卡顿掉帧的原因。

知道了UI掉帧、卡顿的原因, 那么我们就可以基于此,来提出一些`UITableView、UIScrollVIew`的一些滑动优化方案了。

## ✅ 滑动优化方案
### 基于CPU: 节省CPU工作的时间的优化方案
* 对象创建、调整对象创建时间，销毁时间
* 预排版（布局计算，文本计算）
* 预渲染（文本异步绘制，图片编解码等）
### 基于GPU优化
* 减少离屏渲染（设置layer圆角，设置alpha等都会触发离屏渲染）
* 通过CPU的异步渲染异步绘制来减轻GPU的工作

## ✅ UIView 的绘制原理

当我们调用了`UIView`的`setNeedsDisplay`方法之后,实际上并没有立即发生当前视图的绘制工作, 而是在之后的**某一时机才开始视图的真正绘制工作** .

**究竟在哪个时机开始真正绘制工作的那** ?? 看下面这幅图: 

![image](https://user-images.githubusercontent.com/9129983/195063810-d89883f0-135c-4b80-8756-135798ee469d.png)
* 调用UIView的`setNeedsDisplay`方法以后, 它会调用
`view.layer`的同名方法`setNeedsDisplay`, 相当于是在当前layer上面**打上了一个脏标记**;

* 然后在**当前runloop将要结束的时候**, 才会调用`CAlayer`的`display方法`,进行**真正的视图绘制工作**. 

* `CAlayer`的`display`方法, 内部实现上,首先会判断 `layer`的`delegate`是否响应 `dispalyerLayer`这个方法, 假如layer的代理不响应dispalyerLayer这个方法,就会**进入到系统的绘制流程**当中; 假如响应`dispalyerLayer`这个方法, 相当于**提供了异步绘制的入口**,给我们异步绘制留有一个余地

### 系统的绘制流程

**这就构成了UIView的绘制原理**, 我们来看看系统的绘制流程是怎样的??
![image](https://user-images.githubusercontent.com/9129983/195064042-f1196299-67e8-48a1-bbdb-ed8f5c4b1563.png)
在CALayer内部,它会创建一个`backing store`, 可以理解为是一个`CGContextRef`,  一般在`drawRect`可以通过上下文堆栈中取出的`context`, 其实就是当前控件的`CGContextRef`(也可以说是backing store); 

然后看layer是否有代理,如果没有代理调用`[CALayer drawInContext]`方法; 如果有代理调用 `[layer.delegate drawLayer:inContext:]` 方法,然后做当前视图的绘制工作, 然后在一个合适的时机,给予我们一个`drawRect`的回调方法, 所以,我们就**可以通过重写drawRect这个入口, 完成一些自定义绘制的操作**

无论是哪个分支, 最后都是由CAlayer 上传backing store(backing store我们可理解成位图)到GPU

### UI控件的异步绘制
了解了**UIView的绘制原理**,我们来看看**UI控件的异步绘制**是怎么回事 ??
![image](https://user-images.githubusercontent.com/9129983/195064289-ec71a003-d7d4-4231-837b-b9ce54f9a0ba.png)

如果`layer的代理`实现了`displayerLayer方法`的话, 就可以进入异步绘制的流程

### 异步绘制的机制和流程
通过一张时序图来**了解异步绘制的机制**和流程
![image](https://user-images.githubusercontent.com/9129983/195064595-79046009-5ecc-4baa-9386-a6df770cbbb9.png)

**左侧是主队列,右侧是全局并发队列**

假如在某一时机调用了View的 `setNeedsDisplay`方法之后,那么在当前`runloop将要结束`的时候, 会由系统调用当前`CALayer`的`display`方法;

如果**当前layer的代理**实现了`displayLayer`这个方法时, 就会调用代理的`displayLayer`方法, 然后会通过子线程的切换, 在**子线程中去完成位图的绘制** ,此时,主线程就可以做一些其他的工作(other works);

在子线程中主要是通过`CGBitmapContextCreate` 创建一个位图上下文,
然后通过`Core Graphic`的一些API做**当前控件的一些绘制工作**, 然后在通过`CGBitmapContextCreateImage`函数生成一个`CGImage`图片, 然后再回到主队列当中,  把这个`CGImage` 位图设置给`CALayer`的`contents`属性, **这样就完成了一个UI控件异步绘制的过程**.

## ✅ 离屏渲染
**On-Screen Rendering**

意为当前屏幕渲染, 指的是GPU的渲染操作是在当前**用于显示的屏幕缓冲区**中进行

**Off-Screen Rendering**

意为离屏渲染, 指的是GPU在当前屏幕缓冲区以外**新开辟一个缓冲区进行渲染**操作

由此,可见离屏渲染需要额外开辟和销毁缓冲区,所以会耗性能。

### 何时会触发离屏渲染?
* 圆角设置时(当和maskToBounds一起使用时才会触发)
* 图层蒙版
* 阴影设置
* 光栅化

### 为什么要避免离屏渲染?
**初、中级回答**

想一想图像显示原理的内容, 我们知道离屏渲染是发生在GPU层面的, 是因为离屏渲染触发了OpenGL的多通道渲染管线,创建了新的渲染缓冲区,产生了额外的开销, 要将多通道的结果做一个最终的合成,同时还会涉及到上下文切换, 所以我们需要避免离屏渲染

**高级回答**

在触发离屏渲染时,会增加GPU的工作量, 而增加了GPU的工作量很有可能导致GPU和CPU加起来的耗时总和超过16.7毫米 ,就可能导致UI的卡顿和掉帧,所以我们需要避免离屏渲染

