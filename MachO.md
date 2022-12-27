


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

### 1、Headers

每个MachO文件都会有个`Header`对这个MachO文件进行整体描述。根据你打包的选择的架构又分为`Fat Header` 和 `Mach Header`
![image](https://user-images.githubusercontent.com/9129983/209602983-0e85376d-a740-49ff-a688-b4f862304bc3.png)
`Architectures`和`valid Architectures` 的交集就是最后打的包的架构，`Architectures`后面是标准的架构，选择真机，将build改成release

* Header 包含该二进制文件的`一般信息 字节顺序、架构类型、加载指令的数量`等。 快速确认一些信息，比如32位还是64位，对应的处理器是什么、文件类型是什么
* 可以通过 `otool -h MachO文件` 查看它的头部信息， `otool -hv MachO文件` 查看更明确的头部信息
![image](https://user-images.githubusercontent.com/9129983/209601922-4ba9df5f-85d0-44e2-b317-0c4dcce4c190.png)

#### Fat Header 结构体

```c
struct fat_header {
    uint32_t    magic;      /* FAT_MAGIC or FAT_MAGIC_64 */
    uint32_t    nfat_arch;  /* number of structs that follow */
};
```

* `magic：` 因为MachO有很多的文件类型，但起始几个字节的内容是固定的，**根据这几个字节的内容就可以确定文件类型**。因此，这几个字节的内容被称为`Magic
number` 其值分2组分别为
    -  FAT_CIGAM(0xbebafeca)、 FAT_MAGIC(0xcafebabe)和
    -  FAT_CIGAM_64(0xbfbafeca)和FAT_MAGIC_64(0xcafebabf) 
    -  值也就是大小端的区别
<img width="614" alt="image" src="https://user-images.githubusercontent.com/9129983/209603840-e32f44cd-fb93-41ea-aee4-041dfe4d40e5.png">

* `nfat_arch：`描述当前fat有多少个架构

上面说到`fat_header`的`nfat_arch`会描述有多少个架构，其实架构的类型就是fat_arch类型的，结构如下

```c
struct fat_arch {
    cpu_type_t  cputype;    /* cpu specifier (int) */
    cpu_subtype_t   cpusubtype; /* machine specifier (int) */
    uint32_t    offset;     /* file offset to this object file */
    uint32_t    size;       /* size of this object file */
    uint32_t    align;      /* alignment as a power of 2 */
};
```

* `cputype`：说明CPU的类型
    * 一般有CPU_TYPE_X86
    * CPU_TYPE_X86_64
    * CPU_TYPE_ARM64
    * CPU_TYPE_ARM
* `cpusubtype`： 对cpu类型的具体划分
    * 一般有CPU_SUBTYPE_I386_ALL
    * CPU_SUBTYPE_X86_ALL
    * CPU_SUBTYPE_ARM_V7
    * CPU_SUBTYPE_ARM_V7S
* `offset`： 当前架构的偏移量
* `size`：当前架构的大小
* `align`：对齐大小

#### Mach Header 结构体 
![image](https://user-images.githubusercontent.com/9129983/209605824-c24227df-f2ce-4001-b8b1-449e7031f330.png)

![image](https://user-images.githubusercontent.com/9129983/209605766-5a5f6a16-3f90-4f53-a27d-6b7e48acb093.png)

* `magic `标志符 `0xfeedface` 是 32 位， `0xfeedfacf`是 64 位。
* `cputype 和 cpusubtype` 确定 cpu 类型、平台
* `filetype` 文件类型，可执行文件、符号文件（DSYM）、内核扩展等
* `ncmds` 加载 Load Commands 的数量
* `flags` dyld 加载的标志

    * `MH_NOUNDEFS `目标文件没有未定义的符号，
    * `MH_DYLDLINK` 目标文件是动态链接输入文件，不能被再次静态链接,
    * `MH_SPLIT_SEGS` 只读 segments 和 可读写 segments 分离，
    * `MH_NO_HEAP_EXECUTION` 堆内存不可执行…

* flags：文件的表示信息，值如下：

```c
/* Constants for the flags field of the mach_header */
#define    MH_NOUNDEFS 0x1     /* the object file has no undefinedreferences */
#define    MH_INCRLINK 0x2     /* the object file is the output of an
                       incremental link against a base file
                       and can't be link edited again */
#define MH_DYLDLINK    0x4     /* the object file is input for the
                       dynamic linker and can't be staticly
                       link edited again */
#define MH_BINDATLOAD  0x8     /* the object file's undefined
                       references are bound by the dynamic
                       linker when loaded. */
#define MH_PREBOUND    0x10        /* the file has its dynamic undefined
                       references prebound. */
#define MH_SPLIT_SEGS  0x20        /* the file has its read-only and
                       read-write segments split */
#define MH_LAZY_INIT   0x40        /* the shared library init routine is
```

可以使用otool查看
![image](https://user-images.githubusercontent.com/9129983/209605897-79799912-a359-41e0-9669-eb708743b323.png)
上面显示该文件的类型为MH_EXECUTE，Load Commands的数量为21个，数一下确实是21个。
![image](https://user-images.githubusercontent.com/9129983/209605946-1960a47d-b327-4a23-8d84-eb6153d1048f.png)
`mach_header`更多的是对`load Commands`的描述

### 2、Load Commands

![image](https://user-images.githubusercontent.com/9129983/209608011-dd933abd-3552-40e8-a31e-5342b6483760.png)

这些 Load Commands 对应了什么呢? 我们以 arm64 为例
![image](https://user-images.githubusercontent.com/9129983/209608798-aac928e6-2c9f-49e8-9010-aeb805a04c59.png)


* `LC_SEGMENT_64(_PAGEZERO):` 空指针陷阱段，这里是记录的共享虚拟空间信息,它并不会占用实际的磁盘空间,只是一片虚拟内存,这里记录了它的位置和大小,这片空间一般用于置放空指针.
* `LC_SEGMENT_64(_TEXT):` 只读数据段,记录了TEXT的起始位置和大小还有偏移值等信息,这些信息会告知具体的`TEXT段`在哪里.
* `LC_SEGMENT_64(_DATA):`读写数据段,记录了`DATA段`的起始位置和大小还有偏移值等信息,这些信息会告知具体的DATA段在哪里.
* `LC_SEGMENT_64(_LINKEDIT):`链接器使用段,这里记录了链接器(通常是`dyld`)需要的信息的位置.
* `LC_DYLD_INFO_ONLY:`记录具体的链接器需要的信息,比如重定向,懒加载,绑定等.
* `LC_SYMTAB:`符号表的信息,记录符号表的位置,偏移量,数据个数等,便于dyld使用LC_DYSYMTAB:符号表的额外信息,这些信息也会提供给dyld.
* `LC_LOAD_DYLINKER:` 该字段标明我们的MachO是被谁加载进去的(通常是`dyld`）,包含链接器的位置信息等.
* `LC_UUID:`Mach-O的唯一标识符.在分析奔溃信息时可以通过它对应上符号表文件
* `LC_VERSION_MIN_IPHONES:` 该Mach-O运行的最低系统版本.
* `LC_SOURCE_VERSION:`源代码版本信息.
* `LC_MAIN:`入口地址.`dyld`会通过这个段去跳转程序的主入口.
* `LC_ENCRYPTION_INFO_64:`加密标识,标识了是否被加密,加密内容的偏移及大小等.
* `LC_LOAD_DYLIB:` 该字段标记了所有动态库的地址，只有在LC_LOAD_DYLIB中有标记，我们MachO外部的动态库（如：Framework）才能被dyld正确的引用，否则dyld不会主动加载
* `LC_RPATH:`@rpath的路径信息.
* `LC_FUNCTION_STARTS:`函数起始地址表.
* `LC_DATA_IN_CODE:`代码段非指令的表.
* `LC_CODE_SIGNATURE:`代码签名信息.

#### LC_Type

`Load commands` 是由很多的 `LC_Type` 组成的(在文件`loader.h`文件中查看), 列出前几种

```c
/* Constants for the cmd field of all load commands, the type */

#define LC_SEGMENT  0x1 /* segment of this file to be mapped */
#define LC_SYMTAB   0x2 /* link-edit stab symbol table info */
#define LC_SYMSEG   0x3 /* link-edit gdb symbol table info (obsolete) */
[...]
```

每个`LC_Type`都会有一个头部`load_command`， 其结构如下

```c
struct load_command {
    uint32_t cmd;       /* type of load command */
    uint32_t cmdsize;   /* total size of command in bytes */
};
```

* `cmd ：` 当前Load command的类型
* `cmdsize：` Load command的大小




-------

`Load Commands` 详细保存着加载指令的内容, 告诉链接器如何去加载这个 Mach-O 文件，`Load commands`紧跟在`Header`后，**加载Mach-O文件时会使用这里的数据来确定内存的分布**。

`Load Commands`中记录了很多信息，包括动态链接器(比如dyld)的位置、程序的入口地址(main)、依赖库的信息、代码的位置、符号表的位置、动态符号表等等。其中 `_TEXT` 段（代码段）和 `_DATA` 段（数据段）是我们经常需要研究的。

#### `_TEXT`段

其实真正开始读取就是从 `_TEXT`段开始读取的，来看看 `_TEXT`段里都存放了什么?
![image](https://user-images.githubusercontent.com/9129983/209608555-ae92f77e-1fe8-4b78-b1f1-0e3c796caddc.png)

#### `_DATA`段

`_DATA` 在内存中是紧跟在 `_TEXT` 段之后
![image](https://user-images.githubusercontent.com/9129983/209608600-be8a448c-cfdb-4262-b6cd-35dddeaa0aa7.png)
![image](https://user-images.githubusercontent.com/9129983/209608730-cdbd2fce-da1c-44e4-818b-5b19fb485bdb.png)



