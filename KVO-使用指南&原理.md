
首先,我们通过几个疑问🤔️来慢慢揭开KVO的面纱

* iOS用什么方式实现对一个对象的KVO？(即:KVO的本质是什么？)
* 如何手动触发KVO？
* 直接修改成员变量会触发KVO么？


## 一、KVO使用方法

新建`Person类`，一个`age成员变量`，给`Person类`的age添加`KVO监听`。当前控制器类添加`name`属性，给self的name添加KVO监听

```objc
- (void)viewDidLoad {
    [super viewDidLoad];
    
    self.person = [[Person alloc] init];
    self.person.name = @"hello";
    self.person.age = 18;
    
    
    // 给person1对象添加KVO监听
    NSKeyValueObservingOptions options = NSKeyValueObservingOptionNew | NSKeyValueObservingOptionOld;
    [self.person addObserver:self forKeyPath:@"age" options:options context:nil];

    [self.person addObserver:self forKeyPath:@"name" options:options context:nil];
}

// 修改name,age值
- (void)touchesBegan:(NSSet<UITouch *> *)touches withEvent:(UIEvent *)event
{
    self.person.age = 21;
    [self.person setName:@"world"];
}

// 当监听对象的属性值发生改变时，就会调用
- (void)observeValueForKeyPath:(NSString *)keyPath ofObject:(id)object change:(NSDictionary<NSKeyValueChangeKey,id> *)change context:(void *)context
{
    NSLog(@"监听到%@的%@属性值改变了 - %@", object, keyPath, change);
}

- (void)dealloc {
    // 不要忘记在移除观察者
    [self.person removeObserver:self forKeyPath:@"age"];
    [self.person removeObserver:self forKeyPath:@"name"];
}

// 打印结果
2022-01-15 15:36:25.174794+0800 ZZFM[29278:2407369] 监听到<Person: 0x6000006edca0>的age属性值改变了 - {
	kind = 1;
	old = 18;
	new = 21;
}

2022-01-15 15:36:25.175071+0800 ZZFM[29278:2407369] 监听到<Person: 0x6000006edca0>的name属性值改变了 - {
	kind = 1;
	old = hello;
	new = world;
}

```
* 通过set方法修改成员变量都会触发KVO监听
* 直接下划线访问成员变量不会触发KVO
* 不管是`self.person.age`还是`[self.person setAge]`本质都是调用`Person类`的`setAge`方法

#### 使用KVO监听的对象

![image](https://user-images.githubusercontent.com/9129983/194795200-6b5f5dfa-5ca5-40c2-8618-88ea4a4ebfeb.png)

#### 未使用KVO监听的对象

![image.png](https://upload-images.jianshu.io/upload_images/2470124-6f6ee14557689380.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

#### KVO使用注意点

###### 1- 尽早移除监听
```objc
- (void)viewDidLoad {
    [super viewDidLoad];
    
    Person *person1 = [[Person alloc] init];
    person1.name = @"hello";
    person1.age = 18;
    
    Person *person2 = [[Person alloc] init];
    person2.name = @"jia";
    person2.age = 28;
    
    // 给person1对象添加KVO监听
    NSKeyValueObservingOptions options = NSKeyValueObservingOptionNew | NSKeyValueObservingOptionOld;
    [person1 addObserver:self forKeyPath:@"age" options:options context:nil];

    person1.age = 32;
    [person1 removeObserver:self forKeyPath:@"age"];
}
```
* 因为出了大括号p1就释放了，所以这里要尽早移除监听

###### 2- 多个KVO监听

假设我们在一个`TestTableViewController`内对`tableview`的`contentOffset`进行实时监听

```objc
// 在初始化方法中加入
[_tableView addObserver:self forKeyPath:@"contentOffset"options:NSKeyValueObservingOptionNew context:nil];

// 添加默认的响应回调方法
- (void)observeValueForKeyPath:(NSString *)keyPath ofObject:(id)object3change:(NSDictionary *)change context:(void*)context{
    [self doSomethingWhenContentOffsetChanges];
}

// 在dealloc中移除KVO监听
[_tableView removeObserver:self forKeyPath:@"contentOffset"context:nil];
```
当你在`TestTableViewController`中添加多个KVO时，所有的回调都是走上述方法，那就必须对触发回调方法的来源进行判断

```objc
- (void)observeValueForKeyPath:(NSString *)keyPath ofObject:(id)object3change:(NSDictionary *)change context:(void*)context{
    if(object== _tableView && [keyPath isEqualToString:@"contentOffset"]) {
        [self doSomethingWhenContentOffsetChanges];
    }
}
```

###### 3- 父类子类都有KVO, 如何监听

假如`TestTableViewController`还有父类 `XXXViewController`， 且父类也有自己绑定了一些其他KVO，我们知道上述回调方法体中只有一个判断, 如果这个if不成立，这次KVO事件的触发就会到此中断了
事实上，若当前类无法捕捉到这个KVO,那很有可能是在他的superClass，或者super-superClass...中, 上述处理截断了这个链, 所以不合理, 合理的处理方式应该是这样的：

```objc
- (void)observeValueForKeyPath:(NSString *)keyPath ofObject:(id)object3change:(NSDictionary *)change context:(void*)context{
    if(object== _tableView && [keyPath isEqualToString:@"contentOffset"]) {
        [self doSomethingWhenContentOffsetChanges];
    } else {
        [super observeValueForKeyPath:keyPath ofObject:objectchange:change context:context];
    }
}
```
###### 4- 父类子类都有KVO, 如何Remove

还有潜在的问题有可能出现在dealloc中对KVO的注销上:

我们知道在使用KVO的过程中, 如果**对同一个`keypath`进行两次`removeObserver`时**会导致程序`crash`.

这种情况常常出现在`父类有一个kvo`，父类在`dealloc`中`remove`了一次，子类又`remove`了一次就会导致crash

不要以为这种情况很少出现！当你封装framework开源给别人用或者多人协作开发时是有可能出现的，而且**这种crash很难发现**。

不知道你发现没，目前的代码中`context`字段都是`nil`，那能否利用该字段来标识出到底`kvo是superClass`注册的，还是`self注册`的？

我们可以分别`在父类`以及`本类中`定义各自的`context字符串`:
比如在本类中定义`context`为`@"ThisIsMySelfKVOContext"`;  然后在dealloc中`remove observer`时指定移除的自身添加的observer。

```objc
[_tableView removeObserver:self forKeyPath:@"contentOffset" context:&ThisIsMySelfKVOContext];
```
这样就能知道移除的是自己的kvo，而不是父类中的kvo，避免二次remove造成crash

注意点总结：
* key 的值必须正确，如果拼写出现错误，会出现异常
* 如果当前类无法捕捉kvo，有可能是父类中捕捉，所以，添加上`[super observeValueForKeyPath:keyPath ofObject:object change:change context:context];` 准没错

3> **父类和子类`同时存在KVO`时**（监听同一个对象的同一个属性）,很容易出现对**同一个`keyPath`进行两次`removeObserver`操作**，从而导致程序crash。 要避免这个问题，就需要区分出KVO是self注册的，还是`superClass`注册的，我们可以在 `-addObserver:forKeyPath:options:context:和-removeObserver:forKeyPath:context`。这两个方法中传入不同的`context`进行区分。

## 二、本质猜想 & 验证

前面说了更改age属性值实际上是调用了setAge方法.

我们打印一下person在添加KVO监听前和添加监听后setAge方法的地址，看一下它底层到底是调用了什么方法.

```objc
- (void)viewDidLoad {
    [super viewDidLoad];
    
    self.person1 = [[Person alloc] init];
    self.person1.age = 1;
    
    self.person2 = [[Person alloc] init];
    self.person2.age = 2;
    

    NSLog(@"person1添加KVO监听之前 - person1:%p    person2:%p",
           [self.person1 methodForSelector:@selector(setAge:)],
           [self.person2 methodForSelector:@selector(setAge:)]);
    
    // 给person1对象添加KVO监听
    NSKeyValueObservingOptions options = NSKeyValueObservingOptionNew | NSKeyValueObservingOptionOld;
    [self.person1 addObserver:self forKeyPath:@"age" options:options context:@"123"];
    
    NSLog(@"person1添加KVO监听之后 - person1: %p     person2:%p",
          [self.person1 methodForSelector:@selector(setAge:)],
          [self.person2 methodForSelector:@selector(setAge:)]);
}
```

打印结果如下：

![](https://upload-images.jianshu.io/upload_images/738839-24aaafb0d6d4b9a6.png?imageMogr2/auto-orient/strip|imageView2/2/w/1200)

添加KVO后，Person对象的isa实际上是指向了NSKVONotifying_Person类; 因此猜想本质上是不是调用了NSKVONotifying_Person的setAge方法, 在该setAge方法里又调用了KVO的方法通知触发了KVO的 `observeValueForKeyPath: ofObject: change: context:`


结果符合我们的猜想，Person在添加KVO之后，类对象NSKVONotifying_Person调用setAge方法实际上是调用了Foundation框架的`_NSSetIntValueAndNotify`方法，由于Apple上的Foundation不开源, 反编译工具查看Foundation的汇编, `_NSSetIntValueAndNotify`的伪代码:

![image.png](https://upload-images.jianshu.io/upload_images/2470124-337d353c773c8142.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

 简述KVO的实现原理

![image.png](https://upload-images.jianshu.io/upload_images/2470124-2cbca13fdf795d62.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


当设置一个类为观察对象时，系统会动态地创建一个新的类，这个新的类继承自被观察对象的类，还重写了基类被观察属性的setter方法。派生类在被重写的setter方法中实现真正的通知机制。最后，`系统将这个对象的isa指针指向这个新创建的派生类`，这样，被观察对象就变成了新创建的派生类的实例。（注：runtime中，对象的isa指针指向该对象所属的类，类的isa指针指向该类的metaclass。有关OC的对象、类对象、元类对象metaclass object和isa指针）。同时，新的派生类还重写了dealloc方法（removeObserver）

当我们注册一个对象的观察者的时候, 实际上是调用了系统addObserver: forKeyPath这样一个方法,
比如说, 观察者观察A对象的某一属性的变化,  当我们调用了addObserver: forKeyPath这个方法之后, 系统就会在运行期动态创建一个NSKVONotifying_A 这样一个派生类(子类), 然后将类A的isa指针指向这个派生类 , 把isa指针的指向进行修改,其实就是isa混写技术. 

之所以派生出NSKVONotifying_A 这样一个子类, 目的是为了重写类A中的某些属性的setter方法, 子类通过对setter方法重写, 来达到通知所有观察者对象 , 属性变化的目的.

使用setter方法改变值KVO会生效，使用setValue:forKey即KVC改变值KVO也会生效，因为KVC会去调用setter方法
```objc
- (void)setValue:(id)value
{
    [self willChangeValueForKey:@"key"];
    
    [super setValue:value];
    
    [self didChangeValueForKey:@"key"];
}
```

直接赋值`成员变量`会触发KVO吗？

```objc
 _name = @"HHH";
```

不会，因为不会调用setter方法，需要加上
`willChangeValueForKey`和`didChangeValueForKey`方法来手动触发才行



