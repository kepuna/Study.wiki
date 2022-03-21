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

* FengNiao 是使用的三方的CommandLineKit库来处理命令行的输入参数
* 入口main.swift

关于开发命令行工具可以看[使用Swift Package Manager开发命令行工具](https://github.com/kepuna/Study/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8-Swift-Package-Manager-%E5%BC%80%E5%8F%91%E5%91%BD%E4%BB%A4%E8%A1%8C%E5%B7%A5%E5%85%B7%EF%BC%9F)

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

### 1.检索出项目中所有的资源文件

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
### 2.检索出项目中所有已使用的资源文件名

在项目开发中**经常会在字符串中引用图片资源**，为了避免出现误删除的情况,这里默认**将所有代码文件中的字符串都当成图片资源**来处理.

```swift
func allUsedStringNames() -> Set<String> {
        return usedStringNames(at: projectPath)
}
    
// 返回的这个Set集合里存的是已经在文件中使用的 “资源名称字符串”
func usedStringNames(at path: Path) -> Set<String> {
        guard let subPaths = try? path.children() else {
            print("Failed to get contents in path: \(path)".red)
            return []
        }
        
        // 定义一个数组
        var result = [String]()
        for subPath in subPaths {
            // 略过隐藏文件夹
            if subPath.lastComponent.hasPrefix(".") {
                continue
            }
            
            // 略过指定要忽略的文件夹路径
            if excludedPaths.contains(subPath) {
                continue
            }
            
            // 对文件夹进行递归查找
            if subPath.isDirectory {
                result.append(contentsOf: usedStringNames(at: subPath))
            } else {
                // 是不是我们应该查找的文件，比如 .m .mm .swift
                let fileExt = subPath.extension ?? ""
                // 当 fileExt 不是 searchInFileExtensions 数组中 "h", "m", "mm", "swift", "xib", "storyboard", "plist" 这些文件类型时，就会进入else
                guard searchInFileExtensions.contains(fileExt) else {
                    continue
                }
                
                // 根据文件类型 "h", "m", "mm", "swift", "xib", "storyboard", "plist"
                // 匹配合适的 searchRules
                let fileType = FileType(ext: fileExt)
                
                // resourceExtensions 是 ["imageset", "jpg", "png", "gif", "pdf"]
                let searchRules = fileType?.searchRules(extensions: resourceExtensions) ??
                                  [PlainImageSearchRule(extensions: resourceExtensions)]
                
                let content = (try? subPath.read()) ?? ""
                result.append(contentsOf: searchRules.flatMap {
                    $0.search(in: content).map { name in
                        let p = Path(name)
                        guard let ext = p.extension else { return name }
                        return resourceExtensions.contains(ext) ? p.lastComponentWithoutExtension : name
                    }
                })
            }
        }
        return Set(result)
}
```

### 3.过滤掉已使用的资源

从检索出的所有资源文件的 `[String: Set<String>] 字典`中过滤出掉经使用过的资源字符串 `Set集合`，剩下的就是未使用的资源文件

```swift
static func filterUnused(from all: [String: Set<String>], used: Set<String>) -> Set<String> {
        let unusedPairs = all.filter { key, _ in
            return !used.contains(key) &&
                   !used.contains { $0.similarPatternWithNumberIndex(other: key) }
        }
        return Set( unusedPairs.flatMap { $0.value } )
}
```

### 4.delete掉未使用的资源

找到了未被使用的资源，那么接下来就是删除这些资源文件了。删除之后还需要清理 `project.pbxproj` 里面的资源引用

```swift
static public func delete(_ unusedFiles: [FileInfo]) -> (deleted: [FileInfo], failed :[(FileInfo, Error)]) {
        var deleted = [FileInfo]()
        // 数组里存放的是元祖类型
        var failed = [(FileInfo, Error)]()
        for file in unusedFiles {
            do {
                try file.path.delete()
                deleted.append(file)
            } catch {
                failed.append((file, error))
            }
        }
        return (deleted, failed)
}
```