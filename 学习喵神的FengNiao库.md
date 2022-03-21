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

* 入口main.swift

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

### 检索出项目中所有的资源文件

项目中资源文件的检索主要是通过资源后缀名来判断，遍历项目的所有文件夹，根据资源后缀检索出所有的资源文件, 最后把检索到的所有的资源文件以 `[String: Set<String>]` 形式返回。
* key 是资源文件名字
* value是资源文件的路径集合，因为在不同的路径下可能资源文件名字一样

比如这里指定的资源后缀是： resourceExtensions = ["imageset", "jpg", "png", "gif", "pdf"]
具体代码如下：
```swift

func allResourceFiles() -> [String: Set<String>] {
        
        // 相当于创建find命令
        let find = ExtensionFindProcess(path: projectPath, extensions: resourceExtensions, excluded: excludedPaths)
        
        // 执行find命令并将检索结果存到result（一个Set集合）里
        // 该Set集合存的是一个个 “资源文件的路径” 字符串
        guard let result = find?.execute() else {
            print("Resource finding failed.".red)
            return [:]
        }
        
        // 定义一个字典
        var files = [String: Set<String>]()
        // 遍历该Set集合
        fileLoop: for file in result {
            
            // Skip resources in a bundle
            // 处理 regularDirExtensions 数组中的数据
            // regularDirExtensions中原来是 ["imageset", "launchimage", "appiconset", "stickersiconset", "complicationset", "bundle"]
            // 处理后 dirPaths 是 [".imageset/", ".launchimage/", ".appiconset/", ".stickersiconset/", ".complicationset/", ".bundle/"]
            // 跳过 dirPaths 里面的资源文件
            // ？？？ 😯为什么要跳过 ？
            let dirPaths = regularDirExtensions.map { ".\($0)/" }
            for dir in dirPaths where file.contains(dir) {
                continue fileLoop
            }
            
            // 跳过一些有奇葩文件夹命名方式的文件，用非文件夹后缀的名字来命名文件夹
            // 比如用 myfolder.png 来命名文件夹
            let filePath = Path(file)
            if let ext = filePath.extension, filePath.isDirectory && nonDirExtensions.contains(ext)  {
                continue
            }
            
            // resourceExtensions是 ["imageset", "jpg", "png", "gif", "pdf"]
            // 从file路径中取出文件名，存到key里面，这里的文件名去掉了.jpg,.png 等扩展名，去掉了@2x，@3x..
            let key = file.plainFileName(extensions: resourceExtensions)
            if let existing = files[key] {
                // existing 是一个Set集合
                // Set 合并
                files[key] = existing.union([file])
            } else {
                files[key] = [file]
            }
        }
        return files
}
```