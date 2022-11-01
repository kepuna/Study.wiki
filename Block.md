## ✅ Block本质

Block代码编译后在底层其实就是一个**结构体**, 这个结构体具体长什么样, 有哪些成员, **根据block不同的使用场景而不同**，比如:

Block有没有使用外部变量？有没有修改外部变量？外部变量是基本数据类型还是对象类型？以及外部变量的修饰符等等都会影响具体生产的结构体. 但是不管什么样的使用场景, block编译后大致的结构体都或包含着几个东西 :

```c++
struct __main_block_impl_0 {
      struct __block_impl impl; // block具体实现的结构体
      struct __main_block_desc_0* Desc; // block描述信息(大小等) 的结构体指针
        ...
      // 构造函数
      __main_block_impl_0 (void *fp, struct __main_block_desc_0 *desc,...)  {
            impl.isa = &_NSConcreteStackBlock; // 根据不同情况生成的block类型不同 (三种类型block)
            impl.Flags = flags;
            impl.FuncPtr = fp;
            Desc = desc;
      }
};
struct __block_impl {
      void *isa;  // 表明block也属于OC对象
      int Flags;
      int Reserved;
      void *FuncPtr;
};
static void __main_block_func_0(struct __main_block_impl_0 *__cself,...) {
        // 一些复制操作
        //函数调用
 
}
```

**Block使用场景举例子：无参无返回值**

```objc
void (^block)(void)= ^(){
   NSLog(@"Hello world");
};
block();
```
编译后底层`c++`代码：
```c++
// 定义block变量
void (*block)(void)= ((void (*)())&__main_block_impl_0((void *)__main_block_func_0, &__main_block_desc_0_DATA));
// 执行block
((void (*)(__block_impl *))((__block_impl *)block)->FuncPtr)((__block_impl *)block);
```
把内部的强制转换以及多余的代码去掉： 
```c++
void (*block)(void)= &__main_block_impl_0(__main_block_func_0, &__main_block_desc_0_DATA);
// 执行block
block->FuncPtr(block);
```
调用函数 `__main_block_impl_0(xxx, xxx) `拿到函数的返回值，并把返回值的地址赋值给block，相当于我们的block指向了`__main_block_impl_0 `这个函数。看一下这个函数内部做了什么：
<img width="828" alt="BFC21979-24C8-431A-8564-C2F5A29DA96C" src="https://user-images.githubusercontent.com/9129983/198982530-066d0fa9-24ea-4365-90e5-4829db4fce2c.png">
* `__main_block_impl_0` 构造函数三个参数，但最后一个给了默认值，调用时可以不传
* 调用`__main_block_impl_0`构造函数就会返回一个结构体

接着看block内部执行逻辑代码：
<img width="843" alt="10E9E9EB-EAAF-442B-852C-EA73E7565C65" src="https://user-images.githubusercontent.com/9129983/198983368-01b4a356-f2f0-4620-9e5d-987a5dad4eff.png">
<img width="825" alt="BB276DAD-D49A-443C-A67A-28D8036702C7" src="https://user-images.githubusercontent.com/9129983/198983439-0fb6a4e6-5f49-4aff-8e4d-fd1a9379741e.png">

* 在调用函数`__main_block_impl_0`时将 `__main_block_func_0`的函数地址复制给了变量 `fp`
* `fp`又赋值给了` impl`这个结构体的`FunPtr`变量，所以`FunPtr`中存放的其实是函数`__main_block_func_0`的地址
* `Desc`结构体变量指向的是结构体`__main_main_desc_0`

接下来看看`block->FuncPtr` ：
```c++
// 执行block
block->FuncPtr(block);
```
上面知道block 指向的是`__main_block_impl_0`这个结构体，但是这个结构体下的impl下才有FuncPtr，所以我们会想到 `block->impl.FuncPtr` 才可以
我们恢复到最初发现block被强制转换成了 `__block_impl`:
```c++
((__block_impl *)block)
```
为什么block 可以强制转换成`__block_impl`那？
因为impl是结构体的第一个成员，所以**impl的内存地址其实就是block结构体的内存地址**,相当于:
![image](https://user-images.githubusercontent.com/9129983/198985701-db6861be-2fa9-4a48-80eb-899b22fff854.png)
所以可以直接访问.

## ✅  Block 变量捕获

Block捕获变量类型 (基本数据类型、对象类型变量)
* 对于`基本数据`类型的局部变量捕获其值
* 对于`对象类型`的局部变量`连同所有权修饰符`一起捕获
* 以指针形式捕获局部静态变量
* 不捕获全局变量、静态全局变量

为了保证Block内部正常访问外部变量，block有个变量捕获机制。Block内部**专门新增一个变量，来存储外部变量的值**，这个操作称为捕获。

![image](https://user-images.githubusercontent.com/9129983/198991595-4844b470-77a5-4cd4-ad9c-661d8005c860.png)

### 1、block变量捕获-auto变量 （值传递）

```objc
int age = 5;
void (^block)()= ^{
  printf("block的age %d",age);
};
age = 20;
block();
    
// 打印结果 block的age 5  
```

编译成C++底层代码：

```c++
struct __main_block_impl_0 {
  struct __block_impl impl;
  struct __main_block_desc_0* Desc;
  int age;
  __main_block_impl_0(void *fp, struct __main_block_desc_0 *desc, int _age, int flags=0) : age(_age) {
    impl.isa = &_NSConcreteStackBlock;
    impl.Flags = flags;
    impl.FuncPtr = fp;
    Desc = desc;
  }
};
```
* `__main_block_impl_0` 结构体多了一个age变量
* 由构造函数中 `: age(_age)` 会将 `_age` 赋给`age变量`

当创建好block的时候，block就把外部age=5的值捕获进block了，再改变age值时，并不影响block内已捕获的age的值，所以输出还是5

### 2、block变量捕获-static变量 （引用传递）
```objc
int age = 10; // 默认是auto自动变量 离开作用域就销毁
static int height = 20;
void (^block)(void)= ^(){
    NSLog(@"Hello world -- %d--%d",age,height);
};
block();
```
捕获 age、height：
<img width="829" alt="778156D0-8AC4-4FDC-B9AC-725624287F79" src="https://user-images.githubusercontent.com/9129983/198993401-40bed4c4-5b3a-48a4-baaf-6155a7c2bee7.png">

可以看到NSLog 打印的是`age`的值和 `*height`（即height的地址所指向的内容的值） 所以age是10，height是20。

### 3、为什么auto自动变量一定要是值传递，而不是引用传递？
<img width="808" alt="ECC64EEA-E1EF-4D46-B653-60CF0D98965F" src="https://user-images.githubusercontent.com/9129983/198993701-f1685440-2d40-40d2-ae7b-96c673956f84.png">

`static`修饰的变量就不一样了，因为它修饰的变量会一直都在内存中的。所以当24行执行完`height`变量还在内存中，所以执行25行时还能取到height在内存中的最新的值，所以height通过指针去取，就取到了最新的值20。

### 4、block变量捕获-全局变量

```objc
int age_ = 10; // 默认是auto自动变量
static int height_ = 10;

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        void (^block)(void)= ^(){
            NSLog(@"age = %d  height = %d",age_,height_); // 打印 20 20
        };
        age_ = 20;
        height_ = 20;
        block();
    }
    return 0;
}
```
<img width="755" alt="4857473F-AFBF-4664-A0A6-2F02F6453D6B" src="https://user-images.githubusercontent.com/9129983/198994197-9491c5e0-3396-4df3-a2fd-cd491480def4.png">

因为全局变量谁都可以访问，没有必要再block内部捕获。

<img width="830" alt="286D8173-DDB9-4AA3-B2C6-1021D5B38D62" src="https://user-images.githubusercontent.com/9129983/198994275-ce97f373-fb0b-4142-bb21-25d1099a013d.png">

* 所以NSlog时直接访问的就是外部的`age_`和`height_`全局变量
* 因为它们是全局变量，所以在哪里都可以访问到，所以static不加也一样
* 因为**局部变量相当于是夸函数访问**，在一个函数中去访问上一个函数里的变量，所以需要把上一个函数里的变量先存起来，所以要捕获

### 5、demo测试

```objc
@implementation Person

- (void)test {
    void (^block)(void)= ^(){
        NSLog(@"-----%p",self);
    };
    block();
}

- (instancetype)initWithName:(NSString *)name {
    self = [super init];
    if (self) {
        self.name = name;
    }
    return self;
}
@end
```
self 会不会被捕获 ？

test方法底层会编译成一个c语言函数，这个c语言函数有两个默认参数

```c
void test(Person *self, SEL _cmd); // 可见self是一个局部变量，所以会捕获
```
### 6、block内存布局
<img width="569" alt="1E1970FB-961D-44A2-9A45-D5C8B57AF4E9" src="https://user-images.githubusercontent.com/9129983/198999264-7e3a6700-f874-4e95-a60c-b6b311594693.png">

* 前面4个就是对应`__block_impl` 里的4个变量
* 最后一个就是捕获的一些局部变量

## ✅ Block的类型

可以通过调用`class`方法或者`isa`指针查看其具体的类型，Block有3种类型，最终都是继承自`NSBlock`类型

* `全局区 NSGlobalBlock `（ _NSConcreteGlobalBlock ）
* `栈区 NSStackBlock` （ _NSConcreteStackBlock ）
* `堆区NSMallocBlock `（ _NSConcreteMallocBlock ）

三种block在内存中的布局：
![image](https://user-images.githubusercontent.com/9129983/199156073-3414be49-cf9c-4ad5-841d-778423db273b.png)


*  block与class(通过class方法，也能证明block本质是OC对象)

```objc
void test() {
    void (^block)(void) = ^{
        NSLog(@"Hello");
    };
    
    NSLog(@"%@", [block class]);//__NSGlobalBlock__ (其他类型的block为__NSStackBlock__或__NSMallocBlock__)
    NSLog(@"%@", [[block class] superclass]);//__NSGlobalBlock
    NSLog(@"%@", [[[block class] superclass] superclass]);//NSBlock
    NSLog(@"%@", [[[[block class] superclass] superclass] superclass]);//NSObject
}
```

## ✅ 如何区分block的类型?

什么样的block是 NSGlobalBlock?
什么样的block是 NSStackBlock?
什么样的block是 NSMallocBlock?

### 1、MRC
![image](https://user-images.githubusercontent.com/9129983/199156678-d8a7c305-73a1-438a-8215-bc4d15ab169d.png)

`MRC环境`下访问了auto变量的block就是`NSStackBlock`类型。`NSStackBlock`类型的block是不安全的，因为一但函数调用完毕，栈内存就可能被释放，我们再次访问到的就可能是垃圾数据。

![image](https://user-images.githubusercontent.com/9129983/199157152-2b884f48-3d2b-4da6-a3e1-99efcc66590e.png)

那么怎么让栈内存的`NSStackBlock`类型的block变得安全，对`NSStackBlock`类型的block进行copy操作。
![image](https://user-images.githubusercontent.com/9129983/199157217-bf9355c1-7661-4d61-94c9-240ca536b13c.png)

### 2、ARC

在ARC环境下，编译器会根据情况**自动将栈上的block复制到堆上**，比如以下情况：

* block作为函数返回值时
* 将block复制给`__strong`指针时
* block作为`Cocoa API`中方法名含有`usingBlock`的方法参数时
* block作为`GCD API`的方法参数时

#### 2.1作为函数返回值

![image](https://user-images.githubusercontent.com/9129983/199157428-26b529b5-62f1-47d4-9566-242342004a8f.png)
![image](https://user-images.githubusercontent.com/9129983/199157453-8ccef6e8-bc92-42c0-b107-35e741c083ba.png)
* 没有访问任何auto变量的block，默认是NSGlobalBlock类型
* 对NSGlobalBlock类型的block进行copy操作后什么也不做

#### 2.2有强引用指着的block
![image](https://user-images.githubusercontent.com/9129983/199157542-99c9e6c4-b74e-4a38-b836-8c83895c7676.png)

#### 2.3无强引用指着的block

无强引用，不访问auto变量就是NSGlobalBlock
![image](https://user-images.githubusercontent.com/9129983/199157603-53e00fe7-658d-4212-bd1b-32413f1aa437.png)

无强引用 访问auto变量
![image](https://user-images.githubusercontent.com/9129983/199157641-30bc1dda-f403-4af2-9a63-5dcd4a4f8e92.png)

## ✅ 对象类型的auto变量
![image](https://user-images.githubusercontent.com/9129983/199170312-ac97a501-dbba-4ffe-a664-bcf4c0828e84.png)
* 底层转换成c++代码会捕获 `Person *p`;

![image](https://user-images.githubusercontent.com/9129983/199170391-ccf8977e-a769-4114-b388-fc5058b613d3.png)

*  在ARC环境下block又强引用指针，会自动进行copy操作
*  在MRC环境下没有强引用这么一说，而block访问了auto变量，所以是StackBlock类型，需要手动进行copy操作才能保住person的命

**当block内部访问了对象的auto变量时：**

* 如果block是在栈空间，将不会对auto变量产生强引用，不论Person变量是弱引用、还是强引用修饰，block内部都不会对person进行强引用
* 如果block被拷贝到堆上
    * 当block进行copy操作时，底层回自动调用 `__main_block_copy_0`函数，内部会调用 `_Block_object_assign` 函数
    * `_Block_object_assign` 函数会根据auto变量的修饰符(`__strong\__weak\__unsafe_unretained`) 做出相应的操作，类似于retain（形成强引用、弱引用）

![image](https://user-images.githubusercontent.com/9129983/199171100-351197f8-563a-40c6-ab6b-19c8624ba595.png)

* 如果block从堆上移除
    * 会调用block内部的`__main_block_dispose_0`函数
    * 函数内部会调用_Block_object_dispose函数，自动释放引用的auto变量，类似于release
![image](https://user-images.githubusercontent.com/9129983/199171228-c75263b1-cc82-40be-8add-753d464c9770.png)

## ✅ Block修改变量
### 1、`__block` 修饰符

* `__block`可以用于解决block内部无法修改auto变量值的问题
* `__block`不能修饰全局变量、静态局部变量、静态全局变量
* 编译器会将`__block`变量包装成一个` __Block_byref_age_0`对象

<img width="921" alt="image" src="https://user-images.githubusercontent.com/9129983/199174771-afae0eb3-f139-4fdf-8902-10ea29a6256c.png">
<img width="910" alt="image" src="https://user-images.githubusercontent.com/9129983/199174853-d1562c98-df8c-41b9-b7b0-d1fe7ccc22e3.png">


### 2、`__block` 修饰auto基础数据类型

```objc
 __block int age = 10;
   Myblock block = ^(){
     age = 20;
     NSLog(@"----%d",age);
   };
block();
```
编译后底层
![image](https://user-images.githubusercontent.com/9129983/199171417-55cacbaa-ccc6-44aa-b513-6c13487ca33e.png)
![image](https://user-images.githubusercontent.com/9129983/199171456-fea646c2-6870-440b-bef0-bf45ece14ba1.png)

`__Block_byref_age_0 *age` 中age指针 指向结构体` struct __Block_byref_age_0`

### 3、`__block` 修饰auto对象类型

```objc
__block NSObject *obj = [[NSObject alloc] init];
Myblock block = ^(){
   obj = nil;
};
block();
```
编译后底层
![image](https://user-images.githubusercontent.com/9129983/199171738-edd96a7a-bd34-44d8-8984-1277d926d53c.png)

它会相比基础数据类型多两个函数 `copy`和`dispose`
```objc
__block Person *person = [[Person alloc] init];
Myblock block = ^(){
    NSLog(@"--- %@",person);
};
block();
```
![image](https://user-images.githubusercontent.com/9129983/199172091-d4d323fd-8fc8-4284-bda7-afa87cb443b1.png)

![image](https://user-images.githubusercontent.com/9129983/199172131-84e570af-93f3-4f34-be19-a2c27506bd88.png)

### 4、`__weak` 修饰符

```objc
 Person *person = [[Person alloc] init];
__block __weak Person *weakPerson = person;
Myblock block = ^(){
    NSLog(@"--- %@",weakPerson);
};
block();
```
![image](https://user-images.githubusercontent.com/9129983/199172237-da668313-4058-4658-a792-50a74768eb07.png)
![image](https://user-images.githubusercontent.com/9129983/199172476-26c394a2-196f-4268-a45c-c688b9a31a36.png)


### 5、NSMutableArray的情况

```objc
NSMutableArray *array = [NSMutableArray array];
Myblock block = ^(){
     [array addObject:@"1"];
     [array addObject:@"2"];
};
block();
```

这里block内仅仅是使用array，不是修改外部变量，所以不用加__block也不会报错

### 6、被__block修饰的对象类型
![image](https://user-images.githubusercontent.com/9129983/199172602-0e7c5978-3e4c-499c-9ce2-1db09d440cc7.png)

## ✅ __block的内存管理
![image](https://user-images.githubusercontent.com/9129983/199172665-3be54456-60ad-4519-b02a-c341e31d1c7e.png)
![image](https://user-images.githubusercontent.com/9129983/199172711-5b75d73e-7771-44ea-a177-82f4690bed46.png)

## ✅ Block循环引用

```objc
@property (nonatomic, copy) NSString *name;
@property (nonatomic, copy) Myblock block;

int main(int argc, const char * argv[]) {
    @autoreleasepool {
        Person *person = [[Person alloc] init];
        person.name = @"JiaJung";
        person.block = ^{
             NSLog(@"--- %@",person.name);
        };
        NSLog(@"++++++++++");
    }
    return 0;
}
```
![image](https://user-images.githubusercontent.com/9129983/199172827-8362b5af-2104-457f-9667-fa83c18ff1fa.png)
## ✅ 解决循环引用

### 1、` __weak 和 __unsafe_unretained`

* MRC环境不支持 ` __weak`，通过` __unsafe_unretained` 和 `__block ` 解决循环引用
* MRC下 `__block ` 不会使block内部对person产生强引用

```objc
Person *person = [[Person alloc] init];
person.name = @"JiaJung";
// __weak : 不会产生强引用，指向的对象销毁时，会自动让指针指为nil
// __unsafe_unretained : 不会产生强引用 不安全 指向的对象销毁时，指针存储的地址值不变
__unsafe_unretained typeof (person) weakPerson = person;
person.block = ^{
    NSLog(@"--- %@",weakPerson.name);
};
NSLog(@"++++++++++");
```
![image](https://user-images.githubusercontent.com/9129983/199173007-5bf5f37a-f18c-4a77-8507-88341d193d38.png)

### 2、`__block 解决循环引用`

```objc
__block Person *person = [[Person alloc] init];
person.name = @"JiaJung";
person.block = ^{
   NSLog(@"--- %@",person.name);
   person = nil; // 必须要设置为nil
};
person.block(); // 必须要调用      
```
![image](https://user-images.githubusercontent.com/9129983/199173106-4a74e65a-452e-4870-95e0-c76b418007f5.png)
缺点：必须要执行block, 不然环就断不掉。

<img width="629" alt="C08951B4-49C2-4889-97EB-98F6A5DAC617" src="https://user-images.githubusercontent.com/9129983/199175577-14d4a1d4-da32-42c5-82ba-96bd90861089.png">

比如:

`_array` 和 `_strBlk`, 都是当前某对象的 两个成员变量,  在block中使用了当前对象的`_array`成员变量, 这里就产生了一个自循环的循环引用
<img width="312" alt="F927422D-DEF7-4ACE-B9BD-5452E2DF39AB" src="https://user-images.githubusercontent.com/9129983/199175656-00f407cf-fab9-499b-ab49-4a06405893fa.png">

由于当前对象, 是通过`copy`关键字来修饰的`strBlk`, 所以当前对象对Block有一个强引用, 而Block内部有使用到了当前对象的`array`成员变量, 在上面讲捕获 auto 对象类型变量时说过, 会连同其属性关键字共同捕获, 而`array`是通过`strong`关键字修饰的, 所以在Block内部就会对当前对象有一个强引用。怎么解决呢啊?

<img width="649" alt="9FB69F49-10EB-4E68-87DB-9DD3EA0A3B35" src="https://user-images.githubusercontent.com/9129983/199175779-3a8067a1-b6c8-49cc-87d9-a3e2ee9859f7.png">
如果我们 `block`外部用`__weak` 修饰, 那么在`block`内部捕获的对象也是`weak`类型的

<img width="876" alt="image" src="https://user-images.githubusercontent.com/9129983/199175970-22e0c526-a94f-4ea1-8277-7dd08bd1bae7.png">

* 在MRC下，不会产生循环引用
* 在ARC下，会产生循环引用，引起内存泄漏
* MRC下没有copy,  __block 不会使block内部对blockSelf 产生强引用
<img width="533" alt="6F2BB188-1826-4E50-820A-710CBC96D0D5" src="https://user-images.githubusercontent.com/9129983/199176027-38969602-30e6-48fb-ae12-3b1e4f88c6c1.png">
<img width="515" alt="A15FE099-109F-477E-99DC-C64339431DED" src="https://user-images.githubusercontent.com/9129983/199176044-5c3f8a15-fa58-4d19-a958-412ec311bbed.png">
<img width="563" alt="32AD3908-7F56-4EC5-B3AF-037A069390E0" src="https://user-images.githubusercontent.com/9129983/199176077-38eb0e6f-8eae-492c-865a-9e904939d832.png">


## ✅ Block常见面试题

### Q： `__block` 和 `__weak`的区别

**因此，__block和__weak修饰符的区别：**

* 1.__block不管是ARC还是MRC模式下都可以使用，可以修饰对象，还可以修饰基本数据类型。 
* 2.__weak只能在ARC模式下使用，也只能修饰对象（NSString），不能修饰基本数据类型（int）。 
* 3.__block对象可以在block中被重新赋值，__weak不可以。 
* 4.__block对象在ARC下可能会导致循环引用，非ARC下会避免循环引用，__weak只在ARC下使用，可以避免循环引用。

更详细说明参看[__weak与__block修饰符到底有什么区别](https://blog.csdn.net/abc649395594/article/details/45476925)

### Q：为什么block中不能修改普通变量的值？

答：由于main函数里的age和block内部捕获的age不是同一个age，修改也相当于只能修改内部捕获的age的值，没办法跨函数修改外部age的值

无法直接获得原外部变量，技术上无法实现修改，所以编译器直接禁止了。


### Q：为什么通过__block就可以修改auto变量的值？
<img width="857" alt="F4D658DA-FBC3-4810-AB1C-1394991700D3" src="https://user-images.githubusercontent.com/9129983/199179574-23cfb292-8e13-4088-a787-c1030691172b.png">

### Q：__block的作用就是让变量的值在block中可以修改么？

在MRC和ARC中都可以通过block用来让外部变量可以在block中进行修改，但是在非ARC模式下，block修饰符会避免循环引用

### Q：加__block能解决循环引用吗？

在MRC中使用__block修饰外部变量后，编译底层源码可发现不会对引用的外部对象进行retain操作，所以可以避免循环引用问题。
在ARC中不管加不加block都会对引用的外部对象进行retain操作，所以无法通过block来避免循环引用，如果在ARC下要解决循环引用还是要通过 `__week` 或者 `__unsafe__unretained` ，但是 `__week` 更安全些。

<img width="577" alt="030F755A-D5E0-482B-A66D-3134CB953B5B" src="https://user-images.githubusercontent.com/9129983/199176390-880bf0d2-73e5-46bd-836b-7af902409adb.png">

当我们对 `int multiplier` 进行`__block`修饰之后, 它会发生一个奇妙的变化: 通过`__block` 修饰的` int multiplier`最终变成了一个结构体对象 (即: `__block` 修饰的整型变量最终变成了结构体对象), 如下:

<img width="657" alt="C2C8585F-0991-438B-B626-7015BF2AB894" src="https://user-images.githubusercontent.com/9129983/199176749-f6728bf9-bbc9-4ae4-9c44-f790be94db12.png">

可见,这个结构体对象里面有一个指向同数据类型的指针`__forwarding`, 还有一个`int`类型成员变量 `multiplier;`

从这个角度来看,我们在上面函数中中 ,使用的 `int multiplier `实际上都变成了`_Block_byref_multipier` 这种对象.所以,在后面对 `multipier = 4` 进行赋值操作时, 实际此时multipier已经变成了对象, 就相当于 `multipier.__forwarding->multipier = 4;`  (通过multipier这个对象的`__forwarding`指针,找到对应的 `_Block_byref_multipier`类型的对象, 然后对其成员变量`multipier`进行赋值)

<img width="801" alt="82CFFAA1-E087-4400-90B7-D08CC642D12B" src="https://user-images.githubusercontent.com/9129983/199176812-27271bd7-be9b-4bca-9a11-cdb5db537bcd.png">
这里的`__forwarding` 指针指向的是它自己: 比如下面 `_Block_byref_age_0` 这个结构体里面 `&age` ,就是引用了它自己.

<img width="348" alt="E0436CBE-E7DC-4ED8-91E2-52E8E66A7D99" src="https://user-images.githubusercontent.com/9129983/199179313-fc19c83d-a144-44db-81d4-e554d5313721.png">

既然通过`__block` 修饰后,int类型的`multiplier`变成了对象类型, 而且我们block内部捕获了这个对象, 所以block内部也需要对这个对象进行内存管理 , 那block内部是怎么对象 `__block`修饰的变量进行内存管理的那 ?

## ✅  Block的内存管理
### Block的copy操作
<img width="893" alt="3E515331-567E-447F-901C-BCD8C795D761" src="https://user-images.githubusercontent.com/9129983/199180636-b680015f-ff3f-46ee-8284-45d668290806.png">

### 栈上Block的销毁
<img width="888" alt="B9AA54DE-7B8E-47A4-8AF6-B3DA8DCE896D" src="https://user-images.githubusercontent.com/9129983/199180669-3d687a95-d42f-4d30-8b07-ee4cdc02705a.png">

比如, 在栈上有一个 `__block`变量同时也有一个 Block, 当变量的作用域结束之后(或者说栈上的函数结束之后), 栈上的 `__block`变量和 Block也会随之而销毁, 由于`__block`修饰的变量最终会变成对象. 我们知道,**当我们对栈上的block进行copy操作后**, 会将其移至堆中, 同时`__block` 修饰的变量也会被移动到堆中 

<img width="520" alt="5C4298C4-3CA3-4E56-A78A-C24C34FBEB99" src="https://user-images.githubusercontent.com/9129983/199180731-35e73baf-dfd3-462a-8211-8ceb1d36029a.png">

当变量作用域结束后, 栈上的block和`__block` 变量就会销毁,  但是堆上的block和`__block` 变量仍然存在

<img width="552" alt="DF5CA8D1-5FEC-441B-8D4D-0383D83AC882" src="https://user-images.githubusercontent.com/9129983/199180858-b4539461-fb22-4faa-8d44-066f5046bade.png">

## ✅ `__forwarding`指针

举例说明 : 为什么要有一个__forwarding 指针 ?
<img width="259" alt="4207643B-2AE5-4B88-89D4-5C63D65C4D9A" src="https://user-images.githubusercontent.com/9129983/199180988-26a9f696-00c9-4c72-8544-33d4c2e99b7f.png">

比如, 在栈上有一个block和`__block` 变量, `__block` 变量中有一个`__forwarding`指针,  在栈上的时候, 这个`__forwarding`指针是指向它自身栈上的`__block` 变量

<img width="554" alt="398B246D-3E4F-410A-A23B-051F24F3E799" src="https://user-images.githubusercontent.com/9129983/199181040-68f9c3d0-d218-4ba0-9ad8-5e73ac660de2.png">

当我们对栈上的block进行`copy`操作之后, 就会在堆上产生一个一摸一样的block, 此时栈上的`__forwarding`指针就不在指向栈上的`__block `变量,而是指向堆中的`__block` 变量了, 堆上的 `_forwarding`指针 指向的是其自身的`__block` 变量;  所以,我们通过`multiplier.__forwarding->multiplier`对其赋值时, 无论`__block` 变量是在栈上,还是堆上都是可以生效的。

当 block 从栈被拷贝到堆时，`__forwarding` 指针变量也会指向堆区的结构体。但是为什么要这么做呢?

如果,我们对栈上的 `__block` 变量值进行修改时, 如果栈上的block发生过copy操作, 那么此时修改的不是栈上`__block` 变量值,而是栈上`__forwarding`指针,找到堆上的 __block 变量, 然后对堆上的 __block 变量进行修改。

总结:

如果block进行了copy操作, 无论我们是对栈上的`__block` 变量 进行修改, 还是堆上的`__block` 变量进行修改, 最终反应的都是对堆上的`__block `变量进行修改。

如果没有对block进行copy, 那么就是对栈上的`__block` 变量进行修改。

<img width="664" alt="FC56465D-7F9B-456C-BFE0-B7198A58D6E8" src="https://user-images.githubusercontent.com/9129983/199181501-fb0de4fd-40a9-41c6-b2fd-f24d92e6b7d5.png">

当`__block` 修饰后, `multiplier`就变成了一个对象, 所以下面 `multiplier = 6` , 并不是对变量进行赋值,而是通过`multiplier`对象的`__forwarding`指针, 对其对象中的multiplier成员变量进行赋值;

_blk 是某个对象的成员变量, 当我们对_blk进行赋值时,它就会被拷贝到堆上去生成一个副本,  所以  `multiplier = 6;` 最终相当于是`multiplier. __forwarding->multiplier = 6`,  所以最终修改的是`__forwarding`指向的堆上副本的 `__block` 变量的修改, 最终结果是24


## ✅ __forwarding 存在的意义

* 不论在任何内存位置，都可以顺利的访问同一个__block 变量。
