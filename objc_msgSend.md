## ✅ 方法调用的本质

通过clang编译的源码，理解了OC中方法调用的本质。

```objc
// main.m中方法的调用
Person *person = [Person alloc];
[person sayName];
[person sayHello];

//👇clang编译 main.m后生成的 main.cpp文件的底层代码实现
Person *person = ((Person *(*)(id, SEL))(void *)objc_msgSend)((id)objc_getClass("Person"), sel_registerName("alloc"));
((void (*)(id, SEL))(void *)objc_msgSend)((id)person, sel_registerName("sayName"));
((void (*)(id, SEL))(void *)objc_msgSend)((id)person, sel_registerName("sayHello"));
```

可见在OC中通过`[person sayHello]`调用方法，在运行时底层都会转换成 `objc_msgSend`函数调用的方式。
所以，方法调用的本质其实就是调用`objc_msgSend`函数（也叫 objc_msgSend发送消息）。

在开发中方法的调用是很频繁的（即：底层objc_msgSend函数的调用很频繁），所以对该函数的性能要求就很高了，因此`objc_msgSend`函数采用汇编来实现的，用汇编来实现能够提高效率和性能，容易转成机器码被机器来识别。

## ✅ `objc_msgSend`代码实现

这里我们主要看看iOS的arm64结构下`objc_msgSend`的汇编实现：

```c++
// objc源码 ： 文件 objc-msg-arm64.s
/********************************************************************
 *
 * id objc_msgSend(id self, SEL _cmd, ...);
 * IMP objc_msgLookup(id self, SEL _cmd, ...);
 * 
 * objc_msgLookup ABI:
 * IMP returned in x17
 * x16 reserved for our use but not used
 *
 ********************************************************************/

        // ENTRY 表示方法入口
	ENTRY _objc_msgSend
	UNWIND _objc_msgSend, NoFrame

        // 检查p0 （即 判断消息接收者是否为空）
        // p0 表示 objc_msgSend的第一个参数: 消息接收者receiver
	cmp	p0, #0			// nil check and tagged pointer check

// 是否支持 TaggedPointer
#if SUPPORT_TAGGED_POINTERS
	b.le	LNilOrTagged		//  (MSB tagged pointer looks negative)
#else
        // p0 等于空时，直接返回空
	b.eq	LReturnZero
#endif
        // 取出接受对象（类 or 元类）的isa
        // 即从x0寄存器指向的地址 取出isa，存入 p13寄存器
	ldr	p13, [x0]		// p13 = isa

        // 在arm64架构下
        // 通过 p16 = isa（p13） & ISA_MASK，拿出shiftcls信息，得到class信息
	GetClassFromIsa_p16 p13		// p16 = class

LGetIsaDone:
        // 如果有isa，走到 CacheLookup 即缓存查找流程，也就是所谓的sel-imp 快速查找流程
	CacheLookup NORMAL		// calls imp or objc_msgSend_uncached

#if SUPPORT_TAGGED_POINTERS
LNilOrTagged:
    // 等于空，返回空
	b.eq	LReturnZero		// nil check
    // ....省略代码
```
方法`GetClassFromIsa_p16` 即代表：通过**对象的isa** & **mask** 即可得到类。

## ✅ `GetClassFromIsa_p16` 代码实现

```c++
.macro GetClassFromIsa_p16 /* src */

//--- 此处用于watchOS 可忽略
#if SUPPORT_INDEXED_ISA
    // ...省略代码
#elif __LP64__
    //用于64位架构
    // p16 = class = isa & ISA_MASK(位运算 & 即获取isa中的shiftcls信息)
    and	  p16, $0, #ISA_MASK
#else
    // ...省略代码
#endif

.endmacro
```

## ✅ CacheLookup缓存快速查找

`LGetIsaDone:` 获取到类的`isa`后，就进入缓存快速查找流程：`CacheLookup NORMAL`：


```c++
.macro CacheLookup
    // p1 = SEL, p16 = isa
    // 从x16（即isa）中平移16字节，取出cache
    // isa距离cache 正好16字节：isa（8字节）,superClass（8字节）
	ldp	p10, p11, [x16, #CACHE]	// p10 = buckets, p11 = occupied|mask

#if !__LP64__
	and	w11, w11, 0xffff	// p11 = mask
#endif
    // 通过 _cmd & mask 获取到cache哈希表中的下标
	and	w12, w1, w11		// x12 = _cmd & mask
    // 通过下标获取到对应的buckets
	add	p12, p10, p12, LSL #(1+PTRSHIFT)
		             // p12 = buckets + ((_cmd & mask) << (1+PTRSHIFT))

    // 取出 buckets 中的sel 和要查找的方法进行比较
	ldp	p17, p9, [x12]		// {imp, sel} = *bucket

1:	cmp	p9, p1			// if (bucket->sel != _cmd)
	b.ne	2f			//     scan more
    // 找到缓存
	CacheHit $0			// call or return imp
	
2:  // not hit: p12 = not-hit bucket
    // 未找到缓存
	CheckMiss $0			// miss if bucket->sel == 0
	cmp	p12, p10		// wrap if bucket == buckets
	b.eq	3f
	ldp	p17, p9, [x12, #-BUCKET_SIZE]!	// {imp, sel} = *--bucket
	b	1b			// loop

3:  // wrap: p12 = first bucket, w11 = mask
    // 进行缓存操作
	add	p12, p12, w11, UXTW #(1+PTRSHIFT)
	// p12 = buckets + (mask << 1+PTRSHIFT)

	// Clone scanning loop to miss instead of hang when cache is corrupt.
	// The slow path may detect any corruption and halt later.

	ldp	p17, p9, [x12]		// {imp, sel} = *bucket

1:	cmp	p9, p1			// if (bucket->sel != _cmd)
	b.ne	2f			//     scan more
	CacheHit $0			// call or return imp
	
2:	// not hit: p12 = not-hit bucket
	CheckMiss $0			// miss if bucket->sel == 0
	cmp	p12, p10		// wrap if bucket == buckets
	b.eq	3f
	ldp	p17, p9, [x12, #-BUCKET_SIZE]!	// {imp, sel} = *--bucket
	b	1b			// loop 不断循环

3:	// double wrap
	JumpMiss $0
	
.endmacro
```
`CacheLookup` 内部实现了**方法缓存快速查找**的功能。汇编层的整个`CacheLookup`过程，和`objc-cache.mm`文件中的 `cache_fill_nolock(xxx)`函数的过程类似，都是去找imp，找到imp交给接收者调用。

`CacheHit` 即为把响应的IMP返回给接收者：

```c++
// CacheHit: x17 = cached IMP, x12 = address of cached IMP
.macro CacheHit
.if $0 == NORMAL
	TailCallCachedImp x17, x12	// authenticate and call imp
.elseif $0 == GETIMP
	mov	p0, p17
	AuthAndResignAsIMP x0, x12	// authenticate imp and re-sign as IMP
	ret				// return IMP
.elseif $0 == LOOKUP
	AuthAndResignAsIMP x17, x12	// authenticate imp and re-sign as IMP
	ret				// return imp via x17
.else
.abort oops
.endif
.endmacro
```

`CheckMiss` 说明类的cache中没找到方法相应的imp （即：如果缓存未命中，会调用`__objc_msgSend_uncached` 进行下一步查找）

```c++
.macro CheckMiss
	// miss if bucket->sel == 0
.if $0 == GETIMP
	cbz	p9, LGetImpMiss
.elseif $0 == NORMAL
	cbz	p9, __objc_msgSend_uncached
.elseif $0 == LOOKUP
	cbz	p9, __objc_msgLookup_uncached
.else
.abort oops
.endif
.endmacro
```
## ✅ MethodTableLookup 中的慢速查找

可以发现`__objc_msgSend_uncached`实现中，主要进行了`MethodTableLookup`操作：

```c++
    STATIC_ENTRY __objc_msgSend_uncached
    UNWIND __objc_msgSend_uncached, FrameWithNoSaves

    // THIS IS NOT A CALLABLE C FUNCTION
    // Out-of-band p16 is the class to search
    MethodTableLookup
    TailCallFunctionPointer x17

    END_ENTRY __objc_msgSend_uncached
```
`MethodTableLookup`主要对未知的参数进行一系列的处理，然后调用`__class_lookupMethodAndLoadCache3`进行**慢速查找**（这是一个C/C++函数，调用起来比汇编要慢）

```c++
.macro MethodTableLookup
	// push frame
	SignLR
	stp	fp, lr, [sp, #-16]!
	mov	fp, sp

	// save parameter registers: x0..x8, q0..q7
	// ...省略代码

	// receiver and selector already in x0 and x1
	mov	x2, x16
        // 跳转到C/C++ 进行方法查找
	bl	__class_lookupMethodAndLoadCache3

	// IMP in x0
	mov	x17, x0
	
	// restore registers and return
	// ...省略代码

	mov	sp, fp
	ldp	fp, lr, [sp], #16
	AuthenticateLR

.endmacro
```
C/C++ 函数 ` _class_lookupMethodAndLoadCache3` 的实现，在看实现之前，回忆下这些数据结构：

```c++
struct objc_object {
    Class _Nonnull isa  OBJC_ISA_AVAILABILITY;
};

struct objc_class : objc_object {
    // Class ISA;
    Class superclass;
    cache_t cache;  
    class_data_bits_t bits; 
}

struct bucket_t {
	private:
	#if __arm64__
	    MethodCacheIMP _imp;
	    cache_key_t _key;
	#else
	     //...
	#endif
	
	public:
	    //...
};

struct cache_t {
    struct bucket_t *_buckets;
    mask_t _mask;
    mask_t _occupied;
}
//  cache所在的位置应该是class的首地址 + 16位的偏移
// 因为isa跟superclass都是8个字节
```

### 1、`_class_lookupMethodAndLoadCache3` 的实现：

```c++
extern IMP _class_lookupMethodAndLoadCache3(id, SEL, Class);

/***********************************************************************
* _class_lookupMethodAndLoadCache.
* Method lookup for dispatchers ONLY. OTHER CODE SHOULD USE lookUpImp().
* This lookup avoids optimistic cache scan because the dispatcher 
* already tried that.
**********************************************************************/
IMP _class_lookupMethodAndLoadCache3(id obj, SEL sel, Class cls)
{
    return lookUpImpOrForward(cls, sel, obj, 
                              YES/*initialize*/, NO/*cache*/, YES/*resolver*/);
}
```

### 2、`lookUpImpOrForward`实现：

```c++
extern IMP lookUpImpOrForward(Class, SEL, id obj, bool initialize, bool cache, bool resolver);

IMP lookUpImpOrForward(Class cls, SEL sel, id inst, 
                       bool initialize, bool cache, bool resolver)
{
    // 接受传入的参数：initialize=YES，cache=NO，resolver=YES
    // 初始化相关参数
    IMP imp = nil;
    bool triedResolver = NO;

    runtimeLock.assertUnlocked();

    // Optimistic cache lookup
    // 缓存查找，因为cache传入的为NO，这里不会进行缓存查找，因为在CacheLookUp的汇编实现中已经查找过了
    if (cache) {
        imp = cache_getImp(cls, sel);
        if (imp) return imp;
    }
    runtimeLock.lock();
    checkIsKnownClass(cls);

    // 判断类是否已经被创建，如果没有被创建，则将类实例化
    if (!cls->isRealized()) {
        // 对类进行实例化操作
        realizeClass(cls);
    }

    // 第一次调用当前类的话，执行initialize的代码
    if (initialize  &&  !cls->isInitialized()) {
        runtimeLock.unlock();
        _class_initialize (_class_getNonMetaClass(cls, inst));
        runtimeLock.lock();
        // If sel == initialize, _class_initialize will send +initialize and 
        // then the messenger will send +initialize again after this 
        // procedure finishes. Of course, if this is not being called 
        // from the messenger then it won't happen. 2778172
    }

    
 retry:    
    runtimeLock.assertLocked();

    // Try this class's cache.
    // 尝试获取这个类的缓存
    imp = cache_getImp(cls, sel);
    if (imp) goto done;

    // Try this class's method lists.
    {   // 如果没有从cache中查找到，则从方法列表中获取Method
        Method meth = getMethodNoSuper_nolock(cls, sel);
        if (meth) {
            // 如果获取到对应的Method，则加入缓存并从Method获取IMP
            log_and_fill_cache(cls, meth->imp, sel, inst, cls);
            imp = meth->imp;
            goto done;
        }
    }

    // Try superclass caches and method lists.
    {
        unsigned attempts = unreasonableClassCount();
        // 循环获取这个类的缓存IMP 或 方法列表的IMP
        for (Class curClass = cls->superclass;
             curClass != nil;
             curClass = curClass->superclass)
        {
            // Halt if there is a cycle in the superclass chain.
            if (--attempts == 0) {
                _objc_fatal("Memory corruption in class list.");
            }
            
            // Superclass cache.
            // 获取父类缓存的IMP
            imp = cache_getImp(curClass, sel);
            if (imp) {
                if (imp != (IMP)_objc_msgForward_impcache) {
                    // Found the method in a superclass. Cache it in this class.
                    // 如果发现父类的方法，并且不再缓存中，在下面的函数中缓存方法
                    log_and_fill_cache(cls, imp, sel, inst, curClass);
                    goto done;
                }
                else {
                    // Found a forward:: entry in a superclass.
                    // Stop searching, but don't cache yet; call method 
                    // resolver for this class first.
                    break;
                }
            }
            
            // Superclass method list.
            // 在父类的方法列表中，获取method_t对象。如果找到则缓存查找到的IMP
            Method meth = getMethodNoSuper_nolock(curClass, sel);
            if (meth) {
                log_and_fill_cache(cls, meth->imp, sel, inst, curClass);
                imp = meth->imp;
                goto done;
            }
        }
    }

    // No implementation found. Try method resolver once.
    // 【 消息发送阶段 】完成，如果没有找到方法实现，则尝试动态方法解析
    // 首先会检查是否已经被标记为动态方法解析，如果没有才会进入动态方法解析
    if (resolver  &&  !triedResolver) {
        runtimeLock.unlock();
        _class_resolveMethod(cls, sel, inst);
        runtimeLock.lock();
        // Don't cache the result; we don't hold the lock so it may have 
        // changed already. Re-do the search from scratch instead.
        // 将triedResolver标记为yes，下次就不会再进入动态方法解析
        triedResolver = YES;
        goto retry;
    }

    // No implementation found, and method resolver didn't help. 
    // Use forwarding.
    // 【 动态方法解析阶段 】完成，如果没有找到方法实现，并且动态方法解析也没有处理，则进入【消息转发阶段】
    imp = (IMP)_objc_msgForward_impcache;
    cache_fill(cls, sel, imp, inst);

 done:
    runtimeLock.unlock();

    return imp;
}
```
* `lookUpImpOrForward`函数是支持多线程的，所以内部会有很多锁操作。
* 其内部有一个`rwlock_t`类型的`runtimeLock`变量，有`runtimeLock`控制读写锁。
* 通过类对象的`isRealized`函数，判断当前类是否被实现，如果没有被实现，则通过`realizeClass`函数实现该类。
* 在`realizeClass`函数中，会设置`version、rw、superClass`等一些信息。

### 3、类的初始化

```c++
static Class realizeClass(Class cls)
{
    runtimeLock.assertLocked();

    const class_ro_t *ro;
    class_rw_t *rw;
    Class supercls;
    Class metacls;
    bool isMeta;

    if (!cls) return nil;
    if (cls->isRealized()) return cls;
    // 省略了部分代码...
}
```
### 4、`getMethodNoSuper_nolock`函数

如果是第一次调用，是查不到缓存的imp，就会进入到`getMethodNoSuper_nolock`函数中执行。

* `getMethodNoSuper_nolock`中通过遍历class的方法列表（class_data_bits_t结构体下）查找imp
* `getMethodNoSuper_nolock` 其实就是一个遍历方法列表的函数

```c++
getMethodNoSuper_nolock(Class cls, SEL sel) {
    // 根据for循环，从methodList列表中，从头开始遍历，每次遍历后向后移动一位地址。
    for (auto mlists = cls->data()->methods.beginLists(), 
              end = cls->data()->methods.endLists(); 
         mlists != end;
         ++mlists)
    {
        // 对sel参数和method_t做匹配，如果匹配上则返回。
        method_t *m = search_method_list(*mlists, sel);
        if (m) return m;
    }
    return nil;
}
```
### 5、search_method_list 二份法查找

```c++
// search_method_list 表示使用二份法查找
//根据传入的SEL，查找对应的method_t结构体
static method_t *search_method_list(const method_list_t *mlist, SEL sel)
{
    int methodListIsFixedUp = mlist->isFixedUp();
    int methodListHasExpectedSize = mlist->entsize() == sizeof(method_t);
    
    if (__builtin_expect(methodListIsFixedUp && methodListHasExpectedSize, 1)) {
        // 如果方法列表已经排序好了，则通过二分查找法查找方法，以节省时间
        return findMethodInSortedMethodList(sel, mlist);
    } else {
        // Linear search of unsorted method list
        //如果方法列表没有排序好就遍历查找
        for (auto& meth : *mlist) {
            // SEL本质上就是字符串，查找的过程就是进行字符串对比
            if (meth.name == sel) return &meth;
        }
    }

#if DEBUG
 // ...
#endif

    return nil;
}
```
findMethodInSortedMethodList二分查找方法具体实现：

```c++
// 二分查找方法具体实现
static method_t *findMethodInSortedMethodList(SEL key, const method_list_t *list) {
    const method_t * const first = &list->first;
    const method_t *base = first;
    const method_t *probe;
    uintptr_t keyValue = (uintptr_t)key;
    uint32_t count;
    
    // >>1 表示将变量n的各个二进制位顺序右移1位，最高位补二进制0。
    // count >>= 1 如果count为偶数则值变为(count / 2)。如果count为奇数则值变为(count-1) / 2
    for (count = list->count; count != 0; count >>= 1) {
        // probe 指向数组中间的值
        probe = base + (count >> 1);
        // 取出中间method_t的name，也就是SEL
        uintptr_t probeValue = (uintptr_t)probe->name;
        
        if (keyValue == probeValue) {
            // `probe` is a match.
            // Rewind looking for the *first* occurrence of this value.
            // This is required for correct category overrides.
            // 继续向前二分查询
            // 查找同名方法，即查找添加的所有的分类，找到最后一个添加的分类的方法实现
            while (probe > first && keyValue == (uintptr_t)probe[-1].name) {
                probe--;
            }
            // 取出 probe
            return (method_t *)probe;
        }
        // 如果keyValue > probeValue 则折半向后查询
        if (keyValue > probeValue) {
            base = probe + 1;
            count--;
        }
    }
    return nil;
}
```

当调用一个对象的方法时，查找对象的方法，本质上就是遍历对象`isa`所指向类的方法列表，并用调用方法的`SE`L和遍历的`method_t`结构体的`name`字段做对比，如果相等则将IMP函数指针返回。

在`getMethodNoSuper_nolock`函数中，主要是对`Class`的`methods`方法列表进行查找和匹配。类的方法列表都在Class的`class_data_bits_t`中，通过`data()`函数从`bits`中获取到`class_rw_t`的结构体，然后获取到方法列表`methods`，并遍历方法列表。

如果从当前类中获取不到对应的IMP，则进入循环中。循环是从当前类出发，沿着继承者链的关系，一直向根类查找，直到找到对应的IMP实现。

查找步骤和上面也一样，先通过`cache_getImp`函数查找父类的缓存，如果找到则调用对应的实现。如果没找到缓存，表示第一次调用父类的方法，则调用`getMethodNoSuper_nolock`函数从方法列表中获取实现。

## ✅ 父类中查找

当在当前类中没找到方法时，会首先调用`curClass = curClass->superclass` **将当前类的父类赋值给当前类**，即下一步回去父类进行查找。

然后会调用`imp = cache_getImp(curClass, sel);`去查找父类的缓存：
```c++
extern IMP cache_getImp(Class cls, SEL sel);

// _cache_getImp 汇编实现
STATIC_ENTRY _cache_getImp
  //  p0也就是我们的curClass的isa
    GetClassFromIsa_p16 p0
    CacheLookup GETIMP, _cache_getImp

LGetImpMiss:
    mov p0, #0
    ret

    END_ENTRY _cache_getImp
```
这里 CacheLookup 和我们之前说的快速查找流程，唯一的区别就是传入的参数

* `_objc_msgSend`缓存查找的传参为NORMAL
* `_cache_getImp`的方法调用GETIMP

```c++
// _objc_msgSend 方法
CacheLookup NORMAL, _objc_msgSend
// _cache_getImp 方法
CacheLookup GETIMP, _cache_getImp
```

## ✅ 动态方法解析 `_class_resolveMethod`

```c++
void _class_resolveMethod(Class cls, SEL sel, id inst)
{
    //判断class 是否是元类
    if (! cls->isMetaClass()) {
        // try [cls resolveInstanceMethod:sel]
        // 解析实例方法
        _class_resolveInstanceMethod(cls, sel, inst);
    } 
    else {
        // try [nonMetaClass resolveClassMethod:sel]
        // and [cls resolveInstanceMethod:sel]
        // 解析类方法
        _class_resolveClassMethod(cls, sel, inst);
        if (!lookUpImpOrNil(cls, sel, inst, 
                            NO/*initialize*/, YES/*cache*/, NO/*resolver*/)) 
        {
            _class_resolveInstanceMethod(cls, sel, inst);
        }
    }
}
```
在通过消息查找和动态解析失败后，最后会走到`_objc_msgForward_impcache` 方法

```c++
      STATIC_ENTRY __objc_msgForward_impcache

	// No stret specialization.
	b	__objc_msgForward

	END_ENTRY __objc_msgForward_impcache

	ENTRY __objc_msgForward

	adrp	x17, __objc_forward_handler@PAGE
	ldr	p17, [x17, __objc_forward_handler@PAGEOFF]
	TailCallFunctionPointer x17
	
	END_ENTRY __objc_msgForward
```

在汇编中我们可以看到`__objc_msgForward_impcache`中其实就是调用了`__objc_msgForward`，而`__objc_msgForward`中其实主要是调用了`__objc_forward_handler`, 那我们在全局搜索的时候，发现并没有找到对应的实现。

如果汇编找不到，就去找c++的方法，去掉一个`_`，即`_objc_forward_handler`。

```c++
// Default forward handler halts the process.
__attribute__((noreturn, cold)) void
objc_defaultForwardHandler(id self, SEL sel)
{
    _objc_fatal("%c[%s %s]: unrecognized selector sent to instance %p "
                "(no message forward handler is installed)", 
                class_isMetaClass(object_getClass(self)) ? '+' : '-', 
                object_getClassName(self), sel_getName(sel), self);
}
void *_objc_forward_handler = (void*)objc_defaultForwardHandler;

```

这就是平时开发中经常看到的方法找不到的报错信息了。

## ✅ 最后总结

在调用`objc_msgSend`函数后，会有一系列复杂的判断逻辑，总结如下。

1.  判断当前调用的`SEL`是否需要忽略，例如`Mac OS`中的垃圾处理机制启动的话，则忽略`retain`、`release`等方法，并返回一个`_objc_ignored_method`的`IMP`，用来标记忽略。
2.  判断接收消息的对象是否为`nil`，因为在OC中对`nil`发消息是无效的，这是因为在调用时就通过判断条件过滤掉了。
3.  从方法的缓存列表中查找，通过`cache_getImp`函数进行查找，如果找到缓存则直接返回`IMP`。
4.  查找当前类的`method list`，查找是否有对应的`SEL`，如果有则获取到`Method`对象，并从`Method`对象中获取`IMP`，并返回`IMP`(这步查找结果是`Method`对象)。
5.  如果在当前类中没有找到`SEL`，则去父类中查找。首先查找`cache list`，如果缓存中没有则查找`method list`，并以此类推直到查找到`NSObject`为止。
6.  如果在类的继承体系中，始终没有查找到对应的`SEL`，则进入动态方法解析中。可以在`resolveInstanceMethod`和`resolveClassMethod`两个方法中动态添加实现。
7.  动态消息解析如果没有做出响应，则进入动态消息转发阶段。此时可以在动态消息转发阶段做一些处理，否则就会`Crash`。

## ✅ 整体分析

总体可以被分为三部分：

1.  刚调用`objc_msgSend`函数后，内部的一些处理逻辑。
2.  复杂的查找`IMP`的过程，会涉及到`cache list`和`method list`等。
3.  进入消息转发阶段。

在`cache list`中找不到方法的情况下，会通过`MethodTableLookup`从类的方法列表中，查找对应的方法。在`MethodTableLookup`中本质上也是调用`_class_lookupMethodAndLoadCache3`函数，只是在传参时`cache`字段传`NO`，表示不从`cache list`中查找。

在`cache3`函数中，是直接调用的`lookUpImpOrForward`函数。

