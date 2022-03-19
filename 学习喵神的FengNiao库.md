## 一、FengNiao 是什么？

`FengNiao` 是喵神用`Swift`开发并开源的一款 Mac 命令行工具，该工具可用于清理项目中未使用的图片资源。

```
FengNiao 项目主要结构：

* FengNiao/
    * Package.swift
    * Source/
        * FengNiao
        * FengNiaoKit
    * Tests/
    * Dependencies/
    * Products/
```

## 二、关于命令行工具

关于命令行工具可以看之前这片文章

* FengNiao中如何处理命令行的输入参数？

对于命令行的输入参数处理使用的是一个三方CommandLineKit


## 三、 FengNiao 的主要功能如何实现的？

`FengNiao` 的核心功能实现：

* 首先，检索出项目中所有的资源文件 
* 然后，检索出项目中所有已使用的资源文件名（字符串）
* 接着，从所有的资源文件中过滤掉已使用的，剩下的就是未使用的资源
* 最后，`delete` 掉所有未未使用的资源

🤔️ 带着下面这几个疑问来看下FengNiao 核心代码实现

* 如何检索出项目中所有的资源文件 ？
* 如何检索出项目中所有已使用的资源文件名 ？
* 如何过滤掉已使用的资源？
* 如何delete掉未使用的资源？

