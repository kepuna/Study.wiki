
通过[Runtime数据结构篇](https://github.com/kepuna/Study/wiki/objc%E6%BA%90%E7%A0%81-Runtime%E6%95%B0%E6%8D%AE%E7%BB%93%E6%9E%84)知道 `objc_object` 只有一个成员变量`isa`:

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

* 其实，在ARM64架构之前`isa`就是一个普通的指针，存储着Class、Meta-Class对象的内存地址
* 从ARM64架构开始才对`isa进行了优化`，变成了现在的共用体（`union`）结构，并**使用`位域来存储`更多的信息， 使用`位运算来获取`信息**。

## 苹果为什么要优化isa ?

比如:

在之前的32位架构中，指针型的isa 使用32个（0、1）来存储 Class对象的内存地址；
当升级到64位架构时，假设仍然只需要32个（0、1）来存储 Class对象的内存地址，那么剩下的32位空间就浪费了。所以在64位架构中，苹果对isa做了优化，64位空间中一部分拿来存储Class对象的内存地址， 一部分用来存放一些其他内容，将空间充分的利用起来，达到了节省内存的作用。

## isa_t 共用体数据结构 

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

## 宏定义 `ISA_BITFIELD `

```c
# if __arm64__
#   define ISA_MASK        0x0000000ffffffff8ULL
#   define ISA_MAGIC_MASK  0x000003f000000001ULL
#   define ISA_MAGIC_VALUE 0x000001a000000001ULL
#   define ISA_BITFIELD                                                      \
      uintptr_t nonpointer        : 1;                                       \
      uintptr_t has_assoc         : 1;                                       \
      uintptr_t has_cxx_dtor      : 1;                                       \
      uintptr_t shiftcls          : 33; /*MACH_VM_MAX_ADDRESS 0x1000000000*/ \
      uintptr_t magic             : 6;                                       \
      uintptr_t weakly_referenced : 1;                                       \
      uintptr_t deallocating      : 1;                                       \
      uintptr_t has_sidetable_rc  : 1;                                       \
      uintptr_t extra_rc          : 19
#   define RC_ONE   (1ULL<<45)
#   define RC_HALF  (1ULL<<18)

# elif __x86_64__
#   define ISA_MASK        0x00007ffffffffff8ULL
#   define ISA_MAGIC_MASK  0x001f800000000001ULL
#   define ISA_MAGIC_VALUE 0x001d800000000001ULL
#   define ISA_BITFIELD                                                        \
      uintptr_t nonpointer        : 1;                                         \
      uintptr_t has_assoc         : 1;                                         \
      uintptr_t has_cxx_dtor      : 1;                                         \
      uintptr_t shiftcls          : 44; /*MACH_VM_MAX_ADDRESS 0x7fffffe00000*/ \
      uintptr_t magic             : 6;                                         \
      uintptr_t weakly_referenced : 1;                                         \
      uintptr_t deallocating      : 1;                                         \
      uintptr_t has_sidetable_rc  : 1;                                         \
      uintptr_t extra_rc          : 8
#   define RC_ONE   (1ULL<<56)
#   define RC_HALF  (1ULL<<7)

# else
#   error unknown architecture for packed isa
# endif

// SUPPORT_PACKED_ISA
#endif
```
根据上面的判断可知 在 `X86_64 `架构 和 `ARM64` 架构下内存布局有所不同， 但是每个成员和其代表的含义都是相同。

因为 ObjC 的 runtime 只能在 Mac OS 下才能编译，所以文章中的代码都是在 Mac OS，也就是 x86_64 架构下运行的，我们就以 `__x86_64__` 为例进行分析。

