通过[Runtime常见数据结构篇](https://github.com/kepuna/Study/wiki/objc%E6%BA%90%E7%A0%81-Runtime%E6%95%B0%E6%8D%AE%E7%BB%93%E6%9E%84)知道了 `objc_class` 下的成员变量`cache_t cache`，它的主要作用是将我们调用过得方法缓存到当前的类对象的 `cache_t` 结构体中，提高方法查找速度，不用每次从 `class_data_bits_t bits;` 中进行遍历查找, `cache`帮我们更快的找到**方法地址**进行方法调用。

[基于objc4-750源码](https://opensource.apple.com/source/objc4/objc4-750/)

```c++
// objc-runtime-new.h
struct objc_class : objc_object {
    // Class ISA;
    Class superclass;
    cache_t cache;     
    class_data_bits_t bits;  
   // ......
}
```

## ✅ `cache_t `结构体

```c++
// objc-runtime-new.h
struct cache_t {
    // 省略部分代码...
    struct bucket_t *_buckets; // 8字节 （arm64下指针占8个字节）
    mask_t _mask; // 4 字节
    mask_t _occupied; // 4字节

public:
    struct bucket_t *buckets(); // 数组
    mask_t mask();
    mask_t occupied();
    void incrementOccupied();
    void setBucketsAndMask(struct bucket_t *newBuckets, mask_t newMask);
    void initializeToEmpty();

    mask_t capacity();
    bool isConstantEmptyCache();
    bool canBeFreed();

    static size_t bytesForCapacity(uint32_t cap);
    static struct bucket_t * endMarker(struct bucket_t *b, uint32_t cap);

    void expand();
    void reallocate(mask_t oldCapacity, mask_t newCapacity);
    struct bucket_t * find(cache_key_t key, id receiver);

    static void bad_cache(id receiver, SEL sel, Class isa) __attribute__((noreturn));
};
```

结构体中包含了3个成员变量，共占用16个字节，不足以缓存类中所有的的**属性和方法**， 所以，属性、方法等数据主要还是存储在`class_data_bits_t`中。

* 第一个成员 `*_buckets` 可**看成是一个哈希表** （`cache_key_t` 为key，`bucket_t` 为value的一个哈希表）用哈希表存储提高查找速度，是典型的空间换时间
* 第二个成员 `_mask`值（一个32位的int值），该值主要是用来**在哈希函数中计算索引值用的**，该值 = 哈希表容量 - 1 （即：总共可用来缓存的数量）
* 第三个成员 `_occupied`值（一个32位的int值），该值记录哈希表中元素的个数 （即：目前已经使用缓存的数量）

## ✅ `struct bucket_t  *_buckets`

```c++
// objc-runtime-new.h
struct bucket_t {
private:
#if __arm64__
    MethodCacheIMP _imp; // 对应的函数实现的内存地址
    cache_key_t _key; // 方法的SEL，也就是方法名
#else
    // 省略部分代码，因为做iOS开发，这里只考虑arm64的情况
#endif

public:
    inline cache_key_t key() const { return _key; }
    inline IMP imp() const { return (IMP)_imp; }
    inline void setKey(cache_key_t newKey) { _key = newKey; }
    inline void setImp(IMP newImp) { _imp = newImp; }

    void set(cache_key_t newKey, IMP newImp);
};
```
可见在`bucket_t` 结构体中**只有两个成员变量：** `_key` 和 `_imp`。

*  `_key`：缓存的是方法的SEL （由方法名name转换而成，作为缓存方法的关键字）
*  `_imp`：缓存的是方法的IMP  （MethodCacheIMP类型记录方法的指针）

通过 `bucket_t` 结构体可以知道 `cache_t` 中缓存的就是 `imp`和`SEL`，其实缓存的就是OC的方法。

## ✅ 关于`_buckets`这个哈希表，我们需要知道：

#### 1、哈希表的容量（必须是2的倍数）

```c++
// objc-cache.mm
/* Initial cache bucket count. INIT_CACHE_SIZE must be a power of two. */
// 初始化_buckets的容量，必须是2的n次方（容量必须是2的倍数）
enum {
    INIT_CACHE_SIZE_LOG2 = 2,
    INIT_CACHE_SIZE      = (1 << INIT_CACHE_SIZE_LOG2)
};

static void cache_fill_nolock(Class cls, SEL sel, IMP imp, id receiver)
{
    cacheUpdateLock.assertLocked();

    // 判断类是否已经初始化，还没有就直接返回了
    if (!cls->isInitialized()) return;

    // 因为有可能其他线程先进行了存储，所以需要再找查找一遍。
    // 在类里面是否可以找到sel，可以找到，说明方法已经缓存了，直接返回，如果没有，进入下面逻辑进行缓存写入
    if (cache_getImp(cls, sel)) return;

    // 通过类获取类的 cache 对象
    cache_t *cache = getCache(cls);
    // 根据方法名获取 cache_key_t 对象
    cache_key_t key = getKey(sel);

    // Use the cache as-is if it is less than 3/4 full
    mask_t newOccupied = cache->occupied() + 1;
    mask_t capacity = cache->capacity();
    
   /**
    缓存策略：
    1. 当缓存空间未开辟时，调用`reallocate`开辟缓存空间，初始空间为4.
    2. 当新计算出来的缓存数量未超过总缓存空间的3/4的时候，直接进行缓存。
    3. 当新计算出来的缓存数量超过总缓存空间的3/4的时候，进行扩容。
    */
    if (cache->isConstantEmptyCache()) {
        // Cache is read-only. Replace it.
        cache->reallocate(capacity, capacity ?: INIT_CACHE_SIZE);
    }
    else if (newOccupied <= capacity / 4 * 3) {
        // Cache is less than 3/4 full. Use it as-is.
    }
    else {
        // Cache is too full. Expand it.
        cache->expand();
    }

    // Scan for the first unused slot and insert there.
    // There is guaranteed to be an empty slot because the 
    // minimum size is 4 and we resized at 3/4 full.
    bucket_t *bucket = cache->find(key, receiver);
    if (bucket->key() == 0) cache->incrementOccupied();
    bucket->set(key, imp);
}

cache_t *getCache(Class cls) {
    return &cls->cache;
}

cache_key_t getKey(SEL sel) {
    return (cache_key_t)sel;
}

mask_t cache_t::capacity() {
    //获取缓存的容量，注意这里 + 1，原因是因为赋值的时候，用了容量 - 1。
    return mask() ? mask()+1 : 0; 
}

// 获取_mask的值
mask_t cache_t::mask() {
    return _mask; 
}
```
之后再扩容也是2的整数倍

```c++
// objc-cache.mm
void cache_t::expand(){
    cacheUpdateLock.assertLocked();
    
    uint32_t oldCapacity = capacity();
    uint32_t newCapacity = oldCapacity ? oldCapacity*2 : INIT_CACHE_SIZE;

    if ((uint32_t)(mask_t)newCapacity != newCapacity) {
        newCapacity = oldCapacity;
    }
    reallocate(oldCapacity, newCapacity);
}
```

#### 2、 _mask的值

```c++
// objc-cache.mm
void cache_t::reallocate(mask_t oldCapacity, mask_t newCapacity)
{
    bool freeOld = canBeFreed();

    bucket_t *oldBuckets = buckets();
    bucket_t *newBuckets = allocateBuckets(newCapacity);
    
    // 该函数里设置里_mask的值
    setBucketsAndMask(newBuckets, newCapacity - 1);
    
    if (freeOld) {
        cache_collect_free(oldBuckets, oldCapacity);
        cache_collect(false);
    }
}

// _mask 的值 = 哈希表容量 - 1
void cache_t::setBucketsAndMask(struct bucket_t *newBuckets, mask_t newMask) {
    mega_barrier();
    _buckets = newBuckets;
    mega_barrier();
    
    _mask = newMask; // 给cache_t的_mask成员赋值
    _occupied = 0; // 给cache_t的_occupied成员赋值
}
```
_mask这个值主要是用来**在哈希函数中计算索引值**用的。

#### 3、哈希函数

```c++
// objc-cache.mm

// Class points to cache. SEL is key. Cache buckets store SEL+IMP.
// Caches are never built in the dyld shared cache.

static inline mask_t cache_hash(cache_key_t key, mask_t mask) {
    return (mask_t)(key & mask);
}
```

**为什么 _mask的值要是 buckets哈希表的容量减1 ？**

这么设计是为了优化计算索引的方式。之前说过通过**哈希地址和哈希表的容量进行取模运算**可以得到一个索引值，但是通过取模的效率比较低。如果**保证哈希表的容量是2的n次方**，那么`2的n次方减1`之后得到的值，转换成二进制之后永远都是 `…11111`，我们再和这个数值进行 `&` 运算之后得到的值，就会永远小于数组的容量，所以这样可以高效的得到索引值。

#### 3、从哈希表中查询方法缓存

```c++
// objc-cache.mm
// 哈希表 `_buckets` 是 一个以 `cache_key_t` 为key，`bucket_t`为value的一个哈希表 
// find函数通过传入 key，然后获取到对应的value
// cache_key_t 为方法的SEL，也就是方法名
// receiver 为方法的接收者
bucket_t * cache_t::find(cache_key_t k, id receiver)
{
    assert(k != 0);

    bucket_t *b = buckets();
    mask_t m = mask();
    mask_t begin = cache_hash(k, m);
    mask_t i = begin;
    do {
        if (b[i].key() == 0  ||  b[i].key() == k) {
            return &b[i];
        }
    } while ((i = cache_next(i, m)) != begin);

    // hack
    Class cls = (Class)((uintptr_t)this - offsetof(objc_class, cache));
    cache_t::bad_cache(receiver, (SEL)k, cls);
}

#if __arm__  ||  __x86_64__  ||  __i386__
// objc_msgSend has few registers available.
// Cache scan increments and wraps at special end-marking bucket.
//objc_msgSend 几乎没有可用的寄存器。
// 高速缓存扫描增量和特殊端标记在桶中
#define CACHE_END_MARKER 1
static inline mask_t cache_next(mask_t i, mask_t mask) {
    return (i+1) & mask;
}

#elif __arm64__
// objc_msgSend has lots of registers available.
// Cache scan decrements. No end marker needed.
//objc_msgSend 可用的寄存器很多。
// 高速缓存扫描减少。 不需要结束标记。
#define CACHE_END_MARKER 0
static inline mask_t cache_next(mask_t i, mask_t mask) {
    return i ? i-1 : mask;
}
```

直接看`do…while`的代码，上面通过 `cache_hash` 哈希函数计算出一个i索引，当发生哈希冲突时 `cache_next` 方法将索引值减1，进行循环查找。

从代码可知`cache_next`方法, 在`arm64`下是通过i-1来得出i,  而在`arm`、`i386`、`x86_64`下是通过`(i + 1) & mask `得出的i， 我们只考虑arm64的情况。

#### 4、 key明明就是cache_key_t类型，为什么要说是SEL ？

**关于`_buckets`这个哈希表我们还需要知道：**
key就是SEL，也就是 @selector(xxx)，但是上面的代码中 key 明明就是 `cache_key_t`类型，为什么这里要说是SEL类型？

```c++
static void cache_fill_nolock(Class cls, SEL sel, IMP imp, id receiver) {
    // ...
    cache_t *cache = getCache(cls);
    cache_key_t key = getKey(sel); // 重点看这里
    // ...
    bucket_t *bucket = cache->find(key, receiver);
    if (bucket->key() == 0) cache->incrementOccupied();
    bucket->set(key, imp);
}

// SEL类型 强转成了 cache_key_t类型
cache_key_t getKey(SEL sel)  {
    return (cache_key_t)sel;
}
```
## ✅ 缓存查找原理

我们**调用过的方法**都缓存在`_buckets` 哈希表中，当查找缓存的时也是去这个哈希表中查找。比如：

调用 `Test类`下面的  `-(void)test;` 方法，当要查找方法缓存的时候，就会通过 cache_t 中的 `find(cache_key_t k, id receiver)` 函数去 `_buckets` 这个哈希表中查找。 根据`k`（也就是`@selector(test)`）获取到对应的 `bucket_t` 结构体， 然后拿到 `bucket_t` 中的`imp`，然后直接调用就可以了。

## ✅ 缓存写入原理

比如上面的`Test类`的`test`方法，当我们首次调用`test`后要放到缓存里面的时候，系统会通过 `@selector(test) & mask` 来生成一个索引，比如生成的索引为5，那么，就会**将方法缓存包转成`bucket_t` 结构体** ，存放到  `_buckets` 这个哈希表中索引为5的位置上。这样在取得时候，就可以精确的取出来了，那么索引5前面的位置怎么办？
前面的位置，系统会将 null 放进去，是不是很巧妙？加快了查找效率。上面这种做法其实是**空间换时间**的一种方法。

