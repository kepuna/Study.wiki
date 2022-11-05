## ✅ 局部消除警告的方法
```objc
#pragma clang diagnostic push
#pragma clang diagnostic ignored "警告名称"
// 要消息的代码块
// 被夹在这中间的代码针对于此警告都会无视并且不显示出来
#pragma clang diagnostic pop
```
## ✅ 全局消息警告的方法
在项目的pch文件中.pch
```objc
#pragma clang diagnostic ignored "警告名称”
```
## ✅ 关闭某个文件的警告
关闭某个源文件里的某种警告，在`target-> Build Phases->Compile Source`给指定的源文件添加编译选项

## ✅ 关闭cocoPods第三方库警告

如果想关闭第一个cocoPods引入的第三方库引起的警告，可以找到Pod对应的target在编译参数中添加 `-w`。注意，是小写`-w`， 大写`-W`则是显示所有警告

**xcode取得警告名称的方法**

* 在某一个警告处，右键,` reveal in log`
* `[-W]`开头的值

## ✅ 常用的警告名称
```objc
#pragma clang diagnostic ignored "-Wunused-variable" 未使用的变量
#pragma clang diagnostic ignored "-W#warnings" 通过 #warning主动添加的警告
#pragma clang diagnostic ignored "-Wformat" 字符串格式化警告
#pragma clang diagnostic ignored "-Wdeprecated-declarations" 方法弃用告警
#pragma clang diagnostic ignored "-Wincompatible-pointer-types" 不兼容指针类型
#pragma clang diagnostic ignored "-Warc-retain-cycles" retain cycle
```