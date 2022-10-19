

```c++
struct objc_class : objc_object {
    // Class ISA;
    Class superclass;
    cache_t cache;      
    class_data_bits_t bits; 

    class_rw_t *data() { 
        return bits.data();
    }
    void setData(class_rw_t *newData) {
        bits.setData(newData);
    }
    // ... 省略代码
}
```

## ✅ class_data_bits_t 结构体

* class_data_bits_t 这个结构体保存着类的相关信息
* `class_data_bits_t` 主要是对 `class_rw_t`的封装
* `class_rw_t`代表了类相关的**读写**信息，对`class_ro_t`的封装
* `class_ro_t`代表了类相关的**只读**信息


```c++
// objc-runtime-new.h
struct class_data_bits_t {

    // Values are the FAST_ flags above.
    uintptr_t bits;
private:
    bool getBit(uintptr_t bit){
        return bits & bit;
    }
    // ...
    void setBits(uintptr_t set)  {
       // ...
    }

    void clearBits(uintptr_t clear) {
       // ...
    }

public:

    class_rw_t* data() {
        return (class_rw_t *)(bits & FAST_DATA_MASK);
    }
    void setData(class_rw_t *newData)
    {
        uintptr_t newBits = (bits & ~FAST_DATA_MASK) | (uintptr_t)newData;
        atomic_thread_fence(memory_order_release);
        bits = newBits;
    }

#if FAST_HAS_DEFAULT_RR
    bool hasDefaultRR() {
        return getBit(FAST_HAS_DEFAULT_RR);
    }
    void setHasDefaultRR() {
        setBits(FAST_HAS_DEFAULT_RR);
    }
    void setHasCustomRR() {
        clearBits(FAST_HAS_DEFAULT_RR);
    }
#else
    bool hasDefaultRR() {
        return data()->flags & RW_HAS_DEFAULT_RR;
    }
    void setHasDefaultRR() {
        data()->setFlags(RW_HAS_DEFAULT_RR);
    }
    void setHasCustomRR() {
        data()->clearFlags(RW_HAS_DEFAULT_RR);
    }
#endif

#if FAST_HAS_DEFAULT_AWZ
    bool hasDefaultAWZ() {
        return getBit(FAST_HAS_DEFAULT_AWZ);
    }
    void setHasDefaultAWZ() {
        setBits(FAST_HAS_DEFAULT_AWZ);
    }
    void setHasCustomAWZ() {
        clearBits(FAST_HAS_DEFAULT_AWZ);
    }
#else
    bool hasDefaultAWZ() {
        return data()->flags & RW_HAS_DEFAULT_AWZ;
    }
    void setHasDefaultAWZ() {
        data()->setFlags(RW_HAS_DEFAULT_AWZ);
    }
    void setHasCustomAWZ() {
        data()->clearFlags(RW_HAS_DEFAULT_AWZ);
    }
#endif

#if FAST_HAS_CXX_CTOR
    bool hasCxxCtor() {
        return getBit(FAST_HAS_CXX_CTOR);
    }
    void setHasCxxCtor() {
        setBits(FAST_HAS_CXX_CTOR);
    }
#else
    bool hasCxxCtor() {
        return data()->flags & RW_HAS_CXX_CTOR;
    }
    void setHasCxxCtor() {
        data()->setFlags(RW_HAS_CXX_CTOR);
    }
#endif

#if FAST_HAS_CXX_DTOR
    bool hasCxxDtor() {
        return getBit(FAST_HAS_CXX_DTOR);
    }
    void setHasCxxDtor() {
        setBits(FAST_HAS_CXX_DTOR);
    }
#else
    bool hasCxxDtor() {
        return data()->flags & RW_HAS_CXX_DTOR;
    }
    void setHasCxxDtor() {
        data()->setFlags(RW_HAS_CXX_DTOR);
    }
#endif

#if FAST_REQUIRES_RAW_ISA
    bool instancesRequireRawIsa() {
        return getBit(FAST_REQUIRES_RAW_ISA);
    }
    void setInstancesRequireRawIsa() {
        setBits(FAST_REQUIRES_RAW_ISA);
    }
#elif SUPPORT_NONPOINTER_ISA
    bool instancesRequireRawIsa() {
        return data()->flags & RW_REQUIRES_RAW_ISA;
    }
    void setInstancesRequireRawIsa() {
        data()->setFlags(RW_REQUIRES_RAW_ISA);
    }
#else
    bool instancesRequireRawIsa() {
        return true;
    }
    void setInstancesRequireRawIsa() {
        // nothing
    }
#endif

#if FAST_ALLOC
    size_t fastInstanceSize() 
    {
        assert(bits & FAST_ALLOC);
        return (bits >> FAST_SHIFTED_SIZE_SHIFT) * 16;
    }
    void setFastInstanceSize(size_t newSize) 
    {
        // Set during realization or construction only. No locking needed.
        assert(data()->flags & RW_REALIZING);

        // Round up to 16-byte boundary, then divide to get 16-byte units
        newSize = ((newSize + 15) & ~15) / 16;
        
        uintptr_t newBits = newSize << FAST_SHIFTED_SIZE_SHIFT;
        if ((newBits >> FAST_SHIFTED_SIZE_SHIFT) == newSize) {
            int shift = WORD_BITS - FAST_SHIFTED_SIZE_SHIFT;
            uintptr_t oldBits = (bits << shift) >> shift;
            if ((oldBits & FAST_ALLOC_MASK) == FAST_ALLOC_VALUE) {
                newBits |= FAST_ALLOC;
            }
            bits = oldBits | newBits;
        }
    }

    bool canAllocFast() {
        return bits & FAST_ALLOC;
    }
#else
    size_t fastInstanceSize() {
        abort();
    }
    void setFastInstanceSize(size_t) {
        // nothing
    }
    bool canAllocFast() {
        return false;
    }
#endif

    void setClassArrayIndex(unsigned Idx) {
#if SUPPORT_INDEXED_ISA
        // 0 is unused as then we can rely on zero-initialisation from calloc.
        assert(Idx > 0);
        data()->index = Idx;
#endif
    }

    unsigned classArrayIndex() {
#if SUPPORT_INDEXED_ISA
        return data()->index;
#else
        return 0;
#endif
    }

    bool isAnySwift() {
        return isSwiftStable() || isSwiftLegacy();
    }

    bool isSwiftStable() {
        return getBit(FAST_IS_SWIFT_STABLE);
    }
    void setIsSwiftStable() {
        setBits(FAST_IS_SWIFT_STABLE);
    }

    bool isSwiftLegacy() {
        return getBit(FAST_IS_SWIFT_LEGACY);
    }
    void setIsSwiftLegacy() {
        setBits(FAST_IS_SWIFT_LEGACY);
    }
};
```

这个`class_data_bits_t`结构体中的成员和 `isa_t`共用体有点类似，都是通过一个 64 位的 `bits` 储存信息，然后也是通过和bits做位运算获取bits里的内容。

一些宏定义

```c++
// class is a Swift class from the pre-stable Swift ABI
// 是否是来自预稳定 Swift ABI 的 Swift 类
#define FAST_IS_SWIFT_LEGACY    (1UL<<0)
// class is a Swift class from the stable Swift ABI
// 是否是来自已稳定 Swift ABI 的 Swift 类
#define FAST_IS_SWIFT_STABLE    (1UL<<1)
// class or superclass has default retain/release/autorelease/retainCount/
//   _tryRetain/_isDeallocating/retainWeakReference/allowsWeakReference
#define FAST_HAS_DEFAULT_RR     (1UL<<2)
// data pointer
#define FAST_DATA_MASK          0x00007ffffffffff8UL
```

## ✅ data() 和 setData(xxx)

在这是在class_data_bits_t中，一对负责取值/赋值的方法。

```c++
// objc-runtime-new.h
class_rw_t* data() const {
        return (class_rw_t *)(bits & FAST_DATA_MASK);
}
void setData(class_rw_t *newData)
{
        ASSERT(!data()  ||  (newData->flags & (RW_REALIZING | RW_FUTURE)));
        // Set during realization or construction only. No locking needed.
        // Use a store-release fence because there may be concurrent
        // readers of data and data's contents.

        uintptr_t newBits = (bits & ~FAST_DATA_MASK) | (uintptr_t)newData;
        atomic_thread_fence(memory_order_release);
        bits = newBits;
}
```
可以看到`data()`返回的是`class_rw_t`类型的结构体指针，所以会说 `class_data_bits` 主要是对 `class_rw_t` 的封装。

## ✅ class_rw_t

存放类信息的可读写列表

```c++
// objc-runtime-new.h
struct class_rw_t {
    // ...
    const class_ro_t *ro;

    method_array_t methods;
    property_array_t properties;
    protocol_array_t protocols;
    // ...
};
```
`class_rw_t`的`methods`、`properties`、`protocols` 对应的数据结构是都是**二维数组**，是可读可写的，它们都继承自`list_array_tt` 这个数据结构，其中包含了**类的初始内容以及分类的内容**。

![image](https://user-images.githubusercontent.com/9129983/196677421-ff9e8ea2-d1ac-4557-8d97-30c66a0f8076.png)

![image](https://user-images.githubusercontent.com/9129983/196678877-451636d4-fa83-4b06-b56b-c09a51d491ac.png)
![image](https://user-images.githubusercontent.com/9129983/196678935-debc816b-a423-4624-b4ad-56ee25ee73ce.png)
![image](https://user-images.githubusercontent.com/9129983/196679028-f8161d92-4dcd-43b5-8aba-22086cc3f971.png)

这里以`method_array_t`为例，`method_array_t`本身就是一个数组，数组里存的元素又是数组`method_list_t`，`method_list_t`里面最终存放的是`method_t`结构体。

**比如:** 我们添加了一个分类A, 那么分类A当中所有的方法以一个一维数组的形式,作为二维数组的其中一个元素，又增加了一个分类B,那么分类B的所有方法就会作为二维数组的第二个元素

* `class_ro_t` 中存储了当前**类在编译期就已经确定**的属性、方法以及遵循的协议。
* `class_rw_t` 提供了**运行时对类拓展的能力**，其中`class_rw_t`中的的 `methods`、`properties`、`protocols` 保存着通过 Category 在运行时添加的方法、属性及协议。

## ✅ class_ro_t 结构体

`class_ro_t *ro`是只读的，`class_ro_t`中保存的就是在**编译期**就确定的数据。

```c++
// objc-runtime-new.h
struct class_ro_t {
    // ...
    const uint8_t * ivarLayout;
    
    const char * name;
    method_list_t * baseMethodList; // 方法
    protocol_list_t * baseProtocols; // 协议
    const ivar_list_t * ivars; // 成员变量

    const uint8_t * weakIvarLayout; 
    property_list_t *baseProperties; // 属性

    method_list_t *baseMethods() const {
        return baseMethodList;
    }
};
```

`class_ro_t`内部存储的直接就是`method_list_t`、`protocol_list_t` 、`property_list_t`类型的**一维数组**，继承自 `entsize_list_tt`一个泛型的数组结构，没有扩展功能。`baseMethodList`、`baseProperties`、`baseProtocols`等数组里面分别存放的是类的初始信息，当前**类在编译期就已经确定**的属性、方法以及遵循的协议。

以`class_ro_t`结构体下的`method_list_t`为例，`method_list_t`中直接存放的就是`method_t`结构体，并且是只读的，不允许增加、删除、修改。

![image](https://user-images.githubusercontent.com/9129983/196687028-90fa53f9-35db-4b2e-9529-32aec1095573.png)

## ✅ method_t 结构体

```c++
// objc-runtime-new.h
struct method_t {
    SEL name;
    const char *types;
    MethodListIMP imp;
    // ...
};
```

## ✅  method_t 下的types（Type Encodings）

![image](https://user-images.githubusercontent.com/9129983/196690478-30a7d495-4585-48da-962b-4537158b344d.png)

**types具体是怎么代表函数的返回值和参数的那?**

这就要涉及到苹果的 `Type Encodings`技术了。

![image](https://user-images.githubusercontent.com/9129983/196690750-46b301b9-f0cc-4fd3-95ba-c4722324810b.png)

`const char * types`它的形式就是这样: 字符串的最前面的部分表示的是**函数的返回值**， 后面的部分就代表`参数1`, `参数2`…

比如：
![image](https://user-images.githubusercontent.com/9129983/196691113-a7306600-63a1-440e-b8cc-004d0133435e.png)

`-(void)aMethod{};` 这个函数对应的Type Encoding 字符串就是 `v@:`
* `v`对应的就是返回值 ，这里是`void`类型
* `@`对应的是参数1 (@对应OC中的对象类型)
* `:` 冒号对应是参数2 (冒号就对应SEL，说明是一个seleter选择器)

**我们发现aMethod方法并没有指定参数呀?**

我们知道在OC中调用一个方法时，最终都换转换成 objc_msgSend()函数的调用，而 objc_msgSend函数，它的第一个参数和第二个参数是固定的。
* 第一个参数就是消息的接受者，其实就是self 
* 第二个参数就是SEL类型的选择器

[Type Encodings苹果官方文档](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ObjCRuntimeGuide/Articles/ocrtTypeEncodings.html)

## ✅ 类的初始化

类在运行时第一次初始化时会调用realizeClass

```c++
// objc-runtime-new.h
static Class realizeClass(Class cls)
{
    runtimeLock.assertLocked();

    const class_ro_t *ro;
    class_rw_t *rw;
    Class supercls;
    Class metacls;
    bool isMeta;

    //.....
    ro = (const class_ro_t *)cls->data();
    if (ro->flags & RO_FUTURE) {
        // This was a future class. rw data is already allocated.
        rw = cls->data();
        ro = cls->data()->ro;
        cls->changeInfo(RW_REALIZED|RW_REALIZING, RW_FUTURE);
    } else {
        // Normal class. Allocate writeable class data.
        rw = (class_rw_t *)calloc(sizeof(class_rw_t), 1);
        rw->ro = ro;
        rw->flags = RW_REALIZED|RW_REALIZING;
        cls->setData(rw);
    }
}
```

在该方法的实现中，可以知道在**编译期的时候**类的结构中的 `class_data_bits_t *data` 指向的是一个 `class_ro_t *ro`。

在**运行时的时候**调用该realizeClass初始化方法时，首先为 `class_rw_t *rw` 申请内存空间，然后将 `class_ro_t *ro` 赋值给 `rw->ro`，接着设置 `rw` 的标志位标识状态，最后将创建好的 `rw` 通过`cls->setData` 赋值给类的结构中。

