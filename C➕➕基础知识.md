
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

## ✅ C++ 函数
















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


