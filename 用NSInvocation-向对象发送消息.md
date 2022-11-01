Objective-C 是动态语言，所有的消息都是在 Runtime 进行派发的，我们知道所有的消息发送最终都换转成` objc_msgSend`:

```c
OBJC_EXPORT id objc_msgSend(id self, SEL op, …)
```

从上面定义可以看出一个消息转发包含了几大要素：`target、selector、arguments、return value`.

`objc_msgSend` 是 C 函数，苹果不提倡直接使用该函数来向对象消息。苹果提供了两种向对象发送消息的方式：

## performSelector

使用 `performSelector` 给对象发送消息，但是有以下几个缺点:

* [在 ARC 场景下 performSelector 可能会造成内存泄漏](https://link.jianshu.com/?t=http://stackoverflow.com/questions/7017281/performselector-may-cause-a-leak-because-its-selector-is-unknown)
* performSelector 至多接收 2 个参数，如果参数多余 2 个，我们就无法使用 performSelector 来向对象发送消息了。
* performSelector 限制参数类型为 id，以标量数据(int double NSInteger 等)为参数的方法使用 performSelector 调用会出现各种各样诡异的问题

## NSInvocation


`NSInvocation`类的实例用于封装Objective-C消息。一个调用对象中含有一个目标对象、一个方法选择器、以及方法参数。您可以动态地改变调用对象中消息的目标及其参数，一旦消息被执行，您就可以从该对象得到返回值。通过一个调用对象可以多次调用目标或参数不同的消息。

`NSInvocation` 是苹果为我们提供的一个消息发送类，使用它可以给任何OC对象发送消息。
它包含了OC消息的所有成分： target（目标对象）、selector（方法选择器）、参数以及返回值。

一个NSInvocation 对象可以动态的改变它的` target`以及参数

在需要去除消息发送对象和消息接收对象之间的耦合关系的类似场合下， 可以使用`NSInvocation`


### 创建NSInvocation对象

创建NSInvocation对象需要使用NSMethodSignature对象 ， NSMethodSignature对象负责封装与方法参数和返回值有关系的信息。

NSMethodSignature对象的创建又需要用到一个方法选择器。

NSMethodSignature 顾名思义就是“方法签名”， 官方定义该类为 对方法的参数、返回值进行封装，协同NSInvocation实现消息转发。


### NSMethodSignature的接口

```objc
@interface NSMethodSignature : NSObject {


// 通过O C类型编码(OC Type Encodings) 创建一个NSMethodSignature对象
+ (nullable NSMethodSignature *)signatureWithObjCTypes:(const char *)types;


// 方法参数个数
@property (readonly) NSUInteger numberOfArguments;


// 获取参数类型
- (const char *)getArgumentTypeAtIndex:(NSUInteger)idx NS_RETURNS_INNER_POINTER;


// 获取方法的长度
@property (readonly) NSUInteger frameLength;


// 是否是单向
- (BOOL)isOneway;


// 获取方法返回值类型
@property (readonly) const char *methodReturnType NS_RETURNS_INNER_POINTER;


// 获取方法返回值的长度
@property (readonly) NSUInteger methodReturnLength;


@end
```

### NSInvocation的接口

```objc
@interface NSInvocation : NSObject {


// 通过NSMethodSignature对象创建NSInvocation对象，NSMethodSignature为方法签名类
+ (NSInvocation *)invocationWithMethodSignature:(NSMethodSignature *)sig;


// 获取NSMethodSignature对象
@property (readonly, retain) NSMethodSignature *methodSignature;


// 保留参数，它会将传入的所有参数以及target都retain一遍
- (void)retainArguments;


// 判断参数是否还存在
// 调用retainArguments之前，值为NO，调用之后值为YES
@property (readonly) BOOL argumentsRetained;


// 设置消息调用者，注意：target最好不要是局部变量
@property (nullable, assign) id target;


// 设置要调用的消息
@property SEL selector;


// 获取消息返回值
- (void)getReturnValue:(void *)retLoc;


// 设置消息返回值
- (void)setReturnValue:(void *)retLoc;


// 获取消息参数
- (void)getArgument:(void *)argumentLocation atIndex:(NSInteger)idx;


// 设置消息参数
- (void)setArgument:(void *)argumentLocation atIndex:(NSInteger)idx;


// 发送消息，即执行方法
- (void)invoke;


// target发送消息，即target执行方法
- (void)invokeWithTarget:(id)target;


@end
```
## NSInvocation的使用方法


(一). 使用步骤

1 - 根据方法创建签名对象(NSMethodSignature对象)
2 - 根据签名对象创建调用对象(NSInvocation对象)
3 - 设置调用对象(NSInvocation对象)的相关信息
4 - 调用方法
5 - 获取方法返回值

(二). 具体实现

## NSInvocation 注意项
```objc
+ (NSMethodSignature *)instanceMethodSignatureForSelector:(SEL)aSelector;
// Returns an NSMethodSignature object that contains a description of the instance method identified by a given selector.

- (NSMethodSignature *)methodSignatureForSelector:(SEL)aSelector;
// Returns an NSMethodSignature object that contains a description of the method identified by a given selector.
```
从苹果文档可以看到，生成NSMethodSignature对象有2个方法，一个是实例方法和一个类方法。

* 如果SEL是类方法要使用 methodSignatureForSelector
* 如果SEL是实例方法就使用 instanceMethodSignatureForSelector
* 也要注意设置target 和selector 时 类方法和实例方法的区别


## 举例说明
### 1. 调用无参无返回值的方法

```objc
- (void)invocationDemo1 {
    
    // 根据方法 创建签名对象
    /**
     创建实例方法的签名
     NSMethodSignature *signature = [[self class] instanceMethodSignatureForSelector:@selector(instanceMethod1)];
     
     根据签名对象创建 NSInvocaion
     NSInvocation *invocation = [NSInvocation invocationWithMethodSignature:signature];
     
     invocation.target = self;
     invocation.selector = @selector(instanceMethod1);
     
     */

    // 创建类方法的签名
    NSMethodSignature *signature = [[self class] methodSignatureForSelector:@selector(classMethod1)];
    
    NSInvocation *invocation = [NSInvocation invocationWithMethodSignature:signature];
    
    invocation.target = [self class];
    invocation.selector = @selector(classMethod1);
    
    [invocation invoke];
}

- (void)instanceMethod1 {
    NSLog(@"实例方法 - 无参无返回值");
}

+ (void)classMethod1 {
    NSLog(@"类方法 - 无参无返回值");
}
```
### 2. 调用有参无返回值的方法

```objc
- (void)invocationDemo2 {
    
    NSMethodSignature *signature = [[self class] instanceMethodSignatureForSelector:@selector(instanceMethod2WithAge:name:)];
    
    NSInvocation *invocation = [NSInvocation invocationWithMethodSignature:signature];
    invocation.target = self;
    invocation.selector = @selector(instanceMethod2WithAge:name:);
    
    NSInteger age = 10;
    NSString *name = @"ZJ";
    [invocation setArgument:&age atIndex:2];
    [invocation setArgument:&name atIndex:3];
    
    [invocation invoke];
    
}

- (void)instanceMethod2WithAge:(NSInteger)age name:(NSString *)name {
    NSLog(@"实例方法 - 有参数无返回值 age=%zd, name=%@",age, name);
}
```
### 3. 调用有参有返回值的方法

```objc
- (void)invocationDemo3 {
    NSMethodSignature *signature = [[self class] instanceMethodSignatureForSelector:@selector(instanceMethod3WithAge:name:height:)];
    
    NSInvocation *invocation = [NSInvocation invocationWithMethodSignature:signature];
    
    invocation.target = self;
    invocation.selector = @selector(instanceMethod3WithAge:name:height:);
    
    NSInteger age = 10;
    NSString *name = @"ZJ";
    CGFloat height = 185.5;
    
    [invocation setArgument:&age atIndex:2];
    [invocation setArgument:&name atIndex:3];
    [invocation setArgument:&height atIndex:4];
    
    [invocation invoke];
    
    // 获取方法返回值
   CGFloat res = 0;
    [invocation getReturnValue:&res];
    
    NSLog(@"res为：%lf",res);
}


- (CGFloat)instanceMethod3WithAge:(NSInteger)age name:(NSString *)name height:(CGFloat)height {
    NSLog(@"实例方法 - 有参数 有返回值 age=%zd, name=%@, height=%lf",age, name,height);
    return height + 15;
}
```
### 4. 返回值是对象类型时

```objc
- (NSNumber *)invocationDemo4 {
    
    NSMethodSignature *signature = [[self class] instanceMethodSignatureForSelector:@selector(instanceMethod4:num2:)];
    
    NSInvocation *invocation = [NSInvocation invocationWithMethodSignature:signature];
    
    invocation.target = self;
    invocation.selector = @selector(instanceMethod4:num2:);
    
    NSInteger num1 = 10;
    NSInteger num2 = 15;
    
    [invocation setArgument:&num1 atIndex:2];
    [invocation setArgument:&num2 atIndex:3];
    [invocation invoke];
    
    // 获取方法返回值
    void *res = NULL;
    [invocation getReturnValue:&res];
    NSNumber *result = (__bridge NSNumber *)res;
    return result;
}

- (NSNumber *)instanceMethod4:(NSInteger)num1 num2:(NSInteger)num2 {
    return @(num1 + num2);
}
```


如果返回数据是对象类型的，实际上获取到的返回数据是 __unsafe_unretained 类型的，上层函数再把它作为返回数据返回的时候就可能会造成野指针异常。

通常的解决方法有2种：

第一种：新建一个相同类型的对象并指向它，这样做 result 就会强引用 tempResult，当做返回数据返回之后会自动添加 autorelease 关键字，也就不会造成野指针异常。

```objc
NSNumber __unsafe_unretained *tempResult;
[invocation getReturnValue:&tempResult];
NSNumber *result = tempResult;
return result;
```
第二种：使用 __bridge 将缓存区转换为 Objective-C 类型，这种做法其实跟第一种相似。更建议使用这种方式来解决以上问题，因为 getReturnValue 本来就是给缓存区写入数据，缓存区声明为 void* 类型更为合理，然后通过 __bridge 方式转换为 Objective-C 类型并且将该内存区的内存管理交给 ARC。

```objc
void *tempResult = NULL;
[invocation getReturnValue:&tempResult];
NSNumber *result = (__bridge NSNumber *)tempResult;
return result;
```

### 5. NSInvocation的其他属性与方法

...