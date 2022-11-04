## ✅ 什么是Method Swizzling？

* Method Swizzling（方法交换）就是将两个方法的实现交换，即由原来的A－AImp、B－BImp对应关系变成了A－BImp、B－AImp。
* 每个类都维护一个方法Method列表，Method则包含SEL和其对应IMP的信息，方法交换做的事情就是把SEL和IMP的对应关系断开，并和新的IMP生成对应关系。
* Method Swizzing是发生在运行时的，主要用于在运行时将两个Method进行交换，我们可以将Method Swizzling代码写到任何地方，但是只有在这段Method Swilzzling代码执行完毕之后互换才起作用。
* Method Swizzling是OC动态性的最好诠释，深入地去学习并理解其特性，将有助于我们在业务量不断增大的同时还能保持代码的低耦合度，降低维护的工作量和难度。

## Method Swizzling相关函数API

```objc
//获取通过SEL获取一个方法
class_getInstanceMethod
复制代码
//获取一个方法的实现
method_getImplementation
复制代码
//获取一个OC实现的编码类型
method_getTypeEncoding
复制代码
//給方法添加实现
class_addMethod
复制代码
//用一个方法的实现替换另一个方法的实现
class_replaceMethod
复制代码
//交换两个方法的实现
method_exchangeImplementations
```

## ✅ Method Swizzling使用注意事项

* 1.方法交换应该保证唯一性和原子性
    * 唯一性：应该尽可能在`＋load`方法中实现，这样可以保证方法一定会调用且不会出现异常。
    * 原子性：使用`dispatch_once`来执行方法交换，这样可以保证只运行一次。
* 2.一定要调用原始实现
    * 由于iOS的内部实现对我们来说是不可见的，使用方法交换可能会导致其代码结构改变，而对系统产生其他影响，因此应该调用原始实现来保证内部操作的正常运行
* 3.方法名必须不能产生冲突
    * 这个是常识，避免跟其他库产生冲突。
* 4.做好注释和Log
    * 记录好被影响过的方法，不然时间长了或者其他人debug代码时候可能会对一些输出信息感到困惑。
* 5.如果非迫不得已，尽量少用方法交换
    * 虽然方法交换可以让我们高效地解决问题，但是如果处理不好，可能会导致一些莫名其妙的bug。

## 典型案例

Runtime之Method Swizzling黑魔法 https://juejin.cn/post/6844904051721633800