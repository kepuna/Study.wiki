
NSProxy和class NSObject平级，彼此没有继承关系；唯一的相同点是它们都遵循protocol NSObject。

尚未在开发中使用过NSProxy，最近琢磨需求开发的方案时注意到了这个类的存在，有不少疑问，譬如NSproxy存在的意义是什么？如何使用它呢？

## NSObject 协议

<img width="1311" alt="A1572D65-0E17-4B9E-B9E8-9C07D0B5A0A0" src="https://user-images.githubusercontent.com/9129983/197179655-306f4fe7-3f14-4f3e-8e6b-08c13624dbd4.png">

## NSObject 类

<img width="1422" alt="AAF26CC9-22A4-4ECA-A7C8-988121A3BD38" src="https://user-images.githubusercontent.com/9129983/197179761-584ac3ea-1ad1-44ea-8eb3-5958f3af6efd.png">

## NSProxy 简介

<img width="1563" alt="56A2FA6D-1D0D-4650-9D85-9E6D03F2649E" src="https://user-images.githubusercontent.com/9129983/197179835-3ceacf8c-c9b5-4dce-ad00-2cc41d1dae48.png">

NSProxy是一个抽象类，它实现了protocol NSObject所要求的基本方法，譬如内省相关的-isKindOfClass:、派发消息相关的 performSelector 系列方法等；但是不能直接使用它创建对象。

##  NSProxy 的消息转发机制


虽然NSProxy和class NSObject都定义了-forwardInvocation:和-methodSignatureForSelector:，但这两个方法并没有在protocol NSObject中声明；两者对这俩方法的调用逻辑更是完全不同。

对于class NSObject而言，接收到消息后先去自身的方法列表里找匹配的 selector，如果找不到，会沿着继承体系去 superclass 的方法列表找；如果还找不到，先后会经过+resolveInstanceMethod:和-forwardingTargetForSelector:处理，处理失败后，才会到-methodSignatureForSelector:/-forwardInvocation:进行最后的挣扎。更详细的叙述，详见[NSObject 的消息转发机制](https://zhangbuhuai.com/post/message-forwarding/)。

但对于NSProxy，接收 unknown selector 后，直接回调-methodSignatureForSelector:/-forwardInvocation:，消息转发过程比class NSObject要简单得多。

## 使用 NSProxy 设计代理类

使用NSProxy设计简单的代理类非常合适。老司机老谭在其博客[使用 NSProxy 和 NSObject 设计代理类的差异](http://www.tanhao.me/code/160702.html/)中探讨过使用NSProxy设计代理类的优势，简单罗列如下：
* NSProxy会将自省相关方法直接 forward 到forwardInvocation:回调，如果基于class NSObject实现类似的效果，得另外写不少代码，比较麻烦。
* NSProxy比class NSObject干净得多，后者各种 category（譬如NSObject(NSKeyValueCoding)）定义了诸多方法，这些方法的存在使得消息转发变得更麻烦，因为得区分class NSObject对象本身和其所指向的 realObject。
或许是我看到的东西太少，NSProxy的使用场景并不多，只是用于设计一些简单的代理，譬如常见的应用场景是解决NSTimer与其 target 之间的循环引用问题（参考[这里](http://blog.csdn.net/GGGHub/article/details/51374150)）。复杂的代理逻辑，譬如 ReactiveCocoa 的RACDelegateProxy，大多基于NSObject实现，因为NSObject要强大得多，譬如支持 KVO、runtime，而上述罗列的class NSObject的不足，只要基本功扎实，心思缜密，理论上是可以绕过的，只不过要写大量的 override 逻辑。另外，我认为另一个重要的原因是class NSObject的相关实现是开源的，逻辑比较可控。而NSProxy属于 NSFoundation 的一部分，并没有开源。
另外，著名的第三方库 libextobjc 基于NSProxy设计了一个非常有意思的类：EXTNil。该类基本上实现了神奇的nil指针功能：可以接收任何消息而不抛出doesNotRecognizeSelector:异常，但不进行任何处理。之所以说「基本上」，是因为还不彻底，向EXTNil发送的有效消息必须在工程全局范围内能找到有效 selector，否则仍然会抛出doesNotRecognizeSelector:异常。