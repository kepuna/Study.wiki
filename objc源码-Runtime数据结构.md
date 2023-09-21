
## ✅ 为什么要有`Runtime`？

机器语言是计算机能够识别的唯一语言。所以，像`OC` 这类高级语言想要被计算机识别，必须转换成机器语言。高级语言无法直接转换成机器语言，需要先变成汇编语言，汇编语言才能转换成机器语言。但是`OC` 并不能直接转换成汇编语言，需要先转换成`C/C++`语言，再由`C/C++`转换成汇编语言，最后由汇编语言转换成机器语言。

<img width="765" alt="image" src="https://github.com/kepuna/Study/assets/9129983/56303744-f5af-418f-b416-2d08e340505a">

从 `OC` 到 `C/C++`的过渡就是由 `Runtime` 来实现的。`Runtime` 将数据类型的确定由编译时推迟到了运行时。


预览`objc4-750`源码的 `objc-runtime-new.h` 大概包含如下数据结构：


```c++
struct bucket_t {...}
struct cache_t {...}
struct entsize_list_tt {...}
struct method_t {...}
struct ivar_t {...}
struct property_t {...}
struct method_list_t {...}
struct ivar_list_t {...}
struct property_list_t {...}
struct locstamped_category_t {...}
struct locstamped_category_list_t {...}
struct class_ro_t {...}

class list_array_tt {...}
class method_array_t {...}
class property_array_t {...} 
class protocol_array_t {...}

struct class_rw_t {...}
struct class_data_bits_t {...}
struct objc_class : objc_object {...}

struct swift_class_t : objc_class {...}

struct category_t {...}
struct objc_super2 {...}
struct message_ref_t {...}
```
## ✅ Runtime中常见数据结构

### `objc_class`数据结构

```c++
// objc-runtime-new.h （OC 2.0）
// 可见`Class类型`的定义：Class本质其实就是一个结构体

typedef struct objc_class *Class;
struct objc_class : objc_object {
    // Class ISA;
    Class superclass; // 同为Class类型，表明当前类的父类
    cache_t cache;     // 用于加快方法调用     
    class_data_bits_t bits;  // class_rw_t * plus custom rr/alloc flags

    // get、set 方法
    class_rw_t *data() { 
        return bits.data();
    }
    void setData(class_rw_t *newData) {
        bits.setData(newData);
    }
    //这里省略部分方法...
}
```
### `objc_object`数据结构

```c++
// objc-private.h （OC 2.0）
struct objc_object {
private:
    isa_t isa; // 只有1个成员变量，它包含了当前对象所属于的类的信息
public:
    Class ISA();
    Class getIsa();
    //这里省略部分方法...
}
```

### `isa_t`数据结构

```c++
// objc-private.h
union isa_t {
    isa_t() { }
    isa_t(uintptr_t value) : bits(value) { }

    Class cls;
    uintptr_t bits;
#if defined(ISA_BITFIELD)
    struct {
        ISA_BITFIELD;  // defined in isa.h
    };
#endif
};
```
`isa_t`是一个联合体，这意味着 `isa_t` 中保存的既可以是一个 `Class`类型的指针，也可以是一个 64位的 `bits`，但在某一个时刻，只能保存二者中的一个。

### `cache_t`数据结构

```c++
// objc-runtime-new.h （OC 2.0）
struct cache_t {
    struct bucket_t *_buckets; // 8字节
    mask_t _mask; // 4 字节
    mask_t _occupied; // 4字节

public:
    struct bucket_t *buckets(); // 数组
    mask_t mask();
    mask_t occupied();
    mask_t capacity();
    bool isConstantEmptyCache();
    bool canBeFreed();
    // 省略其他方法
};
```

### `bucket_t`数据结构

```c++
// objc-runtime-new.h （OC 2.0）
struct bucket_t {
private:
    // IMP-first is better for arm64e ptrauth and no worse for arm64.
    // SEL-first is better for armv7* and i386 and x86_64.
#if __arm64__
    MethodCacheIMP _imp;
    cache_key_t _key;
#else
    cache_key_t _key;
    MethodCacheIMP _imp;
#endif

public:
    inline cache_key_t key() const { return _key; }
    inline IMP imp() const { return (IMP)_imp; }
    inline void setKey(cache_key_t newKey) { _key = newKey; }
    inline void setImp(IMP newImp) { _imp = newImp; }

    void set(cache_key_t newKey, IMP newImp);
};

#if __LP64__
typedef uint32_t mask_t;  // x86_64 & arm64 asm are less efficient with 16-bits
#else
typedef uint16_t mask_t;
#endif
```

### `class_data_bits_t`数据结构

```c++
// objc-runtime-new.h （OC 2.0）
struct class_data_bits_t {
    // Values are the FAST_ flags above.
    uintptr_t bits;
private:
    bool getBit(uintptr_t bit){
        return bits & bit;
    }
public:

    class_rw_t* data() {
        return (class_rw_t *)(bits & FAST_DATA_MASK);
    }
    void setData(class_rw_t *newData)
    {
        assert(!data()  ||  (newData->flags & (RW_REALIZING | RW_FUTURE)));
        // Set during realization or construction only. No locking needed.
        // Use a store-release fence because there may be concurrent
        // readers of data and data's contents.
        uintptr_t newBits = (bits & ~FAST_DATA_MASK) | (uintptr_t)newData;
        atomic_thread_fence(memory_order_release);
        bits = newBits;
    }
    // 省略部分函数
}
```

这个结构体中的成员和 `isa_t` 结构体相同，都是通过一个 64 位的` bits` 储存信息
通过 `data() `和 `setData()` 可知，class_data_bits_t 其实是对  `class_data_bits  `进行了包装

### `class_rw_t`数据结构

```c++
// objc-runtime-new.h （OC 2.0
struct class_rw_t {
    // Be warned that Symbolication knows the layout of this structure.
    uint32_t flags;
    uint32_t version;

    const class_ro_t *ro;

    method_array_t methods;
    property_array_t properties;
    protocol_array_t protocols;

    Class firstSubclass;
    Class nextSiblingClass;
    // 省略部分成员变量和方法
}
```
### `class_ro_t`数据结构
```c++
// objc-runtime-new.h （OC 2.0
struct class_ro_t {
    uint32_t flags;
    uint32_t instanceStart;
    uint32_t instanceSize;
#ifdef __LP64__
    uint32_t reserved;
#endif

    const uint8_t * ivarLayout;
    
    const char * name;
    method_list_t * baseMethodList;
    protocol_list_t * baseProtocols;
    const ivar_list_t * ivars;

    const uint8_t * weakIvarLayout;
    property_list_t *baseProperties;

    method_list_t *baseMethods() const {
        return baseMethodList;
    }
};
```
### `method_t`数据结构
```c++
// objc-runtime-new.h （OC 2.0
struct method_t {
    SEL name;
    const char *types;
    MethodListIMP imp;

    struct SortBySELAddress :
        public std::binary_function<const method_t&,
                                    const method_t&, bool>
    {
        bool operator() (const method_t& lhs,
                         const method_t& rhs)
        { return lhs.name < rhs.name; }
    };
};
```
## ✅ 画图总结

### `objc_class`结构图
![image](https://user-images.githubusercontent.com/9129983/195493165-b02a1f4e-c75d-4370-8d84-a09856c7b68c.png)

### 整体数据结构图
![image](https://user-images.githubusercontent.com/9129983/195488195-a3ad4289-f83e-43f6-85de-698d924a217e.png)

* `objc_object` 结构体中只有一个 `isa_t` 类型的成员变量`isa`
* `objc_class` 继承自`objc_object`  
    * 所以有一个成员变量`isa`
    * 成员变量 `superclass` 指向了该类的父类
    * 成员变量 `cache` 中缓存了最近调用过的方法
    * 成员变量 `bits` 它是 `class_data_bits_t` 这种数据结构。主要包含类的一些基本信息，比如说：
        * 我们为这个类定义的成员变量、属性、方法列表
        * 包括通过分类添加的成员列表、方法列表、属性等信息都保存在这个数据结构当中
* `class_data_bits_t` 其实是对`class_rw_t`的封装
* `class_rw_t` 又包含了`class_ro_t`, `methods`…

