## NSObject
iOS的基础NSObject，iOS中类的祖先。

![image](https://user-images.githubusercontent.com/9129983/195315389-3825abce-f546-4ec5-ab11-f50e372c772b.png)

选择第一个NSObject.h 

![image](https://user-images.githubusercontent.com/9129983/195318100-62808894-7ed3-463d-a518-50b9247b7ef3.png)
```objc
// NSObject.h
@interface NSObject <NSObject> {
#pragma clang diagnostic push  // 用于去除警告
#pragma clang diagnostic ignored "-Wobjc-interface-ivars"
    Class isa  OBJC_ISA_AVAILABILITY; // NSObject对象只暴露了一个成员变量: `Class类型`的 isa变量
#pragma clang diagnostic pop
}
```

NSObject中这个`Class类型`究竟是什么？继续探索源码：

```c++
// objc-runtime-new.h （OC 2.0）
// 可见`Class类型`的定义：Class本质其实就是一个结构体
// 可见`objc_class` 继承自  `objc_object`
typedef struct objc_class *Class;
struct objc_class : objc_object {
    // Class ISA;
    Class superclass;
    cache_t cache;             // formerly cache pointer and vtable
    class_data_bits_t bits;    // class_rw_t * plus custom rr/alloc flags

    class_rw_t *data() { 
        return bits.data();
    }
    //这里省略部分方法...
}
```
接着，点到 `objc_object`这个数据结构看下，我们发现跳到了`objc-private.h`文件中

```c++
// objc-private.h （OC 2.0）
struct objc_object {
private:
    isa_t isa;
public:
    Class ISA();
    Class getIsa();
    //这里省略部分方法...
}
```
接着，在`objc-private.h`文件中，继续按住Command键点击`objc_object`

![image](https://user-images.githubusercontent.com/9129983/195323070-5a5e4511-dfc1-4b30-9cef-ae2dbc0003f6.png)

* 选择第二个，第二个才是查看`objc4-750源码`的，第1个是macOS系统的，之前这里把我看懵圈了。

因为点击第1个进去是这样的：

![image](https://user-images.githubusercontent.com/9129983/195324073-469d02a6-92bd-484f-8ae5-3549c864b6fe.png)
```c++
/// Represents an instance of a class.
struct objc_object {
    Class _Nonnull isa  OBJC_ISA_AVAILABILITY;
};
```
点击第2个进去是这样的：

![image](https://user-images.githubusercontent.com/9129983/195324701-bdfa0fee-1135-4265-9f32-108eb4413231.png)

```c++
// objc-private.h （OC 2.0）
struct objc_class;
struct objc_object;

typedef struct objc_class *Class;
typedef struct objc_object *id;

namespace {
    struct SideTable;
};

#include "isa.h"
union isa_t {
   //...
};

struct objc_object {
private:
    isa_t isa;
public:
    //这里省略部分方法...
}
```
当时我一看，怎么这个`objc_object` 会定义两个不通的数据结构🤔️？？ 后来，恍然明白，第一个macOS是系统自己的，不是咱们下载的`objc4-750源码`的。

这个`NSObject.mm`文件中包含了下面这些类和结构体：

* 类 `NSInvocation`
* 结构体`SideTable`
* 结构体`macgic_t`
* 类 `AutoreleasePoolPage`
* 类  `__NSUnrecognizedTaggedPointer`
* 剩下的就是`NSObject`的实现
