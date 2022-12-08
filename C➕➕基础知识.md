
## ✅ 头文件 & 预编译指令

###  1、`#include`指令的原理

编译器在处理每个cpp之前，首先进行一个预处理：将所有的`#include`行**替换成头文件的具体内容，形成一个中间文件**，然后再对这个中间文件进行编译。这个在编译之前的预处理过程 ，称为“**预编译**”过程。

注：如果头文件里还有`#include`，则反复替换，直到没有任何`#include`指令为止。

![image.png](https://upload-images.jianshu.io/upload_images/2470124-fd8b0d2eae2dd4db.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

###  2、预处理指令

预处理指令不是语句，行尾不要加分号

```c++
// #define代入的是文本，而不是值
// 只要把文本原番不动地代入后，检查一下语法是否正确，程序是否合乎逻辑
#define PI 3.14  
#define  MAX(a,b)  a>b ? a : b

// 要定义一个值，通常外加一个小括号
#define  MUL  (1 + 2)
```

#### `#define`的取代办法

在程序中应该尽量少用这两种`#define`，取代的办法是：

(1) 定义变量或const常量
```c++
const double PI = 3.14;
```
(2) 定义inline函数 
```c++
inline int max(int a, int b){
    return  a>b ? a: b;
}
```

### 3、头文件与源文件分离

#### class的分离式写法

把`class`的成员函数的定义写在`class`之外，即`class`的大括号的外面，这种写法：
* 成员变量：还是写在类里面
* 成员函数：在类里保留其函数声明，而函数的定义写在类体之外
* 写在外面的时候，要加上类名限定，其中，`::`可以理解为是表示范围的符号 

```c++
///////////  main.cpp ////////////
class Object
{
public:
   int x;
   void Test(); // (1) 成员函数的声明
};
void Object::Test() // (2) 成员函数写在外边，加上类名限定
{ 
}
```

#### 分开头文件和源文件

按照一贯的原则：类型定义写在`头文件.h`里，函数实现写在`源文件.cpp`里

```c++
///////////  Object.h ////////////
class Object {
public:
   int x;
   void Test();
};

///////////  Object.cpp ////////////
#include <stdio.h>
#include "Object.h"

void Object::Test() {
    printf("x is %d \n", x); // 仍然可以省略this->
}
```

## ✅ C++ 引用

引用在本质上就是指针, 只要与指针用法相对照，就很容易理解了。

### 1、指针类型

```c++
// 定义指针类型
int*
double*
Object*

int a = 123;
int* p = &a; // 指针变量p指向了变量a
*p = 888;
```

### 2、引用类型
```c++
// 定义引用类型
int&
double&
Object&

int a = 123;
int& r = a;   // 引用的定义 ，称作：“r是目标对象a的引用”
r = 999;  // 对r的操作，就是对a的操作, 则目标对象a变成了999
printf("%p", &r); // 打印的是目标对象a的地址
```
引用可以看作是目标对象的一个别名，**对引用的操作其实都是对目标对象的操作**。

```c++
// 使用举例
struct Object {
   int id;
   char name[16];
};
Object a = {1, "hello"};
Object& r = a;
r.id = 2;  // 访问目标对象
strcpy(r.name, "xyz"); // 访问目标对象
```

### 3、注意事项

引用 `必须在定义的时候初始化`，也就是一创建就要与目标对象绑定

```c++
// 以下代码有语法错误❌：
int a = 123;
int& r;  // 语法错！必须初始化！
r = a;

// 相比之下，指针的用法则比较宽松
int a = 123;
int* p; // OK, 指针可以不初始化
p = &a; 
```

### 4、引用的更多用法

* 引用作为**函数的参数**
* 引用作为**函数的返回值**

#### 引用作为函数的参数

和指针类似，引用也可以作为函数的参数，功能相同。“传引用”和“传地址”本质相同
```c++
void test (int& a){
   a = 999;
}
int main(){
   int number = 0;
   test(number);
   return 0;
}
```

所以，参数的传递有两种方式：
* 传值 （效率低）
* 传地址或传引用 (效率高）

#### 引用作为函数的返回值

```c++
// 和指针一样，引用也可以作为函数返回值
int number = 0;  // 全局变量
int& test() {
	int& a = number;
	return a; // 返回引用
}
int main(){
	int& r = test();
	r = 123;  // 修改目标对象的值
	return 0;
}
```

也可以简化如下：

```c++
int number = 0;  // 全局变量
int& test(){
	return number; // 此处作了简化
}
```
⚠️ `return number:` 并不是返回了number的值，而返回了它的引用

#### 返回值作为左值

```c++
int main() {
	test() = 123;
	return 0;
}
```
注：**普通函数的返回值都只是右值，只有返回引用时才能当做左值来用**（不过可读性不高）


### 5、安全问题

和指针一样，引用也有安全性问题 ，主要是检查：`引用的目标对象是否有效？` 比如，以下**引用的目标对象是一个局部变量，那么，在函数退出后目标对象失效**，所以引用也就不能再用了
```c++
int& test() { 
    int target = 123;
    return target;
}
```

### 6、引用总结：

* 引用相当于变量的别名（基本数据类型、枚举、结构体、类、指针、数组等，都可以有引用）
* 对引用做计算，就是对引用所指向的变量做计算
* **`引用在定义的时候就必须初始化`**，一旦指向了某个变量，就不可以再改变，“从一而终”
* `引用在定义时需要添加&，在使用时不能添加&`，使用时添加&表示取地址
* 可以利用引用初始化另一个引用，相当于某个变量的多个别名
* 不存在【引用的引用、指向引用的指针、引用数组】
* 引用没有const，指针有const；（指针有“指针常量”即int * const a,但是引用没有int& const a，不过引用有“常引用”即const int &a = 1）



## ✅ 指针与引用

### 1、指针与强制类型转换

指针类型的强制转换，是指**将指针所指的内容的类型由原先的类型转换为后面的类型**
```c++
int a = 1;
int *p = &a;
float *p1 = (float*)p;
```
`p`和`p1`的值都是`&a`，但是`*p`是将`&a`地址中的值按照`int`型变量进行解释，而`*p1`则是将`&a`地址中的值按照`float`型变量进行解释

### 2、引用
```c++
#include <iostream>
using namespace std;
int main() {
     int a = 99;
     int &r = a;
     cout << a << ", " << r << endl;
     cout << &a << ", " << &r << endl;
     return 0;
}
```
打印出的前一行是两个99，第二行是两个地址的值。注意，`引用在定义时需要添加&，在使用时不能添加&`，使用时添加&表示取地址。

由于引用和原始变量都对应同一份内存，所以对其中一个赋值可以改变该变量及其所有引用的值。如果读者**不希望通过引用来修改原始的数据，那么可以在定义时添加 const 限制，即为常引用**。

在`定义或声明函数时`，我们可以`将函数的形参指定为引用`的形式，这样`在调用函数时就会将实参和形参绑定在一起`，让`它们都指代同一份数据`。如此一来，如果在函数体中修改了形参的数据，那么实参的数据也会被修改，从而拥有“在函数内部影响函数外部数据”的效果。

```c++
#include <iostream>
using namespace std;

//直接传递参数内容
void swap1(int a, int b) {
    int temp = a;
    a = b;
    b = temp;
}

//传递指针
void swap2(int *p1, int *p2) {
    int temp = *p1;
    *p1 = *p2;
    *p2 = temp;
}

//按引用传参
void swap3(int &r1, int &r2) {
    int temp = r1;
    r1 = r2;
    r2 = temp;
}

int main() {
    int num1, num2;
    cout << "Input two integers: ";
    cin >> num1 >> num2;
    swap1(num1, num2);
    cout << num1 << " " << num2 << endl;

    cout << "Input two integers: ";
    cin >> num1 >> num2;
    swap2(&num1, &num2);
    cout << num1 << " " << num2 << endl;

    cout << "Input two integers: ";
    cin >> num1 >> num2;
    swap3(num1, num2);
    cout << num1 << " " << num2 << endl;

    return 0;
}
```
1.  `swap1()` 直接传递参数的内容，不能达到交换两个数的值的目的。对于 `swap1()` 来说，a、b 是形参，是作用范围仅限于函数内部的局部变量，它们有自己独立的内存，和 num1、num2 指代的数据不一样。调用函数时分别将 num1、num2 的值传递给 a、b，此后 num1、num2 和 a、b 再无任何关系，在 `swap1()` 内部修改 a、b 的值不会影响函数外部的 num1、num2，更不会改变 num1、num2 的值。
2.  `swap2()` 传递的是指针，能够达到交换两个数的值的目的。调用函数时，分别将 num1、num2 的指针传递给 p1、p2，此后 p1、p2 指向 a、b 所代表的数据，在函数内部可以通过指针间接地修改 a、b 的值。
3.  `swap3()` 是按引用传递，能够达到交换两个数的值的目的。调用函数时，分别将 r1、r2 绑定到 num1、num2 所指代的数据，此后 r1 和 num1、r2 和 num2 就都代表同一份数据了，通过 r1 修改数据后会影响 num1，通过 r2 修改数据后也会影响 num2。

由于`引用可以改变实参的值，它可以作为函数返回值`，毕竟C++只能return一个变量，多变量的时候可以采用这个办法。但是，在将引用作为函数返回值时应该注意一个小问题，就是`不能返回局部数据`（例如局部变量、局部对象、局部数组等）的引用。

因为，当函数调用完成后局部数据就会被销毁，有可能在下次使用时数据就不存在了，C++ 编译器检测到该行为时也会给出警告。

### 3、引用和指针的区别
```c++
#include <iostream>
int main(int argc, char const *argv[])
{
    int a = 5;
    int *p = &a;
    int &r = a;
    std::cout<<a<<std::endl;
    std::cout<<p<<std::endl;
    std::cout<<&r<<std::endl;
    return 0;
}
//输出：
5
0x7fffffffdca4
0x7fffffffdca4
```

### 4、指针和引用转换

* 指针转引用：把指针用`*`就可以转换成对象，可以用在引用参数当中
* 引用转指针：把引用类型的对象用`&`取地址就获得指针了

#### 指针转引用 
```c++
// 1、函数声明为引用类型
int Discover(std::vector<tDeviceInfo>& pDeviceInfo);

// 2、参数声明为指针类型
std::vector<DeviceData::DeviceInfo>* mDeviceInfo;

// 3、调用函数，指针转引用
Discover(*mDeviceInfo); //加上*就是指针转引用
```

引用没有const，指针有const；（指针有“指针常量” 即 `int * const a`,但是引用没有`int& const a`，不过引用有“常引用”即`const int &a = 1`）

`引用在定义时需要添加&，在使用时不能添加&`，使用时添加&表示取地址

## ✅ 函数

* 命名规则
* 成员函数
* 构造函数
* 析构函数

### 1、命名规则

**类名命名： 一般用名词形式**
```c++
// 例如：
Circle
MemoryPool
GoodObject
```
**成员函数命名： 一般用动词形式**
```c++
// 例如：
Open
Close
SendMessage
```
**成员变量：小写开头**
```c++
// 例如：
m_number
m_server
m_port 
m_buffer
```

### 2、成员函数

定义在`class`内的函数，称为该类的**成员函数**
```c++
class Object
{
public:
   int x;
   int y;
   void Test() {
      printf("hello,world!\n");
   }
private:
   void Test2() { // 该函数被private修饰，不能被外部访问
      printf("I am a private function!\n");
   }
};	

// 使用
Object obj;
obj.Test();  // 点号 .

Object* p = &obj;
p->Test();  // 箭头 ->
```
访问成员函数使用`.`号或 `->`

### 3、函数重载

* 函数名相同、函数参数个数、类型不同、参数顺序不同都是函数重载
* ⚠️ 返回值类型与函数重载无关

**本质：** 采用了`name mangling`或者叫`name decoration`技术

C++编译器默认会对符号名（比如函数名）进行改编、修饰、有些地方翻译为“命名倾轧”

```c++
// display_int
void display(int a) {
}
// display_long
void display(long a) {
}
// display_double
void display(double a) {
}
```
看着函数名一样，但是在编译时对函数名进行`name mangling`技术会变成类似上面那样

```c++ 
struct Person { 
	int m_age; 
	Person() { 
		m_age = 0;
	} 
	Person(int age) { 
		m_age = age;
	} 
} 
// 使用
Person g_person0; // Person()
Person g_person1(); // 函数声明，并不是创建person对象
Person g_person2(10); // Person(int)
```
### 4、构造函数 (constructor)

构造函数：对象被创建时被调用。构造函数是类的一种特殊的成员函数:

* 函数名与类名必须相同，并且没有返回值

```c++
class Circle {
...
public:
    // 不需要传参的构造函数，称为默认构造函数
   Circle () {
      x = y = 0;
      radius = 1;
   }
   
   // 构造函数可以带参数，也可以重载
   Circle(int x, int y, int r) {
       this->x = x;
       this->y = y;
       this->radius = r;
   }
};

// 使用
// 它们在内部调用了不同的构造函数，但表面上没有函数调用过程
Circle  a;
Circle  b(1,1, 4); 
```

构造函数和普通成员函数不一样，`一般不显式调用`，在创建一个对象时，构造函数被自动调用。（由编译器完成）

**默认构造函数**很重要。如果一个类没有默认构造函数，则无法构造数组。一般都要给类定义一个默认构造参数，以方便使用

```c++
// 例如：
class Object
{
public:
	Object(int x){}
};

Object objs[4]; // 错误❌
```

如果一个类没有写任何构造函数，则编译器隐含地生成为其添加一个

```c++
// 相当于添加了
Object::Object()
{
}
```

注意：`只有当你没有写构造函数的时候，才给隐含地加一个构造函数`。一旦你写了一个构造函数，它就不给你加了。

### 5、析构函数(destructor)

析构函数：对象被销毁时被调用。析构函数也不是普通的函数

* 名称固定：类名前加上波浪线~
* 没有返回值
* 不能带参数

注：**析构函数只能有一个，不允许重载**

```c++
class Object {
public:
    ~Object(){
     }
};
```
析构函数从不显式地调用，而是`对象被销毁之时`被编译器自动地调用析构函数，就是对象在销毁之前，做一个清理善后工作。比如，申请来的内存要释放掉，打开的文件`FILE*`要关闭掉...

### 6、成员的初始化与析构

如果成员变量本身也是`class`类型的情况：

* 当对象被构造时，成员变量也被构造（成员变量的构造函数被调用）
* 当对象被析构时，成员变量也被析构（成员变量的析构函数被调用）


**结论:**
* 构造的时候，成员被依次构造: 从前到后。先执行成员的构造函数，再执行自己的构造函数
* 析构的时候，成员被依次析构: 从后到前。先执行自己的析构函数，再执行成员的析构


### 7、初始化列表

```c++
// 方法一 ：初始化的方式
class Object
{
public:
    Object() // 已经对 m_child进行了构造 
    {
       m_child.x = 1;
       m_child.y = 2; // 又多了一步操作
    }
};

// 方法二 赋值方式
class Object
{
public:
    Object() : m_child(1,2)
    {
    }
};
```
第一种方式，性能上更好，所以推荐第一种方式。

初始化成员列表和默认参数一起
```c++
Person(int age = 0, int height = 0) :m_age(age), m_height(height) {
        
};
```

将初始化成员列表和默认参数一起，调用时传参数，方式**感觉定义了3个构造函数**
```c++
Person person1；
Person person2(17)；
Person person3(18,180)；
```

声明和实现分离时，**默认参数必须写在声明里**
```
// 声明
struct Person {
    int m_age;
    int m_height;
    Person(int age = 0, int height = 0);
};

// 实现
Person::Person(int age, int height) :m_age(age), m_height(height) {
    
};
```

## ✅ 拷贝构造函数

拷贝构造函数是一种特殊的构造函数。拷贝构造函数的含义：**以一个对象为蓝本，来构造另一个对象**。

* 它是构造函数，所以函数名是类名、没有返回值 
* 它是特殊的构造函数：**参数形式是固定的**

```c++
class Object
{
public:
    Object( const Object& other ); // 拷贝构造函数
};
```

### 1、拷贝函数的调用

拷贝构造函数`从来不显式调用`，而是由编译器隐式地调用。在以下三种情况：

1、定义对象
```c++
Object a;
Object b(a);  // 或写成 Object b = a;
```

2、动态创建对象
```c++
Object a;
Object* p = new Object(a);
```

3、函数的传值调用
```c++
void Test(Object obj);
```

### 2、注意区分“构造”与“赋值”

**构造：**
```c++
Object a;
Object b = a;  // 或写作  Object b(a);
// 此为“构造”，在创建对象的时候给初值，拷贝构造函数被调用
```

**赋值：**
```c++
Object a(1,2);
Object b; // 调用了构造函数创建了b对象
b = a;  // 此为“赋值”，不会调用拷贝构造函数
```

### 3、可以访问同类对象的private成员

在拷贝构造函数，可以访问参数对象的任意成员，因为它们是同类，所以访问不受限制。
```c++
Object(const Object& other) {
	this->a = other.a;
	this->b = other.b;
}
```

### 4、默认的“拷贝构造函数”

当没有写拷贝构造函数时，编译器会默认提供一个拷贝构造函数。**默认的拷贝动作**：`将每一个成员逐个拷贝`。也就是说，在多数情况下，我们无需操心，编译器会帮我们完成**成员的拷贝**动作。

⚠️ 注意：**除非必要，不要添加拷贝构造函数**。一旦你决定了要添加拷贝构造函数，请仔细检查：

* (1)所有的成员变量，要依次拷贝 （所有成员变量，不要遗漏）
* (2)调用父类的拷贝构造函数 (要么不负责，要么负责全部事情)


**问题：拷贝构造函数非常麻烦，容易遗漏，为什么还要自己写一个拷贝构造函数呢？**

当以下情况发生时，`需要添加拷贝构造函数`：

```c++
class Text
{
public:
    // 构造函数
	Text(const char* str)
	{
		// 申请一块内存, 保存此字符串
		m_size = strlen(str) + 1;
		m_buf = new char[m_size];
		strcpy(m_buf, str);		
	}
	~Text()
	{
		// 释放此字符串
		delete [] m_buf;
	}
private:
	int m_size;
	char* m_buf;
};

int main(){
   // 定义第一个对象
	Text t1("helloworld");
   // 第二个对象以t1为蓝本进行拷贝
	Text t2(t1);
	return 0;
}
```

#### 对象创建
对象`t1.m_buf`，指向一块内存
对象`t2`拷贝了`t1`,  `t2.m_buf`指向了同一块内存

#### 对象析构
对象`t1`析构, `delete [] m_buf`;
对象`t2`析构，`delete [] m_buf`; 出错，`此块内存已经被delete`

⚠️ 错误的根本原因：应该拷贝其数据，而不是拷贝其指针

解决办法:

(1) 正规解决方法：添加拷贝构造函数，拷贝其具体的数据。此种情况称为“深度拷贝”

```c++
Text(const Text& other)
{
	m_size = other.m_size;
	m_buf = new char[m_size];
	strcpy(m_buf, other.m_buf);
}
```

(2) 省事的办法：禁止用户进行拷贝构造，将拷贝构造函数设定为private，一般不这么做

```c++
private:
	Text(const Text& other)
	{
	}
```

🤔️ **疑问：对象有默认的拷贝构造函数吗**？

我们自己自定义了拷贝构造函数，编译器就不会帮我们生成默认的拷贝构造函数，需要自己拷贝完成成员变量初始化，这样就完成了拷贝。如果我们自己不自定义任何拷贝构造函数，编译器默认就会将所有的成员变量值，进行拷贝完成初始化。

## ✅ C++ 继承 & 虚拟继承

语法：`class B : public A {}`。表示类B继承于类A，把A称为父类（基类)，把B称为子类(派生类)。

```c++
class Tutorial
{
public:
	char name[32];
	char author[16];
public:
	void ShowInfo();
};
// 类的继承
class VideoTutorial : public Tutorial
{
};
```

当B继承于A时，则自动将父类中所有`public`成员继承过来，则`VideoTutorial`类中也具有了这些成员，例如：

```c++
class VideoTutorial : public Tutorial
{
public:
	void Play(); // 播放
public:
	char url[128]; // 在线观看的URL地址 
	int visits; // 播放量
};

// 使用
VideoTutorial  cpp_guide;
strcpy(cpp_guide.name, "C++学习指南");
strcpy(cpp_guide.author, "牛逼Class");
strcpy(cpp_guide.url, "http://xxx");
cpp_guide.ShowInfo();
```

### 1、访问修饰符 protected

在描述继承关系时，新增一种访问修饰符 `protected`（受保护的），当一个类成员被修饰为`protected`的时候，有以下规则：
* 该成员不能被外部访问，同private
* 该成员可以被子类继承，同public

所以，`public`和`protected`的成员都能够被子类继承

```c++
class Tutorial
{
protected:
	char name[32];
	char author[16];
public:
	void ShowInfo();
};
```

### 3、虚拟继承

子类可以`重写`从父类继承而来的函数（overwriting)

```c++
class Parent
{
public:
	void Test();
};
class Child : public Parent
{
public:
	void Test(); // 重写父类方法
};
```

如果重写的时候，还是要嵌入调用一下父类的函数，怎么办？
```c++
void Child::Test()
{
	Parent::Test(); // 显式地调用父类的函数
}
```

#### 父类指针指向子类对象

可以将父类指针指向一个子类的对象
```c++
class Parent
{
public:
	int a;
public:
	void Test();
};

class Child : public Parent
{
public:
	int b;
public:
	void Test(); // 重写父类方法
};

int main()
{
	Child ch;
	ch.a = 0x11111111;
	ch.b = 0x22222222;

	Parent* p = &ch; // p指向的对象是Child*
	printf("Parent::a = %d \n", p->a);
	
   // 此时调用的Test()是父类的、还是子类的 ？？
   p->Test();
	return 0;
}
```

* 指针p的类型是`Parent*`
* 指针p指向的对象是`Child*`

#### virtual 关键字

当一个成员函数需要子类重写，那么在父类应该将其声明为virtual

```c++
class Parent
{
public:
// virtual本身表明该函数即将被子类重写
	virtual void Test(); 
};

Parent* obj = new Child(); 
obj->Test();

```

(1)只需要在父类中将函数声明为virtual，子类自动地就是virtual了。
(2)即将被重写的函数添加virtual，是一条应该遵守的编码习惯。
(3)构造函数不能加 virtual


### 4、继承关系中的构造与析构

有Child类继承于Parent类
```c++
class Child : public Parent {}
```

* 子类对象构造时，先调用父类的构造函数，再调用子类的构造函数
* 子类对象析构时，先调用子类的析构函数，再调用父类的构造函数

当一个类被继承时，应该将父类的析构函数声明为`virtual`，否则会有潜在的问题

```c++
class Parent
{
	virtual ~Parent(){}  // 声明为virtual
};

Parent* p = new Child();
delete p;  // 此时，调用的是谁的析构函数？
```

如果析构函数没有标识为`virtual`，则有潜在的隐患，并有可能直接导致程序崩溃。(资源没有被释放，并引申一系列问题）

#### 类的大小，与 virtual关键字的影响

(1) 类的大小由成员变量决定。（这struct的原理相同)

类的大小成员函数的个数无关，即使一个类有10000个成员函数，对它所占的内存空间是没有影响的。

(2) 但是，如果有一个成员函数被声明为`virtual`，那类的大小会有些微的变化。（这个变化由编译器决定，一般是增加了4个字节）


### 5、纯虚函数和纯虚类

什么是纯虚函数？纯虚函数的语法：

* 将成员函数声明为`virtual`
* 后面加上 = 0
* 该函数没有函数体

```c++
class CmdHandler
{
public:
   virtual void OnCommand(char* cmdline) = 0;
};
```

含有纯虚函数的类，称抽象类（或纯虚类)`CmdHandler`中有一个纯虚函数`OnCommand()`。因此，它是纯虚类抽象类不能够被实例化，即无法创建该对象

**问题：不能被实例化，还定义这个类做什么用？**
```c++
CmdHandler ch; // 编译错误！！
CmdHandler* p = new CmdHandler(); // 编译错误！
```

#### 抽象类的实际作用

抽象类/纯虚函数的实际用途：充当的“接口规范” ，相当于Java中的interface语法

接口规范：凡是遵循此规范的类，都必须实现指定的函数接口，通常是一系列接口。凡是`遵循CmdHandler`规范的类，都必须实现指定的函数接口：`OnCommand()`


## ✅ friend关键字

```c++
class Object
{
public:
	Object(int v) : value(v)
	{
	}
private:
	int value;
};

void Print(Object* p)
{
	printf("value: %d \n", p->value);
}
```

在全局函数`print`中无法访问Object对象的私有成员。

在类A中，用`friend`关键字可以将一个全局函数声明为该类的“朋友”。也可以将另一个类声明为该类的“朋友”

```c++
class Object
{
   // 将全局函数Print声明为“朋友”
	friend void Print(Object* p);

   // 将类Something声明为“朋友”
  friend class Something;
};
```

举例
```c++
class Object
{
	friend class Something;
      ....
};

class Something
{
public:
   void Print(Object* p)
   {
	printf("value: %d \n", p->value);
   } 
}
```

应用场景:

**负面作用：** friend是不常用的语句，它破坏了访问修饰符的作用，对类的封装够成威胁。

**正面作用：** 可能的应用场景：在封装一个模块时，模块中有多个类，那么他们之间可以互相声明为朋友以便操作（他们是一伙的）。也就是说，模块内部的类都是朋友，而外部调用者不是朋友、受访问修饰符的限制



## ✅ 操作符重载

* 重载算数操作符
* 重载操作符[]
* 重载关系操作符
* 重载类型转换操作符
* 重载输入输出操作符


用一个类`Fraction`，用于表示`2/3`, `87/890`这种分数
```c++
class Fraction
{
public:
     Fraction(int n ,int d): num(n), den(d)
     {
     }
     int num; // 分子
     int den; // 分母
};

// 定义两个数
Fraction fa(2,3); // 2/3
Fraction fb(3,5); // 3/5 
```
按理来说，两个数是可以进行算术运算的 例如:
```c++
int a = 2;
int b = 3;
int c = a + b;
```
对于我们自定义的`Fraction`这种类型，默认情况下是不支持算术运算的，我们希望它也能够支持`加减乘除`的算术运算

```c++
// 希望可以达到这种效果
Fraction fc = fa + fb;
```

### 1、重载算术运算符

使用`重载运算符`的语法，可以使得自己定义的类支持加减乘除等算术运算符

* 第一种方式: 类操作符
```c++
// 重载加号操作符
Fraction operator + (const Fraction& other)
{
	Fraction result;
    // 本对象和other运算，得出结果并返回
	return result;
}
// 在 fc = fa + fb 语句中，operator+被调用
```

注意：
（1）重载操作符的形式上像一个函数，但它不是函数
（2）名称：`operator +` ，这个是固定不变的
（3）返回值：类型不变，总是为该对象的类型
（4）参数：基本上也不变
（5）受`public/protected/private`的限制 

* 另一种写法：重载全局操作符
```c++
// 重载全局操作符
Fraction operator + (const Fraction& a, const Fraction& b)
{
	Fraction result;
	result.den = a.den * b.den; 
	result.num = a.num * b.den + a.den * b.num; 	return result;
}
```
通常，要将全局操作符的重载声明为类的朋友。当`num/den为private`的时候，必须将此重载的操作符声明为`friend`

注意

* 当类操作符和全局操作符同时被重载时，类操作符被优先调用 （就近原则）
* 各种重载操作符，其形式基本是固定的。（名称、参数、返回值，基本上都是固定写法）给出加号(+)的示例。其他的操作符(-, * , / ) 也是一样的
* 通常，要将全局操作符的重载声明为类的朋友
 
举例：实现两个Point相加，即
```c++
Point p1(10,20);
Point p2(20,30);
Point p = p1 + p2;
```

代码如下：

```c++
class Point{
    friend Point operator+ (const Point &, const Point &);
    int m_x;
    int m_y;
public:
    Point(int x, int y):m_x(x), m_y(y) {}
    void display() {
        cout << "(" << m_x << "," << m_y << ")" << endl;
    }
    // 拷贝构造
    Point(const Point &point) {
        m_x = point.m_x;
        m_y = point.m_y;
    }
}

// 重载全局操作符
Point operator+(const Point &p1, const Point &p2) {
    return Point(p1.m_x + p2.m_x, p1.m_y + p2.m_y);
}
```
既然我们是实现Point的运算符重载,所以最好还是将运算符重载的操作放在Point类内部,不用写成全局函数的好

### 2、重载操作符[]

`[]` 用于访问一组元素中的一个元素，默认地，数组是支持下标访问的。
```c++
int a[5] = {1，2，3，4，5};
a[0] = 111; // 写操作
int b = a[0]; // 读操作
```

`[]`中的下标称为：索引，其作用是用来唯一的标识一个元素

#### 什么时候要重载 `[ ]`

当`一个对象设计用于包含多个元素`时，可以重载操作符[]

比如：一个字符串Text，它包含了多个元素（每个元素是一个字符）
```c++
Text txt("hello world");
char ch = txt[0]; // 'h'
```
比如：在一个DataStore里存储多个Student数据
```c++
DataStore ds;
Student&  st = ds["shaofa"]; // 查找姓名为"shaofa"的记录
```

#### 重载操作符的一般形式
```c++
Element&  operator [] (Type index)
{
}
```

* 其中，名字: `operator[]`，是固定不变的
* 返回值：一般应该返回一个子元素的引用，表示返回值是一个“左值”，可读可写
* 参数：类型可以自己选择，用于指定元素的下标。不一定非要使用`int`，使用其他类型也可以。


示例：Text类用于存储一串文本
```c++
char& operator[] (int index)
{
	return m_buf[index];
}
```

注意：

(1) 操作符[]的返回值类型为`引用`，才算是符合使用惯例。
（即：应该返回一个`左值`）

(2) 元素下标的类型是不一定要用`int`，用`char*`也可以

(3) 操作符`[]`是可以重载的，参数类型不同

(4) 必须考虑元素不存在的情形 

### 3、重载关系操作符 

关系操作符： `<, <=, >, >=, ==, !=`

默认地，编译器不支持对自定义的类进行关系操作。例如，我们想判断两个分数Fraction是否相等

```c++
Fraction fa(2, 3);
Fraction fb(4, 6);
if(fa == fb)  // 编译器报错！不支持==
{
}
```

#### 操作符==的重载方法

(1) 重载类操作符
```c++
class Object
{
public:
    bool operator == (const Object& other){ }
};
```
(2) 重载全局操作符
```c++
bool operator == (const Object& a, const Object& b )
{}
```

代码框架：
```c++
class Fraction
{
public:
	///////////////////////////////
	bool operator == (const Fraction& other)
	{
		return true;
	}

};
```

### 4、类型转换操作符 

C++中允许将一个类型转换为另一个类型
```c++
int a = (int) 1.23;  // 将double转成int
```

比如，现在自己定义了一个类Fraction，表示分数。
那么怎么样才可以把Fraction类型直接转成一个double类型呢？

#### 重载类型转换操作符 ()

```c++
class Object
{
public:
 	operator Type() // Type为目标类型
	{
		Type result;
		return result;
	}
};
```

### 5、输入输出操作符

C++中引入操作符 >> 表示输入， <<表示输出

(注意：位操作里它们承担的意思是：左移位、右移位，这里不要混淆了)

```c++
// 在位操作中：
unsigned int a = 0xAA << 4; 
(左操作数为整型时，表示移位)

Logger lg;
lg << "hello,world";
(左操作数为自定义对象，表示输入输出)
```

演示输出操作符 << 的用法

```c++
// 定义一个类: Logger，用于输出打印日志
Logger& operator << (Type value)
{
	return *this;
}

// 定义一个对象
Logger lg; 
lg << 1;
lg << 2.0;
lg << "hello";
       
// 或者串起来写
lg << 1 << ", " << 2.0 << "hello" ;
```

名称: operator <<
返回值：左值，一般返回对象自己
参数：待输出的数据

**说明**

1. 注意：为什么返回左值？因为，如果不返回左值，就没法串起来写。

2. C++是借用了这两个操作符。
当左操作数为整数时，表示“移位”。当为自定义类型class时，表示“输入、输出”

## ✅ 类型转换

C语言风格的转换

```c
int a = 10；
double d = （double）a;
double d2 = double(a);
```

C++ 中有4个类型转换符
* static_cast
* dynamic_cast
* reinterpret_cast
* const_cast

### 1、const_cast

一般用于去除`const`属性，将`const`转换成非`const`
```c++
const Person *p1 = new Person();
p1->m_age = 10;

// 将`const`转换成`非const`
Person *p2 = const_cast<Person *>(p1);
p2->m_age = 20;
```

### 2、dynamic_cast

一般用于多态类型的转换，有运行时的安全检测

![image.png](https://upload-images.jianshu.io/upload_images/2470124-b9866edeaa2e40c9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


* `dynamic_cast` 会做类型安全检测，将p1 强制转换成子类Student明显是不安全的，当dynamic_cast<Student *>(p1) ,检测到这种操作不安全就会将

```c++
Student *stu1 = NULL 置为空
```
### 3、static_cast

* 对比dynamic_cast, 缺乏运行时安全检测
* 不能交叉互换
* 常用与基本数据类型的转换，非const转const

```c++
int a = 10;
double d = a;
等价于
int a = 10;
double d = static_cast<double> (a);

// 非const转换成const
Person *p1 = new Person();
const Person *p2 = static_cast<const Person *>(p1);
```
### 4、reinterpret_cast

属于比较底层的强制转换，没有任何类型检查和格式转换，仅仅是简单的二进制数据拷贝

```c++
Person *p1 = new Person();
Person *p2 = new Student();

Student *stu1 = reinterpret_cast<Student *>(p1);
Student *stu2 = reinterpret_cast<Student *>(p2);
Car *car = reinterpret_cast<Car *>(p1);

// int 转int 不需要&
int *p = reinterpret_cast<int *>(100);
int num = reinterpret_cast<int>(p);

// int 转 double， 需要加&
int i = 10;
doble d1 = reinterpret_cast<doble &>(i);
```

* 直接将右边的内容拷贝到左边的存储空间

```c++
// int i = 10;
int *p = reinterpret_cast<int *>(0x100);
```
接着，可以通过`int a = （int）p` 将值取出来赋给a，也可以
```c++
int a = reinterpret_cast<int>(p);
```

objc源码举例：

![image.png](https://upload-images.jianshu.io/upload_images/2470124-f0d314dbfd1ca246.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## ✅ C++模版

模板是`创建泛型类或函数`的蓝图或公式。库容器，比如迭代器和算法，都是泛型编程的例子，它们都使用了模板的概念

每个容器都有一个单一的定义，比如向量，我们可以定义许多不同类型的向量，比如 `vector <int>` 或 `vector <string>`

### 1、函数模版

比如： 在一个int型数组中，查找最大的数...

```c++
int findmax (int arr[],  int len)
{
	int  val = arr[0];
	for(int i=1; i<len ; i++)
	{
		if(arr[i] > val) val = arr[i];
	}
	return  val;        
}
```

在一个`double`型数组中，查找最大的数...
在一个`float`型数组中，查找最大的数...
在一个`Object[]`数组中，查找最大的元素...

**算法都是一样的：遍例数组，找出最大值**。只是元素的类型不一样而已。如果每一种类型都重载一个`findmax`函数，是否有点太笨拙了呢？定义一个函数模版，自动适应各个类型：

```c++
// 语法：
template <typename T>
T findmax (T arr[],  int len)
{
	T val = arr[0];
	....
}

// 使用时指定具体类型
int main()
{
	int  arr[ 4] = { 1, 42,  87, 100 };
	int  result = findmax <int> (arr,  4);
	return 0;
}
```
* 算法相同
* 元素类型不同，用T代替

C/C++里的，空白是不影响最终编译结果的，所以以下两个风格结果是一样的 
```c++
// 第一种风格：(推荐风格)
template <typename T>
T findmax (T arr[],  int len)
{
}

// 第二种风格：
template <typename T>  T findmax (T arr[],  int len)
{
}
```

**模板参数可以多个**
```c++
template <typename T> T add(T a, T b) {
    return a + b;
}

// 相当于add函数接受两个参数，这两个参数可以是不通的数据类型
// 返回值是T类型
template <typename T, typename S> T add(T a, S b) {
    return a + b;
}
```

### 2、类模版

**需求**：写一个可变长度的数组类 `Array`，用途于存放若干元素，个数未知...

**设计**：
* 内部动态申请一个`buffer`
* `capacity`: 表示`buffer`的大小
* `size`: 表示`buffer`中已经存放元素的个数
    
**接口：**
* `Size()`: 得到当前一个有多个元素
* `Capacity()`: 最大容量
* `Clear()`: 清空，使size为0， capacity不变
* `PushBack()`: 附加一个元素
* 重载操作符`[]`: 返回第几个元素（像数组一样操作它）
    
    
假设我们这个`Array`类，想要存放数据的类型可能是double、char、float、int...， 我们需要创建多个类吗？IntArray, DoubleArray....太麻烦了，这时候可以运用类模版

```c++
// 语法：，
template <typename T>
class Array
{
};

// 使用时候指定具体类型

Array<double> arr(4); // 创建array，初始capacity为4
arr.PushBack(123);
arr.PushBack(456);
int size = arr.Size();
arr[0] = 100;
```

## ✅ 内存操作new & delete 

回顾`malloc/free`，`malloc`申请而来的只是内存，严格地说并不是“对象”

```c++
// 4个int , 16个字节
int* p = (int*) malloc(16);
for(int i=0; i<4; i++){
    p[i] = i;
}
free(p);
```

在C++中，用`new/delete`操作符取代`malloc/free`

```c++
// 申请一个对象 ：
int*  p = new int; 
delete  p; // 释放

// 申请多个对象 ：例如，申请1024个int对象
int*  p = new int [1024] ;
delete []  p;

// 申请一个int, 一个double
int* p1 = new int;
*p1 = 12;
delete p1; // 用完后释放 

double p2 = new double(12.34);
printf("%f \n", *p2);
delete p2; // 用完后释放

// 申请一个Student对象
Student* s = new Student;
s->id = 12;
strcpy(s->name, "shaofa");
// 用完之后，释放
delete s;

//申请一个长度为10000的char数组，填充为1,2,3,...
char*  arr = new char [10000];
for(int i=0; i<10000; i++)
{
    arr[i] = i + 1;
}
delete [] arr;

```

注意:
* new的返回值直接就是对象指针，不用再转换
* new的时候可以设初始值  new int(12);
* 用new申请的内存，必须用delete释放
* 如果new的时候用了[]，则释放的时候使用delete []操作符


和free一样，delete之后指针所指向的内存不再可用
```
delete p;
p = nullptr; // 最好置为空指针
```

### 1、动态创建对象

对于`class`类型，必须用`new/delete`来创建、销毁。
`malloc/free`是无法胜任的

#### new:动态创建一个对象：
* 申请一块内存
* 内部调用了构造函数

#### delete:释放这个对象：
* 调用了析构函数
* 释放内存

```c++
// 动态创建一个对象
// new的时候构造函数被调用，delete的时候析构函数被调用
Circle* c = new Circle(); // 默认构造函数
Circle* c = new Circle; // 不加括号也可以
Circle* c = new Circle(1,1,4); // 传构造参数
delete c;

// 动态创建多个对象
// ⚠️ 含有“默认构造函数”的类，才可能使用new []一次性地创建多个对象
Circle* c = new Circle[4];
delete [] c;
```

### 2、new与malloc的最大区别

#### new和malloc巨大区别：
   * malloc返回的只是一片内存、不是对象（malloc不负责构造）
   * new返回的是一个可以正常工作的对象（因为它调用了构造函数）

所以，`new/delete` 不仅仅时申请内存这么简单，它是申请了内存，并且构造了对象

```c++
Circle* p = (Circle*)malloc(sizeof(Circle));
// 强转为Circle* ??? 没用，因为没有调用构造函数

double area = p->GetArea(); // !!! 对象不可用
```

### 3、小结

* new得到的是一个对象，malloc得到的不是对象 。因此，C++的类必须用new，不能用malloc
* new一个对象的时候，可以传参，内部会调用构造函数。
* new多个对象（数组）的时候，不能传参数，要求该类必须有默认构造函数

## ✅ 用new创建类对象与不用new的区别

* new创建类对象需要指针接收
* new创建类对象使用完需delete销毁
* new创建对象直接使用堆空间，而局部不用new定义类对象则使用栈空间
* new对象指针用途广泛，比如作为函数返回值、函数参数等
* 频繁调用场合并不适合new，就像new申请和释放内存一样

```c++
// 1. 使用new创建对象
// new申请的对象，则只有调用到delete时再会执行析构函数，如果程序退出而没有执行delete则会造成内存泄漏
CTest* pTest = new CTest();
delete pTest;

// 2. 不使用new，直接使用类定义声明
// 此种创建方式，使用完后不需要手动释放，该类析构函数会自动执行
CTest mTest;

// 例如：
#include <iostream>
using namespace std;
 
class A
{
private:
    int n;
public:
    A(int m):n(m)
    {
    }
    ~A(){}
};
 
int main()
{
    A a(1);  //栈中分配
    A b = A(1);  //栈中分配
    A* c = new A(1);  //堆中分配
　  delete c;
    return 0;
}
```

第一个隐式调用，第二个显式调用，两者都是在进程虚拟地址空间中的栈中分配内存，而第三种使用了new，在堆中分配了内存，栈中内存的分配和释放是由系统管理，堆中内存的分配和释放必须由程序员手动释放

**总结**

一般来说对于一个进程栈的大小远远小于堆的大小。在Window下，栈的大小是2MB，Linux下，默认栈空间大小为8MB。对于堆，比如32位系统最大不超过2G，而64位系统最大不超过4G，当需要`分配一个非常大的内存时，请用new`。

栈是机器系统提供的数据结构，计算机会在底层对栈提供支持：分配专门的寄存器存放栈的地址，压栈出栈都有专门的指令执行，这就决定了栈的效率比较高。

堆则是C/C++函数库提供的，它的机制是很复杂的，例如为了分配一块内存，库函数会按照一定的算法（具体的算法可以参考数据结构/操作系统）在 堆内存中搜索可用的足够大小的空间，如果没有足够大小的空间（可能是由于内存碎片太多），就需要申请足够大小的内存，然后进行返回。显然，堆的效率比栈要低得多。

由上可知，`一般情况不使用new`，直接使用类定义声明，`申请内存特别大`的情况下，或者`作为函数返回值`时，使用`new`创建对象

## ✅ C++面向对象编程

面向对象编程是一种设计思想，并不局限于语言。无论是`C++`, `Java`，还是`C语言`, 或者`Shell`, `Perl`, `Python`，甚至`汇编语言`，都可以实现面向对象编程，“面向对象编程”是设计思想，`C/C++`是实现手段。相对来说，`C++`更容易实现这种设计思想，而C则相对是麻烦了一点。

## 如何实现面向对象编程？

第一步：假设存在一个对象。初步设想它应该提供哪些服务。（把这个对象当成一个工具、或者是一个服务员）

第二步：定义如何使用它的服务，**细化为函数**。
 
 * create/destroy: 创建与销毁对象
 * 其他功能函数：指该对象提供的服务

第三步：选择一种实现方法，写代码完成上述函数接口。

<hr>

**举例子：现在的需求是：需要存储一系列Student对象**

第一步：定义服务
   
假设存在一个对象`DataStore`，它为我们**提供`Student`对象的存储服务**。它提供以下的服务：

* 可以向它加入一个对象
* 可以按ID来查找一个对象
* 可以按ID删除一个对象
* 可以打印显示所有的对象

第二步：细化为函数

* 定义一个类型 (注：成员变量先不用考虑)
```c++
struct DataStore
{
};
```

* 创建与销毁
```c++
DataStore*  ds_create();
void ds_destroy(DataStore*  store);
```

* 其他功能函数：
```c++
// 可以向它加入一个对象
void ds_add( DataStore* store, const Student* obj);
// 可以按ID来查找一个对象
Student* ds_find(DataStore* store, int id);
// 可以按ID删除一个对象
void ds_remove(DataStore* store, int id);
// 可以打印显示所有的对象
void show_all(DataStore* store);
```

* 确定该对象的使用方式
```c++
// 创建一个对象
DataStore* store = ds_create(); 

// 调用ds_add
Student obj;
ds_add(store, &obj);

// 销毁对象
ds_destroy(store);
```

至此，已经完成了面向对象编程的设计工作，接下来选择一种实现，使用链表来实现，把相关的数据放在`DataStore`对象里
```c++
struct DataStore
{
	Student head; // 存一个有头链表
};

// 创建对象
DataStore*  ds_create()
{
	// 动态创建对象
	DataStore* store = (DataStore*)malloc(sizeof(DataStore));
	
      // 初始化
	store->head.next = NULL;
	return store;
}

// 销毁对象
void ds_destroy(DataStore*  store)
{
	// 释放所有相关资源
	Student* p = store->head.next;
	while(p)
	{
		Student* next = p->next;
		free(p);
		p = next;
	}
	// 销毁对象
	free(store);
}

// 添加对象
void ds_add( DataStore* store, const Student* obj)
{
	// 创建对象、复制数据
	Student* copy = (Student*)malloc(sizeof(Student));
	*copy = *obj;
	
	// 添加到链表
	// ...
}
```


