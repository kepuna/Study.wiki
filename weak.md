在了解weak的原理之前，需要了解[指针和地址](https://github.com/kepuna/Study/wiki/%E6%B5%8B%E8%AF%95%E6%8C%87%E9%92%88%E5%92%8C%E5%9C%B0%E5%9D%80)


```objc
int main(int argc, const char * argv[]) {
    @autoreleasepool {
        NSObject *obj = [[NSObject alloc] init]; 
        __weak NSObject *weakObj = obj;
        
        NSLog(@"obj的值=%@",obj); // obj的值=<NSObject: 0x1006f3770>
        NSLog(@"weakObj的值=%@",weakObj); // weakObj的值<NSObject: 0x1006f3770>
      
        NSLog(@"obj的地址=%p",&obj);
        NSLog(@"weakObj的地址=%p",&weakObj);
    }
    return 0;
}



// obj地址=0x7ffeefbff5b0
// weakObj地址=0x7ffeefbff5b8
// 此时 haveOld是0， haveNew是1
```
<img width="1959" alt="47D7F295-AE68-4EE2-BEDA-63422079F32E" src="https://user-images.githubusercontent.com/9129983/197506833-0ac17ba9-c8e7-4a93-8681-7d2b0c3ac398.png">

这句 `__weak NSObject *weakObj = obj;` 在objc4底层大概是这样 `id objc_initWeak(&weakObj, obj)`，更直观的可以写成：`id objc_initWeak(0x7ffeefbff5b8, 0x1006f3770)`。后面的`storeWeak(id *location, objc_object *newObj)`函数也相当于是`storeWeak(0x7ffeefbff5b8, 0x1006f3770)`

<img width="1107" alt="image" src="https://user-images.githubusercontent.com/9129983/197783672-57a41f1e-d604-4465-90d6-8102a19be70e.png">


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
// 相当于objc_initWeak(0x7ffeefbff5b8, 0x1006f3770)
id
objc_initWeak(id *location, id newObj)
{
    if (!newObj) { // objc_initWeak(0x7ffeefbff5b8, nil)
        *location = nil; // 将0x7ffeefbff5b8里的内容置为nil?
        return nil;
    }
    return storeWeak<DontHaveOld, DoHaveNew, DoCrashIfDeallocating>
        (location, (objc_object*)newObj);
}

// 相当于storeWeak(0x7ffeefbff5b8, 0x1006f3770)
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
            // If this class is finished with +initialize then we're good.
            // If this class is still running +initialize on this thread 
            // (i.e. +initialize called storeWeak on an instance of itself)
            // then we may proceed but it will appear initializing and 
            // not yet initialized to the check above.
            // Instead set previouslyInitializedClass to recognize it on retry.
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

## weak_register_no_lock

相当于 weak_register_no_lock(&newTable->weak_table,0x7ffeefbff5b8, 0x1006f3770,crashIfDeallocating)

```

```



## weak_unregister_no_lock
```c++
void
weak_unregister_no_lock(weak_table_t *weak_table, id referent_id, 
                        id *referrer_id)
{
    objc_object *referent = (objc_object *)referent_id;
    objc_object **referrer = (objc_object **)referrer_id;

    weak_entry_t *entry;

    if (!referent) return;

    if ((entry = weak_entry_for_referent(weak_table, referent))) {
        remove_referrer(entry, referrer);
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

        if (empty) {
            weak_entry_remove(weak_table, entry);
        }
    }

    // Do not set *referrer = nil. objc_storeWeak() requires that the 
    // value not change.
}
```