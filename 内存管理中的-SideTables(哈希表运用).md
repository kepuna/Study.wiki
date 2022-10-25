

在了解weak的原理之前，需要先了解几个重要的数据结构

* SideTables
* SideTable
* weak_table
* weak_entry_t

## ✅ StripedMap模板类

SideTabls 实质类型为模板类型StripedMap  来看StripedMap模板类的定义：
<img width="974" alt="CC656163-0D24-4578-B4FE-37DD3ADE0C0F" src="https://user-images.githubusercontent.com/9129983/197709841-62621ef8-dd1c-4797-a629-866bd9942b2b.png">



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
referrers这个哈希表