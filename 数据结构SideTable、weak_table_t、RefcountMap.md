
内存管理中这几个重要数据结构 SideTable、weak_table_t、RefcountMap、weak_entry_t 需要了解。

* StripedMap
* SideTable
* StripedMap
* RefcountMap
* weak_table
* weak_entry_t

## ✅ StripedMap的数据结构
```c++
// objc4-750/objc-private.h
enum { CacheLineSize = 64 };
// StripedMap<T> is a map of void* -> T, sized appropriately 
// for cache-friendly lock striping. 
// For example, this may be used as StripedMap<spinlock_t>
// or as StripedMap<SomeStruct> where SomeStruct stores a spin lock.

// StripedMap模板类
template<typename T>
class StripedMap {
#if TARGET_OS_IPHONE && !TARGET_OS_SIMULATOR // iPhone真机设备，非模拟器
    enum { StripeCount = 8 };
#else
    enum { StripeCount = 64 };
#endif
    struct PaddedT {
        T value alignas(CacheLineSize);
    };
    PaddedT array[StripeCount];
    static unsigned int indexForPointer(const void *p) {
        uintptr_t addr = reinterpret_cast<uintptr_t>(p);
        return ((addr >> 4) ^ (addr >> 9)) % StripeCount;
    }
 public:
    T& operator[] (const void *p) { 
        return array[indexForPointer(p)].value; 
    }
    const T& operator[] (const void *p) const { 
        return const_cast<StripedMap<T>>(this)[p]; 
    }
    // Shortcuts for StripedMaps of locks.
    // …省略代码不用关心
    
#if DEBUG
   // ...
#else
    constexpr StripedMap() {}
#endif
};
```
通过上面的数据结构可知 `StripedMap` 其实就是一个哈希表，之前说过哈希表本质可以理解成一个数组,  哈希表中存放的元素是泛型T，自然可以存放 `SideTable` 类型的数据.通过上面代码可知在iOS设备上`StripedMap`哈希表的容量是8.


## ✅ SideTable结构体
SideTable 主要存放了OC对象的引用计数和弱引用相关信息。

```c++
// objc4-750/NSObject.mm
struct SideTable {
    spinlock_t slock; // 自旋锁，防止多线程访问冲突
    RefcountMap refcnts; // 引用计数哈希表
    weak_table_t weak_table; // 一个全局的弱引用哈希表
    SideTable() {
        memset(&weak_table, 0, sizeof(weak_table));
    }
    ~SideTable() {
        _objc_fatal("Do not delete SideTable.");
    }
    void lock() { slock.lock(); }
    void unlock() { slock.unlock(); }
    void forceReset() { slock.forceReset(); }
    // Address-ordered lock discipline for a pair of side tables.
    template<HaveOld, HaveNew>
    static void lockTwo(SideTable *lock1, SideTable *lock2);
    template<HaveOld, HaveNew>
    static void unlockTwo(SideTable *lock1, SideTable *lock2);
};

// ... 省略部分代码

// alignas 做内存对齐的
// alignas(8) 按照8字节对齐
// alignas(16) 按照16字节对齐
// alignas(Person) 比如Person类型的对象占用10个字节，那就按照10字节对齐
// alignas(StripedMap<SideTable>) 同理
alignas(StripedMap<SideTable>) static uint8_t 
    SideTableBuf[sizeof(StripedMap<SideTable>)];

static void SideTableInit() {
    new (SideTableBuf) StripedMap<SideTable>();
}

// 函数SideTables()
static StripedMap<SideTable>& SideTables() {
    return *reinterpret_cast<StripedMap<SideTable>*>(SideTableBuf);
}
```

* 上面通过`SideTableInit()` 函数初始化了一个`StripedMap`哈希表，这是一个全局的哈希表，它里面存放的是一个个` SideTable`类型的元素.

* 通过 `SideTables( )` 函数可以拿到这个全局的哈希表所占的那块内存区域
    * reinterpret_cast<StripedMap<SideTable>*>(SideTableBuf) 拿到的是一个指针
    * *reinterpret_cast<...>(XXX) 是拿到指针指向的那块内存空间，所以返回值类型要写成StripedMap<SideTable>&
    * 这里StripedMap<SideTable>& 就相当于返回那块内存空间



## ✅ SideTables这个哈希表
<img width="812" alt="image" src="https://user-images.githubusercontent.com/9129983/197707131-82618a0d-a788-4ecf-afc1-a3d9dba7941d.png">
```c++
// NSObject.mm 
static StripedMap<SideTable>& SideTables() {
    return *reinterpret_cast<StripedMap<SideTable>*>(SideTableBuf);
}
```
## ✅ SideTable结构体
SideTable 主要存放了OC对象的引用计数和弱引用相关信息。

```c++
struct SideTable {
    spinlock_t slock; // 自旋锁，防止多线程访问冲突
    RefcountMap refcnts; // 引用计数哈希表
    weak_table_t weak_table; // 一个全局的弱引用哈希表
    SideTable() {
        memset(&weak_table, 0, sizeof(weak_table));
    }
    ~SideTable() {
        _objc_fatal("Do not delete SideTable.");
    }
    void lock() { slock.lock(); }
    void unlock() { slock.unlock(); }
    void forceReset() { slock.forceReset(); }
    // Address-ordered lock discipline for a pair of side tables.
    template<HaveOld, HaveNew>
    static void lockTwo(SideTable *lock1, SideTable *lock2);
    template<HaveOld, HaveNew>
    static void unlockTwo(SideTable *lock1, SideTable *lock2);
};
```
### 1、spinlock_t slock

`spinlock_t`是一个`uint32_t`类型的非公平的自旋锁。所谓非公平，就是说获得锁的顺序和申请锁的顺序无关。就是说，第一个申请锁的线程有可能最后一个获得到该锁，或刚获得锁的线程会再次立刻获得到该锁，造成饥饿等待。 同时，在OC中`_os_unfair_lock_opaque`也记录了获取它的线程信息，只有获得该锁的线程才能够解开这把锁。
```c++
typedef struct os_unfair_lock_s {
	uint32_t _os_unfair_lock_opaque;
} os_unfair_lock, *os_unfair_lock_t;
```
关于自旋锁的实现，苹果并未公布，但是大体上应该是通过操作`_os_unfair_lock_opaque` 这个`uint32_t`的值，当大于0时，锁可用，当等于或小于0时，需要锁等待。

### 2、RefcountMap refcnts
refcnts 用来存储OC对象的引用计数信息。它是一个RefcountMap类型的 HashMap: 这个HashMap 的  key 是**对象的地址**， value 是**对象的引用计数**。
当OC对象的引用计数变为0时，会自动将相关的信息从HashMap中剔除。RefcountMap的定义如下：
```c++
// RefcountMap disguises its pointers because we 
// don't want the table to act as a root for `leaks`.
// RefcountMap 伪装它的指针，因为我们不希望该table成为 '内存泄漏' 的根源
//   实质上是模板类型objc::DenseMap
// 模板的三个类型参数DisguisedPtr<objc_object>，size_t, true 
// 分别表示DenseMap的hash key类型，value类型，是否需要在value==0的时候自动释放掉响应的hash节点，这里是true
typedef objc::DenseMap<DisguisedPtr<objc_object>,size_t,true> RefcountMap;
```
### 3、weak_table_t weak_table

```c++
/**
 * The global weak references table. Stores object ids as keys,
 * and weak_entry_t structs as their values. 全局弱引用表
 */
//objc-weak.h 
// 明显的哈希表结构
struct weak_table_t {
    weak_entry_t *weak_entries; 
    size_t    num_entries;
    uintptr_t mask; 
    uintptr_t max_hash_displacement;
};
```
`weak_table_t`这个结构体中通过来`weak_entries`这个哈希表存储每个对象的弱引用信息。

* 哈希表的 key 是 对象的地址 
* value 是一个个hash节点（即 weak_entry_t类型的结构体）
* num_entries 表示weak_entries这个哈希表中当前元素的个数
* mask 是用来进行哈希函数计算，得到索引用的， mask的值就是哈希表的容量减1
* max_hash_displacement 表示可能发生的哈希冲突的最大次数，用于判断是否出现了逻辑错误（哈希表中的哈希冲突次数绝不会超过该值）

**🤔️ 为什么不用SideTables直接包含自旋锁、引用计数表、弱引用表呢？**

这是因为在众多线程同时访问这个 `SideTable` 表的时候，为了保证数据安全，需要给其加上自旋锁。如果只有一张 `SideTable` 的表，那么所有数据访问都会出一个进一个，单线程进行，非常影响效率。虽然自旋锁已经是效率非常高的锁，这会带来非常不好的用户体验。针对这种情况，将一张 `SideTable` 分为多张表的 `SideTables`，再各自加锁保证数据的安全，这样就增加了并发量，提高了数据访问的效率。这就是为什么一个 `SideTables` 下涵盖众多 `SideTable` 表的原因。

* 自旋锁适用于小型数据、耗时很少的操作，速度很快。

## ✅ weak_entry_t结构体

```c++
//objc-weak.h 
struct weak_entry_t {
    DisguisedPtr<objc_object> referent;
    union {
        struct {
            weak_referrer_t *referrers;  // 明显的哈希表结构
            uintptr_t        out_of_line_ness : 2;
            uintptr_t        num_refs : PTR_MINUS_2;
            uintptr_t        mask;
            uintptr_t        max_hash_displacement;
        };
        struct {
            // out_of_line_ness field is low bits of inline_referrers[1]
            weak_referrer_t  inline_referrers[WEAK_INLINE_COUNT];
        };
    };
    bool out_of_line() {
        return (out_of_line_ness == REFERRERS_OUT_OF_LINE);
    }
    weak_entry_t& operator=(const weak_entry_t& other) {
        memcpy(this, &other, sizeof(other));
        return *this;
    }
    weak_entry_t(objc_object *newReferent, objc_object **newReferrer)
        : referent(newReferent)
    {
        inline_referrers[0] = newReferrer;
        for (int i = 1; i < WEAK_INLINE_COUNT; i++) {
            inline_referrers[i] = nil;
        }
    }
};
```

## ✅ weak_entry_t的设计

`weak_entry_t `有一个巧妙的设计，即如果一个对象对应的弱引用数目较少的话(<=`WEAK_INLINE_COUNT`，runtime底层这个值设置为4)，则其弱引用会被依次保存到一个`inline_referrers`数组里。这个`inline_referrers`数组的内存会在`weak_entry_t`初始化的时候一并分配好，而不是需要用到的时候再去申请新的内存空间，从而达到提到运行效率的目的。

此外，union中的两个struct是共享同一块内存的，如果不使用`inline_referrers`数组，而直接使用`referrers`哈希表的方式来实现，那么`num_refs`，`mask`和`max_hash_displacement`这些变量都需要单独的存储空间，会使用更多的内存。综上，使用`inline_referrers`数组在节约一定内存空间的同时还相对提高了运行效率。

`out_of_line_ness`占用的是`inline_referrers[1]`最低两位的空间，也是`weak_entry_t`当前使用inline数组还是outline数组(也就是`referrers`哈希表的实现)的标记位。由于`DisguisedPtr`的最低两个bit保证是00或者11(DisguisedPtr的实现此处不需要了解，不影响对于`weak_entry_t`的理解)，所以如果`out_of_line_ness`不是0的话，也就意味着`weak_entry_t`已经不再使用inline数组。这一点从`out_of_line()`函数的实现可以得到证实，需要判断`out_of_line_ness`的值等于`REFERRERS_OUT_OF_LINE`。`REFERRERS_OUT_OF_LINE`在runtime底层中被设置为2，可以被两个bit来存储表示。

对`weak_entry_t`主要操作的函数是`grow_refs_and_insert(xxx)`和`append_referrer(xxx)`两个

* `append_referrer`函数首先处理`weak_entry_t`还在使用inline数组的情况。首先尝试像inline数组中插入一个新的弱引用，如果inline数组已满，那就创建一个`WEAK_INLINE_COUNT`大小的新数组，改用outline的方式，将inline数组中的元素依次拷贝过来。
* 函数的后半部分处理使用outline数组(也就是`referrers`哈希表)的情况，如果`referrers`哈希表的使用率在75%及以上时，就会调用`grow_refs_and_insert`函数对哈希表进行扩容，并且插入新的弱引用。否则就直接进行hash运算插入，过程和`weak_table_t`的插入过程基本相同。

## ✅ 引用计数RefcountMap

关于引用计数RefcountMap的详情，看[引用计数机制](https://github.com/kepuna/Study/wiki/%E5%BC%95%E7%94%A8%E8%AE%A1%E6%95%B0%E8%A1%A8%E6%9C%BA%E5%88%B6) 这篇文章。

## ✅ 弱引用表weak_table

关于弱引用表weak_table的详情，看[weak弱引用原理](https://github.com/kepuna/Study/wiki/weak%E5%8E%9F%E7%90%86) 这篇文章。

 