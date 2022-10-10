## ✅ swift底层 - 初识SIL

历时5年发展，从`Swift1.x`发展到了`Swift5.x`版本，ABI终于稳定了

* ABI（Application Binary Interface）：应用程序二进制接口。涉及的内容有：目标文件格式、数据类型的大小 \布局 \对齐、函数调用约定等等

随着ABI的稳定，Swift语法基本不会再有太大的变动，正是学习Swift的好时机。Swift完全开源，主要采用C++编写：[源码地址](https://github.com/apple/swift)  

iOS中不管是`Objective-C`还是`Swift`最终都会编译生成 `LLVM IR` 中间代码，只是:

* Objective-C通过 `clang编译器前端`生成IR，然后再生成可执行文件.o
* Swift 通过 `swift编译器前端`生成IR，然后再生成可执行文件.o

今天主要看下一个Swift文件的编译过程都经历了那些步骤：
![image.png](https://upload-images.jianshu.io/upload_images/2470124-4ed6de6f93641df6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 一、swift 编译器前端

通过如下swiftc -h命令查看都能做什么事情：

![image.png](https://upload-images.jianshu.io/upload_images/2470124-ec7fb77e7e0bc27d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

swift 编译器可执行文件存放在Xcode内部
```
Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
```
![image.png](https://upload-images.jianshu.io/upload_images/2470124-361b0c93e4878daf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

一些常用操作命令：

* 生成语法树: `swiftc -dump-ast main.swift`
* 生成最简洁的SIL代码: `swiftc -emit-sil main.swift`
* 生成LLVM IR代码: `swiftc -emit-ir main.swift -o main.ll`
* 生产汇编代码：`swiftc -emit-assembly main.swift -o main.s`

### 二、生成 SIL

在OC中可以通过`Clang`命令，生成C++文件来看底层原理；而在Swift中也通过`swiftc`命令生成SIL（Swift Intermediate Language）来看底层原理

新建一个最简单的Demo，打开Xcode

![image.png](https://upload-images.jianshu.io/upload_images/2470124-8ebd62383f35d12b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

在生成的main.swift文件中编写如下代码：
```swift
import Foundation
class Teacher {
    var age: Int = 18
    var name: String = "Tom"
}

var person = Teacher()
person.age = 6
```
然后，通过终端进入main.swift所在的文件夹，输入如下指令：
```shell
swiftc -emit-sil main.swift
```
在`main.swift` 同级目录下就生成了`main.sil `文件，然后使用你喜欢的编辑器软件打开，我一般使用VS Code，打开`main.sil` 文件

#### 1-Teacher的声明：
```c++
// 打开`main.sil` 文件，首先看到了Teacher的声明
class Teacher {
  @_hasStorage @_hasInitialValue var age: Int { get set }
  @_hasStorage @_hasInitialValue var name: String { get set }
  @objc deinit
  init()
}

@_hasStorage @_hasInitialValue var person: Teacher { get set }

// person
sil_global hidden @main.person : main.Teacher : $Teacher
```

* @_hasStorage表示的是储存属性
* @_hasInitialValue表示的是具有初始值
* @sil_global表示的是全局变量
* 一个析构方法deinit
* 一个初始化函数init()

这里声明了Teacher类，并定义了一个全局的person属性，属于Teacher类

#### 2- 看下`main.sil `文件中的main 函数

每个程序的开始都是main函数，swift语言也不例外，但是swift中的main函数被隐藏了，`main.swift`文件就代表了整个main函数，在文件里写的代码会在main中运行

```c++
// main函数，相当于c程序入口函数int main(int argc, char * argv[])
sil @main : $@convention(c) (Int32, UnsafeMutablePointer<Optional<UnsafeMutablePointer<Int8>>>) -> Int32 {
bb0(%0 : $Int32, %1 : $UnsafeMutablePointer<Optional<UnsafeMutablePointer<Int8>>>):
//初始化全局变量person
  alloc_global @main.person : main.Teacher       // id: %2
//创建对之前由alloc_global初始化的全局变量地址的引用
  %3 = global_addr @main.person : main.Teacher : $*Teacher // users: %7, %8
//元类型Teacher
  %4 = metatype $@thick Teacher.Type              // user: %6
// 方法__allocating_init()的引用
  %5 = function_ref @main.Teacher.__allocating_init() -> main.Teacher : $@convention(method) (@thick Teacher.Type) -> @owned Teacher // user: %6
//调用函数__allocating_init，并传入参数元类型Teacher
  %6 = apply %5(%4) : $@convention(method) (@thick Teacher.Type) -> @owned Teacher // user: %7
//将函数__allocating_init的结果存入person的引用
  store %6 to %3 : $*Teacher                      // id: %7
//开始访问全局变量地址的引用
  %8 = begin_access [read] [dynamic] %3 : $*Teacher // users: %9, %11
//将内容载入%9
  %9 = load %8 : $*Teacher                        // users: %16, %14, %15, %10
//引用计数加一
  strong_retain %9 : $Teacher                     // id: %10
//结束访问
  end_access %8 : $*Teacher                       // id: %11
//创建字面量6
  %12 = integer_literal $Builtin.Int64, 6         // user: %13
//生成Int值6，swift中Int是结构体
  %13 = struct $Int (%12 : $Builtin.Int64)        // user: %15
//Teacher.age的setter方法
  %14 = class_method %9 : $Teacher, #Teacher.age!setter : (Teacher) -> (Int) -> (), $@convention(method) (Int, @guaranteed Teacher) -> () // user: %15
//调用setter方法，传入Int值6，和类实例本身
  %15 = apply %14(%13, %9) : $@convention(method) (Int, @guaranteed Teacher) -> ()
//引用计数减一
  strong_release %9 ://创建字面量0
  %17 = integer_literal $Builtin.Int32, 0         // user: %18
//生成Int值0，swift中Int是结构体
  %18 = struct $Int32 (%17 : $Builtin.Int32)      // user: %19
//最后将0从main函数中返回出去
  return %18 : $Int32       $Teacher                    // id: %16
//创建字面量0
  %17 = integer_literal $Builtin.Int32, 0         // user: %18
//生成Int值0，swift中Int是结构体
  %18 = struct $Int32 (%17 : $Builtin.Int32)      // user: %19
//最后将0从main函数中返回出去
  return %18 : $Int32                             // id: %19
} // end sil function 'main'
```

*  @main 这里是标示我们当前main.swift的入口函数，SIL中的标示符以 @作为前缀
* %0，%1……在SIL也叫寄存器，这里我们可以理解为我们日常开发的常量，一旦赋值之后就不可以在修改，如果SIL中还要继续使用，那么就不断的累加数字
*  alloc_global是创建一个全局变量
*  global_addr是拿到全局变量的地址，赋值给%3
*  metatype是拿到Teacher的Metaldata赋值给%4
* 接下来就是将__allocating_init()的函数地址赋值给%5
*  apply是调用函数，这里是调用%5也就是__allocating_init()，%4是参数，并将返回值给%6
* 然后将%6的值存储到%3，也就是我们刚刚创建的全局变量的地址
* 然后是构建Int并return

#### 3- 这里面有些固定搭配

* 初始化一个引用
```c++
//初始化全局变量person
  alloc_global @main.person : main.Teacher
//创建对之前由alloc_global初始化的全局变量地址的引用
  %3 = global_addr @main.person : main.Teacher 
```
* 调用一个方法
```
// 方法__allocating_init()的引用
  %5 = function_ref @main.Teacher.__allocating_init() -> main.Teacher : $@convention(method) (@thick Teacher.Type) -> @owned Teacher
//调用函数__allocating_init，并传入参数元类型Teacher
  %6 = apply %5(%4) : $@convention(method) (@thick Teacher.Type) -> @owned Teacher
```

* 获得swfit的基本类型
```c++
//创建字面量6
  %12 = integer_literal $Builtin.Int64, 6
//生成Int值6，swift中Int是结构体
  %13 = struct $Int (%12 : $Builtin.Int64)
```

### 三、探索alloc，init

在`main.sil `文件中搜索 `@main.Teacher.__allocating_init()`， 就能找到这个方法的具体实现：
```c++
sil hidden [exact_self_class] @main.Teacher.__allocating_init() -> main.Teacher : $@convention(method) (@thick Teacher.Type) -> @owned Teacher {
// %0 "$metatype"
bb0(%0 : $@thick Teacher.Type):
//分配一个引用类型为Teacher的对象
  %1 = alloc_ref $Teacher                         // user: %3
  // function_ref Teacher.init()
  //调用init方法
  %2 = function_ref @main.Teacher.init() -> main.Teacher : $@convention(method) (@owned Teacher) -> @owned Teacher // user: %3
  %3 = apply %2(%1) : $@convention(method) (@owned Teacher) -> @owned Teacher // user: %4
  return %3 : $Teacher                            // id: %4
} // end sil function 'main.Teacher.__allocating_init() -> main.Teacher'
```

我们可以看到在__allocating_init函数中，先是分配空间给引用对象，然后引用对象调用init方法：
*  %0存储了metatype（元类，也就是对象的类信息）
*  %1存储来了alloc_ref（对象的引用计数）
*  %2是是Teacher的init函数
* 通过apply调用%2存储的函数，也就是init，并将返回值存储到%3中
* 返回 %3

接着看下init方法：
```c++
// Teacher.init()
sil hidden @main.Teacher.init() -> main.Teacher : $@convention(method) (@owned Teacher) -> @owned Teacher {
// %0 "self"                                      // users: %18, %14, %4, %1
bb0(%0 : $Teacher):
  debug_value %0 : $Teacher, let, name "self", argno 1 // id: %1
//初始化age为18
  %2 = integer_literal $Builtin.Int64, 18         // user: %3
  %3 = struct $Int (%2 : $Builtin.Int64)          // user: %6
  %4 = ref_element_addr %0 : $Teacher, #Teacher.age // user: %5
  %5 = begin_access [modify] [dynamic] %4 : $*Int // users: %6, %7
  store %3 to %5 : $*Int                          // id: %6
  end_access %5 : $*Int                           // id: %7
//初始化name为Tom
  %8 = string_literal utf8 "Tom"                  // user: %13
  %9 = integer_literal $Builtin.Word, 3           // user: %13
  %10 = integer_literal $Builtin.Int1, -1         // user: %13
  %11 = metatype $@thin String.Type               // user: %13
  // function_ref String.init(_builtinStringLiteral:utf8CodeUnitCount:isASCII:)
  %12 = function_ref @Swift.String.init(_builtinStringLiteral: Builtin.RawPointer, utf8CodeUnitCount: Builtin.Word, isASCII: Builtin.Int1) -> Swift.String : $@convention(method) (Builtin.RawPointer, Builtin.Word, Builtin.Int1, @thin String.Type) -> @owned String // user: %13
  %13 = apply %12(%8, %9, %10, %11) : $@convention(method) (Builtin.RawPointer, Builtin.Word, Builtin.Int1, @thin String.Type) -> @owned String // user: %16
  %14 = ref_element_addr %0 : $Teacher, #Teacher.name // user: %15
  %15 = begin_access [modify] [dynamic] %14 : $*String // users: %16, %17
  store %13 to %15 : $*String                     // id: %16
  end_access %15 : $*String                       // id: %17
  return %0 : $Teacher                            // id: %18
} // end sil function 'main.Teacher.init() -> main.Teacher'
```
init方法看着比较长，其实就做了两个属性的赋值。值得注意的是赋值直接调用的store，不是调用的setter方法。

### 四、汇编验证

我们可以下符号断点`Teacher.init`，然后运行：

![image.png](https://upload-images.jianshu.io/upload_images/2470124-628abf7dad63b93c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

可以看到上面的堆栈符合分析的预期，我们点到__allocating_init里看下：

![image.png](https://upload-images.jianshu.io/upload_images/2470124-29f5c7352b44d204.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

可以看到分配空间调用的swift_allocObject，这样我们就可以定位swift的源码，然后查看类的结构了。

[SIL参考文档](https://links.jianshu.com/go?to=https%3A%2F%2Fgithub.com%2Fapple%2Fswift%2Fblob%2Fmain%2Fdocs%2FSIL.rst "P ")


## ✅ Swift几个高阶函数简介

**高阶函数 （ Higher order functions）仅仅只是一个函数**，其可以接收函数作为参数，或者返回一个函数来操作其他函数。

Swift的集合类型中就有这些高阶函数: 
```swift
Map, FlatMap, Filter, Reduce
```

### 一、 Map

通过map对集合进行循环，并对集合中的每个元素采取相同的操作。
举例： 
将`[1, 2, 3]`转换为`["1", "2", "3"]`

```swift
var numbers = [1, 2, 3]
// 使用map函数
var testMap1 = numbers.map({(value: Int) -> String in
    return String(value)
})

// Swift中闭包是函数的唯一参数或是其最后一个参数时，map的（）可以被省略
var testMap2 = numbers.map{(value: Int) in
    return String(value)
}
var testMap3 = numbers.map{ value in String(value) }

// Swift 自动为内联函数提供了参数名称缩写功能，可以直接通过$0,$1,$2来顺序调用闭包的参数
var testMap4 = numbers.map{ String($0) }
// 上面例子中$0为数组numbers内部每一个元素的代表
```

以上四种Map函数的使用都是等价的

### 二、Filter

循环遍历集合并返回包含满足条件的元素的数组

举例：
我们需要对数组中数字进行奇数和偶数的处理：

```swift
var numbersFilter = [1, 2, 3, 4, 5, 6, 7, 8]

//从数组中删除所有奇数（即保留所有满足条件的元素）
var evenNumbersFilter = numbersFilter.filter { $0 % 2 == 0 }
print(evenNumbersFilter)
//"[2, 4, 6, 8]\n"

//删除所有偶数
var oddNumbersFilter = numbersFilter.filter { $0 % 2 == 1 }
print(oddNumbersFilter)
//"[1, 3, 5, 7]\n"
```
### 三、Reduce

将集合中的所有项组合起来，以创建一个单一的值

举例：
假设我们现在需要计算数组中数字的和：
```swift
var numbersReduce = [1, 2, 3, 4, 5]
var sum = numbersReduce.reduce(0) { $0 + $1 } // 15
```
reduce(0) 中的0表示一个初始值，上面的例子等同于：0+1+2+3+4+5， $0是前两个值的和(即0 + 1 = 1)，$1是前面的结果 + 下一个元素（即 2，3，....）

举例：将字符串数组中的字符串进行合并：

```swift
var combineStrings = ["oh","captain",",","my","captain"].reduce(""){$0 + $1};
//combineStrings = ohcaptain,mycaptain
```
### 四、FlatMap

当在序列上实现时:对集合的集合进行平化

举例：
假设我们现在有一个数组，其元素是两个数组，每个数组内的元素是一些数字，我们需要将这些数字放到一个数组中：

```swift
var arrayInArray = [[1,2,3],[6,7,8]]

var flattenedArray = arrayInArray.flatMap{$0}
//flattenedArray = [1, 2, 3, 6, 7, 8]
```

### 学习这些高阶函数有什么意义？

* 阅读和理解复杂的函数式编程
* 编写更优美、更易于维护的代码，具有更好的可读性
* 提高我们的Swift语言能力

### 最后：链式调用

```swift
let animals = ["cat", "dog", "turtle", "swift", "elephant"]
let listAnimals = animals
    .filter {$0 != "dog"}
    .map {"\($0) "}
    .reduce("") { $0 + $1 }
print(listAnimals)
```
* 首先，创建一个数组，然后对数组animals调用filter函数，filter内部的条件帮助我们去除了animals中的字符串dog并生成了一个新的数组 `["cat", "turtle", "swift", "elephant"]`
* 然后，对新数组调用map函数,生成一个每个元素都包含一个空格的新数组` ["cat ", "turtle ", "swift ", "elephant "]`
* 最后，对这个新数组执行reduce函数，初始值接受一个空字符串，尾随闭包执行合并数组中元素的操作，最终，listAnimals的结果是合并成一个字符串 `cat turtle swift elephant `


## ✅ Swift基础

### 一、Playground

* command + shift + enter 运行整个Playground
* shift + enter 运行截止到某一行代码
* Playground 支持多Page

### 二、 常见数据类型
**只有这两种类型**：值类型、引用类型
![image.png](https://upload-images.jianshu.io/upload_images/2470124-ad33a584ad78dade.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![image.png](https://upload-images.jianshu.io/upload_images/2470124-ef06e2179440828c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 三、元组
![image.png](https://upload-images.jianshu.io/upload_images/2470124-6812cbd1736b9457.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 四、循环

#### repeat-while 相当于C语言的 do-while

![image.png](https://upload-images.jianshu.io/upload_images/2470124-555a406023c685eb.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

#### 语法 for (index, value) in array.enumerated()

[本节内容摘自SwiftGG-泛型-类型约束实践](https://swiftgg.gitbook.io/swift/swift-jiao-cheng/22_generics#type-constraints-in-action)

这里有个名为 `findIndex(ofString:in:) `的非泛型函数，该函数的功能是在一个 `String` 数组中查找给定 `String` 值的索引。若查找到匹配的字符串，`findIndex(ofString:in:)` 函数返回该字符串在数组中的索引值，否则返回` nil：`

```swift
func findIndex(ofString valueToFind: String, in array: [String]) -> Int? {
    for (index, value) in array.enumerated() {
        if value == valueToFind {
            return index
        }
    }
    return nil
}
```
`findIndex(ofString:in:) `函数可以用于查找字符串数组中的某个字符串值：
```swift
let strings = ["cat", "dog", "llama", "parakeet", "terrapin"]
if let foundIndex = findIndex(ofString: "llama", in: strings) {
    print("The index of llama is \(foundIndex)")
}
// 打印“The index of llama is 2”
```

如果只能查找字符串在数组中的索引，用处不是很大。不过，你可以用占位类型 T 替换 String 类型来写出具有相同功能的泛型函数 `findIndex(_:_:)`

下面展示了` findIndex(ofString:in:) `函数的泛型版本 `findIndex(of:in:)`。请注意这个函数返回值的类型仍然是` Int?`，这是因为函数返回的是一个可选的索引数，而不是从数组中得到的一个可选值。需要提醒的是，这个函数无法通过编译，原因将在后面说明：

```swift
func findIndex<T>(of valueToFind: T, in array:[T]) -> Int? {
    for (index, value) in array.enumerated() {
        if value == valueToFind {
            return index
        }
    }
    return nil
}
```

上面所写的函数无法通过编译。问题出在相等性检查上，即` "if value == valueToFind"`。不是所有的 Swift 类型都可以用等式符`（==）`进行比较。例如，如果你自定义类或结构体来描述复杂的数据模型，对于这个类或结构体而言，Swift 无法明确知道“相等”意味着什么。正因如此，这部分代码无法保证适用于任意类型` T`，当你试图编译这部分代码时就会出现相应的错误。
不过，所有的这些并不会让我们无从下手。Swift 标准库中定义了一个 `Equatable` 协议，该协议要求任何遵循该协议的类型必须实现等式符`（==）`及不等符`（!=）`，从而能对该类型的任意两个值进行比较。所有的 Swift 标准类型自动支持` Equatable `协议。
遵循 `Equatable` 协议的类型都可以安全地用于` findIndex(of:in:)` 函数，因为其保证支持等式操作符。为了说明这个事情，当定义一个函数时，你可以定义一个 `Equatable` 类型约束作为类型参数定义的一部分：
```swift
func findIndex<T: Equatable>(of valueToFind: T, in array:[T]) -> Int? {
    for (index, value) in array.enumerated() {
        if value == valueToFind {
            return index
        }
    }
    return nil
}
```
`findIndex(of:in:)` 类型参数写做 `T: Equatable`，也就意味着“任何符合 `Equatable` 协议的类型 `T`”。

`findIndex(of:in:) `函数现在可以成功编译了，并且适用于任何符合` Equatable` 的类型，如 `Double` 或 `String`：

```swift
let doubleIndex = findIndex(of: 9.3, in: [3.14159, 0.1, 0.25])
// doubleIndex 类型为 Int?，其值为 nil，因为 9.3 不在数组中
let stringIndex = findIndex(of: "Andrea", in: ["Mike", "Malcolm", "Andrea"])
// stringIndex 类型为 Int?，其值为 2
```
### 五、swift语法 switch case中的where

[本节内容摘自SwiftGG-控制流](https://swiftgg.gitbook.io/swift/swift-jiao-cheng/05_control_flow#control-transfer-statements)

case 分支的模式可以使用 where 语句来判断额外的条件。

下面的例子把下图中的点 (x, y)进行了分类：

```swift
let yetAnotherPoint = (1, -1)

switch yetAnotherPoint {
case let (x, y) where x == y:
    print("(\(x), \(y)) is on the line x == y")
case let (x, y) where x == -y:
    print("(\(x), \(y)) is on the line x == -y")
case let (x, y):
    print("(\(x), \(y)) is just some arbitrary point")
}
// 输出“(1, -1) is on the line x == -y”
```

![image.png](https://upload-images.jianshu.io/upload_images/2470124-426f64c1ca619536.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

在上面的例子中，`switch `语句会判断某个点是否在绿色的对角线 `x == y `上，是否在紫色的对角线 `x == -y `上，或者不在对角线上。

这三个 `case `都声明了常量 `x 和 y `的占位符，用于临时获取`元组 yetAnotherPoint `的两个值。
这两个常量被用作 `where 语句`的一部分，从而创建一个动态的`过滤器（filter）`。当且仅当 where 语句的条件为 true 时，匹配到的 case 分支才会被执行。

再比如下面的例子：

```swift
// while 循环体
gameLoop: while square != finalSquare {
    diceRoll += 1
    if diceRoll == 7 { diceRoll = 1 }
  // switch控制语句
    switch square + diceRoll {
    case finalSquare:
        // 骰子数刚好使玩家移动到最终的方格里，游戏结束。
        break gameLoop
    case let newSquare where newSquare > finalSquare:
        // 骰子数将会使玩家的移动超出最后的方格，那么这种移动是不合法的，玩家需要重新掷骰子
        continue gameLoop
    default:
        // 合法移动，做正常的处理
        square += diceRoll
        square += board[square]
    }
}
print("Game over!")
```
其中  `case let newSquare where newSquare > finalSquare: ` 这个case中声明了常量 newSquare ，用于临时获取 square + diceRoll 的值， 这个常量newSquare被用作 where 语句的一部分，当且仅当 where 语句的条件为 true 时，匹配到的 case 分支才会被执行。

### 六、swift语法 带标签的语句

[本节内容摘自SwiftGG-控制流](https://swiftgg.gitbook.io/swift/swift-jiao-cheng/05_control_flow#control-transfer-statements)

在 Swift 中，你可以在`循环体和条件语句`中嵌套循环体和条件语句来创造`复杂的控制流结构`。并且，循环体和条件语句都可以使用 `break` 语句来提前结束整个代码块。
因此，显式地指明 break 语句想要终止的是哪个循环体或者条件语句，会很有用。类似地，如果你有许多嵌套的循环体，显式指明 continue 语句想要影响哪一个循环体也会非常有用。

为了实现这个目的，你可以使用`标签（statement label）`来标记一个循环体或者条件语句，对于一个条件语句，你可以`使用 break 加标签`的方式，来结束这个被标记的语句。
对于一个循环语句，你可以`使用 break 或者 continue 加标签`，来结束或者继续这条被标记语句的执行。

声明一个带标签的语句是通过在该语句的关键词的同一行前面放置一个标签，作为这个语句的前导关键字（introducer keyword），并且该标签后面跟随一个冒号。
下面是一个针对 while 循环体的标签语法，同样的规则适用于所有的循环体和条件语句。

```swift
 label name: while condition {
     statements
 }
```

下面的例子是前面章节中蛇和梯子的适配版本，在此版本中，我们将使用一个带有标签的 while 循环体中调用 break 和 continue 语句。
这次，游戏增加了一条额外的规则：
* 为了获胜，你必须刚好落在第 25 个方块中。

如果某次掷骰子使你的移动超出第 25 个方块，你必须重新掷骰子，直到你掷出的骰子数刚好使你能落在第 25 个方块中。
游戏的棋盘和之前一样：

![image.png](https://upload-images.jianshu.io/upload_images/2470124-ad078f8b9274078b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

```swift
// 初始化 finalSquare、board、square 和 diceRoll
let finalSquare = 25
var board = [Int](repeating: 0, count: finalSquare + 1)
board[03] = +08; board[06] = +11; board[09] = +09; board[10] = +02
board[14] = -10; board[19] = -11; board[22] = -02; board[24] = -08
var square = 0
var diceRoll = 0
```

这个版本的游戏`使用 while 循环和 switch 分支语句`来实现游戏的逻辑。
while 循环有一个标签名 `gameLoop`，来表明它是游戏的主循环。

该 while 循环体的条件判断语句是` while square !=finalSquare`，这表明你必须刚好落在方格25中。

```swift
// while 循环体
gameLoop: while square != finalSquare {
    diceRoll += 1
    if diceRoll == 7 { diceRoll = 1 }
  // switch控制语句
    switch square + diceRoll {
    case finalSquare:
        // 骰子数刚好使玩家移动到最终的方格里，游戏结束。
        break gameLoop
    case let newSquare where newSquare > finalSquare:
        // 骰子数将会使玩家的移动超出最后的方格，那么这种移动是不合法的，玩家需要重新掷骰子
        continue gameLoop
    default:
        // 合法移动，做正常的处理
        square += diceRoll
        square += board[square]
    }
}
print("Game over!")
```

每次循环迭代开始时掷骰子。与之前玩家掷完骰子就立即移动不同，这里使用了 switch 语句来考虑每次移动可能产生的结果，从而决定玩家本次是否能够移动。

* 如果骰子数刚好使玩家移动到最终的方格里，游戏结束。`break gameLoop `语句跳转控制去执行 `while 循环体`后的第一行代码打印 Game Over，意味着游戏结束。

* 如果骰子数将会使玩家的移动超出最后的方格，那么这种移动是不合法的，玩家需要重新掷骰子。`continue gameLoop` 语句结束本次 while 循环，开始下一次循环。

* 在剩余的所有情况中，骰子数产生的都是合法的移动。玩家向前移动 diceRoll 个方格，然后游戏逻辑再处理玩家当前是否处于蛇头或者梯子的底部。接着本次循环结束，控制跳转到 while 循环体的条件判断语句处，再决定是否需要继续执行下次循环。

⚠️注意

> 如果上述的 `break 语句`没有使用 `gameLoop `标签，那么它将会中断 switch 语句而不是 while 循环。
使用 gameLoop 标签清晰的表明了 break 想要中断的是哪个代码块。
同时请注意，当调用 `continue gameLoop `去跳转到下一次循环迭代时，这里使用 gameLoop 标签并不是严格必须的。
因为在这个游戏中，只有一个循环体，所以 continue 语句会影响到哪个循环体是没有歧义的。然而，continue 语句使用 gameLoop 标签也是没有危害的。这样做符合标签的使用规则，同时参照旁边的 break gameLoop，能够使游戏的逻辑更加清晰和易于理解。

### 七、swift语法 guard 提前退出

像 if 语句一样，guard 的执行取决于一个表达式的布尔值。我们可以使用 guard 语句来要求条件必须为真时，以执行 guard 语句后的代码。不同于 if 语句，一个 guard 语句总是有一个 else 从句，`如果条件不为真`则执行 else 从句中的代码。

```swift
func greet(person: [String: String]) {
    guard let name = person["name"] else {
        return
    }

    print("Hello \(name)!")

    guard let location = person["location"] else {
        print("I hope the weather is nice near you.")
        return
    }

    print("I hope the weather is nice in \(location).")
}
```
当 `person["name"] ` 为空时 就会进入guard语句的else从句执行return

再比如下面的写法：

```swift
public func unusedFiles() throws -> [FileInfo] {
       guard !resourceExtensions.isEmpty else {
            throw FengNiaoError.noResourceExtension
        }
        guard !searchInFileExtensions.isEmpty else {
            throw FengNiaoError.noFileExtension
        }

        let allResources = allResourceFiles()
        let usedNames = allUsedStringNames()
        
        return FengNiao.filterUnused(from: allResources, used: usedNames).map( FileInfo.init )
}
```

当` resourceExtensions.isEmpty` 为`true`时就会进入 `else`从句执行 `throw Error`

### 八、swift 语法 do-catch & try错误处理模式

## 一、 do-catch & try

语法格式

```swift
do {
      try   //throw error语句
      //没有错误发生时的后续语句
}catch {
    //错误处理语句
}
```

举例子
```swift
    //自定义错误类型枚举
    enum ZZError: Error{
        case err1
        case err2
        case err3
    }
    //有抛出错误的方法
    func getNetwordData() throws {
        throw ZZError.err1 //抛出错误
    }
    
    //调用函数
    func myMethod() {
        do{
           try getNetwordData() //必须要有try
        }catch let error{
            print("error:\(error)")//捕捉到错误，处理错误
        }
    }
```

⚠️说明：

try 后面必须接用throws修饰的函数，当这个函数发送错误并throw error 时，由catch语句来捕捉并进行处理。

## 二、throws 关键字

可以抛出错误的方法必须在方法声明的后面加上 `throws`关键字表示该方法可以抛出错误。
* 当方法没有返回值时，throws放在参数后面；
* 当方法有返回值时，throws放在参数和返回值之间；

```swift
func throwMethod1() throws{
 }
func throwMethod2(_ parameter:Int8) throws ->(Bool){           
}
```

