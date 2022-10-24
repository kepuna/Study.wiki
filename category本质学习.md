
先看几个问题开始:

* Category 的实现原理
* Category和Class Extension的区别 ?
* Category中有load方法吗? load方法是什么时候调用的 ? load方法能继承吗?
* Category为什么会覆盖原类方法？
* load、initialize方法的区别什么? 它们在Category中的调用顺序 ? 以及出现继承时它们之间的调用过程 ?
* Category能否添加成员变量 ?
* category和关联对象 ？

## ✅ 分类的load方法

**为什么分类覆盖了原类的`+load`方法，原类的`load`方法还能正常调用那？**

* 每个类、分类的`+load`方法,在程序运行过程中只调用一次
* 调用顺序
    * 先调用类的`+load`方法
        * 按照编译先后顺序调用(先编译,先调用)
        * 调用子类的`+load`之前会先调用父类的`+load`
    * 再调用分类的`+load`
        * 按照编译先后顺序调用(先编译,先调用)

## ✅ +initialize 和 +load

`+initialize` 方法会在类第一次接收到消息时调用。调用顺序: 先调用父类的`initialize`, 在调用子类的`initialize`。
* 如果子类没有实现`+initialize`, 会调用父类的`+initialize` (所以父类的`+initialize` 可能会被调用多次)
* 如果分类实现`+initialize`,就覆盖类本身的`+initialize`调用

## ✅ +initialize 和 +load区别:

* 调用方式不同
    * `+load`方法是**根据函数指针地址**直接调用的
    * `+initialize`是通过**objc_msgSend** 进行调用的
* 调用时刻不同
    * `+load`是`runtime`加载类、分类时调用(只会调用一次)
    * `+initialize`方法会在类第一次接收到消息时调用，每一个类只会`+initialize`一次 (⚠️ 父类的`+initialize` 可能会被调用多次)

Q：**为什么即使类和分类都没有使用，Person类、Person的分类的+load方法仍然会调用 ？**

因为load方法是直接通过函数指针，指向那个函数，拿到函数的地址，找到函数的代码直接调用，不是通过objc_msgSend 来调用。

## ✅ category 一些问题

**Category主要作用**

1. 声明私有方法
2. 分解体积庞大的类文件
3. 把Framework的私有方法公开
**Category中可以添加哪些内容 ?**

1. 类方法
2. 实例方法
3. Procotol
4. 属性 [可以添加属性，但是不回自动生成set和get方法的实现，不可以添加 成员变量 ]

**Category的特点**
* 运行时决议
* 可以为系统类添加分类
**Category使用注意**

1. 分类只能增加方法，不能增加成员变量。
2. 分类方法实现中可以访问原来类中声明的成员变量。
3. 分类可以重新实现原来类中的方法，但是会***覆盖掉原来的方法***，会导致原来的方法没法再使用（实际上并没有真的替换，而是Category的方法被放到了新方法列表的前面，而原来类的方法被放到了新方法列表的后面，这也就是我们平常所说的Category的方法会“覆盖”掉原来类的同名方法，这是因为运行时在查找方法的时候是顺着方法列表的顺序查找的，它只要一找到对应名字的方法，就会罢休，殊不知后面可能还有一样名字的方法）。
4. 当分类、原来类、原来类的父类中有相同方法时，方法调用的优先级：分类(最后参与编译的分类优先) –> 原来类  –> 父类，即先去调用分类中的方法，分类中没这个方法再去原来类中找，原来类中没有再去父类中找。
5. Category的方法是在runtime时合并到类里面的，而不是在编译的时候。
6. 名字相同的分类 会引起编译报错

**category名为什么不能重复 ?**
category的名字用来给各种列表以及后面的category结构体本身命名，而且有static来修饰,所以在同一个编译单元里我们的category名不能重复


**category 为什么不能添加成员变量 ?**
在编译时，类的成员变量的布局就已经确定了，无法在改变了。它是存在class_ro_t 结构体下

## ✅ category和extension

 extension在编译期决议，它就是类的一部分，在编译期和头文件里的@interface以及实现文件里的@implement一起形成一个完整的类，它伴随类的产生而产生，亦随之一起消亡。extension一般用来隐藏类的私有信息，你必须有一个类的源码才能为一个类添加extension，所以你无法为系统的类比如NSString添加extension。
但是category则完全不一样，它是在运行期决议的。 就category和extension的区别来看，我们可以推导出一个明显的事实，extension可以添加实例变量，而category是无法添加实例变量的（因为在运行期，对象的内存布局已经确定，如果添加实例变量就会破坏类的内部布局，这对编译型语言来说是灾难性的）。

## ✅ category_t数据结构

分类文件在`编译`时，会被转化成category_t的结构体（在objc-runtime-new.h中可以找到此定义），它包含了：

```c++
// objc-runtime-new.h
struct category_t {
    const char *name; // 类的名字（name）
    classref_t cls; // 类（cls）编译期间这个字段不会有值，在app被runtime加载时才会根据name对应到类对象
    struct method_list_t *instanceMethods; // category中所有给类添加的实例方法的列表
    struct method_list_t *classMethods; // category中所有添加的类方法的列表
    struct protocol_list_t *protocols; // category实现的所有协议的列表
    struct property_list_t *instanceProperties; // category中添加的所有属性
    // Fields below this point are not always present on disk.
    struct property_list_t *_classProperties; // category中添加的所有类属性

    method_list_t *methodsForMeta(bool isMeta) {
        if (isMeta) return classMethods;
        else return instanceMethods;
    }

    property_list_t *propertiesForMeta(bool isMeta, struct header_info *hi);
};
// 从结构体也可以看出category的可为（可以添加实例方法，类方法，甚至可以实现协议，添加属性）
// 和不可为（无法添加实例变量）
```

## ✅ Category真面目 (编译阶段)

举例来看，对于一个具体的分类Person+Test：

<img width="809" alt="0FA74D0C-B2BB-497E-AA55-496672E327DD" src="https://user-images.githubusercontent.com/9129983/197442023-db1b5a29-6626-4bbd-9afc-3c0d76cfaef6.png">

将会依次对应的传入参数并生成一个_category_t类型的结构体对象_OBJC_$_CATEGORY_Person_$_Test
```c++
static struct _category_t _OBJC_$_CATEGORY_Person_$_Test __attribute__ ((used, section ("__DATA,__objc_const"))) =
{
    //主类名
    "MJPerson", 
    0, // &OBJC_CLASS_$_Person,
    //对象方法列表
    (const struct _method_list_t *)&_OBJC_$_CATEGORY_INSTANCE_METHODS_Person_$_Test,
    //类方法列表 --未实现
    0,
    //协议列表--未实现
    0,
    //属性列表--未实现
    0,
};
```
先注意这个category的名字_OBJC_$_CATEGORY_Person_$_Test，这是一个按规则生成的符号了，中间的Person是类名，后面的Test是类别的名字，这也就是为什么同一个类的category名不能冲突了
