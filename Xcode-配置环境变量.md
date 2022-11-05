### Xcode环境配置

[Xcode Build System Guide - Xcode构建系统指南](https://developer.apple.com/library/archive/documentation/DeveloperTools/Conceptual/XcodeBuildSystem/100-Targets/bs_targets.html#//apple_ref/doc/uid/TP40002689-CIHEHECG)

苹果只为我们提供了一些不怎么好用的默认配置，而没有更好的帮助我们学习如何达到最佳实践。

如何更好地利用 Xcode 配置，如何把 APP 的设置定义得更加有条理。

## Xcode 配置

**Xcode 可以通过各种配置构建不同设置的包**。通俗地讲，配置就是告诉编译器如何构建版本的一系列设置。IDE 允许你根据不同的配置来自定义一些设置。

🔴🔴 注意在shell中需要将`$(XXX)`替换成`${XXX}`

```objc
TARGET_NAME=${TARGET_NAME}
echo "TARGET_NAME=${TARGET_NAME}"

PROJECT_DIR=${PROJECT_DIR}
echo "PROJECT_DIR=${PROJECT_DIR}"
```

#### `$(PROJECT_NAME)` 和 `$(TAEGET_NAME)`

![d36699ade81e649ee11c094c8a51db58.png](evernotecid://2BC0C921-30D5-49CF-9BB2-6BD1A9EB161B/appyinxiangcom/15482973/ENResource/p281)
* `PROJECT_NAME`： 项目的名称 是`DNStatisticSDK`
* `TAEGET_NAME`： Target的名称 是`DNStatisticScript`

#### `$(SRCROOT)` 和 `$(PROJECT_DIR)`

`$(SRCROOT)`：代表的是项目根目录下

例如这里的`SRCROOT`是 
```
/Users/donews/Desktop/Pro/DNStatisticSDK
```

`$(PROJECT_DIR)` 代表.xcodeproj所在目录
这里是 
```
/Users/donews/Desktop/Pro/DNStatisticSDK
```

#### `$(BUILT_PRODUCTS_DIR)`

build成功后的，最终产品路径
可以在`Build Settings`参数的`Per-configuration Build Products Path`项里设置

例如：这里`BUILT_PRODUCTS_DIR`是
```
/Users/donews/Library/Developer/Xcode/DerivedData/DNStatisticSDK-aeolhezbvbnjyvdipccqpwurhppe/Build/Products/Release-iphoneos
```

#### `$(SYMROOT)、$(BUILD_DIR)、$(BUILD_ROOT)`

这里三者都是：
```shell
$(SYMROOT) = $()/Build/Products
$(BUILD_DIR) = $()/Build/Products
$(BUILD_ROOT) = $()/Build/Products
说明： $() 是xcode数据目录
三者打印都是：
/Users/donews/Library/Developer/Xcode/DerivedData/DNStatisticSDK-aeolhezbvbnjyvdipccqpwurhppe/Build/Products
```


#### `$(CURRENT_PROJECT_VERSION)`
当前工程版本号


#### `recursive`和`non-recursive`

是否在你设置的路径下递归搜索

#### `$(inherited)`

这个是target在设置自己路径的时候如果加了这个，那么就是继承project里设置的路径。如果不需要继承就不加，要不然乱加有可能整混导致路径错误