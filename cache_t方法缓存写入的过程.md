上面知道了 方法实际是缓存在了 ` _buckets ` 这个成员里面， 那么，究竟是怎样一步步将方法缓存到 `_buckets`里的那 ？
下面来一点点探索， 先找到缓存的入口...

## ✅ 缓存写入过程的入口

**什么时候开始缓存写入的？**

通过objc4-750源码中 objc_cache.mm文件的注释，可以简要了解一个**缓存读和写的大致过程**。

![image](https://user-images.githubusercontent.com/9129983/196627720-9c469a24-0ced-4143-a479-2bcf8c7a0e21.png)

**缓存查找的过程**： 即在发送 `objc_msgSend` 时先去cache_t缓存中查找，如果找到已缓存的方法的imp， 直接调用，如果没有找到，则进行缓存写入操作。缓存查找的详细过程将在下一节分析，本节重点讲解缓存写入的过程。

**缓存写入的过程**： 主要objc_cache.mm文件注释中`Cache writers`部分。

通过`Cache writers`注释可知，`cache_fill` 这个函数是缓存写入的入口，并且**缓存写入过程是需要加锁来保证线程安全**的。

## ✅ 函数 cache_fill

```c++
mutex_t cacheUpdateLock;

void cache_fill(Class cls, SEL sel, IMP imp, id receiver)
{
#if !DEBUG_TASK_THREADS
    mutex_locker_t lock(cacheUpdateLock);
    cache_fill_nolock(cls, sel, imp, receiver);
#else
    _collecting_in_critical();
    return;
#endif
}
```
可见缓存写入主要通过：`cache_fill_nolock`函数实现的。

## ✅ 函数 cache_fill_nolock

```c++
static void cache_fill_nolock(Class cls, SEL sel, IMP imp, id receiver)
{
    cacheUpdateLock.assertLocked();

    // 判断类是否已经初始化，还没有就直接返回了
    if (!cls->isInitialized()) return;

    // 因为有可能其他线程先进行了存储，所以需要再找查找一遍。
    // 在类里面是否可以找到sel，可以找到，说明方法已经缓存了，直接返回，如果没有，进入下面逻辑进行缓存写入
    if (cache_getImp(cls, sel)) return;

    //  通过类获取类的 cache 对象
    cache_t *cache = getCache(cls);
  //  根据方法名 获取 cache_key_t 对象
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
```
## ✅ 缓存写入主要步骤

#### 第1步. 条件判断

* `if (!cls->isInitialized()) return;`如果类没有进行初始化操作，则不能进行缓存的操作
* `if (cache_getImp(cls, sel)) return;`因为有可能其它线程先进行了存储，所以需要再找查找一遍，如果可以找到缓存，则直接返回，不需要进行缓存的存储

#### 第2步. 从当前类获取cache成员 

* `cache_t *cache = getCache(cls);`和`cache_key_t key = getKey(sel);`分别为获取到类的`cache_t`对象和根据方法名获取到`cache_key_t`对象

#### 第3步 计算ocuppied 和获取capacity容量

* `mask_t newOccupied = cache->occupied() + 1;`和`mask_t capacity = cache->capacity();`分别为`cache`对象的`occupied`和`mask`在原基础上+1
* occupied()函数返回的是_occupied，即当前已经占用缓存空间大小。


#### 第4步 缓存容量的处理

* `if (cache->isConstantEmptyCache())`表示cache是只读的，此时，需要执行`cache->reallocate(capacity, capacity ?: INIT_CACHE_SIZE);`方法进行重新申请内存
* `else if (newOccupied <= capacity / 4 * 3)`没有超出哈希表3/4容量时，跳过直接进行下面缓存的操作
* 如果超出哈希表3/4容量时，需要执行`cache->expand();`进行哈希表扩容

#### 第5步 查找 bucket 以及赋值
```c++
bucket_t *bucket = cache->find(key, receiver);
// occupied 自动增加
if (bucket->key() == 0) cache->incrementOccupied();
// 写入哈希表
 bucket->set(key, imp);
```

通过上面对缓存的写入步骤有了大概了解，其中重点是第4、5步：
* cache 如何申请空间 `cache->reallocate(capacity, capacity ?: INIT_CACHE_SIZE)`
*  cache 如何扩容 `cache->expand() `
* cache 如何写入缓存` bucket_t *bucket = cache->find(key, receiver)`

接下来详细看看上面第4步和第5步做了什么 ？？？

#### 详细说明第4步 申请缓存空间的处理

申请缓存空间的 方法 ：`cache_t::reallocate`
```c++
void cache_t::reallocate(mask_t oldCapacity, mask_t newCapacity)
{
// 是否要释放旧的缓存空间
    bool freeOld = canBeFreed();
// 获取旧的缓存空间
    bucket_t *oldBuckets = buckets();
// 根据传入的newCapacity生成新的缓存空间，初始值为INIT_CACHE_SIZE 4字节
    bucket_t *newBuckets = allocateBuckets(newCapacity);
// 设置cache_t 中的几个属性
    setBucketsAndMask(newBuckets, newCapacity - 1);
    
    if (freeOld) {
// 释放旧的缓存空间，在新的缓存空间进行缓存
        cache_collect_free(oldBuckets, oldCapacity);
        cache_collect(false);
    }
}

void cache_t::setBucketsAndMask(struct bucket_t *newBuckets, mask_t newMask)
{
    mega_barrier();
    _buckets = newBuckets;
    mega_barrier();

    _mask = newMask;
    _occupied = 0;
}
```

#### 详细说明第4步 cache->expand() 扩容
```
void cache_t::expand()
{
    cacheUpdateLock.assertLocked();

    // 扩容后的容量会是旧容量的2倍
    uint32_t oldCapacity = capacity();
    uint32_t newCapacity = oldCapacity ? oldCapacity*2 : INIT_CACHE_SIZE;

    if ((uint32_t)(mask_t)newCapacity != newCapacity) {
        newCapacity = oldCapacity;
    }
    reallocate(oldCapacity, newCapacity);
}
```

该方法就是判断如果此时存储大于了缓存空间的3/4时，对缓存空间进行扩容，算法也比较简单粗暴，就是扩容到之前缓存空间的2倍，然后调用reallocate生成缓存空间

#### 详细解析第5步  查找bucket过程以及赋值

```c++
bucket_t *bucket = cache->find(key, receiver);
if (bucket->key() == 0) cache->incrementOccupied();
bucket->set(key, imp);
```
详细看一下
```c++
bucket_t * cache_t::find(cache_key_t k, id receiver)
{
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

void cache_t::incrementOccupied() 
{ 
// 在缓存里面没有找到的时候，这个时候要存到缓存里面，则已占用的空间需要增加
    _occupied++;
}

void bucket_t::set(cache_key_t newKey, IMP newImp)
{
    assert(_key == 0  ||  _key == newKey);
    _imp = newImp;
    
    if (_key != newKey) {
        mega_barrier();
        _key = newKey;
    }
}

```
该方法就是根据 `key`找到底层哈希表存储的对应的` bucket_t`

* 通过cache_hash 算法，即`key&mask`计算出key值对应的index值 begin，用来记录查询起始索引

* do ... while循环表示用这个i从散列表取值，如果取出来的bucket_t的 key = k，则查询成功，返回该bucket_t，如果key = 0，说明在索引i的位置上还没有缓存过方法，同样需要返回该bucket_t，用于中止缓存查询。

* while相当于 i = i-1,回到上面do循环里面，相当于查找散列表上一个单元格里面的元素，再次进行key值k的比较，当i=0时，也就i指向散列表最首个元素索引的时候重新将mask赋值给i，使其指向散列表最后一个元素，重新开始反向遍历散列表，其实就相当于绕圈，把散列表头尾连起来，不就是一个圈嘛，从begin值开始，递减索引值，当走过一圈之后，必然会重新回到begin值，如果此时还没有找到key对应的bucket_t，或者是空的bucket_t，则循环结束，说明查找失败，调用bad_cache方法

## 最后总结

* 当方法调用需要被缓存时，以`cache_key_t_key`和`MethodCacheIMP`的方式缓存在`cache_t`结构体的`_buckets`哈希表中，初始是一个4字节的哈希表，mask值为哈希表长度-1。存储时，使用SEL转换的`cache_key_t_key&mask`来计算出存入哈希表的索引，然后存入哈希表

* 当已缓存的容量大于哈希表总容量3/4时，就会进行扩容，扩容会清空之前所有缓存，并**生成之前缓存空间2倍的新空间进行重新缓存**。

**总结缓存写入**

实例对象在调用方法的时候，即会调用`objc_msgSend`方法，实际也就是去寻找方法的`imp`. 经过底层的一些方法调用后，最终会调用到`cache_fill_nolock`方法。

在`cache_fill_nolock`方法中，先会判断当前缓存空间里面是否缓存了该方法，如果缓存了，那么即得到了imp直接调用，如果没有缓存，那么继续执行缓存逻辑。

如果没有缓存方法，那么应该缓存这个方法。首先应判断缓存空间是否已经开辟，如果没有开辟，那么调用`reallocate方法`进行开辟，并设置初始值。

如果缓存方法的时候，缓存空间已经开辟了，那么继续判断算上当前这个方法的总缓存数量是否超过了总缓存空间容量的3/4，如果没超过，只执行缓存写入操作，如果超过了，那么需要先通过expand方法扩容。

扩容方法里面则会重新开辟一个大小为原空间容量2倍的新缓存空间，并且释放掉原缓存空间。

最后进行当前方法的缓存，找到对应缓存位置的bucket_t，设置通过key-value将方法缓存写入到bucket_t中。

