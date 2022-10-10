KVC的全称是`Key-Value Coding`，俗称“键值编码”，可以通过一个key来访问某个属性

```objc
(void)setValue:(id)value forKeyPath:(NSString *)keyPath;
(void)setValue:(id)value forKey:(NSString *)key;
(id)valueForKeyPath:(NSString *)keyPath;
(id)valueForKey:(NSString *)key;

```

## 一、KVC的原理是什么?

KVC的赋值和取值过程是怎样的？即KVC实现原理是什么?

### setValue:forKey:的原理

![](https://upload-images.jianshu.io/upload_images/738839-9f51c0e44e718e13.png?imageMogr2/auto-orient/strip|imageView2/2/w/1200)

**简单分析一下：**

1. 当系统执行到`[person setValue:@10 forKeyPath:@"age"];`方法的时候,系统首先会去查找`setAge:方法`,如果该方法不存在则继续去寻找`_setAge:方法`,如果找到则传递参数调用方法.


2. 没有找到 则去查看`- (BOOL) accessInstanceVariablesDirectly方法`的返回值,其默认值就是`YES`，系统就会按照`_age、_isAge、age、isAge`顺序**查找成员变量**,如果找到了则直接赋值,否则执行步骤3;


3. 系统自动调用`setValue:forUndefinedKey:方法`并且抛出`NSUnknownKeyException`的异常.

### valueForKey:的原理也类似

![](https://upload-images.jianshu.io/upload_images/738839-5e21296f41121d96.png?imageMogr2/auto-orient/strip|imageView2/2/w/1200)


### 通过KVC给修改属性会触发KVO嘛？

```objc
- (void)viewDidLoad {
    [super viewDidLoad];

    Person *person = [[Person alloc] init];
    // 添加KVO监听
    [person addObserver:self forKeyPath:@"age" options:NSKeyValueObservingOptionNew | NSKeyValueObservingOptionOld context:NULL];
    
    // 通过KVC修改age属性
    [person setValue:@10 forKey:@"age"];

    // 移除KVO监听
    [person removeObserver:self forKeyPath:@"age"];
}

- (void)observeValueForKeyPath:(NSString *)keyPath ofObject:(id)object change:(NSDictionary<NSKeyValueChangeKey,id> *)change context:(void *)context
{
    NSLog(@"observeValueForKeyPath - %@", change);
}
// 打印结果
2022-10-10 12:04:18.355874+0800 ZZKit[4000:192370] observeValueForKeyPath - {
    kind = 1;
    new = 10;
    old = 0;
}
```

**KVC内部实现了通知逻辑**(`willChangeValueForKey`&&`didChangeValueForKey`)。即使没有实现`set`方法，也能被通知.

从上述结果看通过KVC修改属性值确实能调用KVO属性监听.

也就是说当调用
```objc
[person setValue:@20 forKeyPath:@"age"];
```
大概等价于下面这段代码:

```objc
[person willChangeValueForKey:@"age"];
 person->age = 20;
[person didChangeValueForKey:@"age"];
```

