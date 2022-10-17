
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

* 其实，在ARM64架构之前`isa`就是一个普通的指针，存储着Class、Meta-Class对象的内存地址。
* 从ARM64架构开始才对`isa进行了优化`，变成了现在的共用体（`union`）结构，并**使用`位域来存储`更多的信息， 使用`位运算来获取`信息**，占用8个字节的内存。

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
这个 union 占用64位（即8个字节的）内存。
`isa_t `中定义了三个语义相关的成员 `bits`、`cls` 和 `struct { ISA_BITFIELD }`，同一时刻只有一个成员能使用这8个字节的内存。
* **bits字段** 是一个 8 字节简单无符号长整形，主要用于引用计数位域的初始化和算术运算、魔术值初始化等
* **cls字段** 由位域 `shiftcls : 44` 表示
* **struct { ISA_BITFIELD }** 这个成员在 64位的空间中定义了多个位域，充分利用了这8个字节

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

因为 ObjC 的 runtime 只能在 Mac OS 下才能编译，所以文章中的代码都是在 Mac OS，也就是 x86_64 架构下运行的，我们就以 `__x86_64__` 为例进行分析。为了方便理解，我们直接把`struct { ISA_BITFIELD }` 写成如下：

```c++
struct {
    uintptr_t nonpointer        : 1;
    uintptr_t has_assoc         : 1;
    uintptr_t has_cxx_dtor      : 1;
    uintptr_t shiftcls          : 44;
    uintptr_t magic             : 6;
    uintptr_t weakly_referenced : 1;
    uintptr_t deallocating      : 1;
    uintptr_t has_sidetable_rc  : 1;
    uintptr_t extra_rc          : 8;
};
// 成员后面的数字1，44，6... 表示的就是位域
// 其实就是占的位数，总数加起来是64位（即8个字节）
```

* 成员 `nonpointer`：用于区分是否是优化后的isa
    * 如果nonpointer为0表示未优化（isa 中仅保存Class 类型的指针）
    * 如果为1表示已优化，使用位域来存储更多的信息 （isa 中保存的是 uintptr_t bits，Runtime会对这 64位的 bits进行配置）

* 成员  `has_assoc `：用于表示是否设置过关联对象，如果没有关联对象，会更快地释放内存。（0表示没有，1表示有）
* 成员 `has_cxx_dtor`：用于表示是否有C++的析构函数（.cxx_destruct），如果有析构函数则需要执行析构逻辑，如果没有,会更快地释放内存
* 成员 `shiftcls` ：用于存储Class、Meta-Class对象的内存地址信息（原来老版本中未优化的isa 做的事情）
* 成员`magic`： 用于在调试时区分对象是否**未完成**初始化
* 成员`weakly_referenced`： 用于表示是否被弱引用指向过，如果没有，会更快地释放内存
* 成员`deallocating`：  用于表示对象是否正在释放
* 成员`has_sidetable_rc`：  用于表示是否要将对象的引用计数存储在 SideTable  散列表中，如果has_sidetable_rc为1，说明对象的引用计数过大，无法存储在isa中了，此时引用计数就会存储在一个 SideTable  散列表中
* 成员`extra_rc`： 用于存储对象的引用计数（存储的值是引用计数器-1，如果引用计数器为 10，该值就为 9），我们可以看到extra_rc的位域是8， 表示如果引用数器的值能够用 8个二进制位存储是，会直接存储在 extra_rc 里，如果超过了8个二进制位，就会存储在SideTable 中 
 
疑问？？？？（如果对象的引用计数为10，那么 extra_rc 为 9。如果引用计数大于 10 则需要使用 has_sidetable_rc）

关于SideTable散列表 ？？？？

Runtime会对isa的 64 位的 bits 进行如下配置：
![image](https://user-images.githubusercontent.com/9129983/196076744-32888f14-5b2f-41ad-b514-e303697b699f.png)

## isa 的初始化
我们可以通过 isa 初始化的方法 ` initIsa(...) ` 来初步了解这 64 位的 bits 的作用：
```c++
// objc-object.h
inline void 
objc_object::initClassIsa(Class cls)
{
    if (DisableNonpointerIsa  ||  cls->instancesRequireRawIsa()) {
        initIsa(cls, false/*not nonpointer*/, false);
    } else {
        initIsa(cls, true/*nonpointer*/, false);
    }
}

inline void 
objc_object::initInstanceIsa(Class cls, bool hasCxxDtor)
{
    // 省略ASSERT
    initIsa(cls, true, hasCxxDtor);
}

inline void 
objc_object::initIsa(Class cls)
{
    initIsa(cls, false, false);
}

// 对方法内 assert断言代码做了删减
inline void 
objc_object::initIsa(Class cls, bool nonpointer, bool hasCxxDtor) 
{ 
    if (!nonpointer) {
        isa = isa_t((uintptr_t)cls);
    } else {
        isa_t newisa(0);

#if SUPPORT_INDEXED_ISA
        ASSERT(cls->classArrayIndex() > 0);
        newisa.bits = ISA_INDEX_MAGIC_VALUE;
        // isa.magic is part of ISA_MAGIC_VALUE
        // isa.nonpointer is part of ISA_MAGIC_VALUE
        newisa.has_cxx_dtor = hasCxxDtor;
        newisa.indexcls = (uintptr_t)cls->classArrayIndex();
#else
        newisa.bits = ISA_MAGIC_VALUE;
        // isa.magic is part of ISA_MAGIC_VALUE
        // isa.nonpointer is part of ISA_MAGIC_VALUE
        newisa.has_cxx_dtor = hasCxxDtor;
        newisa.shiftcls = (uintptr_t)cls >> 3;
#endif
        isa = newisa;
    }
}
```

看下关于 `SUPPORT_INDEXED_ISA` 这个宏的定义：
```
#if __ARM_ARCH_7K__ >= 2  ||  (__arm64__ && !__LP64__)
#   define SUPPORT_INDEXED_ISA 1
#else
#   define SUPPORT_INDEXED_ISA 0
#endif
```

这个 `ARM_ARCH_7K` 应该是对watchOS的一种处理，感兴趣朋友可以搜一下。我们直接看  `SUPPORT_INDEXED_ISA ` 为 0的情况，即：
```c++
//  isa_t的共用体中成员bits 赋值为 ISA_MAGIC_VALUE
newisa.bits = ISA_MAGIC_VALUE;
newisa.has_cxx_dtor = hasCxxDtor;
newisa.shiftcls = (uintptr_t)cls >> 3;

// ISA_MAGIC_VALUE 的值
#define ISA_MAGIC_VALUE 0x001d800000000001ULL
// 0x 表示十六进制前缀
// ULL后缀表示 unsigned long long
// 默认情况下，C语言中的整型变量都是有符号的，也就是说最左位保留为符号位。
// 若要告诉编译器变量没有符号位，需要把它声明成unsigned类型。
```

无符号整数主要用于系统编程和底层与机器相关的应用。 [更多内容可以看文章-十六进制数后跟L/U/UL解析]([https://blog.csdn.net/slj_win/article/details/53422465](https://blog.csdn.net/slj_win/article/details/53422465)
)

将 `0x001d800000000001ULL` 转换成二进制如下：
```
0b 0000 0000 0001  1101 1000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0000 0001
```
`ISA_MAGIC_VALUE` 赋值完之后，布局图如下，看一下哪些属性对应的位被这行代码初始化了（标记为红色）：
![image](https://user-images.githubusercontent.com/9129983/196078336-f6f58b55-18e0-4530-9350-0d6357876fb2.png)

在使用 `ISA_MAGIC_VALUE` 设置 `struct { ... }`结构体之后，实际上只是设置了 `nonpointer` 和 `magic` 这两部分的值。

接着 `newisa.has_cxx_dtor = hasCxxDtor;` 赋值完之后，布局如下：
![image](https://user-images.githubusercontent.com/9129983/196078498-3771ad50-e012-49ff-bff9-0c7bea626664.png)

最后 `newisa.shiftcls = (uintptr_t)cls >> 3; `  将当前对象对应的类指针cls 存入 `shiftcls`中

### cls是怎么存储到 shiftcls中的 ？

打个断点：
![image](https://user-images.githubusercontent.com/9129983/196134884-b593ec55-afce-4b73-9847-7bace4123bf2.png)
LLDB输出信息如下：

```c
(lldb) p/t 8303511812964353 // 输出 bits 二进制
(long) $4 = 0b0000000000011101100000000000000000000000000000000000000000000001
(lldb) p/t (uintptr_t)cls   // 输出 cls 指针二进制
(uintptr_t) $5 = 0b0000000000000000000000000000000100000000010001110100000000111000
(lldb) p/t (uintptr_t)cls >> 3  // 右移三位
(uintptr_t) $6 = 0b0000000000000000000000000000000000100000000010001110100000000111
```
可以看到未给`shiftcls` 赋值前，二进制的`bits`中从右往左数 3到46位都是0
![image](https://user-images.githubusercontent.com/9129983/196136380-2a9f49e1-4be7-47d1-94d4-4f4e952b392a.png)

**为什么要将 cls 的地址右移三位再存入 shiftcls ？？**

右移三位的主要原因是:

在 OC 中，类的指针是按照**字节(8 bytes)**对齐的，也就是说类的指针cls的地址转化成十进制后必须是8的倍数；
类的指针cls的地址转化成二进制后，最后三位都是0（其指针后三位都是没有意义的 0），所以可以右移三位来节省位的使用，用节省下来的空间存储一些其他信息。

让断点往下走一步，给shiftcls赋值完后如下图：
![image](https://user-images.githubusercontent.com/9129983/196138554-e21c03da-0c46-47f0-8cf7-69b6b9de6790.png)
LLDB输出信息如下：
```c
(lldb) p/t 8303516112601145 // 将 bits 转为二进制
(long) $8 = 0b0000000000011101100000000000000100000000010001110100000000111001
```

可以看到，给shiftcls赋值完的 bits 中3到46位正好是之前 **cls 指针右移三位的内容**，转换过程如下图：
![image](https://user-images.githubusercontent.com/9129983/196139201-fbb82a9a-7721-4b1b-9300-664a451cf915.png)
至此，`cls`指针地址已经存至 `isa_t` 的`shiftcls`中。

## ISA() 方法
```
union isa_t {
    isa_t() { }
    isa_t(uintptr_t value) : bits(value) { }

    Class cls;
    uintptr_t bits;
    // 这个结构体和位域的目的是为了增加代码可读性，并没有实际的代码赋值、运算操作
    // 真正参与赋值、运算操作的都是uintptr_t bits;
    // 通过位域可知占了64位，即8个字节
    struct {
       uintptr_t nonpointer        : 1;
       uintptr_t has_assoc         : 1;
       uintptr_t has_cxx_dtor      : 1;
       uintptr_t shiftcls          : 44;
       uintptr_t magic             : 6;
       uintptr_t weakly_referenced : 1;
       uintptr_t deallocating      : 1;
       uintptr_t has_sidetable_rc  : 1;
       uintptr_t extra_rc          : 8;
    };
};
```

因为**优化后的isa是一个isa_t共用体，cls类的指针地址**按照位域**保存到了isa_t共用体下bits的3-46位，所以需要提供一个方法来获取cls类的指针地址，这个方法就是ISA()

```c++
#define ISA_MASK 0x00007ffffffffff8ULL
#if SUPPORT_NONPOINTER_ISA  // 必须是优化后的isa

inline Class 
objc_object::ISA() 
{
#if SUPPORT_INDEXED_ISA
    // ... 省略不用关心
#else
    // 这里的isa就是objc_object结构体下的成员变量 isa_t isa;
    // bits就是isa_t共用体下的成员变量 uintptr_t bits;
    // 和ISA_MASK进行位运算（与运算）之后就拿到cls类的指针地址
    return (Class)(isa.bits & ISA_MASK);
#endif
}
// ...省略部分代码
// SUPPORT_NONPOINTER_ISA
#else
// not SUPPORT_NONPOINTER_ISA
// ...省略部分代码
// not SUPPORT_NONPOINTER_ISA
#endif
```
关于[位运算的知识](https://github.com/kepuna/Study/wiki/%E4%BD%8D%E8%BF%90%E7%AE%97)可以看这里。


