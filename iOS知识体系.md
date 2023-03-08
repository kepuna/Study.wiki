深度剖析一线互联网公司的面试真题, 深入了解`iOS底层`技术机制、原理, 完善iOS技术知识体系。
* UI视图部分 https://github.com/kepuna/Study/wiki/UI%E7%9B%B8%E5%85%B3%E9%97%AE%E9%A2%98
* OC语言特性
* Runtime
* 内存管理
* Block https://github.com/kepuna/Study/wiki/Block
* 多线程&锁 https://github.com/kepuna/Study/wiki/%E5%A4%9A%E7%BA%BF%E7%A8%8B
* Runloop
* 网络
* 设计模式
* 架构/框架
* 常用算法
* 常用第三方实现原理

### UI视图部分

* UITableView相关 https://github.com/kepuna/Study/wiki/UITableView%E7%9B%B8%E5%85%B3%E9%97%AE%E9%A2%98
* 事件传递 & 视图响应 https://github.com/kepuna/Study/wiki/%E4%BA%8B%E4%BB%B6%E4%BC%A0%E9%80%92&%E5%93%8D%E5%BA%94%E9%93%BE
* 图像显示原理
* UI卡顿、掉帧
* UI绘制原理 / 异步绘制
* 离屏渲染

### OC语言特性面试

* objc4 750源代码结构 https://github.com/kepuna/Study/wiki/objc4-750%E6%BA%90%E4%BB%A3%E7%A0%81%E7%BB%93%E6%9E%84
* objc源码 NSObject的结构 https://github.com/kepuna/Study/wiki/objc4-750%E6%BA%90%E7%A0%81NSObject%E7%9A%84%E7%BB%93%E6%9E%84
* 分类的本质 https://github.com/kepuna/Study/wiki/category%E6%9C%AC%E8%B4%A8%E5%AD%A6%E4%B9%A0
* 关联对象的本质 https://github.com/kepuna/Study/wiki/%E5%85%B3%E8%81%94%E5%AF%B9%E8%B1%A1%E7%9A%84%E6%9C%AC%E8%B4%A8
* KVC原理 https://github.com/kepuna/Study/wiki/KVC%E5%8E%9F%E7%90%86
* KVO使用指南&原理 https://github.com/kepuna/Study/wiki/KVO-%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97&%E5%8E%9F%E7%90%86
* NSNotification实现原理
* 属性关键字 https://github.com/kepuna/Study/wiki/%E5%B1%9E%E6%80%A7%E7%9B%B8%E5%85%B3%E9%97%AE%E9%A2%98
* 弱引用__unsafe_unretained https://github.com/kepuna/Study/wiki/%E5%BC%B1%E5%BC%95%E7%94%A8__unsafe_unretained
* 基础集合类 https://objccn.io/issue-7-1/

* 从NSArray看类簇 http://blog.sunnyxx.com/2014/12/18/class-cluster/
* 哈希表 NSDictionary的原理 https://github.com/kepuna/Study/wiki/%E5%93%88%E5%B8%8C%E8%A1%A8-NSDictionary%E7%9A%84%E5%8E%9F%E7%90%86

* 哈希表是什么 https://github.com/kepuna/Study/wiki/%E5%93%88%E5%B8%8C%E8%A1%A8%E6%98%AF%E4%BB%80%E4%B9%88%EF%BC%9F
* 哈希表容量为什么必须是2的倍数？ https://github.com/kepuna/Study/wiki/%E5%93%88%E5%B8%8C%E8%A1%A8%E5%AE%B9%E9%87%8F%E5%BF%85%E9%A1%BB%E6%98%AF2%E7%9A%84%E5%80%8D%E6%95%B0%EF%BC%9F
* 哈希冲突常见解决方法 https://github.com/kepuna/Study/wiki/%E5%93%88%E5%B8%8C%E5%86%B2%E7%AA%81%E5%B8%B8%E8%A7%81%E8%A7%A3%E5%86%B3%E6%96%B9%E6%B3%95

* iOS App签名的原理 https://wereadteam.github.io/2017/03/13/Signature/
* dyld探索
* Mach-O探索

### Runtime相关

* objc4-750源代码结构 https://github.com/kepuna/Study/wiki/objc4-750%E6%BA%90%E4%BB%A3%E7%A0%81%E7%BB%93%E6%9E%84
* objc4-750源码NSObject的结构 https://github.com/kepuna/Study/wiki/objc4-750%E6%BA%90%E7%A0%81NSObject%E7%9A%84%E7%BB%93%E6%9E%84
* 对象的本质 https://github.com/kepuna/Study/wiki/OC%E5%AF%B9%E8%B1%A1%E7%9A%84%E6%9C%AC%E8%B4%A8
* 对象、类对象、元类对象间关系 https://github.com/kepuna/Study/wiki/%E5%AF%B9%E8%B1%A1%E3%80%81%E7%B1%BB%E5%AF%B9%E8%B1%A1%E3%80%81%E5%85%83%E7%B1%BB%E5%AF%B9%E8%B1%A1%E9%97%B4%E5%85%B3%E7%B3%BB
* objc4-750源码-Runtime常见数据结构 https://github.com/kepuna/Study/wiki/objc%E6%BA%90%E7%A0%81-Runtime%E6%95%B0%E6%8D%AE%E7%BB%93%E6%9E%84
* isa https://github.com/kepuna/Study/wiki/isa
* 对象创建过程-alloc https://github.com/kepuna/Study/wiki/%E5%AF%B9%E8%B1%A1%E5%88%9B%E5%BB%BA%E8%BF%87%E7%A8%8B-alloc%E3%80%81init%E3%80%81new
* 一个对象dealloc释放时做了哪些事情？https://github.com/kepuna/Study/wiki/%E4%B8%80%E4%B8%AA%E5%AF%B9%E8%B1%A1dealloc%E9%87%8A%E6%94%BE%E6%97%B6%E5%81%9A%E4%BA%86%E5%93%AA%E4%BA%9B%E4%BA%8B%E6%83%85%EF%BC%9F
* objc4-750源码-cache_t方法缓存实现https://github.com/kepuna/Study/wiki/cache_t%E6%96%B9%E6%B3%95%E7%BC%93%E5%AD%98%E5%AE%9E%E7%8E%B0
* 方法查找流程 https://github.com/kepuna/Study/wiki/%E6%96%B9%E6%B3%95%E6%9F%A5%E6%89%BE%E6%B5%81%E7%A8%8B

* 动态方法解析&消息转发&动态添加方法 https://github.com/kepuna/Study/wiki/%E5%8A%A8%E6%80%81%E6%96%B9%E6%B3%95%E8%A7%A3%E6%9E%90&%E6%B6%88%E6%81%AF%E8%BD%AC%E5%8F%91
* 方法缓存实现 https://github.com/kepuna/Study/wiki/cache_t%E6%96%B9%E6%B3%95%E7%BC%93%E5%AD%98%E5%AE%9E%E7%8E%B0
* Method-Swizzling方法交换 https://github.com/kepuna/Study/wiki/Method-Swizzling-%E6%96%B9%E6%B3%95%E4%BA%A4%E6%8D%A2
* Hook原理
* 用NSInvocation 向对象发送消息 https://github.com/kepuna/Study/wiki/%E7%94%A8NSInvocation-%E5%90%91%E5%AF%B9%E8%B1%A1%E5%8F%91%E9%80%81%E6%B6%88%E6%81%AF

### 内存管理

* 内存管理布局和策略 
* Tagged Pointer内存管理 https://github.com/kepuna/Study/wiki/Tagged-Pointer%E5%86%85%E5%AD%98%E7%AE%A1%E7%90%86
* 几个重要数据结构SideTables、SideTable、weak_table_t、RefcountMap https://github.com/kepuna/Study/wiki/%E6%95%B0%E6%8D%AE%E7%BB%93%E6%9E%84SideTable%E3%80%81weak_table_t%E3%80%81RefcountMap
* 引用计数机制 https://github.com/kepuna/Study/wiki/%E5%BC%95%E7%94%A8%E8%AE%A1%E6%95%B0%E8%A1%A8%E6%9C%BA%E5%88%B6
* weak弱引用原理 https://github.com/kepuna/Study/wiki/weak%E5%8E%9F%E7%90%86
* AutoReleasePool 实现原理和机制 https://github.com/kepuna/Study/wiki/%E8%87%AA%E5%8A%A8%E9%87%8A%E6%94%BE%E6%B1%A0
* 循环引用 https://github.com/kepuna/Study/wiki/%E5%BE%AA%E7%8E%AF%E5%BC%95%E7%94%A8

### Block 

* Block的本质、Block 截获变量特性、__block 修饰符的本质、Block的内存管理、Block循环引用 https://github.com/kepuna/Study/wiki/Block


### 多线程 

* GCD/NSOperation / NSOperationQueue/NSThread/pthread的运用 https://github.com/kepuna/Study/wiki/%E5%A4%9A%E7%BA%BF%E7%A8%8BGCD
* 
* 线程同步&锁（互斥锁、自旋锁、递归锁）https://github.com/kepuna/Study/wiki/%E7%BA%BF%E7%A8%8B%E5%90%8C%E6%AD%A5&%E9%94%81

### Runloop

* 什么是Runloop https://github.com/kepuna/Study/wiki/Runloop
* Mode/Source/Timer/Oberver
* 事件循环机制
* Runloop域NSTimer
* Runloop于线程之间的关系
* 常驻线程
* YYKit作者深入理解Runloop https://blog.ibireme.com/2015/05/18/runloop/

### 网络

* HTTP协议各字段含义 https://github.com/kepuna/Study/wiki/HTTP%E5%8D%8F%E8%AE%AE
* HTTPS与网络安全
* TCP/UDP https://github.com/kepuna/Study/wiki/TCP%E5%92%8CUDP
* DNS解析
* Session/ Cookie
* NSURLSession https://github.com/kepuna/Study/wiki/NSURLSession
* NSURLSession与线程问题 https://github.com/kepuna/Study/wiki/NSURLSession%E4%B8%8E%E7%BA%BF%E7%A8%8B%E9%97%AE%E9%A2%98

### 设计模式

* 设计六大原则
* 责任链模式
* 桥接模式
* ...


### 架构/框架设计

* 图片缓存、时间统计、MVVM、客户端整体架构设计 https://github.com/kepuna/Study/wiki/%E6%9E%B6%E6%9E%84%E8%AE%BE%E8%AE%A1%E7%9B%B8%E5%85%B3

### 算法

* 复杂度分析 https://github.com/kepuna/Study/wiki/%E5%A4%8D%E6%9D%82%E5%BA%A6%E5%88%86%E6%9E%90
* 递归 https://github.com/kepuna/Study/wiki/%E9%80%92%E5%BD%92
* 数组&动态数组 https://github.com/kepuna/Study/wiki/%E6%95%B0%E7%BB%84&%E5%8A%A8%E6%80%81%E6%95%B0%E7%BB%84
* 链表 https://github.com/kepuna/Study/wiki/%E9%93%BE%E8%A1%A8-Linked-List
* 双向链表 https://github.com/kepuna/Study/wiki/%E5%8F%8C%E5%90%91%E9%93%BE%E8%A1%A8
* 循环链表 https://github.com/kepuna/Study/wiki/%E5%BE%AA%E7%8E%AF%E9%93%BE%E8%A1%A8
* 栈 https://github.com/kepuna/Study/wiki/%E6%A0%88
* 单调栈 https://github.com/kepuna/Study/wiki/%E5%8D%95%E8%B0%83%E6%A0%88
* 队列 https://github.com/kepuna/Study/wiki/%E9%98%9F%E5%88%97
* 哈希表 https://github.com/kepuna/Study/wiki/%E5%93%88%E5%B8%8C%E8%A1%A8%E6%98%AF%E4%BB%80%E4%B9%88%EF%BC%9F
* 哈希冲突 https://www.hello-algo.com/chapter_hashing/hash_collision/
* 哈希冲突常见处理 https://github.com/kepuna/Study/wiki/%E5%93%88%E5%B8%8C%E5%86%B2%E7%AA%81%E5%B8%B8%E8%A7%81%E8%A7%A3%E5%86%B3%E6%96%B9%E6%B3%95
* 二叉树 https://github.com/kepuna/Study/wiki/%E4%BA%8C%E5%8F%89%E6%A0%91
* 二叉树的遍历 https://github.com/kepuna/Study/wiki/%E4%BA%8C%E5%8F%89%E6%A0%91%E7%9A%84%E9%81%8D%E5%8E%86
* 二叉搜索树 https://github.com/kepuna/Study/wiki/%E4%BA%8C%E5%8F%89%E6%90%9C%E7%B4%A2%E6%A0%91
* 平衡二叉搜索树 https://github.com/kepuna/Study/wiki/%E5%B9%B3%E8%A1%A1%E4%BA%8C%E5%8F%89%E6%9F%A5%E6%89%BE%E6%A0%91

* 分治 https://github.com/kepuna/Study/wiki/%E5%88%86%E6%B2%BB
* 回溯 https://github.com/kepuna/Study/wiki/%E5%9B%9E%E6%BA%AF%E6%B3%95
* 贪心
* 动态规划

#### 排序

* 二分查找 https://github.com/kepuna/Study/wiki/%E4%BA%8C%E5%88%86%E6%9F%A5%E6%89%BE

* 排序-概述 https://github.com/kepuna/Study/wiki/%E6%8E%92%E5%BA%8F-%E6%A6%82%E8%BF%B0
* 冒泡排序 https://github.com/kepuna/Study/wiki/%E5%86%92%E6%B3%A1%E6%8E%92%E5%BA%8F
* 快速排序 https://github.com/kepuna/Study/wiki/%E5%BF%AB%E9%80%9F%E6%8E%92%E5%BA%8F
* 直接插入排序 https://github.com/kepuna/Study/wiki/%E6%8F%92%E5%85%A5%E6%8E%92%E5%BA%8F
* 希尔排序 https://github.com/kepuna/Study/wiki/%E5%B8%8C%E5%B0%94%E6%8E%92%E5%BA%8F
* 选择排序 https://github.com/kepuna/Study/wiki/%E9%80%89%E6%8B%A9%E6%8E%92%E5%BA%8F
* 归并排序 https://github.com/kepuna/Study/wiki/%E5%BD%92%E5%B9%B6%E6%8E%92%E5%BA%8F
* 堆排序 https://github.com/kepuna/Study/wiki/%E5%A0%86%E6%8E%92%E5%BA%8F

#### 算法刷题

* 📖 LeetCode算法 https://github.com/kepuna/Study/wiki/%E5%8A%9B%E6%89%A3%E5%88%B7%E9%A2%98-%E7%AE%80%E5%8D%95


### 第三方库

* GCD https://github.com/kepuna/Study/wiki/%E5%A4%9A%E7%BA%BF%E7%A8%8BGCD
* NSOperation和NSOperationQueue https://github.com/kepuna/Study/wiki/NSOperation%E5%92%8CNSOperationQueue
* NSURLSession https://github.com/kepuna/Study/wiki/NSURLSession
* NSURLSession与线程问题 https://github.com/kepuna/Study/wiki/NSURLSession%E4%B8%8E%E7%BA%BF%E7%A8%8B%E9%97%AE%E9%A2%98

* NSURL介绍 https://www.jianshu.com/p/38f5f53dfbad
* AFNetworking https://github.com/kepuna/Study/wiki/AFN%E6%BA%90%E7%A0%81%E8%A7%A3%E6%9E%90
* YYImage框架整体剖析 https://github.com/kepuna/Study/wiki/YYImage%E6%A1%86%E6%9E%B6%E6%95%B4%E4%BD%93%E5%89%96%E6%9E%90
* YYImage源码 https://github.com/kepuna/Study/wiki/YYImage%E6%BA%90%E7%A0%81
* YYWebImage源码剖析 https://github.com/kepuna/Study/wiki/YYWebImage%E6%BA%90%E7%A0%81%E5%89%96%E6%9E%90
* SDWebImage(4.4.1)下载图片实现 https://github.com/kepuna/Study/wiki/SDWebImage(4.4.1)%E5%AE%9E%E7%8E%B0%E5%88%86%E6%9E%90
* SDWebImage(4.4.1)缓存图片实现 https://github.com/kepuna/Study/wiki/SDWebImage(4.4.1)%E7%BC%93%E5%AD%98%E5%9B%BE%E7%89%87%E5%AE%9E%E7%8E%B0
* SDWebImage编解码
* RAC
* AsyncDisplayKit
* iOS缓存框架设计 https://github.com/kepuna/Study/wiki/iOS%E7%BC%93%E5%AD%98%E6%A1%86%E6%9E%B6%E8%AE%BE%E8%AE%A1

### 图形图像

* iOS图像处理框架梳理 https://github.com/kepuna/Study/wiki/iOS%E5%9B%BE%E5%83%8F%E5%A4%84%E7%90%86%E6%A1%86%E6%9E%B6%E6%A2%B3%E7%90%86
* ImageIO框架 https://github.com/kepuna/Study/wiki/ImageIO%E6%A1%86%E6%9E%B6
* 图片解码到渲染过程 https://github.com/kepuna/Study/wiki/%E5%9B%BE%E7%89%87%E8%A7%A3%E7%A0%81%E5%88%B0%E6%B8%B2%E6%9F%93%E8%BF%87%E7%A8%8B

### 计算机基础

* 操作系统基础

以真题入手,分析其中的技术原理,然后分析企业级的实践来加深印象