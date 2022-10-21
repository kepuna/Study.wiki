## ✅ 十五、typedef和define有什么区别

[typedef和define有什么区别](https://www.cnblogs.com/li-peng/p/3853818.html)


## ✅ 十四、sizeof和strlen的区别

`sizeof`和`strlen`有如下区别：
* `sizeof`是一个操作符，`strlen`是库函数
* `sizeof`的参数可以是数据的类型，也可以是变量。而`strlen`只能**以`’\0’`结尾的字符串**做参数
* 编译器在编译时就计算出了`sizeof`的结果。而`strlen`函数必须在运行时才能计算出来。并且`sizeof`计算的是数据类型占内存的大小，而`strlen`计算的是字符串实际的长度
* 数组做`sizeof`的参数不退化，传递给`strlen`就退化为指针了

有些是操作符看起来像是函数，而有些函数名看起来又像操作符，这类容易混淆的名称应加以区分，否则遇到数组名这类特殊数据类型做参数时就很容易出错。最容易混淆的操作符就是`sizeof`。

## ✅ 十三、变量声明和定义的区别

开发中时刻都用到变量的定义和变量的声明. 知道它们是怎么用，它们的区别如下：

**变量的声明**有两种情况：
* 一种是需要建立存储空间的。例如：`int a` 在声明的时候就已经建立了存储空间。`int a`它既是声明，同时又是定义。
* 另一种是不需要建立存储空间的。 例如：`extern int a` 其中变量a是在别的文件中定义的。对于`extern int a`来讲它只是声明不是定义。

一般情况下常常这样描述：把建立空间的声明称之为“定义”，而把不需要建立存储空间的声明称之为“声明”。

```c
int main() {
    // 这是个声明而不是定义，声明A是一个已经定义了的外部变量
    // 声明外部变量时可以把变量类型去掉如：extern A;
    extern int A;
    //执行函数
    doSomething(); 
}
int A; // 是定义，定义了A为整型的外部变量
```

外部变量的“定义” 与 外部变量的“声明”是不相同的。**外部变量的定义只能有一次**，它的位置是在所有函数之外，而同一个文件中的**外部变量声明可以是多次的**。它可以在函数之内(哪个函数要用就在那个函数中声明)，也可以在函数之外声明 (在外部变量的定义点之前)。系统会根据外部变量的定义(而不是根据外部变量的声明)分配存储空间的。

对于外部变量来讲，初始化只能是在“定义”中进行,而不是在“声明”中。所谓的“声明”，其作用，是声明该变量是一个已在后面定义过的外部变量，仅仅是为了“提前”引用该变量而作的“声明”而已。

* extern 只作声明，不作任何定义。

**我们声明的最终目的是为了提前使用，即在定义之前使用，如果不需要提前使用就没有单独声明的必要。变量是如此，函数也是如此，所以声明不会分配存储空间，只有定义时才会分配存储空间。**

### static声明变量的作用

用static来声明一个变量的作用有二：
* 对于局部变量用static声明，则是为该变量分配的空间在整个程序的执行期内都始终存在
* 外部变量用static来声明，则该变量的作用域只限于本文件模块 

## ✅十二、深入理解字符串

### 字符串的几种形式

* 字符数组  `char buf[128] = “hello”`;
* `char*`指针
* 字符串常量   `“hello,world”`

注意：他们都是char*类型


### 字符串常量

```c
左侧：const char*类型 
右侧：也是const char*类型
const char* str = “hello,world”;
```

字符串常量的类型是const char*，它本身表示一个内存地址，该地址存放了一串字符

**为什么是const char*类型？**

此内存是只读的，在常量数据区

**为什么不需要长度信息？**

C风格字符串不需要另外指定长度，因为规定了结束字符,当到结束符时，认为字符串结束.

### 字符串操作

#### 1、字符串的遍历

```c
遍历：访问字符串的每个字符

int show_string (const char* str)
{
	for(int i=0;  ; i++)
	{
		char ch = str[i];
		if(ch == 0) 
			break; // 发现结束符

		printf("%c ", ch);
	}
	return 0;
}
```

#### 2、字符串的长度

字符串长度：是指从头开始，一直到结束符，中间的字符的个数

```c
// 例如：
// 长度为2
char str[128] = {'h', 'e', 0 , 'n','i', 'c', 'e'};
// 长度为0
char str[128] = {0, 'h', 'e', 0 , 'n','i', 'c', 'e'};


int get_length (const char* p)
{
	int count = 0;
	while( p[count] ) 
		count ++;	
	return count;
}
```

#### 3、字符串的复制

复制字符串，是指将一个字符串的内容复制到目标字符串，包括结束符。
（注：结束符之后的无效数据不被复制）

```c
char  src [] = "hello";  // 源
char  dst[128];     // 目标
int i = 0;
while (1)
{
   dst[i] = src[i] ; 
   if(src [i] == 0) break;   
   i ++;
}
```

关于复制，注意两点：

* 目标缓冲区要足够大，避免越界
* 以下并非复制：
```c
char buf[128] = "hello";
char* p = buf;  // 这不是复制！！
```
复制是指字符串中的每一个字节的复制 


#### 4、字符串的比较

比较方法：逐个字符依次比较，当所有字符全部相同时才认为两者相等。-1, 0, 1

例如：第5个字符分出高低
Jack  : 'J'  'a'  'c'  'k'  '\0'
Jacky : 'J'  'a'  'c'  'k'  'y'   '\0'

例如：第2个字符分出高下，剩余字符不再比较
Jack  : 'J'  'a'  'c'  'k'  '\0'
John  : 'J'  'o'  'h'  'n'  '\0' 

**初学者最易犯的错误：**

```c
char input[128];
scanf("%s", input);
if(input =="yes") // 这比较的是两个地址，永远不会相等
{
    printf("OK");
}
else
{
    printf("Cancel");
}
```

#### 5、删除字符

从一个字符串中间删除一个字符

例如，char str[10] = "hello"
![image.png](https://upload-images.jianshu.io/upload_images/2470124-80cd4043c631f090.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

删除 'e' , 后面的字符需要前移
![image.png](https://upload-images.jianshu.io/upload_images/2470124-549f29a302954d82.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

"hllo"

所以，从字符串中间删除字符，这个操作是一个成本比较高的操作。每次都要移动很多数据。

 (解释什么叫成本：指所需的cpu或内存资源)

```c
void erase(char text[], int index)
{
	int len = strlen(text);
	for(int i = index; i<len ; i++)
	{
		text[i] = text[i + 1]; // 后面的字符前移
	}
}

// 如果只是删除末尾的字符，则成本较低，只需一行代码
text[len-1] = 0;

```

如果要从一个字符串里删除多个不相邻的字符，则最佳方案是复制一份。这样只拷贝一次。(或拷贝2次）

比如，把一个字符串里的所有的 'a' 删掉。

字符串 
 `"China is a great country with a long history"`
按前面的删除方法，有4个'a'，要移动4次数据，这个成本太高了。

用复制的方法替代删除 
```c
void erase(char text[], char del)
{
	int len = strlen(text); // 原字符串长度

	int count = 0;
	char* copy = (char*) malloc(len + 1);
	for(int i=0; i<len; i++)
	{
		char ch = text[i];
		if(ch != del )
		{
			copy[count] = ch;
			count ++;
		}
	}
	copy[count] = 0; // 添加结束符
	
	strcpy(text, copy); // 拷回原字符串
	free(copy); // 释放内存
}

```

#### 6、插入字符

向一个字符串中间插入字符
* 同样地，也是成本比较高的操作，需要移动大量数据
* 需要保证目标缓冲区足够大，防止越界

用复制的方法替代插入

```c
void insert(char text[], int index, char ins)
{
}
```

## ✅ 十一、位运算

很多轮子的源码底层都会用到大量的位运算, 比如最经典的用 `“>>1”代替“/2”`, 比如`加密解密算法、哈希算法、置位`等等，都要用到位运算。因为,这可以提高性能, 加减乘除底层其实都是通过位运算实现的.

### 一、按位与（ & ）

按位`&` 操作 通常用于`二进制取位操作`

例如： 一个数 `&(and) 1` 的结果就是取二进制的最末位

这可以用来判断一个整数的奇偶，二进制的最末位为0表示该数为偶数，最末位为1表示该数为奇数.
相同位的两个数字都为1，则为1；若有一个不为1，则为0

```c
00111
11100
（&或者and）
----------------
00100
```

### 二、按位或（ | ）

按位或操作通常用于`二进制特定位上的无条件赋值`

例如： 一个数 `|(or) 1` 的结果就是把二进制最末位强行变成1
如果需要把二进制最末位变成0，对这个数or 1之后再减一就可以了

```c
00111
11100
（|或者or）
----------------
11111
```

### 三、按位异或（ ^ ）

按位`异或`运算通常`用于对二进制的特定一位进行取反`操作
按位`异或`运算的逆运算是它本身，也就是说两次`异或`同一个数最后结果不变

0和1`异或`结果为1
1和0`异或`结果为1
1和1`异或`结果为0
0和0`异或`结果为0

```c
00111
11100
（^或者xor）
----------------
11011
```

### 四、右移位运算 ( >> )

右移1位即除以2，并且取整

```c
m_Height>>4相当于：m_Height/16
```

### 五、左移位运算 (  << )

若左移一位，则其数值变为` a*2`

### 六、按位取反 ( ~ )

按位取反也就是`基于二进制`进行的一个操作. 所不同的是，在完成按位取反之后，还需要转换为“原码”

如果开始二进制是 :  `00111`
按位取反后的二进制: `11000`

⚠️: 比如十进制数字： `57`

表示成8位二进制是 : `00111001`
按位取反后的二进制:  `11000110`

`负数`在计算机里要用其`补码`来表示: 补码 = 符号位以后按位取反 + 1

所以我们得到的(`11000110`)是一个补码, 知道了补码,然后求`原码`:

负整数原码 = 补码除符号位后按位取反 + 1

所以`11000110` 除符号位以后按位取反后为 10111001 再加1 则为(10111010)

10111010 换成十进制为:`-58`
因此 `~57 = -58`

```c
例如: 32位cpu下, 计算~5的值, 过程如下：

5 的二进制为：0000 0000 0000 0000 0000 0000 0000 0101
~运算后: 1111 1111 1111 1111 1111 1111 1111 1010

如果忘记了负数的二进制表达方式, 可能会以为它(1……1010)应该表示-10

计算机使用补码表示负数, 所以
求原码 = 1111 1111 1111 1111 1111 1111 1111 1010 除符号位后取反 + 1 
      = 1000 0000 0000 0000 0000 0000 0000 0110
换成十进制等于: -6
即~5 = -6
因此，可以总结出~按位取反的计算结论是：~n = -(n+1)
例如: ~5 = -(5+1)
~3 = -(3+1) = -4 // 3按位取反后的十进制结果是: -4 ,即 ~3 = -4
~-4 = -(-4+1) = 3
```

#### 按位取反应用

```c
unsigned int a, b;
a=3; // 按位取反后的十进制结果是: -4 ,即 ~a = -4
b=~a;
printf("b is %d\n",b); // -4
a=~b;
printf("a is %d\n",a); // 3
```

✅ : 大胆猜测下, 关联对象中 HashMap的key 按位取反的原因是否是这样的原因

按位取反中，~-1=0，~0=-1, 在C语言中,非0即为真

#### 底层其他常用位运算

常可以看到这样的表达 `a|=b` ，意思是`a =（a|b）`, 这与 `a+=b`有点类似(`a = a+b`)

```c
int  a =  1 , b =  2 ,c =  4 ; // 0x0001,0x0010,0x0100
a |= b; // a = 0x0011 = 3
b |= c; // b = 0x0110 = 6
```

这种表达很有用，这个方式在很多需要一个值标识多种状态下普遍适用


## ✅十、函数作为函数的参数

```c
// 方式一 
// 定义了一个函数指针类型
typedef int (*FuncPointer) (int, int);

int mineFunc(int a, int b, FuncPointer func) {
    return func(a, b);
}

// 方式二
// 定义了FuncType这种函数数据类型
typedef int FuncType(int, int);

int mineFunc2(int a, int b, FuncType func) {
    return func(a, b);
}

int add(int a, int b) {
    return a + b;
}

int sub(int a, int b) {
    return a - b;
}

int main(int argc, const char * argv[]) {
    int res = mineFunc(5, 2, sub); // 2
//    int res = mineFunc(5, 2, add); // 7
    int res2 = mineFunc2(5, 2, add); // 7
    printf("res = %d\n res2 = %d\n",res,res2);
    
    return 0;
}
```

## ✅九、标准库函数

**何为标准库函数？ **

就是这套函数在任何平台上都被支持、且保证函数功能一致（基本一致）
    使得你的同一个源码，在windows编译运行的结果、和在linux上编译运行的结果相同。（不需要修改代码）

### sprintf与sscanf

```c

#include <stdio.h>
// sprintf与sscanf  字符串的格式化与解析, 实际工程中常用的一对函数

sprintf – 格式化字符串, 首字母s表示string
sscanf   - 解析字符串

例：
char buf[128];
sprintf(buf, "Name:%s , Age:%d", "shaofa", 33);

// 或
char* buf = (char*)malloc(128); 
sprintf(buf, "Name:%s , Age:%d", "shaofa", 33);

// sscanf用于提取字符串的字段
// sscanf的返回值表示实际解析出的字段的个数
// sscanf适用于提取数字，不能提取字符串
const char* text = "2015-12-13";
int year,month,day;
int n = sscanf(text, "%d-%d-%d", &year, &month, &day);
if( n != 3) {
	printf("bad format!\n");
}
```

### rand与srand : 随机数的生成

```c
#include <stdlib.h>
// rand 与 srand    随机数的生成

// 每次rand()的返回值是不同的数
for(int i=0; i<10; i++){
	printf("%d \n", rand());
}

// 通常地，要对rand()返回的结果取模，使其坐落在一个区间内

// 比如，要在100和160之间随机取一个数。其中，60是区间长度
int r = rand() % 60 + 100;

// 比如，要在0.00和1.00之间取一个小数
int r = rand() % 100;
double rp = r / 100.0; // 转成小数

```

应用举例：彩票随机下注
有一种彩票叫“七星彩”，每次生成的中奖号码是7个届于0~9之间的随机数字。

```c
srand (time (NULL));
int code[7];   // 一注号码为7个数字
for(int i=0; i<7; i++)
{
	   int r = rand () % 10; 
	   code[i] = r;
}
```

### 获得当前系统时间

#### 1、使用time()函数获取当前时间 

```c
// time_t类型：是一个整数，可以强转为int型来打印
// time_t的是一个整数，跟编译器有关，通常是32位整数或64位整数
time_t now = time(NULL);
printf("now: %d \n", (int) now);

```

#### 2、转化成“年月里时分秒”

可以把time_t转成年月日时分秒
```c
// 使用localtime()函数
// 输入参数：time_t*
// 返回值  : tm*
// 其中，tm是一个struct类型，包含了年、月、日、时、分、秒、星期等详细信息
tm * localtime(const time_t *p);

// struct tm的定义
struct tm 
{
    int tm_sec;   // 秒: 0~59
    int tm_min;   // 分：0~59
    int tm_hour;  // 时: 0~23
    int tm_mday;  // 日：1~31
    int tm_mon;   // 月：0~11
    int tm_year;  // 年: +1900
    int tm_wday;  // 星期几: 0~6，其中0表示星期日
    int tm_yday;  // 这一年的第几天: 0~365
};

// 转化成“年月里时分秒”

time_t now = time(NULL);	
tm info = *localtime(&now); // 保存结果

int year = info.tm_year + 1900;
int month = info.tm_mon + 1;
int day = info.tm_mday;
int hour = info.tm_hour;
int minute = info.tm_min;
int second = info.tm_sec;
```

例：求出自今天起、300天以后的日期值

```c
time_t now = time(NULL); // 当前时间
now += 300 * 24 * 3600;  // 加上时间间隔
tm info = *localtime(&now);
```

#### 3、年月里时分秒”转换为time_t?

我们可以把一个时间转成time_t, 比如，"2015-02-01 00:00:00" 转成 time_t

```c
// 使用mktime函数
time_t mktime(tm * p);

time_t convert(int year, int month, int day, 
		int hour, int minute, int second)
{
	tm info = {0};
	info.tm_year = year - 1900;
	info.tm_mon  = month - 1;
	info.tm_mday = day;
	info.tm_hour = hour;
	info.tm_min = minute;
	info.tm_sec = second;
	return mktime(&info);
}

例：计算两个日期之间隔了多少天
比如，“2015-4-6”到“2013-2-2”

time_t start = convert(2013,2,2,0,0,0) ;
time_t end = convert(2015,4,6,0,0,0);
// 差值
int  diff = (int)(end – start);
// 计算是多少天
int  days = diff / (24*3600);

```

## ✅八、动态分配内存 malloc & free

需要用一个数组来保存用户的输入，但是却不知道用户会输入多少条数据。

* (1) 如果设一个太大的数组，则显得浪费内存
* (2) 如果设得太小，又怕不够

**问题：如何做到恰好够用、又一点不浪费呢？**

> C/C++里，要求数组长度为常量

```c
int Contact[100]; // 长度必须在代码里固定

// 不能这样
int n = 0;
scanf(“%d”, &n);
int Contact[n]; // 编译错误！！数组长度必须为常量❌
```

### 动态内存分配 – malloc/free

系统中存在一个内存管理器(MM, Memory Manager)，它负责管理一堆闲置内存。它被设计用于解决此类问题。

MM提供的服务：应用程序可以向MM申请（借出）一块指定大小的内存，用完之后再释放（还回）。

```c
例如：
void* ptr = malloc (1024); // 申请，从MM借出内存
free(ptr); // 释放，还回MM
```
* malloc函数申请的内存空间要用一个指针类型的变量指向其首地址
* 上面在堆内存开辟了1024个字节

#### 1、malloc函数

```c
// 参数size: 指定要申请的内存空间的大小
// 返回值: void* ，指向这一块内存地址
// (MM不关心你拿这块内存来存储何种数据，所以返回void*)
void* malloc(int size)
```

应用程序在使用malloc时，要把返回值转换成目标类型。


```c
// 例如，要申请一块空间存放1000个Contact对象，则：

int size = 1000 * sizeof(Contact);
Contact* p = (Contact*) malloc(size);
```

这块内存和数组没有本质区别，用法完全相同。

#### 2、free函数

```c
// ptr: 先前malloc返回的内存地址
// 返回值: void* ，指向这一块内存地址
void free(void* ptr)
```

需要先计算需要多少字节的内存空间

```c
// 举例： 
char* p = (char*)malloc(8); // 申请8个字节
for(int i=0; i<8; i++)
{
   p[i] = i + 1;
}
free(p); // 释放 （只需要释放p，不要被循环误导）

// 举例：
int size = 4 * sizeof(Contact);
Contact* p = (Contact*) malloc (size);
p[0].id = 1;
strcpy(p[0].name, “shaofa”);

free (p);

// 举例：
// 用户自己决定要输入多少条记录
int n = 0;
scanf(“%d”,&n); 

// 用户需要多少，就分配多少内存
int size = n * sizeof(Contact);
Contact* p = (Contact*) malloc(size);

// 释放
free(p);

```
数组举例子：
```c
double * pdoubles[10]; // 定义要一个指针数组
for(int i=0; i<10; i++) {
    pdoubles[i] = malloc(sizeof(double));
    if(pdoubles[i] == NULL) { // 判断是否成功分配
        printf("report malloc error");
    }
}

// 释放分配的内存
for(int i=0; i<10; i++) {
    if(pdoubles[i] != NULL) {
       free(pdoubles[i])
    }
}
```


释放的时候需要注意， 因为在for循环执行之后，p的地址往前移动了10， 所以需要减去10， 然后再释放p，不然会有问题

```c
char *p = (char *) malloc(4);
p[0] = 10;
p[1] = 11;
p[2] = 12;

// 等价
*p = 10
*(p+1) = 11
*(p+2) = 12

```
// 当销毁时只需要free一次，malloc了几个字节就会free几个字节，和char类型还是int类型无关
free(p);

**在一个函数中动态分配的内存,在另一个函数中操作这块内存**

```c
void func(int *q) {
    *q = 200;
}

void func2() {
    int *p = (int *)malloc(sizeof(int));
    *p = 10;
    
    printf("%d\n",*p); // 10
    func(p);
    printf("%d\n",*p); // 200
    free(p);
}
```


### 关于MM

(1) MM是一个系统级的东西，所有的应用程序都向同一个MM申请内存。

(2) 何为借出？实际上，在内存被借出时，MM只是把它管理的内存标记了一下，表示该段内存已经被占用。比如，它把每一段被占用的内存给记录下来（首地址，长度)
  `(p0,n0) (p1, n1) (p2, n2) ...`

(3) MM非常慷慨：①只要有人`malloc`，它都同意借出 ②你不归还，它永远不会主动要求你`free`。

(4) MM管理的内存区域称为“堆”Heap

这意味着，用户程序应该自觉得及时`free`，以便不耽误别的应用程序的使用。如果有个应用程序不停地`malloc`，而不`free`，那最终会用光MM的内存。当MM没有更多闲置内存时，`malloc`返回`NULL`，表示内存已经用完。

再次重申：`应用程序在malloc之后，应该尽早free`!

**使用原则：需要的时候再申请，不需要的时候立即释放**



### 为何free的时候只需一个首地址呢？为什么不传递长度？

实际上，MM对借出的内存块进行标识
  `(p0, n0)  (p1, n1) (p2, n2) ...`
它内部已经保证任意两块内存不会“交叠”，即不会重叠，不会把一块内存同时借给两个应用程序使用。

所以，每块内存的首地址都是不同的，在`free`的时候只需要指明首地址即可。

### 何为“对象”

对象指的一块内存

```c
// a是一个对象，即存放着一个对象的数据
Contact a;  

// 确切地说：p指向了一个对象
Contact* p = (Contact*) malloc(sizeof(Contact));

```

示例：用Citizen表示一个市民，用Car表示一个辆车。他起初没有车，但未来可能有一辆车。

```c
struct Car
{
    char maker[32]; // 制造商
    int  price;  // 价格
};
struct Citizen
{
    char name[32]; // 名字
    int  deposite; // 存款
    Car* car;  // NULL时表示没车
};

// 定义一个对象,开始没车
Citizen shaofa = { “shaofa”, 100, NULL };

// 后来，他可能买了一辆车
void buy(Citizen* owner)
{ 
    // 创建一个对象
    Car* car = (Car*) malloc(sizeof(Car));
    strcpy(car->maker, “Chevrolet”);
    car->price = 10;

    // 保存此对象 (确切地说是记住了指针）
    owner->car = car; // 有车了
    owner->deposite -= car->price; // 钱没了
}

// 终有一天，这车会报废...
void discard(Citizen* who)
{
    free(who->car); // 此对象被销毁
    who->car = NULL;  // 回到无车状态   
}

// 也有可能会买给别人
void sell(Citizen* owner, Citizen* other)
{
    Car* car = owner->car;
    car->price *= 0.5; //半价出售
    other->car = car; // 别人拥有了这辆车

    owner->deposite += car->price; // 收回一部分成本
    //free(car); // oh,no! 不能free，这车在别人手里 ❌
    owner->car = NULL;  // 回到无车状态   
}
```

### malloc和free注意事项

#### 1、不是malloc的指针，不可以free

```c
例如：
  int a = 10;
  int* p = a;
  free (p ); // 开什么玩笑？？这个指针根本不是从MM那里借来的
```

#### 2、malloc的内存，必须及时free

怎么样才算“及时”？ “不及时”会怎样？

MM里可用的内存是有限的，你用完了就得尽快还，因为别的应用程序也需要MM的内存。

只借不还，积累到一定程度，MM没有更多内存可用，于是malloc返回NULL。
```c
while(1)
{
   void* ptr = malloc(1024*512);
}
```

#### 3、要free必须free首地址

```c
错误的例子：
char* p = (char*) malloc(100); // 100个字节
free (p+50); // 借了100, 只还50？
```

要还就得全还，否则MM那边处理不了

#### 4、malloc的返回值需要检测
```c
char* ptr = (char*) malloc(1024); // 512K
if(ptr != NULL)
{
    ...
}
```
原因是：MM可能此时没有闲置内存可用。（虽然这种情况一般不会发生）

#### 5、free之后，该指针不应再使用

free之后，该内存交还给MM，该内存不再可用（失效）

```c
// 以下代码是错误的：
char* p = (char*) malloc(100); 
free (p); 
for(int i=0; i<100; i++)
{
   p[i] = i; //该内存已经被free，绝不可继续使用！
}

// 良好的编程习惯是：
free(p);
p = NULL;  // 置为空指针
```

#### 6、malloc得到的内存，可以任意位置释放

不一定要在相同的函数里释放，在应用程序的任意一个角落释放都是有效的。

**也就是说：这一块内存被malloc出来之后，完全交给你处置**



### 内存处理函数

#### 1、memset()

```c
void *memset(void *s, int ch, size_t n);
```
功能：将`s`中当前位置后面的`n`个字节 （typedef unsigned int size_t ）用 `ch` 替换并返回 `s` 

参数：

```c
s：需要操作内存s的首地址
ch：填充的字符，ch虽然参数为int，但必须是unsigned char， 范围为 0-255
n：指定需要设置的大小
返回值：s的首地址

例如：
int *p = (int *)malloc(sizeof(int) * 10);
memset(p, 0, 40); // 重置内存空间的值
```

#### 2、 memcpy()

```c
void *memcpy(void *dest, void *src, unsigned n);
```

参数：
```c
dest： 指向用于存储复制内容的目标数组，类型强制转换为 void* 指针。
src： 指向要复制的数据源，类型强制转换为 void* 指针。
n： 要被复制的字节数

返回值
该函数返回一个指向目标存储区dest的指针
```

#### 3、 memmove()

```c
void *memmove( void* dest, const void* src, size_t n);
```

功能：由`src`所指内存区域复制`n`个字节到`dest`所指内存区域。

`memmove()`功能用法和`memcpy()）`一样，区别在于：`dest`
和`src`所指的内存空间重叠时，`memmove()`仍然能处理，不过执行效率比`memcpy()`低一些

## ✅ 七、函数

### 局部变量：作用域

生命期开始：自定义之处起生效
生命期结束：所在大括号结束
```c
int main()
{
   if(1)
   {
      int b=123; // b生效 (定义之处开始)
   } // b已经失效
   
   // 不可以访问一个已经失效的变量 ❌
   printf("%d \n", b); 
   return 0;
}

int test()
{
   int a = 111; // a生效
   if(1)
   {
      printf("a: %d \n", a);
   } 
   return 0;
} //a失效

名称的覆盖: 本层的变量名覆盖上一层的变量名

int test2()
{
   int a = 1;
   {
      int a = 2;  // 每一层大括号，都是一个新的上下文
      printf("%d \n", a);
   }
   printf("%d \n", a);
   return 0;
} //a失效
```


### 全局变量：永不失效的变量

定义在函数之外的变量，称为全局变量。
全局变量永不失效，每个函数都可以访问。

```c
int number = 1;
void test()
{ 
   number = 2;
}
int main()
{
   printf("number: %d \n",number);
   number ++;
   printf("number: %d \n",number);
   test();
   printf("number: %d \n",number);
   return 0;
}
```

### 如何选择：局部变量与全局变量

* 只要能用局部变量解决的问题，就不用全局变量。

* 当你发现局变量解决不了一个问题的时候，考虑用全局变量


### C语言的麻烦之处

C语言不允许函数重名，所以不能实现函数重载，这给程序员带来了不小的麻烦
可以使用C++实现函数重载

### 返回指针的函数

指针也是C语言中的一种数据类型，因此一个函数的返回值肯定可以是`指针类型`的

返回`指针类型`的函数，比如下面这个函数，返回一个指向char类型变量的指针

```c
// 将字符串str中的小写字母变成大写字母，并返回改变后的字符串
// 注意的是：这里的参数要传字符串变量，不能传字符串常量
char * upper(char *str) {
    // 先保留最初的地址。因为等会str指向的位置会变来变去的。
    char *dest = str;
    
    // 如果还不是空字符
    while (*str != '\0') {
        // 如果是小写字母
        if (*str >= 'a' && *str <= 'z') {
            // 变为大写字母。小写和大写字母的ASCII值有个固定的差值
           *str -= 'a' - 'A';
        }
        // 遍历下一个字符
        str++;
   }
   // 返回字符串
   return dest;
}

int main()
{
    // 定义一个字符串变量
    char str[] = "jia";
    // 调用函数
    char *dest = upper(str);
    printf("%s", dest); // JIA
    return 0;
}

```

### 指向函数的指针

#### 1、为什么指针可以指向一个函数？

函数作为一段程序，在内存中也要占据部分存储空间，它也有一个起始地址，即函数的入口地址。`函数有自己的地址`，那就好办了，我们的`指针变量就是用来存储地址`的。因此，可以利用一个指针指向一个函数。

其中，函数名就代表着函数的地址。

#### 2、指向函数的指针的定义

```c
int sum(int a, int b) {
    return a + b;
}

int main()
{
    // 定义一个指针变量p，指向sum函数
    int (*p)(int a, int b) = sum;
    // 或者 int (*p)(int, int) = sum;
    // 或者 int (*p)() = sum;
    
    // 利用指针变量p调用函数
    int result = (*p)(1, 3);
    // 或者 int result = p(1, 3);
    
    printf("%d", result); // 4
    return 0;
}
```

指向函数的指针变量主要有两个用途：

* 调用函数

* 将函数作为参数在函数间传递


```c
int sum(int a, int b) {
    return a + b;
}

int minus(int a, int b) {
    return a - b;
}

void counting( int (*p)(int, int) , int a, int b) { 
    int result = p(a, b);
    printf("计算结果为：%d\n", result);
}

int main()
{
    // 进行加法运算
    counting(sum, 6, 4);
    
    // 进行减法运算
    counting(minus, 6, 4);
    return 0;
}
```

如果以后想再增加一种乘法运算，非常简单，根本不用修改counting函数的代码，只需要再增加一个乘法运算的函数

```c
int mul(int a, int b) {
    return a * b;
}
```
然后counting(mul, 6, 4);就可以进行乘法运算了


## ✅六、结构体

### 结构体基本形式

```c
struct  TypeName
{
    // Members
};
```

其中，`struct`是关键字, `TypeName`为新类型的名称, `Members`则是一系列成员变量。


```C
例如，
struct Contact
{
   int id;
   char name[16];
   char phone[16];
};

```
定义一个新类型`Contact`，成员变量有id, name, phone

### 结构体运用

新类型的使用和基本类型差不多...

```c
(1)定义一个结构体变量
Contact  c;

(2)定义结构体数组
Contact  cs[4];

(3)结构体指针
Contact*  pc = &c;

(4)结构体作为函数参数
void test(Contact c);

(5)结构体作为返回值类型
Contact make(int id);

```

#### 1、变量定义和初始化

```c
// 定义一个变量，不给初始值
Contact  a; 
// 后边给成员赋值
a.id = 201501;
strcpy(a.name, "John");
strcpy(a.phone, "15913245635");


// 定义时初始化：用大括号将各个成员的初始值列出,按顺序列表 
Contact a = 
{ 
    201501,       // int的初始化
   "Jennifer",  // char数组的初始化
   “13810022334”
};


// 可以只初始化部分成员变量
Contact a = { 201501, "John"}; //只初始化前2个成员

// 也可以直接清零,则该变量的每一位都是0
Contact a = {0}; 


```
初始化时：
* ①注意使用大括号，末尾要加分号结束
* ②各字段的初始值要与该字段的类型匹配
* ③各初始值以逗号分开
按顺序初始化

#### 2、结构体变量可以互相赋值

```c
Contact a = { 20141003, "John", "15913245635"};
Contact b = a;
```

#### 3、结构体的成员可以是结构体

```c
struct Score
{
   float chinese;
   float english;
   float math;
};
struct Student
{
   int id;
   char name[16];
   Score  score; // 此成员变量的类型是struct
};

// 访问成员的子成员：仍然是使用点号
Student s;
s.score.english = 89.5;
```
注意前后顺序：把Score类型的定义放在Student的前面

**另外一种形式：** (这种应用场景相对复杂）

```c
struct Student
{
   int id;
   char name[16];
   Score* ps; // 使用指针，而不是直接包含 
};

Score _score = { 88.0, 90.0, 98.0};
Student _stu;
_stu.ps = &score;
```


#### 4、定义数组

和基本类型一样，定义时可以初始化，也可以不初始化

```c
// 定义，不初始化
Contact cs[4];
cs[0].id = 201501;
strcpy(cs[0].name, "John");
strcpy(cs[0].phone, "15913245635");


// 定义时初始
Contact cs[4] = 
{
	{201501, "John",     "18601011223"},
	{201502, "Jennifer", "13810022334"},
	{201503, "AnXi",     "18600100100"},
	{201504, "Unnamed",  "18601011223"}
};

```

#### 5、结构体指针

```c
Contact a = { 20141003, "John", "15913245635"};
Contact* p = &a;

// 使用箭头->够p访问各成员变量
printf("id: %d, name: %s \n", p->id, p->name);

也可以写作： (*p).id ，但一般大家不会这么写

```

#### 6、结构体作为函数参数

和基本类型一样，可以作为函数参数

```c
// 传值
void test(Contact a)
{
    printf("id: %d , name: %s \n", a.id, a.name);
}
// 传地址
void test(Contact* p)
{
    printf("id: %d , name: %s \n", p->id, p->name);
}

void test2(const Contact* p)
{
    printf("id: %d , name: %s \n", p->id, p->name);
}

```

结构体的体积较大，占用的内存空间较多，往往不使用传值方式

使用传值方式两大问题：
（1）空间因素：使用了更多的内存空间
（2）时间因素：将值拷贝到参变量who，要花费较多的cpu

结构体作为函数的参数时，总是用“传地址”方式。如果只是输入参数，则加上`const`修饰


#### 6、结构体作为函数返回值

```c
Contact  make (int id)
{
   Contact a;
   a.id = id;
   return a; // 像基本类型一样
};

// 但通常我们写成这样，来做返回值
void make(int id, Contact* a)
{
   a->id = id;
}
```

### 匿名struct

只定义变量，不定义其类型。（只想定义一个变量，因而不需要类型）

```c
// 该struct没有命名，编译器会内部分配一个名字
struct 
{
   char guid[128];
   int  user_id;
}info;    

void main()
{
      info.user_id = 8780087;
      strcpy(info.guid, 
           "{cfff140d5-af72-44ba-a763-c861304b46f8}");
}
```

### ⚠️ 结构体注意事项

**结构体默认只支持`=`，不支持其他运算：加减乘除...**

```c
Contact a, b;
Contact c = a + b; // 编译错误！不支持加法
```

**杜绝非正规写法**

可以把结构体的类型定义写在函数内部，语法上允许，不建议这么写：之所以要自定义一个类型，最终目的是要重用，这样定义的类型无法重用

```c
int main()
{
	struct Contact
	{
		int id;
		char name[16];
		char phone[16];
	};

	Contact a = { 20141003, "AnXin", "18601011223"};
	return 0;
}
```

另一种非正规写法： 直接把变量名写在后面..

```c
struct Contact
{
	int id;
	char name[16];
	char phone[16];
}a, b;
```
类型的定义一般是放在头文件里


### C语言-深入理解结构体

内存对齐（也称字节对齐）：
一个变量占用`n`个字节，则该变量的起始地址必须是n的整数倍，即：`存放起始地址 % n = 0`

如果是结构体，那么结构体的起始地址是其所有成员中`字节数最大的那个成员的数据类型`的整数倍

### 结构体的内存对齐问题

```c
struct Object
{
	char a; // 1个字节
	int  b; // 4个字节
};

printf("%d \n", sizeof(Object)); // ??? 不是1+4, 结果和我们那想象的不一样，因为存在结构体对齐问题

```
因为存在内存对齐, 上面的结构体并不是我们想象中占用5个字节,而是占用了8个字节，因为结构体中所占字节最大的成员是 `int  b` 4个字节，所以结构体有2个成员，结构体占的字节必须是 4的整数倍： 2 x 4 = 8 个字节

为什么要对齐：
因为cpu的指令要求，只能在对齐的地址上存取，属于指令集的语法要求。不对齐就没法存取。内存对齐,就是用空间来换取时间,提高执行效率，虽然可以手动关闭内存对齐，但是永远不要这么做
（并不是所有的cpu都有此限制）

为了实现对齐，编译器会对结构体进行填充Padding...
 (注：`C/C++标准没有规定一定要对齐，这是编译器自己的行为`)

## ✅ 五、const 指针

在普通指针类型前面，加上const修饰

例如：
```c
const int* p;
const char* p;
const double* p;
```
### const 指针：区别

加不加const，有什么区别？

```c
// 1-不加const
int a = 10;
int* p = &a;
*p = 20; // 可写
int b = *p; // 可读

// 2-加上const
int a = 10;
const int* p = &a;
*p = 20; // Error ❌，不可写
int b = *p; // 可读

```
const的作用是限制星号操作里的写内存功能（这块内存只能读，不能写）

### const指针：用途

const 用于限定函数的参数

```c
int test(const int*p, int len) {
    for(int i=0; i<len; i++) {
        printf("%d \n", *p); // 可以读取
        p = p + 1; // 没问题
        *p = 20; // Error ❌ Read-only variable is not assignable
    }
}

```
用于显式地制定：该函数的参数是输入参数，在函数里面只是读取这个内存，而不会修改这个内存的值
当你不需要修改内存时，在指针前面加上const修饰，避免一不小心的错误发生。

const只是限制的星号操作，不允许写内存，但是对于普通的指针加减法是没关系的

### const 一个不常用的语法

```c
int a = 10;
int b = 20;
int* const p = &a; // 这是另一种语法, 实际开发中不会用到
p = &b; // Error ❌  Cannot assign to variable 'p' with const-qualified type 'int *const'

```

### const 总结

* const 指针：表示该内存是只读的
* 常用于修饰函数的参数，当被const修饰，表示该参数仅用于输入 `int test(const int*p, int len)`。

## ✅ 四、指针和数组

### 指针加减法

指针加法：后移n个元素
指针减法：前移n个元素

```c
int main(int argc, const char * argv[]) {
    int arr[4] = {1,2,3,4};
    int* p = arr;
    p += 1; // 后移一个元素
    printf("后移一个元素：%d \n", *p);

    p -= 1; // 前移一个元素
    printf("前移一个元素：%d \n", *p);
 }
 
// 打印结果
后移一个元素：2 
前移一个元素：1    
```

### 指针和数组

数组名是**数组的首元素地址**，但它是一个常量。

```c
int main(int argc, const char * argv[]) {
    
    // 定义数组
    int arr[] = {1,2,3,4,5};
    // 打印数组a的地址
    printf("arr=%p\n",arr);
    // 打印数组a首元素的地址
    printf("&arr[0]=%p\n",&arr[0]);
    
    // arr = 10; // ❌ error， 数组名只是常量，不能修改
    
    // 定义int类型指针变量p
    int *p;
    // 变量p里面存放的是数组的地址
    p = arr;
    
    printf("p指针：%p\n",p);
    printf("arr：%p\n",arr);
    
    // 用p指向数组中arr的任意一个元素，下面两种写法是一样的
    p = arr + 3
    p = &arr[3];
    
    // 修改数组元素
    arr[3] = 10;
    *(arr+3) = 10;
    
    // 遍历数组
    for(int i=0; i<5; i++)
    {
        printf("第%d个元素：%d \n",i, arr[i]);
    }

    for(int* p= arr; p<arr+5; p++) // 注: arr+5
    {
        printf("元素：%d \n", *p);
    }
    
    // ⚠️ 使用指针访问数组元素时，不能越界
    *(p + 5) = 99; // 错误❌，严重的隐患
    return 0;
}

// 打印结果
a=0x7ffeefbff590
&a[0]=0x7ffeefbff590

```

### 指针数组

指针数组：它是一个数组，这个数组里的每个元素都是指针类型。

```c
int main(int argc, const char * argv[]) {

    // 指针数组
    int *pArray[3];
    int a1 = 1;
    int a2 = 2;
    int a3 = 3;
    
    int *p1 = &a1;
    int *p2 = &a2;
    int *p3 = &a3;
    
    pArray[0] = p1;
    pArray[1] = p2;
    pArray[2] = p3;
    
    // 也可以直接向这样写
    pArray[0] = &a1;
    pArray[1] = &a2;
    pArray[2] = &a3;
    
    return 0;
    
}
```

也可以定义指针数组的同时赋值

```c
    int a1 = 1;
    int a2 = 2;
    int a3 = 3;

    // 数组里存的元素都是地址
    int *pArray[3] = {&a1, &a2, &a3};
    
        // 获取地址对应的数据
    // sizeof(pArray)/sizeof(pArray[0]) 就是计算数组中元素个数
    for (int i = 0; i < sizeof(pArray)/sizeof(pArray[0]); i++) {
        printf("%d\n",*pArray[i]);
    }

```

## ✅ 三、指针的用法

**如何表示地址？**

地址是整数，是否可以用int？
理论上可以，但是为了强调它是个内存地址，提出一些新的类型：

```c
char* ：表示一个char类型变量的地址
short* ：表示一个short类型变量的地址
int* ：表示一个int类型变量的地址
float* ：表示一个float类型变量的地址
double* ：表示一个double类型变量的地址
unsigned char* ：表示一个unsigned char类型变量的地址
XXX* ： 表示XXX类型变量的地址
```

上面的指针都是基本数据类型的指针
基本类型指针就是指：存放基本数据类型地址的指针

```c
int *p;
int i = 3;
p = &i;

int j;
j = *p;

```

* `int *p;` 中p是变量的名字，p是一个指针变量
* `int *` 可以理解为是数据类型；`int *` 表示变量p存放的是int类型变量的【地址】
* `&i` 表示取i的地址，然后赋值给指针变量p，所以变量p保存了i的地址，因此p指向了i，所以通过指针变量p就可以找到i；
* `*p `就完全等同于i （或理解为：在所有出现`*p`的地方都可以替换成i，在所有出现i的地方都可以替换成`*p`）
* `p` 和 `i`是两个不同的变量，并且他们的数据类型也不一样

### 关于指针

* 1- 不同类型的指针，不能互相赋值

```c
int a = 10;
int* pa = &a; 
double* pd = pa; // Error ❌ 左侧double* ，右侧int* ， 不能互相赋值

char a = 78；
float* p = &a; // Error ❌ 左侧float* ，右侧cahr* ， 不能互相赋值
```

* 2- 星号*的位置

以下几种方式均可以，没有区别, 看个人习惯

```c
int* p；
int * p;
int *p;
```

### 星号操作：按地址访问

有一个指针变量p， 则*p用于**访问p指向的变量**（p指向的内存）。

```c
int a = 0x123;
int *p = &a; // p指向a所在的内存
*p += 2；

int b = *p;  // 取得p指向内存的值
int c = *p + 2;

```

### 指针作为函数的参数

可以把指针作为函数的参数

```c
void test(int *p) {
    // 能把指针干什么呢？
    // 使用星号操作*p，来读写内存
    *p = 10;
}

int main() {
    int a = 0;
    test(&a);
    print("a=%d",a); // 打印10
}

```
使用指针作为参数，可以实现两种功能：

* 可以读取上一层函数中变量的值 *p
* 可以修改上一层函数中变量的值 *p (普通的参数无法实现)

```c
例: 交换两个变量的值
void swap(int* a, int* b)
{
    int t = *a;
    *a = *b;
    *b = t;
}
int main()
{
    int a=10, b=11;
    swap(&a, &b);
    return 0;
}
```

### 传递数组作为参数

之前说过数组名，实质就是**指针类型**，传递数组，就是传递指针

```c
int test(int *p, int length) {
    int sum = 0;
    for(int i=0; i<length; i++) {
        sum += p[i];
    }
    return sum;
}

int main() {
    int arr[] = {1, 2, 3, 4};
    int ret;
    
    ret = test(arr,4); // 从arr[0] 到 arr[3] 结果sum=10
    ret = test(arr,3); // 从arr[0] 到 arr[2] 结果sum=6
    ret = test(arr + 1,3); // 从arr[1] 到 arr[3] 结果sum=9
    
}

```
❤️ 对于test函数来说，不关心传进来的是不是数组；在它眼里，它只是接收到一个内存地址而已

* 以下两种方法完全等价

```c
int test(int *p, int length)
和
int test(int p[], int length)
```
* 传递数组时，**总是要传递长度信息**，不能只把手地址传递给函数，这样是不够的


### 传指针有什么作用？

把一个指针传给函数，有什么作用？

* 返回多个参数： return只能返回一个值，如果一个函数要返回多个值，必须使用指针参数（输出参数）
* 效率问题： 传值和传地址，后者一般效率更高


### 如何安全的使用指针 ？

指针不可乱用，安全的使用指针，需要对指针有足够清晰的认识。
在使用指针之前，一定要弄清楚两个问题：

* 这个指针指向了哪儿？
* 这个指针指向的那个地方是否有效？（即：是否能够访问）

#### 指针指向了哪儿？

* 指向了变量、数组、结构体
* 指向0

指向0的情况：（**空指针**）

int* p = 0; // 空指针

#### 空指针

值为0的指针，称为空指针

```c
int* p = 0;

当指针为空时，不能使用星号操作。
int* p = 0;
printf(“%d \n”, *p); // 不能这么干❌

但空指针是程序员可以接受的一种情况，只需加一个if判断就能解决！
if(p) {
    printf(“%d \n”, *p);
} 
```

#### 空指针：应用

某些参数可以省，当不想传入时就传一个空指针
```c
void max_min(const int* arr, int len,
                int* pmax, int* pmin)
{
    ...
    if(pmax) *pmax = _max;
    if(pmin) *pin = _min;
}
// 调用时
int _max;
// 表示只需要得到最大值
max_min(arr,4, &_max, 0); 
```


#### 危险的情况

```c
int* p;
printf("%d", *p); // 立即crash
```

这个指针指向哪了？ 当一个指针未赋值时，其值为随机值，此时指向了一个随机的内存地址，称为“野指针”

### 安全使用指针

#### 1、杜绝野指针

一个好习惯：初始化为空指针 ： int *  p = 0;

考虑：为什么传递一个空指针是允许的？而传一个野指针是不允许的？ (空指针也会崩溃）

```c
int *  p = 0;
printf(“ %d  \n”, *p); // 空指针也会崩溃 ❌
```

传递空指针：函数内部是有办法处理，判断一下就行。
传递野指针：函数内无法判断出来你是个野指针！！

```c
void test(int* p)
{
  // 在使用指针前判断
    if( p != 0)
    {
         printf(“%d \n”, *p);
    }
}
```

#### 2、严防数组越界

当指针指向数组时，要注意不要越界访问

```c
int arr[4];
int* p = arr;

p += 4;
*p = 12; // 已经越界！但不容易察觉！
```

#### 3、变量是否已经失效？

如果指向的目标的生命期已经终结（失效），则该指针也失效

```c
int main()
{
	int* p = 0;
	if(1)
	{
		int a = 10; // a生效
		p = &a; // p指向a
	} // a已失效

	*p = 11; // p指向了一个无效的位置⚠️
	return 0;
}
```

所以，指向全局变量的指针，安全性相对较高。因为它的生命期是永恒的，这一块内存总是有效。


## ✅ 二、字符数组和字符串

C语言中没有**字符串**这种数据类型，C语言中通过`char型数组`来替代字符串的功能。
C语言中的`字符串一定是一个char的数组`，但是注意 **char的数组未必是字符串**

* 数字`0` （和字符`'0'` 等价）结尾的`char`数组就是一个字符串 
* 如果`char`数组没有以`0`结尾，那么就不是一个字符串，只是一个`普通的字符数组`
* 字符串可以理解成是一个特殊的`char`数组

```c
int main(int argc, const char * argv[]) {

    // 字符
    char ch = 'w';
    // 字符数组
    char arr[5] = {'h','e','l','l','o'};
    // 字符串
    // 字符串结束的标志必须是\0 (数字0 等同于\0，但不等同于字符'0')
    char str[] = {'h','e','l','l','o','\0'};
    // char str[] = {'h','e','l','l','o','0'}; 和上面等价
    
    // 字符串 “hello” 会以 \0 作为结束标志位
    char *str1 = "hello";
    // char str[] = "hello" 等同于 char str[] = {'h','e','l','l','o','\0'};
    char str2[] = "hello";
    
    // 如果一串字符没有以0结束，则printf会一直尝试打印下去...
    printf("%s",str); 
    
    // 遍历
    for (int i = 0; i < sizeof(arr); i++) {
        printf("%c",arr[i]); // 打印 hello
    }
    
    for (int i = 0; i < sizeof(str); i++) {
        printf("%c",str[i]); // 打印 hello
    }
    
    for (int i = 0; i < sizeof(str2); i++) {
        printf("%c",str2[i]); // 打印 hello
    }
 
    return 0;
}   
```

### 字符串的长度

从头开始，一直到结束符0，中间的字符个数就是字符串的长度

### 注意事项

```c
int main() {
    int i;
    char str1[30] = "http://c.biancheng.net";
    char str2[] = "C Language";
    char str3[30] = "You are a good\0 boy!";
    printf("str1: %s\n", str1);
    printf("str2: %s\n", str2);
    printf("str3: %s\n", str3);
    return 0;
}

// 打印结果
str1: http://c.biancheng.net
str2: C Language
str3: You are a good

```

`str1` 和 `str2` 很好理解，编译器会在字符串最后自动添加 `‘\0’`，并且数组足够大，所以会输出整个字符串。对于 `str3`，由于字符串中间存在 `‘\0’`，`printf()` 扫描到这里就认为字符串结束了，所以不会输出后面的内容。

* (1) 数组要足够大: `length + 1`
* (2) 不以0结束的字符串，不是正常的字符串
* (3) `0`之后的字符不会被打印出来


## ✅ 一、数组

### 一维数组

#### 1、定义数组：

```c
char arr[5]; 
int arr[5]; 
double arr[5]; 
float arr[5]; 

// 下面的都是正确写法：
int  a[5];   // 整型常量
int  b['A'];  // 字符常量，其实就是65
int  c[3*4];  // 整型常量表达式

// []只能放在数组名的后面，下面的都是❌错误写法:
int[5] a; // 错误
int[] b; // 错误

```

 `[]`里面的个数**必须是一个固定值**，可以是`常量`(比如6、8)、`常量表达式`(比如3+4、5*7)。绝对`不能使用变量或者变量表达式`来表示元素个数，大多数情况下不要省略元素个数（当数组作为函数的形参和数组初始化时除外）

#### 2、数组的初始化

```c
// 数组定义时可以不初如化，例如，
char arr[5];

// 数组也可以初始化，例如，
char  arr[5] = {90,91,92,93,94};

// 也可以只初始化一部分元素：
char  arr[5] = {90,91};

// 数组初始化时的赋值方式只能用于数组的定义，定义之后只能一个元素一个元素地赋值
// 下面的写法是错误的：
int a[3];
a[3] = {1, 2, 3}; // 错误
a = {1, 2, 3}; // 错误

```
要注意的是，**数组名代表着整个数组的地址，也就是数组的起始地址**。

#### 3、访问数组

```c
char  arr[5] = {90,91,92,93,94 };
char s1 = arr[0];
char s2 = arr[1];

// 改变数组中元素的值
arr[1] = 89;
```
⚠️ 注意的是：C语言中编译器是不会对数组下标越界进行检查的，所以自己访问数组元素时要小心

#### 4、数组作为函数实参

我们知道，**数组名代表着整个数组的地址**，如果一维数组的名字作为函数实参，传递的是整个数组，即形参数组和实参数组完全等同，是存放在同一存储空间的同一个数组。这样形参数组修改时，实参数组也同时被修改了



### 二维数组

```c
// 二维数组初始化
char arr[5][3] =
{
    { 91, 92, 93 },  // 每一行以逗号分隔
    { 81, 82, 83 },  // 每一行以逗号分隔
    { 71, 72, 73 },  // 每一行以逗号分隔
    { 61, 62, 63 },  // 每一行以逗号分隔
    { 51, 52, 53 },  // 每一行以逗号分隔
};

// 二维数组的访问
// 访问元素的方法：

arr[0][0]; // 第0行第0列
arr[m][n]; // 第m行第n列

// 注：下标从0开始

```

一维数组最重要，二维数组或高维数组极少被使用！




