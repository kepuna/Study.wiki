
命令行工具本质也是一个`可执行文件`，和App差不多，只不过App是由：可执行文件 + 资源构成的。
命令行工具一般是发布给别人用，所以我们用Xcode开发Swift命令行工具时，`scheme`都选择`release`版本。


## 一、什么是 Swift Package Manager ？

`Swift Package Manager(SPM)` 是 `Swift3.0`以后自带的一个包管理器，类似 `CocoaPods`、`Carthage` 都是可以用来做依赖管理的工具。使用 Swift Package Manager 可以开发命令行工具。

```
# 查看本地上的 Swift Package Manager 版本号
swift package --version 
```
## 二、使用Swift Package Manager开发命令行工具

下面使用 Swift Package Manager 来开发一个简单命令行工具：`filecreator`。该命令行工具的主要功能是：能够根据输入的文件名创建对应的文件。

### 1.初始化项目

首先，通过以下命令来创建并初始化项目。
```
$ mkdir FileCreator
$ cd FileCreator
# 创建命令行项目
$ swift package init --type executable
# 生成 `xcodeproj` 文件，不然 Xcode 无法打开该项目
$ swift package generate-xcodeproj
```
其中，`--type executable` 表示我们要创建的是一个可执行文件（一个命令行工具），而不是一个 framework

当初始化完毕之后，项目目录下会生成一系列文件：

* `Package.swift`：一个描述文件，定义了 Package 的基本信息以及依赖
* `Sources/`：源码目录。
   * FileCreator 自动生成的同名文件夹
      * 自动生成的 `main.swift` 文件（即：命令行工具的入口）
* `Tests/`：测试目录，存放测试代码
* `.gitignore`：默认忽略了 SPM 的编译目录 `.build` 以及 Xcode 项目相关文件。

### 代码拆分

在开发命令行工具是，一般建议**将源代码拆分为两部分**。一部分用于实现工具的核心功能，另一部分用于生成可执行文件。
即：在Sources目录下一般会有两个主要文件夹，一个是上面生成的同名文件夹FileCreator，接着我们还需要创建一个FileCreatorCore文件夹

```
$ cd Sources
$ mkdir FileCreatorCore
```
* FileCreator里的代码文件主要是生成可执行文件的逻辑
* FileCreatorCore里的代码文件实现命令行工具的核心功能

这么分开的好处是FileCreatorCore可以作为framework，成为其他工具的依赖库，而且也方便单元测试。

接下来更新 `Package.swift`， 定义两个 target：一个用于 `FileCreator`，一个用于 `FileCreatorCore`：
```
import PackageDescription

let package = Package(
    name: "FileCreator",
    dependencies: [
        // Dependencies declare other packages that this package depends on.
        // .package(url: /* package url */, from: "1.0.0"),
    ],
    targets: [
        .target(
            name: "FileCreator",
            dependencies: ["FileCreatorCore"]),
        .target(
            name: "FileCreatorCore",
            dependencies: []),
        .testTarget(
            name: "FileCreatorTests",
            dependencies: ["FileCreator"]),
    ]
)
```
文件中定义了 `FileCreator` 依赖 `FileCreatorCore`。

### 3.程序入口

通过Xcode打开 `FileCreator.xcodeproj`。
日常开发中所有程序都有一个 main 入口函数。这里虽然没有定义 main 函数，但是定义了一个` main.swift `文件（因此我们不能修改 main.swift 的文件名）。一般而言，我们建议将核心实现逻辑放在单独一个文件中，而核心调用逻辑则放在 `main.swift` 中。

在 `Sources/FileCreatorCore` 目录下创建一个`FileCreatorCore.swift`用于实现命令行工具的核心功能

```
// Sources/FileCreatorCore/FileCreatorCore.swift
import Foundation

public final class FileCreator {
    private let arguments: [String]

    public init(arguments: [String] = CommandLine.arguments) { 
        self.arguments = arguments
    }

    public func run() throws {
        print("Hello world")
    }
}
```

然后，在 main.swift 中调用 run() 方法。
```
import FileCreatorCore

let tool = FileCreator()
do {
    try tool.run()
} catch {
    print("Whoops! An error occurred: \(error)")
}
```

### 4.编译运行

接下来，我们来对项目进行编译并运行，命令分别如下：
```
$ swift build
$ swift run
> Hello world
```

### 5.添加依赖

和 iOS 开发一样，我们开发 swift package 时也会依赖第三方的 swift package 或 framework。依赖关系则定义在 ` Package.swift ` 中，如下所示：
```
import PackageDescription

let package = Package(
    name: "FileCreator",
    dependencies: [
        .package(
            name: "Files",
            url: "https://github.com/johnsundell/files.git",
            from: "4.0.0"
        )
    ],
    targets: [
        .target(
            name: "FileCreator",
            dependencies: ["FileCreatorCore"]
        ),
        .target(
            name: "FileCreatorCore",
            dependencies: ["Files"]
        )
    ]
)
```
Files 是一个基于 Swift 编写的第三方框架，支持简单的处理文件和目录。我们在 fileCreator 中使用 Files 实现在当前目录下创建文件。

### 6.安装依赖

当声明的依赖发生变化后，我们可以使用 SPM 来解析并安装依赖，然后重新生成 Xcode 项目。

```
$ swift package update
$ swift package generate-xcodeproj
```
安装完依赖后，会生成一个 Package.resolved 文件，这是 SPM 生成的锁存文件，记录了依赖更新后的全版本列表。

### 7.读取参数

接下来，我们来修改 ` Sources/FileCreatorCore/FileCreator.swift` ，替换掉 ` print "Hello world"` ，实现通过传入参数创建文件的功能。

```
import Foundation
import Files

public final class FileCreator {
    private let arguments: [String]

    public init(arguments: [String] = CommandLine.arguments) { 
        self.arguments = arguments
    }

    public func run() throws {
        guard arguments.count > 1 else {
            throw Error.missingFileName
        }
        
        let fileName = arguments[1]

        do {
            try Folder.current.createFile(at: fileName)
        } catch {
            throw Error.failedToCreateFile
        }
    }
}

public extension FileCreator {
    enum Error: Swift.Error {
        case missingFileName
        case failedToCreateFile
    }
}
```
### 8.测试

由于之前我们将命令行工具的实现才分为了两部分：framework 和可执行文件，因此，测试也变得非常简单。我们要做的仅仅是运行并断言创建了相应的文件即可。

首先，我们在 ` Package.swift`  中声明一个测试模块，如下所示：
```
.testTarget(
    name: "FileCreatorTests",
    dependencies: ["FileCreatorCore", "Files"]
)
```
然后，重新生成 Xcode 项目。
```
$ swift package generate-xcodeproj
```
重新使用 Xcode 打开项目，修改 ` FileCreatorTests.swift` 。
```
import Foundation
import XCTest
import Files
import FileCreatorCore

class FileCreatorTests: XCTestCase {
    func testCreatingFile() throws {
        // Setup a temp test folder that can be used as a sandbox
        let tempFolder = Folder.temporary
        let testFolder = try tempFolder.createSubfolderIfNeeded(
            withName: "FileCreatorTests"
        )

        // Empty the test folder to ensure a clean state
        try testFolder.empty()

        // Make the temp folder the current working folder
        let fileManager = FileManager.default
        fileManager.changeCurrentDirectoryPath(testFolder.path)

        // Create an instance of the command line tool
        let arguments = [testFolder.path, "Hello.swift"]
        let tool = FileCreator(arguments: arguments)

        // Run the tool and assert that the file was created
        try tool.run()
        XCTAssertNotNil(try? testFolder.file(named: "Hello.swift"))
    }
}
```
最后，执行` swift test `即可进行测试。

## 三、安装命令行工具
截止现在，我们已经构建并测试了我们的命令行工具，接下来我们来安装它，使得能够在命令行进行全局调用。对此，我们需要使用 release 配置进行构建，然后将编译产出的二进制放到 ` /usr/local/bin`  目录下。
```
$ swift build -c release
$ cd .build/release
$ cp FileCreator /usr/local/bin/filecreator
```



