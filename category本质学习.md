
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
先注意这个category的名字_OBJC_$_CATEGORY_Person_$_Test，这是一个按规则生成的符号了，中间的Person是类名，后面的Test是类别的名字，这也就是为什么同一个类的category名不能冲突了。

其中_I_Person_Test_run 符号就代表了category里面的- run方法，同样遵循了一定的命名规范，里面的I表示实例方法
最后，这个类的category们生成了一个数组，存在了__DATA段下的__objc_catlist 的section里, 我们在App的MachO文件中可以找看到。

## ✅ 举例来看

```objc
#import <Foundation/Foundation.h>

@interface MyClass : NSObject
- (void)printName;
@end

@interface MyClass(MyAddition)
@property(nonatomic, copy) NSString *name;
- (void)printName;
@end

@implementation MyClass
- (void)printName{
    NSLog(@"%@",@"MyClass");
}
@end

@implementation MyClass(MyAddition)
- (void)printName {
    NSLog(@"%@",@"MyAddition");
}
@end
```
我们使用clang的命令`clang -rewrite-objc MyClass.m`去看看category到底会变成什么，我们忽略掉所有和我们无关的东西，在文件的最后，我们找到了如下代码片段：

```c++
static struct /*_method_list_t*/ {
unsigned int entsize;  // sizeof(struct _objc_method)
unsigned int method_count;
struct _objc_method method_list[1];
} _OBJC_$_CATEGORY_INSTANCE_METHODS_MyClass_$_MyAddition __attribute__ ((used, section ("__DATA,__objc_const"))) = {
sizeof(_objc_method),
1,
{{(struct objc_selector *)"printName", "v16@0:8", (void *)_I_MyClass_MyAddition_printName}}
};

static struct /*_prop_list_t*/ {
unsigned int entsize;  // sizeof(struct _prop_t)
unsigned int count_of_properties;
struct _prop_t prop_list[1];
} _OBJC_$_PROP_LIST_MyClass_$_MyAddition __attribute__ ((used, section ("__DATA,__objc_const"))) = {
sizeof(_prop_t),
1,
{{"name","T@\"NSString\",C,N"}}
};

extern "C" __declspec(dllexport) struct _class_t OBJC_CLASS_$_MyClass;

static struct _category_t _OBJC_$_CATEGORY_MyClass_$_MyAddition __attribute__ ((used, section ("__DATA,__objc_const"))) =
{
"MyClass",
0, // &OBJC_CLASS_$_MyClass,
(const struct _method_list_t *)&_OBJC_$_CATEGORY_INSTANCE_METHODS_MyClass_$_MyAddition,
0,
0,
(const struct _prop_list_t *)&_OBJC_$_PROP_LIST_MyClass_$_MyAddition,
};
static void OBJC_CATEGORY_SETUP_$_MyClass_$_MyAddition(void ) {
_OBJC_$_CATEGORY_MyClass_$_MyAddition.cls = &OBJC_CLASS_$_MyClass;
}
#pragma section(".objc_inithooks$B", long, read, write)
__declspec(allocate(".objc_inithooks$B")) static void *OBJC_CATEGORY_SETUP[] = {
(void *)&OBJC_CATEGORY_SETUP_$_MyClass_$_MyAddition,
};
static struct _class_t *L_OBJC_LABEL_CLASS_$ [1] __attribute__((used, section ("__DATA, __objc_classlist,regular,no_dead_strip")))= {
&OBJC_CLASS_$_MyClass,
};
static struct _class_t *_OBJC_LABEL_NONLAZY_CLASS_$[] = {
&OBJC_CLASS_$_MyClass,
};
static struct _category_t *L_OBJC_LABEL_CATEGORY_$ [1] __attribute__((used, section ("__DATA, __objc_catlist,regular,no_dead_strip")))= {
&_OBJC_$_CATEGORY_MyClass_$_MyAddition,
};
```

1)、首先编译器生成了实例方法列表OBJC$_CATEGORY_INSTANCE_METHODSMyClass$_MyAddition和属性列表OBJC$_PROP_LISTMyClass$_MyAddition，两者的命名都遵循了公共前缀+类名+category名字的命名方式，而且实例方法列表里面填充的正是我们在MyAddition这个category里面写的方法printName，而属性列表里面填充的也正是我们在MyAddition里添加的name属性。还有一个需要注意到的事实就是category的名字用来给各种列表以及后面的category结构体本身命名，而且有static来修饰，所以在同一个编译单元里我们的category名不能重复，否则会出现编译错误。

2)、其次，编译器生成了category本身OBJC$_CATEGORYMyClass$_MyAddition，并用前面生成的列表来初始化category本身。
3)、最后，编译器在DATA段下的objc_catlist section里保存了一个大小为1的category_t的数组L_OBJC_LABELCATEGORY$（当然，如果有多个category，会生成对应长度的数组^_^），用于运行期category的加载。
到这里，编译器的工作就接近尾声了，对于category在运行期怎么加载，我们下节揭晓。

## ✅ category如何加载 (运行阶段)

OC程序的运行依赖runtime的，而OC的runtime和其他系统库一样，通过dyld动态加载的。
dyld通过调用`objc-init` 函数完成运行时的初始化，入口方法如下（在`objc-os.mm`文件中）：

```c++
// objc-os.mm
void _objc_init(void)
{
    static bool initialized = false;
    if (initialized) return;
    initialized = true;
    
    // fixme defer initialization until an objc-using image is found?
    environ_init();
    tls_init();
    static_init();
    lock_init();
    exception_init();

    _dyld_objc_notify_register(&map_images, load_images, unmap_image);
}
```

分类的加载调用栈:

<img width="802" alt="image" src="https://user-images.githubusercontent.com/9129983/197443468-9d21daa1-c747-4971-9c12-1e542473dd0f.png">


注意,这里上面的images并不是图片的意思,而是镜像的意思, 可以看到 当_objc_init  时,会首先完成一些程序镜像相关的一些处理,当执行_read_images 函数起始就是读取一些可执行文件到内存中.

* 1.通过_objc_init方法完成运行时的初始化，在library加载前由libSystem dyld调用
* 2.调用map_images方法将文件中的imagemap到内存
* 3.调用_read_images方法初始化map后的image，这里面干了很多的事情，像load所有的类、协议和category，著名的+ load方法就是这一步调用的，方法中循环调用了_getObjc2CategoryList方法，在调用完_getObjc2CategoryList后，runtime终于开始了category的处理

_objc_init里面的调用的map_images最终会调用objc-runtime-new.mm里面的_read_images方法，而在_read_images方法的结尾，有以下的代码片段：

```c++
    for (EACH_HEADER) {
        category_t **catlist =
            _getObjc2CategoryList(hi, &count);
        for (i = 0; i < count; i++) {
            category_t *cat = catlist[i];
            class_t *cls = remapClass(cat->cls);

            if (!cls) {
                // Category's target class is missing (probably weak-linked).
                // Disavow any knowledge of this category.
                catlist[i] = NULL;
                if (PrintConnecting) {
                    _objc_inform("CLASS: IGNORING category \?\?\?(%s) %p with "
                                 "missing weak-linked target class",
                                 cat->name, cat);
                }
                continue;
            }

            // Process this category. 
            // First, register the category with its target class. 
            // Then, rebuild the class's method lists (etc) if 
            // the class is realized. 
            BOOL classExists = NO;
            if (cat->instanceMethods ||  cat->protocols 
                ||  cat->instanceProperties)
            {
                addUnattachedCategoryForClass(cat, cls, hi);
                if (isRealized(cls)) {
                    remethodizeClass(cls);
                    classExists = YES;
                }
                if (PrintConnecting) {
                    _objc_inform("CLASS: found category -%s(%s) %s",
                                 getName(cls), cat->name,
                                 classExists ? "on existing class" : "");
                }
            }

            if (cat->classMethods  ||  cat->protocols 
                /* ||  cat->classProperties */)
            {
                addUnattachedCategoryForClass(cat, cls->isa, hi);
                if (isRealized(cls->isa)) {
                    remethodizeClass(cls->isa);
                }
                if (PrintConnecting) {
                    _objc_inform("CLASS: found category +%s(%s)",
                                 getName(cls), cat->name);
                }
            }
        }
    }
```

首先，我们拿到的catlist就是上节中讲到的编译器为我们准备的category_t数组，关于是如何加载catlist本身的，我们暂且不表，这和category本身的关系也不大，有兴趣的同学可以去研究以下Apple的二进制格式和load机制。
略去PrintConnecting这个用于log的东西，这段代码很容易理解：分成两拨，一拨是实例对象相关的调用`addUnattachedCategoryForClass`，一拨是类对象相关的调用`addUnattachedCategoryForClass`
* 1)、把category的实例方法、协议以及属性添加到类上
* 2)、把category的类方法和协议添加到类的metaclass上
值得注意的是，在代码中有一小段注释 /* || cat->classProperties */，看来苹果有过给类添加属性的计划啊。
我们接着往里看，category的各种列表是怎么最终添加到类上的，就拿实例方法列表来说吧：
在上述的代码片段里，addUnattachedCategoryForClass只是把类和category做一个关联映射，而remethodizeClass才是真正去处理添加事宜的功臣。

```c++
static void remethodizeClass(class_t *cls)
{
    category_list *cats;
    BOOL isMeta;

    rwlock_assert_writing(&runtimeLock);

    isMeta = isMetaClass(cls);

    // Re-methodizing: check for more categories
    if ((cats = unattachedCategoriesForClass(cls))) {
        chained_property_list *newproperties;
        const protocol_list_t **newprotos;
       
        if (PrintConnecting) {
            _objc_inform("CLASS: attaching categories to class '%s' %s",
                         getName(cls), isMeta ? "(meta)" : "");
        }
       
        // Update methods, properties, protocols
       
        BOOL vtableAffected = NO;
        attachCategoryMethods(cls, cats, &vtableAffected);
       
        newproperties = buildPropertyList(NULL, cats, isMeta);
        if (newproperties) {
            newproperties->next = cls->data()->properties;
            cls->data()->properties = newproperties;
        }
       
        newprotos = buildProtocolList(cats, NULL, cls->data()->protocols);
        if (cls->data()->protocols  &&  cls->data()->protocols != newprotos) {
            _free_internal(cls->data()->protocols);
        }
        cls->data()->protocols = newprotos;
       
        _free_internal(cats);

        // Update method caches and vtables
        flushCaches(cls);
        if (vtableAffected) flushVtables(cls);
    }
}

```
而对于添加类的实例方法而言，又会去调用attachCategoryMethods这个方法，我们去看下attachCategoryMethods：

```c++
static void 
attachCategoryMethods(class_t *cls, category_list *cats,
                      BOOL *inoutVtablesAffected)
{
    if (!cats) return;
    if (PrintReplacedMethods) printReplacements(cls, cats);

    BOOL isMeta = isMetaClass(cls);
    method_list_t **mlists = (method_list_t **)
        _malloc_internal(cats->count * sizeof(*mlists));

    // Count backwards through cats to get newest categories first
    int mcount = 0;
    int i = cats->count;
    BOOL fromBundle = NO;
    while (i--) {
        method_list_t *mlist = cat_method_list(cats->list[i].cat, isMeta);
        if (mlist) {
            mlists[mcount++] = mlist;
            fromBundle |= cats->list[i].fromBundle;
        }
    }

    attachMethodLists(cls, mlists, mcount, NO, fromBundle, inoutVtablesAffected);

    _free_internal(mlists);

}
```

attachCategoryMethods做的工作相对比较简单，它只是把所有category的实例方法列表拼成了一个名字为mlists二维数组(大的实例方法列表), 这个数组里存放的元素的类型是 method_list_t类型的,;( 类方法列表也一样的道理), 此时这个二维数组大概是这样的:

> [分类A的实例方法列表, 分类B的实例方法列表, 分类C的实例方法列表]

⚠️:注意这里, while(i--) , 这里是倒叙添加, 即先进来的category的实例方法列表(mlist), 会被放在二维数组的后面, 越后进来的category的实例方法列表会被放在二维数组的前面.
接着, 把这个mlists二维数组转交给了attachMethodLists方法, 这个方法负责把 分类的实例方法列表添加到类的实例方法列表上. 
首先说明 attachMethodLists 分类的实例方法列表添加到类的实例方法列表上, 顺序是这样的: 

> [分类A的实例方法列表, 分类B的实例方法列表, 分类C的实例方法列表,原方法列表] 

接着看看attachMethodLists代码里是怎么做的,（我发誓，这是本节我们看的最后一段代码了^_^），这个方法有点长，我们只看一小段：

```c++
for (uint32_t m = 0;
             (scanForCustomRR || scanForCustomAWZ)  &&  m < mlist->count;
             m++)
        {
            SEL sel = method_list_nth(mlist, m)->name;
            if (scanForCustomRR  &&  isRRSelector(sel)) {
                cls->setHasCustomRR();
                scanForCustomRR = false;
            } else if (scanForCustomAWZ  &&  isAWZSelector(sel)) {
                cls->setHasCustomAWZ();
                scanForCustomAWZ = false;
            }
        }
       
        // Fill method list array
        newLists[newCount++] = mlist;
    .
    .
    .

    // Copy old methods to the method list array
    for (i = 0; i < oldCount; i++) {
        newLists[newCount++] = oldLists[i];
    }

```

需要注意的有两点：
1)、category的方法没有“完全替换掉”原来类已经有的方法，也就是说如果category和原来类都有methodA，那么category附加完成之后，类的方法列表里会有两个methodA
2)、category的方法被放到了新方法列表的前面，而原来类的方法被放到了新方法列表的后面，这也就是我们平常所说的category的方法会“覆盖”掉原来类的同名方法，这是因为运行时在查找方法的时候是顺着方法列表的顺序查找的，它只要一找到对应名字的方法，就会罢休^_^，殊不知后面可能还有一样名字的方法。

## ✅ category和方法覆盖

鉴于上面我们已经把原理都讲了，这一节只有一个问题：
怎么调用到原来类中被category覆盖掉的方法？ 对于这个问题，我们已经知道category其实并不是完全替换掉原来类的同名方法，只是category在方法列表的前面而已，所以我们只要顺着方法列表找到最后一个对应名字的方法，就可以调用原来类的方法：

```c++
Class currentClass = [MyClass class];
MyClass *my = [[MyClass alloc] init];

if (currentClass) {
    unsigned int methodCount;
    Method *methodList = class_copyMethodList(currentClass, &methodCount);
    IMP lastImp = NULL;
    SEL lastSel = NULL;
    for (NSInteger i = 0; i < methodCount; i++) {
        Method method = methodList[i];
        NSString *methodName = [NSString stringWithCString:sel_getName(method_getName(method)) 
                                        encoding:NSUTF8StringEncoding];
        if ([@"printName" isEqualToString:methodName]) {
            lastImp = method_getImplementation(method);
            lastSel = method_getName(method);
        }
    }
    typedef void (*fn)(id,SEL);
    
    if (lastImp != NULL) {
        fn f = (fn)lastImp;
        f(my,lastSel);
    }
    free(methodList);
}   
```
## ✅ category和关联对象

如上所见，我们知道在category里面是无法为category添加实例变量的。但是我们很多时候需要在category中添加和对象关联的值，这个时候可以求助关联对象来实现

```c++
// MyClass+Category1.h
@interface MyClass (Category1)
@property(nonatomic,copy) NSString *name;
@end

// MyClass+Category1.m
@implementation MyClass (Category1)

+ (void)load {
    NSLog(@"%@",@"load in Category1");
}

- (void)setName:(NSString *)name {
    objc_setAssociatedObject(self,
                             "name",
                             name,
                             OBJC_ASSOCIATION_COPY);
}

- (NSString*)name {
    NSString *nameObject = objc_getAssociatedObject(self, "name");
    return nameObject;
}
@end

```

但是关联对象又是存在什么地方呢？ 如何存储？ 对象销毁时候如何处理关联对象呢？
我们去翻一下runtime的源码，在objc-references.mm文件中有个方法_object_set_associative_reference：

```c++
void _object_set_associative_reference(id object, void *key, id value, uintptr_t policy) {
    // retain the new value (if any) outside the lock.
    ObjcAssociation old_association(0, nil);
    id new_value = value ? acquireValue(value, policy) : nil;
    {
        AssociationsManager manager;
        AssociationsHashMap &associations(manager.associations());
        disguised_ptr_t disguised_object = DISGUISE(object);
        if (new_value) {
            // break any existing association.
            AssociationsHashMap::iterator i = associations.find(disguised_object);
            if (i != associations.end()) {
                // secondary table exists
                ObjectAssociationMap *refs = i->second;
                ObjectAssociationMap::iterator j = refs->find(key);
                if (j != refs->end()) {
                    old_association = j->second;
                    j->second = ObjcAssociation(policy, new_value);
                } else {
                    (*refs)[key] = ObjcAssociation(policy, new_value);
                }
            } else {
                // create the new association (first time).
                ObjectAssociationMap *refs = new ObjectAssociationMap;
                associations[disguised_object] = refs;
                (*refs)[key] = ObjcAssociation(policy, new_value);
                _class_setInstancesHaveAssociatedObjects(_object_getClass(object));
            }
        } else {
            // setting the association to nil breaks the association.
            AssociationsHashMap::iterator i = associations.find(disguised_object);
            if (i !=  associations.end()) {
                ObjectAssociationMap *refs = i->second;
                ObjectAssociationMap::iterator j = refs->find(key);
                if (j != refs->end()) {
                    old_association = j->second;
                    refs->erase(j);
                }
            }
        }
    }
    // release the old value (outside of the lock).
    if (old_association.hasValue()) ReleaseValue()(old_association);
}
```
我们可以看到所有的关联对象都由AssociationsManager管理，而AssociationsManager定义如下：
```c++
class AssociationsManager {
    static OSSpinLock _lock;
    static AssociationsHashMap *_map;               // associative references:  object pointer -> PtrPtrHashMap.
public:
    AssociationsManager()   { OSSpinLockLock(&_lock); }
    ~AssociationsManager()  { OSSpinLockUnlock(&_lock); }
    
    AssociationsHashMap &associations() {
        if (_map == NULL)
            _map = new AssociationsHashMap();
        return *_map;
    }
};
```

AssociationsManager里面是由一个静态AssociationsHashMap来存储所有的关联对象的。这相当于把所有对象的关联对象都存在一个全局map里面。而map的的key是这个对象的指针地址（任意两个不同对象的指针地址一定是不同的），而这个map的value又是另外一个AssociationsHashMap，里面保存了关联对象的kv对。
而在对象的销毁逻辑里面，见objc-runtime-new.mm:
```c++
void *objc_destructInstance(id obj) 
{
    if (obj) {
        Class isa_gen = _object_getClass(obj);
        class_t *isa = newcls(isa_gen);

        // Read all of the flags at once for performance.
        bool cxx = hasCxxStructors(isa);
        bool assoc = !UseGC && _class_instancesHaveAssociatedObjects(isa_gen);

        // This order is important.
        if (cxx) object_cxxDestruct(obj);
        if (assoc) _object_remove_assocations(obj);
        
        if (!UseGC) objc_clear_deallocating(obj);
    }

    return obj;
}
```

runtime的销毁对象函数objc_destructInstance里面会判断这个对象有没有关联对象，如果有，会调用_object_remove_assocations做关联对象的清理工作。

**关联对象总结**

由一个manager(AssociationsManager)通过二维map(AssociationsHashMap)统一管理

**实现原理**
<img width="924" alt="image" src="https://user-images.githubusercontent.com/9129983/197445055-022fffda-c6c1-4a3e-8c7b-8c4df73682e3.png">

