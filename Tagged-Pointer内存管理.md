在 2013年9月，苹果推出了iPhone5s，它配备了首个采用 64位架构的A7双核处理器，为了节省内存和提高执行效率，苹果推出了`Tagged Pointer`。引入`Tagged Pointer`后，相关逻辑能减少一半的内存占用，以及 3 倍的访问速度提升，100 倍的创建、销毁速度提升。

可以通过设置Xcode环境变量 `OBJC_DISABLE_TAGGED_POINTERS` 为YES来禁用`Tagged Pointer`，但是如果这么做，运行就会Crash。因为Runtime在程序运行时会判断`Tagged Pointer`是否被禁用，如果被禁用的话会调用`_objc_fatal()`函数杀死进程。所以，虽然苹果提供了`OBJC_DISABLE_TAGGED_POINTERS`这个环境变量，但`Tagged Pointer`还是无法禁用。

** 没有`Tagged Pointer`的话，对象为什么会浪费内存？ **

假设我们要存储一个 `NSNumber` 对象，其值是一个整数。正常情况下，如果这个整数只是一个 `NSInteger` 的普通变量，那么它所占用的内存是与 CPU 的位数有关，在 32 位 CPU 下占 4 个字节，在 64 位 CPU 下是占 8 个字节的。
而指针类型的大小通常也是与 CPU 位数相关，一个指针所占用的内存在 32 位 CPU 下为 4 个字节，在 64 位 CPU 下也是 8 个字节。

所以一个普通的 iOS 程序，如果没有`Tagged Pointer`的话，从 32 位机器迁移到 64 位机器后，虽然逻辑没有任何变化，但这种 `NSNumber`、`NSDate` 一类的对象所占用的内存会翻倍。如下图所示：

![image](https://user-images.githubusercontent.com/9129983/196892700-7126ad97-da8b-4ded-aa2b-e01d2efd5603.png)

再来看看效率上的问题，为了存储和访问一个 `NSNumber` 对象，我们需要在堆上为其分配内存，另外还要维护它的引用计数，管理它的生命期。这些都给程序增加了额外的逻辑，造成运行效率上的损失。

为了改进上面提到的**内存占用和效率**问题，苹果引入了`Tagged Pointer`。

```objc
int main(int argc, char * argv[])
{
    @autoreleasepool {
        NSNumber *number1 = @1;
        NSDate *date1 = [NSDate new];
        NSString *str = @"abc";
    }
}
```

其实对于 `NSNumber`、`NSDate`、`NSString`这类变量本身的值，一般不需要单独开辟一块堆内存，然后通过指针变量指向这块内存。

所以我们可以将一个对象的指针拆成两部分：
* 一部分直接保存数据
* 另一部分作为特殊标记，标记这是一个特别的指针，不指向任何一个内存地址。

## ✅ Tagged Pointer的实现

```objc
static inline void * _Nonnull
_objc_makeTaggedPointer(objc_tag_index_t tag, uintptr_t value)
{
    if (tag <= OBJC_TAG_Last60BitPayload) {
        uintptr_t result =
            (_OBJC_TAG_MASK | 
             ((uintptr_t)tag << _OBJC_TAG_INDEX_SHIFT) | 
             ((value << _OBJC_TAG_PAYLOAD_RSHIFT) >> _OBJC_TAG_PAYLOAD_LSHIFT));
        return _objc_encodeTaggedPointer(result);
    } else {
        uintptr_t result =
            (_OBJC_TAG_EXT_MASK |
             ((uintptr_t)(tag - OBJC_TAG_First52BitPayload) << _OBJC_TAG_EXT_INDEX_SHIFT) |
             ((value << _OBJC_TAG_EXT_PAYLOAD_RSHIFT) >> _OBJC_TAG_EXT_PAYLOAD_LSHIFT));
        return _objc_encodeTaggedPointer(result);
    }
}

static inline objc_tag_index_t 
_objc_getTaggedPointerTag(const void * _Nullable ptr) {
    uintptr_t value = _objc_decodeTaggedPointer(ptr);
   // ...
}

static inline uintptr_t
_objc_getTaggedPointerValue(const void * _Nullable ptr) {
    uintptr_t value = _objc_decodeTaggedPointer(ptr);
    // ...
}

static inline intptr_t
_objc_getTaggedPointerSignedValue(const void * _Nullable ptr) {
    uintptr_t value = _objc_decodeTaggedPointer(ptr);
    // ...
}

extern uintptr_t objc_debug_taggedpointer_obfuscator;
// 编码
static inline void * _Nonnull
_objc_encodeTaggedPointer(uintptr_t ptr) {
    return (void *)(objc_debug_taggedpointer_obfuscator ^ ptr);
}
// 解码
static inline uintptr_t
_objc_decodeTaggedPointer(const void * _Nullable ptr) {
    return (uintptr_t)ptr ^ objc_debug_taggedpointer_obfuscator;
}
```
系统对`taggedPointer`进行了 `_objc_encodeTaggedPointer` 编码，该编码的实现就是对`value`进行了 `objc_debug_taggedpointer_obfuscator` 的异或操作。

在读取`taggedPointer`的时候，通过 `_objc_decodeTaggedPointer` 进行解码，还是进行了`objc_debug_taggedpointer_obfuscator`的异或操作，这样进行了两次异或操作就还原了初始值。

### NSNumber例子

![image](https://user-images.githubusercontent.com/9129983/197108530-c0b74086-79e4-4d73-b9cd-66dd585c6228.png)
![image](https://user-images.githubusercontent.com/9129983/197108595-e6a761b9-8455-439c-93b5-32ddd09e2acc.png)

以`number1`为例:
* 经过`_objc_decodeTaggedPointer`解码出来的值是`0xb0000000000000a2`，可以看到倒数第二位是值，倒数第一位是类型
* 可以得出最后一位 2、4、5、3 分别代表int long float double 类型

### NSString例子
![image](https://user-images.githubusercontent.com/9129983/197108888-ada6f23f-5055-47bd-9419-db504fb3d09a.png)
![image](https://user-images.githubusercontent.com/9129983/197108904-7136160b-09f8-4e91-9fc6-bdf85ffa973a.png)

字符串类型解压出来的值，最后一位代表的是字符串长度，而61、62、63、64对应的是ASCII的a、b、c、d




引入了Tagged Pointer对象之后，64 位 CPU 下 NSNumber 的内存图变成了以下这样：
![image](https://user-images.githubusercontent.com/9129983/196895751-7d9d3b37-9dee-4fd4-a799-cbd95253f906.png)

* Tagged Pointer专门用来存储小的对象，例如NSNumber、NSDate、NSString
* Tagged Pointer指针的值不再是地址了，而是真正的值。所以，实际上它不再是一个对象了，它只是一个披着对象皮的普通变量而已。所以，它的内存并不存储在堆中，也不需要 malloc 和 free

```objc
NSNumber *number1 = @1;
NSNumber *number2 = @2;
NSNumber *number3 = @3;
NSNumber *numberFFFF = @(0xFFFF);
    
// 打印几个指针变量   
NSLog(@"number1 pointer is %p", number1);
NSLog(@"number2 pointer is %p", number2);
NSLog(@"number3 pointer is %p", number3);
NSLog(@"numberFFFF pointer is %p", numberFFFF);

// Log打印结果
number1 pointer is 0xb000000000000012
number2 pointer is 0xb000000000000022
number3 pointer is 0xb000000000000032
numberFFFF pointer is 0xb0000000000ffff2
```

打印结果可以看出，如果去掉最末尾的 2 和开头的 0xb，剩下的数字刚好表示了相应`number1`，`number2`，`number3`，`numberFFF`的值1，2，3，0xFFFF。由此可见，苹果确实是将NSNumber的值直接存储到了指针变量里面。

**最末尾的数字 2 和最开头的 0xb 是否就是苹果对于Tagged Pointer的特殊标记呢**？

我们尝试将一个8字节的长的整数赋值到NSNumber实例中，对于该实例，由于Tagged Pointer无法将其按上面的压缩方式来保存，那么应该就会**以普通对象的方式来保存**，实验如下：

```c++
NSNumber *bigNumber = @(0xEFFFFFFFFFFFFFFF);
NSLog(@"bigNumber pointer is %p", bigNumber);

// Log打印结果
bigNumber pointer is 0x10921ecc0
// 验证结果可知bigNumber的地址更像是一个普通的指针地址
```
可见，在64位架构中，当8字节可以承载所赋的值时，系统就会以Tagged Pointer的方式存储值，如果8字节承载不了时，则又会以普通的指针的方式存储。


## ✅ Tagged Pointer使用时的注意事项

Tagged Pointer的引入也带来了问题，即Tagged Pointer因为并不是真正的对象，而是一个伪对象。所有对象都有 isa 指针，而Tagged Pointer其实是没有的，因为它不是真正的对象。因为不是真正的对象，所以如果你直接访问Tagged Pointer的isa成员的话，在编译时将会有如下警告：
![image](https://user-images.githubusercontent.com/9129983/197109961-d67b3dd8-f836-462c-ae4d-f25ae40cd80a.png)

所以，objc4源码的多地方都会看到：在对**对象进行相关操作之前，都会先判读一下 `isTaggedPointer`**，如果是YES，则直接return。

## ✅ 总结

苹果引入`Tagged Pointer`给 64 位系统带来了内存的节省和运行效率的提高。`Tagged Pointer`通过在其**最后一个 bit 位设置一个特殊标记，用于将数据直接保存在指针本身中**。因为`Tagged Pointer`并**不是真正的对象**，我们在使用时需要注意不要直接访问其 isa 变量。

* Tagged Pointer是苹果为了解决32位CPU到64位CPU的转变带来的内存占用和效率问题，针对NSNumber、NSDate以及部分NSString的内存优化方案。
* Tagged Pointer指针的值不再是地址了，而是真正的值。所以，实际上它不再是一个对象了，它只是一个披着对象皮的普通变量而已。所以，它的内存并不存储在堆中，也不需要malloc和free。

## 参考文章
* [深入理解Tagged Pointer](https://blog.devtang.com/2014/05/30/understand-tagged-pointer/)