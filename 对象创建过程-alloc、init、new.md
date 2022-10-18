
```objc
Person *person = [[Person alloc] init];
```
创建person对象时，`[[Person alloc] init]` 到底时如何工作的 ？ `alloc`和`init`都做了什么？
接着进入`objc4-781`源代码中的`NSObject.mm`文件一探究竟：

![image](https://user-images.githubusercontent.com/9129983/195548371-691b6f60-58be-4781-bf95-1a2498af200e.png)

## ✅ alloc里面都做了什么？
```objc
// NSObject.mm
+ (id)alloc {
    return _objc_rootAlloc(self);
}

id
_objc_rootAlloc(Class cls)
{
    return callAlloc(cls, false/*checkNil*/, true/*allocWithZone*/);
}

static ALWAYS_INLINE id
callAlloc(Class cls, bool checkNil, bool allocWithZone=false)
{
#if __OBJC2__
    if (slowpath(checkNil && !cls)) return nil;
    if (fastpath(!cls->ISA()->hasCustomAWZ())) {
        return _objc_rootAllocWithZone(cls, nil);
    }
#endif

    // No shortcuts available.
    if (allocWithZone) {
        return ((id(*)(id, SEL, struct _NSZone *))objc_msgSend)(cls, @selector(allocWithZone:), nil);
    }
    return ((id(*)(id, SEL))objc_msgSend)(cls, @selector(alloc));
}

+ (id)allocWithZone:(struct _NSZone *)zone {
    return _objc_rootAllocWithZone(self, (malloc_zone_t *)zone);
}
```
根据代码 `cls->ISA()->hasCustomAWZ()`用来判断`Person类`内部是否重写了 `+ (id)allocWithZone:` 方法
* 如果`hasCustomAWZ()`返回true，说明重写了，就会执行下面代码 ，接着判断变量 `allocWithZone`
   * 如果为true则会通过`@selector(allocWithZone:)`调用重写的`+ (id)allocWithZone:` 方法**申请内存空间**
   * 如果为false会通过`@selector(alloc)`调用系统默认的`alloc`方法**申请内存空间**
* 如果`hasCustomAWZ()`返回false，就会调用系统的实现 `_objc_rootAllocWithZone`

### callAlloc 函数分析

#### 1、ISA()
![image](https://user-images.githubusercontent.com/9129983/195555493-254bcc50-5888-4444-9f9d-45ac2812fca6.png)

```c++
// objc-object.h
#if SUPPORT_NONPOINTER_ISA

inline Class 
objc_object::ISA() 
{
    ASSERT(!isTaggedPointer()); 
#if SUPPORT_INDEXED_ISA
    // 省略代码不用关心...
#else
    return (Class)(isa.bits & ISA_MASK);
#endif
}
// ... 省略代码 ...
// SUPPORT_NONPOINTER_ISA
#else
// ... 省略代码 ...
// not SUPPORT_NONPOINTER_ISA
#endif
```
可见这是一个C++函数。返回一个`Class`类型，其实就是[Runtime数据结构](https://github.com/kepuna/Study/wiki/objc%E6%BA%90%E7%A0%81-Runtime%E6%95%B0%E6%8D%AE%E7%BB%93%E6%9E%84)这篇文章中提到的 `objc_class`数据结构:

```c++
// objc-runtime-new.h （OC 2.0）
// `Class类型`的定义：
typedef struct objc_class *Class;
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
    //这里省略部分方法...
}
```
#### 2、hasDefaultAWZ()
`hasDefaultAWZ()方法`是用来判断当前class是否有默认的`allocWithZone`
```objc
// objc-runtime-new.h （OC 2.0）

// class or superclass has default alloc/allocWithZone: implementation
// Note this is is stored in the metaclass.
#define RW_HAS_DEFAULT_AWZ    (1<<16)

#if FAST_CACHE_HAS_DEFAULT_AWZ
    bool hasCustomAWZ() const {
        // 这里的cache就是objc_class数据结构下的成员变量cache
        return !cache.getBit(FAST_CACHE_HAS_DEFAULT_AWZ);
    }
    void setHasDefaultAWZ() {
        cache.setBit(FAST_CACHE_HAS_DEFAULT_AWZ);
    }
    void setHasCustomAWZ() {
        cache.clearBit(FAST_CACHE_HAS_DEFAULT_AWZ);
    }
#else
    bool hasCustomAWZ() const {
        // 这里的bits就是objc_class数据结构下的成员变量bits
        return !(bits.data()->flags & RW_HAS_DEFAULT_AWZ);
    }
    void setHasDefaultAWZ() {
        bits.data()->setFlags(RW_HAS_DEFAULT_AWZ);
    }
    void setHasCustomAWZ() {
        bits.data()->clearFlags(RW_HAS_DEFAULT_AWZ);
    }
#endif
```
#### slowpath & fastpath两个宏
```c
// objc-os.h
#define fastpath(x) (__builtin_expect(bool(x), 1))
#define slowpath(x) (__builtin_expect(bool(x), 0))
```
其中的`__builtin_expect`指令是由gcc引入的，目的是告诉编译器可以对代码进行优化，以减少指令跳转带来的性能下降。
* 指令的写法为：`__builtin_expect(EXP, N)` 表示 EXP==N的概率很大。
    * fastpath定义中__builtin_expect((x),1)表示 x 的值为1的可能性更大
    * slowpath定义中的__builtin_expect((x),0)表示 x 的值为0的可能性更大
    * 它和if一起使用，`if (fastpath(x))`表示执行if语句的可能性大；小
    * `if (slowpath(x))`表示执行if语句的可能性
* 在日常的开发中，也可以通过Xcode设置来优化编译器，达到性能优化的目的，设置的路径为：`Build Setting` --> `Optimization Level` --> `Debug` --> 将`None` 改为 `fastest` 或者 `smallest`

### _objc_rootAllocWithZone(...)

```c++
id
_objc_rootAllocWithZone(Class cls, malloc_zone_t *zone __unused)
{
    // allocWithZone under __OBJC2__ ignores the zone parameter
    return _class_createInstanceFromZone(cls, 0, nil,
                                         OBJECT_CONSTRUCT_CALL_BADALLOC);
}

/***********************************************************************
* class_createInstance
* fixme
* Locking: none
*
* Note: this function has been carefully written so that the fastpath
* takes no branch.
 注意: 此函数是经过精心编写的,这样fastpath就不需要分支了.
**********************************************************************/
static ALWAYS_INLINE id
_class_createInstanceFromZone(Class cls, size_t extraBytes, void *zone,
                              int construct_flags = OBJECT_CONSTRUCT_NONE,
                              bool cxxConstruct = true,
                              size_t *outAllocatedSize = nil)
{
    ASSERT(cls->isRealized());

    // Read class's info bits all at once for performance
    // 为了提高性能，一次读取objc_class数据结构下的bits
    bool hasCxxCtor = cxxConstruct && cls->hasCxxCtor();
    bool hasCxxDtor = cls->hasCxxDtor();
    bool fast = cls->canAllocNonpointer();
    size_t size;

    size = cls->instanceSize(extraBytes);
    if (outAllocatedSize) *outAllocatedSize = size;

    id obj;
    if (zone) {
        obj = (id)malloc_zone_calloc((malloc_zone_t *)zone, 1, size);
    } else {
        obj = (id)calloc(1, size);
    }
    if (slowpath(!obj)) {
        if (construct_flags & OBJECT_CONSTRUCT_CALL_BADALLOC) {
            return _objc_callBadAllocHandler(cls);
        }
        return nil;
    }

    if (!zone && fast) {
        obj->initInstanceIsa(cls, hasCxxDtor);
    } else {
        // Use raw pointer isa on the assumption that they might be
        // doing something weird with the zone or RR.
        obj->initIsa(cls);
    }

    if (fastpath(!hasCxxCtor)) {
        return obj;
    }

    construct_flags |= OBJECT_CONSTRUCT_FREE_ONFAILURE;
    return object_cxxConstructFromClass(obj, cls, construct_flags);
}

#define FAST_CACHE_HAS_CXX_CTOR       (1<<1)
#if FAST_CACHE_HAS_CXX_CTOR
    bool hasCxxCtor() {
        ASSERT(isRealized());
        return cache.getBit(FAST_CACHE_HAS_CXX_CTOR);
    }
    void setHasCxxCtor() {
        cache.setBit(FAST_CACHE_HAS_CXX_CTOR);
    }
#else
    bool hasCxxCtor() {
        ASSERT(isRealized());
        return bits.data()->flags & RW_HAS_CXX_CTOR;
    }
    void setHasCxxCtor() {
        bits.data()->setFlags(RW_HAS_CXX_CTOR);
    }
#endif
// ...
#define FAST_CACHE_HAS_CXX_DTOR       (1<<0)
#if FAST_CACHE_HAS_CXX_DTOR
    bool hasCxxDtor() {
        ASSERT(isRealized());
        return cache.getBit(FAST_CACHE_HAS_CXX_DTOR);
    }
    void setHasCxxDtor() {
        cache.setBit(FAST_CACHE_HAS_CXX_DTOR);
    }
#else
    bool hasCxxDtor() {
        ASSERT(isRealized());
        return bits.data()->flags & RW_HAS_CXX_DTOR;
    }
    void setHasCxxDtor() {
        bits.data()->setFlags(RW_HAS_CXX_DTOR);
    }
#endif
```
* hasCxxCtor()判断Person类内部是否有C++的构造函数
* hasCxxDtor()判断Person类内部是否有C++的析构函数
* canAllocNonpointer()判断是否为优化的isa
* 函数`instanceSize(extraBytes)` 是计算内存对齐的
* 创建对象失败会调用 函数`_objc_callBadAllocHandler`
* 如果Person类内部是有C++构造函数，会接着调用 `object_cxxConstructFromClass`
* 如果没有就直接 `return obj;`

我们自定义的Person类中没有 C++的构造函数，如果不用继续关系`object_cxxConstructFromClass`了。

通过上述流程，一个对象就已经申请内存，并创建好了isa。下面就该看看init和new方法是干了什么？

#### 1、`instanceSize(extraBytes)` 源码分析

```c++
size_t instanceSize(size_t extraBytes) const {
     // ... 省略部分代码
     size_t size = alignedInstanceSize() + extraBytes;
     // CF requires all objects be at least 16 bytes.
     // 对象是以16字节对齐的，要求所有的对象至少占16个字节内存
     if (size < 16) size = 16;
     return size;
}

// Class's ivar size rounded up to a pointer-size boundary.
uint32_t alignedInstanceSize() const {
    return word_align(unalignedInstanceSize());
}

// word_align函数是一个进行对齐的算法
#define WORD_MASK 7UL
static inline uint32_t word_align(uint32_t x) {
    return (x + WORD_MASK) & ~WORD_MASK;
}
// 其中WORD_MASK为7，通过二进制的& ~ 运算，即代表该算法为8字节对齐
// 即所计算出的内存为8的倍数,代表对象实际根据属性数来申请内存的话
// 其实是以8的倍数来进行申请的
```
**总结：oc中的对象在申请内存时都是以16字节对齐的（即对象申请的内存时16的倍数）**

#### 2、n字节对齐方式算法(x为初始值)
```c
1.（x + (2^n - 1)）& ~(2^n - 1)
2.（x + (2^n - 1) 位运算：>>n <<n
```

## ✅ init和new干了什么？

```c++
// NSObjec.mm
- (id)init {
    return _objc_rootInit(self);
}

// 通过_objc_rootInit可看出init方法直接返回了self，并未做其他任何操作
id
_objc_rootInit(id obj)
{
    // In practice, it will be hard to rely on this function.
    // Many classes do not properly chain -init calls.
    // 在实践中，很难依赖这个功能。
    // 许多类没有正确地调用 chain-init.
    return obj;
}

// new方法只是通过callAlloc后，调用了init方法
// [xxx new] = [[xxx alloc] init]
+ (id)new {
    return [callAlloc(self, false/*checkNil*/) init];
}
```

可见，`init`和`new` 方法只是**返回了`alloc`之后就返回的对象本身**，未做其他操作，是方便开发者重写自己的逻辑的一种**工厂模式**。
