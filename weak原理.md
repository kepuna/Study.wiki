在了解weak的原理之前，需要了解[指针和地址](https://github.com/kepuna/Study/wiki/%E6%B5%8B%E8%AF%95%E6%8C%87%E9%92%88%E5%92%8C%E5%9C%B0%E5%9D%80)

```objc
int main(int argc, const char * argv[]) {
    @autoreleasepool {
        // case1: 一个弱引用&weakObj指向一个对象obj
        NSObject *obj = [[NSObject alloc] init];
        __weak NSObject *weakObj = obj; // haveOld=0 haveNew=1
        
        NSLog(@"obj的内容=%@",obj); // obj的内容=<NSObject: 0x100b5c2e0>
        NSLog(@"obj的地址=%p",&obj); // obj的地址=0x7ff7bfeff350
        NSLog(@"weakObj的内容=%@",weakObj); // weakObj的内容=<NSObject: 0x100b5c2e0>
        NSLog(@"weakObj的地址=%p",&weakObj); // weakObj的地址=0x7ff7bfeff360
        
        // case2: 修改弱引用&weakObj的指向，指向另一个对象obj2
        NSObject *obj2 = [[NSObject alloc] init];
        weakObj = obj2; // haveOld=1 haveNew=1

        NSLog(@"obj2的内容=%@",obj2); // obj2的内容=<NSObject: 0x100b5bba0>
        NSLog(@"obj2的地址=%p",&obj2); // obj2的地址=0x7ff7bfeff348
        NSLog(@"weakObj的内容=%@",weakObj); // weakObj的内容=<NSObject: 0x100b5bba0>
        NSLog(@"weakObj的地址=%p",&weakObj); // weakObj的地址=0x7ff7bfeff360
        
        // case3: 两个弱引用&weakObj和&weakObj2 指向同一个对象obj
        __weak NSObject *weakObj2 = obj; // haveOld=0 haveNew=1
        
        NSLog(@"weakObj2的内容=%@",weakObj2); // weakObj2的内容=<NSObject: 0x100b5c2e0>
        NSLog(@"weakObj2的地址=%p",&weakObj2);// weakObj2的地址=0x7ff7bfeff340
    }
    return 0;
}
```

## ✅ Case1
```objc
// 一个弱引用&weakObj指向一个对象obj
NSObject *obj = [[NSObject alloc] init];
__weak NSObject *weakObj = obj; // haveOld=0 haveNew=1
```
<img width="1227" alt="image" src="https://user-images.githubusercontent.com/9129983/198188894-b69638e1-4e8a-4de2-8266-4eaf38606e36.png">

这句 `__weak NSObject *weakObj = obj;` 在objc4底层大概是这样 `id objc_initWeak(&weakObj, obj)`
* &weakObj理解成c++的引用
* obj实例对象

### 1、objc_initWeak(&weakObj, obj)
```c++
/** 
 * Initialize a fresh weak pointer to some object location. 
 * It would be used for code like: 
 *
 * (The nil case) 
 * __weak id weakPtr;
 * (The non-nil case) 
 * NSObject *o = ...;
 * __weak id weakPtr = o;
 * 
 * This function IS NOT thread-safe with respect to concurrent 
 * modifications to the weak variable. (Concurrent weak clear is safe.)
 *
 * @param location Address of __weak ptr. 
 * @param newObj Object ptr. 
 */
// 相当于objc_initWeak(&weakObj, obj)
id objc_initWeak(id *location, id newObj) {
    if (!newObj) { // objc_initWeak(&weakObj, nil)
        *location = nil; // 将弱引用所指向的堆空间内存置为nil
        return nil;
    }
    return storeWeak<DontHaveOld, DoHaveNew, DoCrashIfDeallocating>
        (location, (objc_object*)newObj);
}
```
### 2、storeWeak(&weakObj, obj)

```c++
// 相当于storeWeak(&weakObj, obj)
template <HaveOld haveOld, HaveNew haveNew,
          CrashIfDeallocating crashIfDeallocating>
static id 
storeWeak(id *location, objc_object *newObj)
{
    assert(haveOld  ||  haveNew);
    if (!haveNew) assert(newObj == nil);
    Class previouslyInitializedClass = nil;
    id oldObj;
    SideTable *oldTable;
    SideTable *newTable;
    // Acquire locks for old and new values.
    // Order by lock address to prevent lock ordering problems. 
    // Retry if the old value changes underneath us.
 retry:
    if (haveOld) {
        oldObj = *location;
        // 这里调用的是 StripedMap中 []运算符重载的方法
        // 即调用的 T& operator[] (const void *p) {…}
        oldTable = &SideTables()[oldObj];
    } else {
        oldTable = nil;
    }
    if (haveNew) {
        newTable = &SideTables()[newObj];
    } else {
        newTable = nil;
    }
    // 加锁操作，防止多线程中竞争冲突
    // *location 应该和 oldObj一致
    // 如果不同，说明当前的location的值被其他线程所修改，需要解锁并重复前面的操作
    SideTable::lockTwo<haveOld, haveNew>(oldTable, newTable);
    if (haveOld  &&  *location != oldObj) {
        SideTable::unlockTwo<haveOld, haveNew>(oldTable, newTable);
        goto retry;
    }
    // Prevent a deadlock between the weak reference machinery
    // and the +initialize machinery by ensuring that no 
    // weakly-referenced object has an un-+initialized isa.
    // 防止弱引用间死锁
    if (haveNew  &&  newObj) {
        Class cls = newObj->getIsa();
        if (cls != previouslyInitializedClass  &&  
            !((objc_class *)cls)->isInitialized()) 
        {
            SideTable::unlockTwo<haveOld, haveNew>(oldTable, newTable);
            _class_initialize(_class_getNonMetaClass(cls, (id)newObj));
           
            previouslyInitializedClass = cls;
            goto retry;
        }
    }
    // Clean up old value, if any. 弱引用表中清除旧值
    if (haveOld) {
        weak_unregister_no_lock(&oldTable->weak_table, oldObj, location);
    }
    // Assign new value, if any.
    if (haveNew) {
        newObj = (objc_object *)
            weak_register_no_lock(&newTable->weak_table, (id)newObj, location, 
                                  crashIfDeallocating);
        // weak_register_no_lock returns nil if weak store should be rejected
        // Set is-weakly-referenced bit in refcount table.
        if (newObj  &&  !newObj->isTaggedPointer()) {
            newObj->setWeaklyReferenced_nolock();
        }
        // Do not set *location anywhere else. That would introduce a race.
        *location = (id)newObj;
    }
    else {
        // No new value. The storage is not changed.
    }
    SideTable::unlockTwo<haveOld, haveNew>(oldTable, newTable);
    return (id)newObj;
}
```
* 如果`haveOld`为1，先调用`weak_unregister_no_lock`从`weak_table`中清除旧值
* 如果`haveNew`为1，调用`weak_register_no_lock`设置新值

### 3、weak_register_no_lock(weak_table,obj,&weakObj) 设置新值

```c++
/** 
 * Registers a new (object, weak pointer) pair. Creates a new weak
 * object entry if it does not exist.
 * 
 * @param weak_table The global weak table.
 * @param referent The object pointed to by the weak reference.
 * @param referrer The weak pointer address.
 */
id 
weak_register_no_lock(weak_table_t *weak_table, id referent_id, 
                      id *referrer_id, bool crashIfDeallocating)
{
    objc_object *referent = (objc_object *)referent_id; // referent_id = 实例id （obj对象）
    objc_object **referrer = (objc_object **)referrer_id; // referrer_id = 引用id （&weakObj）

    if (!referent  ||  referent->isTaggedPointer()) return referent_id;

    // ensure that the referenced object is viable
    bool deallocating;
    if (!referent->ISA()->hasCustomRR()) {
        deallocating = referent->rootIsDeallocating();
    }
    else {
        BOOL (*allowsWeakReference)(objc_object *, SEL) = 
            (BOOL(*)(objc_object *, SEL))
            object_getMethodImplementation((id)referent, 
                                           SEL_allowsWeakReference);
        if ((IMP)allowsWeakReference == _objc_msgForward) {
            return nil;
        }
        deallocating =
            ! (*allowsWeakReference)(referent, SEL_allowsWeakReference);
    }

    if (deallocating) {
        if (crashIfDeallocating) {
            _objc_fatal("Cannot form weak reference to instance (%p) of "
                        "class %s. It is possible that this object was "
                        "over-released, or is in the process of deallocation.",
                        (void*)referent, object_getClassName((id)referent));
        } else {
            return nil;
        }
    }

    // now remember it and where it is being stored
    weak_entry_t *entry;
    if ((entry = weak_entry_for_referent(weak_table, referent))) { // 一个obj对应一个entry
        append_referrer(entry, referrer);
    } 
    else { // 创建一个新的entry(obj,&weakObj)
        weak_entry_t new_entry(referent, referrer);
        weak_grow_maybe(weak_table);
        weak_entry_insert(weak_table, &new_entry);
    }

    // Do not set *referrer. objc_storeWeak() requires that the 
    // value not change.
    return referent_id;
}
```

### 4、weak_entry_for_referent(weak_table, obj) 拿到entry

```c++
/** 
 * Return the weak reference table entry for the given referent.  返回给定对象的弱引用表entry
 * If there is no entry for referent, return NULL. 没找到entry返回NULL
 * Performs a lookup.
 *
 * @param weak_table 
 * @param referent The object. Must not be nil. 不能为空
 * 
 * @return The table of weak referrers to this object.
 * 这个对象的弱引用表entry （比如返回obj对象对应的entry）
 */
static weak_entry_t *
weak_entry_for_referent(weak_table_t *weak_table, objc_object *referent)
{
    assert(referent);
    // 拿到weak_entries哈希表
    weak_entry_t *weak_entries = weak_table->weak_entries;

    if (!weak_entries) return nil;
    // 计算出索引
    size_t begin = hash_pointer(referent) & weak_table->mask;
    size_t index = begin;
    size_t hash_displacement = 0;
    // 从哈希表取数据
    while (weak_table->weak_entries[index].referent != referent) {
        index = (index+1) & weak_table->mask;
        if (index == begin) bad_weak_table(weak_table->weak_entries);
        hash_displacement++;
        // 当哈希冲突超过了 max_hash_displacement时，说明元素没有在哈希表中，返回nil
        if (hash_displacement > weak_table->max_hash_displacement) {
            return nil;
        }
    }
    return &weak_table->weak_entries[index];
}
```

一个对象会对应一个entry，比如一个obj对象在底层就对应一个entry，所有指向obj的弱引用都保存在这个entry中。同理，obj2对象也对应有另外一个entry，所有指向obj2的弱引用都保存在这个entry中。 这些多个entry又是存储在一个全局的weak_table哈希表中。我们知道哈希表中根据f(key）哈希函数生成的哈希地址，然后和哈希表容量做位运算生存索引...

* 哈希表中用到的key就是对象的地址（obj的地址，obj2的地址...）
* 哈希表存的元素就是一个个的entry

比如，哈希函数f(key)根据obj的地址计算出索引为3，然后就会将obj对应的entry存到哈希表索引为3的位置；哈希函数f(key)根据obj2的地址计算出索引为5，然后就会将obj2对应的entry存到哈希表索引为5的位置。

```objc
// 伪代码
weak_table[3] = obj对应的entry
weak_table[5] = obj2对应的entry
```

### 5、append_referrer(entry, &weakObj) 存到entry中

将弱引用保存到某个`entry`（有两种情况，一种保存到`inline_referrers`数组，一种保存到`new_referrers`哈希表），所以 `weak_entry_t` 结构体里有一个`inline_referrers`的数组和一个`referrers`哈希表。

```c++
/**
 * The internal structure stored in the weak references table. 
 * It maintains and stores
 * a hash set of weak references pointing to an object.
 * 它维护并存储指向对象的弱引用散列集。
 * If out_of_line_ness != REFERRERS_OUT_OF_LINE then the set
 * is instead a small inline array.
 * 如果 out_of_line_ness! = REFERRERS_OUT_OF_LINE，则该集合是一个小的内联数组
 */
#define WEAK_INLINE_COUNT 4

// out_of_line_ness field overlaps with the low two bits of inline_referrers[1].
// inline_referrers[1] is a DisguisedPtr of a pointer-aligned address.
// The low two bits of a pointer-aligned DisguisedPtr will always be 0b00
// (disguised nil or 0x80..00) or 0b11 (any other address).
// Therefore out_of_line_ness == 0b10 is used to mark the out-of-line state.
#define REFERRERS_OUT_OF_LINE 2

#define TABLE_SIZE(entry) (entry->mask ? entry->mask + 1 : 0)
static void append_referrer(weak_entry_t *entry, objc_object **new_referrer);

/** 
 * Add the given referrer to set of weak pointers in this entry.
 * Does not perform duplicate checking (b/c weak pointers are never
 * added to a set twice). 
 *
 * @param entry The entry holding the set of weak pointers. 
 * @param new_referrer The new weak pointer to be added.
 */
// 将弱引用保存到某个entry（有两种情况，一种保存到inline_referrers数组，一种保存到new_referrers哈希表）
// 所以 weak_entry_t 结构体里有一个inline_referrers的数组和一个referrers哈希表
static void append_referrer(weak_entry_t *entry, objc_object **new_referrer)
{
    if (! entry->out_of_line()) {
        // Try to insert inline.
        for (size_t i = 0; i < WEAK_INLINE_COUNT; i++) {
            if (entry->inline_referrers[i] == nil) {
                entry->inline_referrers[i] = new_referrer;
                return;
            }
        }

        // Couldn't insert inline. Allocate out of line.
        weak_referrer_t *new_referrers = (weak_referrer_t *)
            calloc(WEAK_INLINE_COUNT, sizeof(weak_referrer_t)); // calloc申请内存空间
        // This constructed table is invalid, but grow_refs_and_insert
        // will fix it and rehash it.
        for (size_t i = 0; i < WEAK_INLINE_COUNT; i++) {
            new_referrers[i] = entry->inline_referrers[i];
        }
        entry->referrers = new_referrers;
        entry->num_refs = WEAK_INLINE_COUNT;
        entry->out_of_line_ness = REFERRERS_OUT_OF_LINE;
        entry->mask = WEAK_INLINE_COUNT-1;
        entry->max_hash_displacement = 0;
    }

    assert(entry->out_of_line());

    if (entry->num_refs >= TABLE_SIZE(entry) * 3/4) { // 扩容
        return grow_refs_and_insert(entry, new_referrer);
    }
    size_t begin = w_hash_pointer(new_referrer) & (entry->mask);
    size_t index = begin;
    size_t hash_displacement = 0;
    while (entry->referrers[index] != nil) {
        hash_displacement++;
        index = (index+1) & entry->mask;
        if (index == begin) bad_weak_table(entry);
    }
    if (hash_displacement > entry->max_hash_displacement) {
        entry->max_hash_displacement = hash_displacement;
    }
    weak_referrer_t &ref = entry->referrers[index];
    ref = new_referrer;
    entry->num_refs++;
}
```

`weak_entry_t `有一个巧妙的设计，即如果一个对象对应的弱引用数目较少的话(<=`WEAK_INLINE_COUNT`，runtime底层这个值设置为4)，则其弱引用会被依次保存到一个`inline_referrers`数组里。这个`inline_referrers`数组的内存会在`weak_entry_t`初始化的时候一并分配好，而不是需要用到的时候再去申请新的内存空间，从而达到提到运行效率的目的。

此外，union中的两个struct是共享同一块内存的，如果不使用`inline_referrers`数组，而直接使用`referrers`哈希表的方式来实现，那么`num_refs`，`mask`和`max_hash_displacement`这些变量都需要单独的存储空间，会使用更多的内存。综上，使用`inline_referrers`数组在节约一定内存空间的同时还相对提高了运行效率。

`out_of_line_ness`占用的是`inline_referrers[1]`最低两位的空间，也是`weak_entry_t`当前使用inline数组还是outline数组(也就是`referrers`哈希表的实现)的标记位。由于`DisguisedPtr`的最低两个bit保证是00或者11(DisguisedPtr的实现此处不需要了解，不影响对于`weak_entry_t`的理解)，所以如果`out_of_line_ness`不是0的话，也就意味着`weak_entry_t`已经不再使用inline数组。这一点从`out_of_line()`函数的实现可以得到证实，需要判断`out_of_line_ness`的值等于`REFERRERS_OUT_OF_LINE`。`REFERRERS_OUT_OF_LINE`在runtime底层中被设置为2，可以被两个bit来存储表示。

对`weak_entry_t`主要操作的函数是`grow_refs_and_insert(xxx)`和`append_referrer(xxx)`两个

* `append_referrer`函数首先处理`weak_entry_t`还在使用inline数组的情况。首先尝试像inline数组中插入一个新的弱引用，如果inline数组已满，那就创建一个`WEAK_INLINE_COUNT`大小的新数组，改用outline的方式，将inline数组中的元素依次拷贝过来。
* 函数的后半部分处理使用outline数组(也就是`referrers`哈希表)的情况，如果`referrers`哈希表的使用率在75%及以上时，就会调用`grow_refs_and_insert`函数对哈希表进行扩容，并且插入新的弱引用。否则就直接进行hash运算插入，过程和`weak_table_t`的插入过程基本相同。

## ✅ Case2
```objc
// case2: 修改弱引用&weakObj的指向，指向另一个对象obj2
NSObject *obj2 = [[NSObject alloc] init];
weakObj = obj2; // haveOld=1 haveNew=1
// haveOld=1表示弱引用&weakObj在指向obj2之前，有旧的指向（即，之前&weakObj是指向obj）
// haveNew=1 表示有新的弱引用&weakObj指向obj2 （&weakObj从指向obj，改成指向obj2，&weakObj第一次指向obj2，所以haveNew=1）
```
<img width="1212" alt="image" src="https://user-images.githubusercontent.com/9129983/198205341-c91069c2-b7a4-46e5-bc9b-be51b6741552.png">

此时haveOld就为1了，就会调用 `weak_unregister_no_lock` 清理旧值

### 1、weak_unregister_no_lock(weak_table,obj,&weakObj) 清除旧值

```c++
void
weak_unregister_no_lock(weak_table_t *weak_table, id referent_id, 
                        id *referrer_id)
{
    objc_object *referent = (objc_object *)referent_id; // referent_id = 实例 （obj对象）
    objc_object **referrer = (objc_object **)referrer_id; // referrer_id = 引用 （&weakObj）

    weak_entry_t *entry;

    if (!referent) return;

    if ((entry = weak_entry_for_referent(weak_table, referent))) {
        // 拿到obj对应的entry，将旧的弱引用，从entry中清除
        remove_referrer(entry, referrer);
        // remove_referrer 之后判断是否还有弱引用指向obj，没有的话empty是true
        bool empty = true;
        if (entry->out_of_line()  &&  entry->num_refs != 0) {
            empty = false;
        }
        else {
            for (size_t i = 0; i < WEAK_INLINE_COUNT; i++) {
                if (entry->inline_referrers[i]) {
                    empty = false; 
                    break;
                }
            }
        }
       // 比如，当没有弱引用指向obj之后，empty为true，就将obj对应的entry从weak_table哈希表中移除
        if (empty) {
            weak_entry_remove(weak_table, entry);
        }
    }
    // Do not set *referrer = nil. objc_storeWeak() requires that the 
    // value not change.
}
```
### 2、remove_referrer(entry, &weakObj)
remove_referrer函数负责将弱引用从entry中删除。
拿到`obj`对应的`entry`之后，将旧的弱引用&weakObj，从entry中清除。
```c++
/** 
 * Remove old_referrer from set of referrers, if it's present.
 * Does not remove duplicates, because duplicates should not exist. 
 * 
 * @todo this is slow if old_referrer is not present. Is this ever the case? 
 *
 * @param entry The entry holding the referrers.
 * @param old_referrer The referrer to remove. 
 */
static void remove_referrer(weak_entry_t *entry, objc_object **old_referrer)
{
    if (! entry->out_of_line()) { // 情况1: 从inline_referrers数组中移除 旧的弱引用
        for (size_t i = 0; i < WEAK_INLINE_COUNT; i++) {
            if (entry->inline_referrers[i] == old_referrer) {
                entry->inline_referrers[i] = nil;
                return;
            }
        }
        _objc_inform("Attempted to unregister unknown __weak variable "
                     "at %p. This is probably incorrect use of "
                     "objc_storeWeak() and objc_loadWeak(). "
                     "Break on objc_weak_error to debug.\n", 
                     old_referrer);
        objc_weak_error();
        return;
    }

    size_t begin = w_hash_pointer(old_referrer) & (entry->mask);
    size_t index = begin;
    size_t hash_displacement = 0;
    while (entry->referrers[index] != old_referrer) {
        index = (index+1) & entry->mask;
        if (index == begin) bad_weak_table(entry);
        hash_displacement++;
        if (hash_displacement > entry->max_hash_displacement) {
            _objc_inform("Attempted to unregister unknown __weak variable "
                         "at %p. This is probably incorrect use of "
                         "objc_storeWeak() and objc_loadWeak(). "
                         "Break on objc_weak_error to debug.\n", 
                         old_referrer);
            objc_weak_error();
            return;
        }
    }
    // 情况2: 从referrers哈希表中移除 旧的弱引用
    entry->referrers[index] = nil;
    entry->num_refs--;
}
```
### 3、weak_entry_remove(weak_table, entry)

当没有弱引用指向obj时，从weak_table哈希表中移除obj对应的entry

```
/**
 * Remove entry from the zone's table of weak references.
 */
static void weak_entry_remove(weak_table_t *weak_table, weak_entry_t *entry)
{
    // remove entry
    if (entry->out_of_line()) free(entry->referrers);
    bzero(entry, sizeof(*entry));

    weak_table->num_entries--;

    weak_compact_maybe(weak_table);
}
// Shrink the table if it is mostly empty.
// Shrink vt. & vi. 收缩；退缩
static void weak_compact_maybe(weak_table_t *weak_table)
{
    size_t old_size = TABLE_SIZE(weak_table);

    // Shrink if larger than 1024 buckets and at most 1/16 full.
    if (old_size >= 1024  && old_size / 16 >= weak_table->num_entries) {
        weak_resize(weak_table, old_size / 8);
        // leaves new table no more than 1/2 full
    }
}
```

## ✅ Case3
```c++
// case3: 两个弱引用&weakObj和&weakObj2 指向同一个对象obj
NSObject *obj = [[NSObject alloc] init];
__weak NSObject *weakObj = obj; // haveOld=0 haveNew=1 （haveNew=1 表示有新的弱引用&weakObj指向obj）
__weak NSObject *weakObj2 = obj; // haveOld=0 haveNew=1（haveNew=1 表示有新的弱引用&weakObj2指向obj）
```
<img width="1226" alt="image" src="https://user-images.githubusercontent.com/9129983/198219478-288638bb-13aa-48a4-9344-f0a5c1b5b753.png">

因为一个obj对应一个entry，这里`&weakObj` 和 `&weakObj2` 两个弱引用都指向同一个obj，所以这两个弱引用是存储在同一个entry里（详情来说是存储在entry的`referrers`哈希表中或`inline_referrers`数组中）。

**一个对象dealloc释放时，指向该对象的弱引用是如何置为nil的 ?**

通过 `void  weak_clear_no_lock(weak_table_t *weak_table, id referent_id);` 函数将所有指向该对象的弱引用置为nil。

```c++
/** 
 * Called by dealloc; nils out all weak pointers that point to the 
 * provided object so that they can no longer be used.
 * 
 * @param weak_table 
 * @param referent The object being deallocated. 
 */
void 
weak_clear_no_lock(weak_table_t *weak_table, id referent_id) 
{
    objc_object *referent = (objc_object *)referent_id;

    // 拿到obj对象对应的entry
    weak_entry_t *entry = weak_entry_for_referent(weak_table, referent);
    if (entry == nil) {
        /// XXX shouldn't happen, but does with mismatched CF/objc
        //printf("XXX no entry for clear deallocating %p\n", referent);
        return;
    }

    // zero out references
    weak_referrer_t *referrers;
    size_t count;
    
    if (entry->out_of_line()) {
        referrers = entry->referrers;
        count = TABLE_SIZE(entry);
    } 
    else {
        referrers = entry->inline_referrers;
        count = WEAK_INLINE_COUNT;
    }
    // 清除该entry下存储的所有弱引用
    for (size_t i = 0; i < count; ++i) {
        objc_object **referrer = referrers[i];
        if (referrer) {
            if (*referrer == referent) {
                *referrer = nil;
            }
            else if (*referrer) {
                _objc_inform("__weak variable at %p holds %p instead of %p. "
                             "This is probably incorrect use of "
                             "objc_storeWeak() and objc_loadWeak(). "
                             "Break on objc_weak_error to debug.\n", 
                             referrer, (void*)*referrer, (void*)referent);
                objc_weak_error();
            }
        }
    }
    // 将该entry从哈希表中删除
    weak_entry_remove(weak_table, entry);
}
```

更多关于对象dealloc释放时都做了哪些事，[看这篇文章](https://github.com/kepuna/Study/wiki/%E4%B8%80%E4%B8%AA%E5%AF%B9%E8%B1%A1dealloc%E9%87%8A%E6%94%BE%E6%97%B6%E5%81%9A%E4%BA%86%E5%93%AA%E4%BA%9B%E4%BA%8B%E6%83%85%EF%BC%9F)。

## ✅ weak_table 哈希表扩容
```c++
// Grow the given zone's table of weak references if it is full.
static void weak_grow_maybe(weak_table_t *weak_table)
{
    size_t old_size = TABLE_SIZE(weak_table);
    // Grow if at least 3/4 full.
    if (weak_table->num_entries >= old_size * 3 / 4) {
        weak_resize(weak_table, old_size ? old_size*2 : 64);
    }
}
```

## ✅ weak_table 哈希表缩容
```c++
// Shrink the table if it is mostly empty.
// Shrink vt. & vi. 收缩；退缩
static void weak_compact_maybe(weak_table_t *weak_table)
{
    size_t old_size = TABLE_SIZE(weak_table);
    // Shrink if larger than 1024 buckets and at most 1/16 full.
    if (old_size >= 1024  && old_size / 16 >= weak_table->num_entries) {
        weak_resize(weak_table, old_size / 8);
        // leaves new table no more than 1/2 full
    }
}
```
## ✅ entry下referrers哈希表扩容

```c++
/** 
 * Grow the entry's hash table of referrers. Rehashes each
 * of the referrers.
 * 
 * @param entry Weak pointer hash set for a particular object.
 */
__attribute__((noinline, used))
static void grow_refs_and_insert(weak_entry_t *entry, 
                                 objc_object **new_referrer)
{
    assert(entry->out_of_line());
    size_t old_size = TABLE_SIZE(entry);
    size_t new_size = old_size ? old_size * 2 : 8;
    size_t num_refs = entry->num_refs;
    weak_referrer_t *old_refs = entry->referrers;
    entry->mask = new_size - 1;
    
    entry->referrers = (weak_referrer_t *)
        calloc(TABLE_SIZE(entry), sizeof(weak_referrer_t));
    entry->num_refs = 0;
    entry->max_hash_displacement = 0;
    
    for (size_t i = 0; i < old_size && num_refs > 0; i++) {
        if (old_refs[i] != nil) {
            append_referrer(entry, old_refs[i]);
            num_refs--;
        }
    }
    // Insert
    append_referrer(entry, new_referrer);
    if (old_refs) free(old_refs);
}
```

