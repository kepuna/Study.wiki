[Type Encodings苹果官方文档](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ObjCRuntimeGuide/Articles/ocrtTypeEncodings.html)

编译器将每一个方法的返回值类型和参数类型都编码成一个字符串，并且将该字符串和方法选择器关联在一起。它使用的编码方案在其他上下文中也很有用，可以直接使用@encode()编译指令来得到具体的编码。给@encode() 传入一个指定的类型，然后@endode将返回该类型的编码后对应的字符串。

<img width="818" alt="17832390-13FC-47CE-9D6E-28140A6B9A1E" src="https://user-images.githubusercontent.com/9129983/197180763-ba9c15b1-0501-481a-95da-eed8ed2028ae.png">

@encode() 中传入的类型可以是 基本数据类型，例如int、float、double.. 还可以是指针、结构体、联合体、数组、或者一个类…

## 具体的类型编码

注意：

* 这里列出来的有些编码不是@encode()产生的。（关于对象编码的更多信息，请参考Foundation框架参考库中的NSCoder类文档）
* Objective-C不支持long double类型。 @encode(long double)和double一样，返回的字符串都是d

![54D36F76-AE8A-47A5-BA81-E45B19937A27](https://user-images.githubusercontent.com/9129983/197180962-3746538c-cd53-4703-b41c-5150e3baf0f7.png)

数组的类型编码以方括号［array type ］来表示，紧接着左方括号的是数组元素的数量，然后是数据元素的类型。

例如，一个存放了 12个 float指针的数组可以表示如下：
```c
[12^f]
```

* 其中［array type] 对应 An array
* ^type 对应 A pointer to type（指针指向的数据类型）

结构体类型编码的显示是一个大括号里面包含名称和变量的类型编码，例如下面的结构体：
```c++
typedef struct example {
    id   anObject;
    char *aString;
    int  anInt;

} Example;
// 这个结构体对应类型编码是：{example=@*i}
```

括号中首先是结构体标签，然后是一个=符号，接着是结构体中各个成员@encode后对应的编码

* 因为 id   anObject 对应的类型编码是 @
* char *aString 对应的类型编码是  *
* int  anInt 对应的类型编码是 i

如果要表示指向这个结构体的“结构体指针” 的类型编码为:
```c
^{example=@*i}
```

对象（Object）与结构体类似。例如NSObject的编码：
```c++
 typedef struct objc_object {
    Class isa;
 } *id;
// 所以NSObject对应的类型编码为：{NSObject=#}
```
请注意，虽然 @encode() 不直接返回他们，但运行时系统在协议中声明方法时，将表 6-2 中列出的附加编码用于类型修饰符。

<img width="647" alt="C36732B3-0E0B-41D9-B462-8DEC18B4EB3D" src="https://user-images.githubusercontent.com/9129983/197181864-352d90e2-c98f-4d32-9b31-10e52b7efcf8.png">


