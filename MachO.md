


[MachO官方文档](https://developer.apple.com/library/archive/documentation/DeveloperTools/Conceptual/MachOTopics/0-Introduction/introduction.html)

## 什么是Mach-O

Mach-O是`Mach Object File Format`文件格式的缩写，可以是可执行文件、目标代码或共享库、动态库。类似于windows上的PE格式 (Portable Executable), Linux上的`ELF`格式 (Executable and Linking Format)。

Mach内核的操作系统比如 macOS、iPadOS 和iOS 都是用的 Mach-O。

## 为什么要了解Mach-o? 

**了解Mach-o文件可以做什么?**

通过学习 Mach-O，可以了解应用程序是如何加载到内存的，**如何执行的。还能了解符号查找，函数调用堆栈符号化等**。更重要的是能够了解如何设计数据结构，这对于日后开发生涯的收益是长期的。了解这些对于了解编译和逆向工程都会有帮助，你还会了解到**动态链接器的内部工作原理以及字节码格式的信息**，Leb128字节流，Mach 导出时 Trie 二进制 image 压缩。

## Mach-O文件类型

Mach-O 支持多种类型文件, 所以引入了 `filetype` 字段来标明，filetype可以在 `#import <mach-o/loader.h>`文件中找到，一共11种类型

```c
#define MH_OBJECT   0x1     /* Target 文件：编译器对源码编译后得到的中间结果 */
#define MH_EXECUTE  0x2     /* 可执行二进制文件 */
#define MH_FVMLIB   0x3     /* VM 共享库文件（还不清楚是什么东西） */
#define MH_CORE     0x4     /* Core 文件，一般在 App Crash 产生 */
#define MH_PRELOAD  0x5     /* preloaded executable file */
#define MH_DYLIB    0x6     /* 动态库 */
#define MH_DYLINKER 0x7     /* 动态连接器 /usr/lib/dyld */
#define MH_BUNDLE   0x8     /* 非独立的二进制文件，往往通过 gcc-bundle 生成 */
#define MH_DYLIB_STUB   0x9     /* 静态链接文件（还不清楚是什么东西） */
#define MH_DSYM     0xa     /* 符号文件以及调试信息，在解析堆栈符号中常用 (编译成功后XXX.app.dSYM) */
#define MH_KEXT_BUNDLE  0xb     /* x86_64 内核扩展 */
```

当用户点击打开我们的app程序, 那程序(即: App的`MachO`)需要载进内存中才能运行,  那是什么东西帮我们把程序载进内存的那?

是`dyld`(动态连接器)。所以，dyld不仅仅可以加载动态库，MachO文件也是由dyld来加载的。上面说到MachO的文件类型大概有11种。但是，dyld只能用来加载这三种类型的MachO文件:

**MH_EXECUTE** : 我们App的MachO就是这种类型
**MH_DYLIB** : 我们的动态库就是这种类型
**MH_BUNDLE**  : bundle类型的一些库都是这种类型

## iOS中常见的Mach-O文件类型

* MH_OBJECT
    * 目标文件（.o）
    * 静态库文件（.a），静态库其实就是N个.o文件合并在一起

* MH_DYLIB
    * .dylib
    * .framework/xx

* MH_DYLINKER：动态链接编辑器
    * /usr/lib/dyld

* MH_DSYM：存储着二进制文件符号信息的文件

在Xcode中可以选择Mach-O文件类型
![image](https://user-images.githubusercontent.com/9129983/209528707-a299c885-12c2-481a-b232-575cdc37b5b7.png)

## 通用二进制文件

MachO可以是**多架构的二进制文件**，称之为`通用二进制文件`, 主要架构有armv7、armv7s、arm64、i386、x86_64，其中iPhone中多数使用arm64

**什么是通用二进制文件？**

它是苹果公司提出的一种的`新的二进制的存储文件`的结构。它可以**同时存储多种架构的二进制指令**。 使`CPU`在读取该二进制文件时候可以自动检测并选用合适的架构以最理想的方式来读取。

因为该文件会**同时存储多种架构**所以该文件比单一架构的二进制文件要大。所以也被称为`胖二进制文件`。

## ✅ MachO文件的基本结构

Mach-O 文件结构包含了三部分：

* `Header（头部）`:指明了 cpu 架构、大小端序、文件类型、Load Commands 个数等一些基本信息
* `Load Commands（加载命令)`:描述了怎样加载每个 Segment 的信息。在 Mach-O 文件中可以有多个 Segment(每个Segment可能包含一个或多个 Section)。
* `Data（数据区）`: Segment 的具体数据，包含了代码和数据等

我们充分了解了Segment段、Section相关信息才能知道怎样往别人的App里注入一些东西，只有了解了这些才知道哪些段是只读的，哪些段是可以读写的等等...

![image](https://user-images.githubusercontent.com/9129983/209529576-cbbd9680-5fdb-4257-9ae6-40a9cc1f0f5c.png)
<img width="899" alt="image" src="https://user-images.githubusercontent.com/9129983/209529646-b2bdea01-dcb6-4bfd-b9cf-aeaa5f88a631.png">

[MachOView已修复奔溃版源码下载](https://github.com/mythkiven/MachOView)
[Hopper Disassembler下载地址，按照破解说明安装](http://www.ddooo.com/softdown/118723.htm)
[dSYMTools符号化工具](https://github.com/answer-huang/dSYMTools)