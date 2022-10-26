## ✅ 一个NSObject对象占用多少内存？
* 系统分配了16个字节的内存空间给NSObject对象（通过malloc_size函数获得）
* 但NSObject对象内部只使用了8个字节的空间（64位下可恶通过class_getInstanceSize函数获得）

```objc
NSObject *obj = [[NSObject alloc] init];
```
我们知道了OC对象本质在底层中就是一个结构体，只有1个成员变量isa。要想搞清楚NSObject对象占多少内存，首先要要搞清楚一个obj对象在内存中是怎么分布的。
<img width="404" alt="image" src="https://user-images.githubusercontent.com/9129983/197959519-d9d7b930-37d5-41b3-a207-f0c6359cddbf.png">

```c++
// 内存对齐
size_t instanceSize(size_t extraBytes) {
     size_t size = alignedInstanceSize() + extraBytes;
     // CF requires all objects be at least 16 bytes.
     if (size < 16) size = 16; // alloc函数会调用到这里
     return size;
}
```
## ✅ 实时查看内存数据

<img width="843" alt="image" src="https://user-images.githubusercontent.com/9129983/197961142-ca864a83-fddf-40e6-bff7-f606a31a15cb.png">

一个**16进制**代表4个**二进制位**，两个16进制代表8个二进制位，而8个二进制位代表一个字节。

![image](https://user-images.githubusercontent.com/9129983/197961396-e53b7441-0c9b-48de-9365-2e0f7ead3ce1.png)

通过上图可以看出后8个字节都是0

## ✅ 常用LLDB指令

<img width="897" alt="image" src="https://user-images.githubusercontent.com/9129983/197961734-6e9b4bc9-770a-41a7-a9f5-d2531bd83ee9.png">
<img width="906" alt="image" src="https://user-images.githubusercontent.com/9129983/197962145-dce595d0-7737-4f58-9667-7ee5c30bc805.png">

## ✅ OC对象本质

Student继承自NSObject
<img width="925" alt="image" src="https://user-images.githubusercontent.com/9129983/197962432-76b06433-4489-4b18-9692-7916739ea02b.png">

转换成底层代码大致如下：

```c++
struct NSObject_IMPL {
    Class isa;
}
struct Student_IMPL {
    struct NSObject_IMPL NSObject_IVARS; // 相当于直接写Class isa；
    int _no;
    int _age;
}
```
Student内存结构图

![image](https://user-images.githubusercontent.com/9129983/197963513-f00d1ca8-3e99-4865-9eca-168e326dd426.png)
![image](https://user-images.githubusercontent.com/9129983/197963702-70ffce08-6a88-47a8-8592-a7492341c6e9.png)
iOS都是小端模式，读取内存时从高地址开始读取：
```c++
(lldb) 0x00000004 0x00000005
```

更复杂的继承

```c++
// 系统分配了16个字节的内存空间，实际只用了12字节
// 但是Person的对象在内存中实际占用还是16字节
// 内存对齐：结构体的大小必须是最大成员大小的倍数
struct Person_IMPL {
    struct NSObject_IMPL NSObject_IVARS; //8字节
    int _age; // 4字节
}
struct Student_IMPL {
    struct Person_IMPL Person_IVARS; 
    int _no;
}
```
<img width="1148" alt="image" src="https://user-images.githubusercontent.com/9129983/197968600-9b060d66-4a38-4d0c-b9d0-2984d0d1454e.png">

我们发现只要是继承自NSObject的对象，那么底层结构体内一定有一个isa指针。
那么他们所占的内存空间是多少呢？单纯的将指针和成员变量所占的内存相加即可吗？上述代码实际打印的内容是16 16，也就是说，person对象和student对象所占用的内存空间都为16个字节。
其实实际上person对象确实只使用了12个字节。但是因为内存对齐的原因。使person对象也占用16个字节。

 **属性和方法**
 
将来可能创建很多Person对象 ，不同Person可能有不同的age、height属性，但是set、get方法都是一样的，所以不同Person对象的成员变量放在自己的内存里，但是每个Person对象它们的方法都是一样，所以不会放在成员变量的内存里；最终方法其实是放在了类对象的方法列表里面的。