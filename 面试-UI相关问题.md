## UIView 和CALayer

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

## 图层树

### CALayer你可能不知道的事情

CALayer维护着三个`layer tree` 分别是：

* `PresentLayer Tree` : 呈现出来的layer，也就是我们做动画时你看到的那个layer，可以通过layer.presentationLayer获得
* `ModeLayer Tree`: 也就是我们通常所说的UIView的layer
* `Render Tree`: 私有，无法访问。主要是对Presentation Tree数据进行渲染，并且不会阻塞线程

在**做动画的时**，修改动画的属性，其实是修改**presentLayer**的属性值,但最终**展示在界面上**的其实是`modelLayer`

### 什么时候会发生「隐式动画」？

当改变CALayer的一个可做动画的属性，它并不能立刻在屏幕上体现出来.相反，它是从先前的值平滑过渡到新的值。这一切都是默认的行为，你不需要做额外的操作,这就是隐式动画。所以,当改变CALayer的可做动画的属性时,就会发生**隐式动画**。

## 图像显示原理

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

