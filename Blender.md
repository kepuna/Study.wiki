

Blender 开源、免费、小巧几百M。

它也是一个全流程软件, 从建模, 到后面的雕刻、渲染,到最后制成一个4D短片,它对全流程都是支持的。

![image.png](https://upload-images.jianshu.io/upload_images/2470124-a3e7954f31990fde.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

Blender- 使用方式
- 建立模型，导出到游戏引擎
- 全流程制作，生成CG短片作品

官方下载Blender, 3.X 版本或LTS版本
![image.png](https://upload-images.jianshu.io/upload_images/2470124-3ed409beb88fc130.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![image.png](https://upload-images.jianshu.io/upload_images/2470124-7b66113a33f592cd.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
 选择general

## ✅  Blender主界面

- 主菜单
- 工作区workspace
- 3D视图窗口，模型编辑窗口
- 大纲窗口，物体节点管理
- 属性窗口，当前物体的各种属性
- 状态栏

![image.png](https://upload-images.jianshu.io/upload_images/2470124-c5a98eb599d7c2b3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

➡️ 不同的工作区：
![image.png](https://upload-images.jianshu.io/upload_images/2470124-1e7f63e948f112d2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- layout 布局
- Modeling 模型编辑
- Sculpting 雕刻
- UV Editing 
- Texture Paint 纹理渲染
- Shading 着色器
- Animation 动哈u编辑器
-...

每种工作区都给了一个现成的布局，方便后续操作。
最初，都是在第一个Layout的工作区进行的。

➡️ 大纲窗口：（有些3D软件里叫层级管理器，类似 Cocos Creator的层级管理器）
![image.png](https://upload-images.jianshu.io/upload_images/2470124-e4c4d323e2272f22.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

大纲指的是这个场景里摆放了哪些物体
![image.png](https://upload-images.jianshu.io/upload_images/2470124-7a8f20602c2128ff.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

➡️  最下面一排叫状态栏：
![image.png](https://upload-images.jianshu.io/upload_images/2470124-fc513db8c2babc90.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## ✅   3D视图窗口

- 选择模式，操作模式，显示模式
- 上下文菜单
- 上下文工具栏
- 视图导航工具
- 编辑区

➡️ 上下文菜单：
![image.png](https://upload-images.jianshu.io/upload_images/2470124-bb097d090bf33632.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
我们真正操作的时候使用的都是这个上下文菜单；最上面的主菜单很少用。

➡️ 上下文工具栏：
![image.png](https://upload-images.jianshu.io/upload_images/2470124-8579511bee716252.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

➡️  视图相关操作：
![image.png](https://upload-images.jianshu.io/upload_images/2470124-2867ad6400d7a986.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
比如，下面显示了一个gizmo，叫做导航器（指南针）。
它显示了当前这几个轴的方向：x轴方向，y轴方向，z轴方向.
![image.png](https://upload-images.jianshu.io/upload_images/2470124-7653edbd40383da6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

➡️  练习：对物体的 旋转、缩放、平移操作（比如，Cube ）

可以使用 移动, 旋转 和 缩放 按钮：
![image.png](https://upload-images.jianshu.io/upload_images/2470124-2e546f25fcb280e1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

也可用快捷键：G, R, 和 S 来移动、旋转和缩放选中元素。
* 连续按两次 G，根据选中项类型，进入 滑动边线 或者 顶点滑动 工具。

➡️  练习：对3D视图的旋转、缩放、平移操作 （整个3D视图区，注意和上面的区别）

* 鼠标滚轮，旋转
* 按住ctrl ，滑动鼠标滚轮缩放。
* shift，鼠标，整个平面移动


## ✅ 3D视图操作

红线和绿线只是视觉上的辅助：
![image.png](https://upload-images.jianshu.io/upload_images/2470124-7fa6051c193be752.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

右上角的导航器，表明了当前红线方向，绿线的方向
红线表示x轴方向，绿色表示y轴方向（为了便于理解，把x轴称为‘东西’， 把y轴称为‘南北’）
Blender默认z轴方向向上，每个3D软件都有自己的规定（比如Unity默认y轴向上）
可以调整快捷键，把他们统一成一样的快捷键。
![image.png](https://upload-images.jianshu.io/upload_images/2470124-b1469b62686ff9a9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

游标（Cursor）：它是用来辅助定位用的，默认坐落在世界的中心
![image.png](https://upload-images.jianshu.io/upload_images/2470124-f7d7403f6780b2c4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

添加物体：
![image.png](https://upload-images.jianshu.io/upload_images/2470124-04575e0a58c889df.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## ✅ 修改3D视图快捷键

* 选择Edit -》Preferences -〉Keymap -》3D View -〉3D View（Global）
![image.png](https://upload-images.jianshu.io/upload_images/2470124-7dc025b8f3f45ad6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![image.png](https://upload-images.jianshu.io/upload_images/2470124-6422a167964ce75e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![image.png](https://upload-images.jianshu.io/upload_images/2470124-c6860d71af6a154b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## ✅ 四视图

四视图，即4中常用的查看角度
- 透视图
- 顶视图，数字7键 （仅小数字键盘有效）
- 正视图，数字1键（仅小数字键盘有效）
- 右视图，数字3键（仅小数字键盘有效）
- 四格视图，ctrl +alt + q

![image.png](https://upload-images.jianshu.io/upload_images/2470124-a4c3eacec520d077.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

其中，旋转视角，即可返回透视图。

如果没有数字小键盘，只能通过菜单切换了：
![image.png](https://upload-images.jianshu.io/upload_images/2470124-366bdba025ee96ae.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## ✅ 移动物体
![image.png](https://upload-images.jianshu.io/upload_images/2470124-3856591d3f4f3f4f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- 沿着坐标轴移动（拖拽三个方向的箭头）
- 在坐标平面内移动（拖拽三个方向的小方格）
- 自由移动（不好控制，不推荐）

➡️ 侧边栏（SideBar）：用于展示当前项的一些参数。按键盘n键， 展开/收起。
![image.png](https://upload-images.jianshu.io/upload_images/2470124-cba8dabce0d3e6c1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
通过侧边栏，可以手动控制物体的位置，旋转，缩放等

➡️ 微调面板（Adjust Last Operation）：对上一步操作进行微调。

![image.png](https://upload-images.jianshu.io/upload_images/2470124-008ca6275cff3360.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

按F9可以调出这个面板。这个面板记录了刚才上一步操作。（❤️ 比较常用）

比如，新加一个Cube，通过微调面板可以，把Size调成2.8m

![image.png](https://upload-images.jianshu.io/upload_images/2470124-86475b808608c8ff.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## ✅ 旋转和缩放物体

![image.png](https://upload-images.jianshu.io/upload_images/2470124-4cddfacc12685681.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![image.png](https://upload-images.jianshu.io/upload_images/2470124-8d5a2899a17a48a4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![image.png](https://upload-images.jianshu.io/upload_images/2470124-2012d0b2ce06d821.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


比如，我们想让物体沿x轴的方向变长一些，就可以按住红色的轴，拉长

![image.png](https://upload-images.jianshu.io/upload_images/2470124-f38b020142eee8d5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

➡️ 几个快捷键：

- alt + g 坐标归零（g代表 grab / move）
- alt + r 旋转归零（r代表rotate）
- alt + s 缩放归零（s代表 scale）

注意，需要先选中物体再快捷操作。

➡️ 尺寸（Dimensions）：值得是矩形框的尺寸

![image.png](https://upload-images.jianshu.io/upload_images/2470124-d1c7659656b9d955.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

矩形框默认是不显示的，

![image.png](https://upload-images.jianshu.io/upload_images/2470124-6b720bd20ea54815.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

➡️ 要点和细节：
![image.png](https://upload-images.jianshu.io/upload_images/2470124-81bc05a9912cc369.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## ✅ 删除、抓取、复制

➡️ 删除：
- 右键，删除
- 快捷键：delete键
- 键盘x键，确认后删除

➡️ Grab抓取移动

-  选中一个物体，按g，进入Grab模式
- 此时可以任意移动物体：
       - 再按x，锁定沿x轴移动
       - 再按y，锁定沿y轴移动
       - 再按z，锁定沿z轴移动

➡️ 物体复制

- ctrl + c/ ctrl +v ， 原位复制
- shift + d， 复制物体，并进入Grab模式

➡️ 练习：

![image.png](https://upload-images.jianshu.io/upload_images/2470124-af0aa39ce65253a9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

其实，复杂的模型也都是通过基础的形状搭建起来的，把基础的形状捏一捏，捏成你最终需要的形状。

## ✅ 游标 Cursor

![image.png](https://upload-images.jianshu.io/upload_images/2470124-f3738152b724dd5d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

游标，代表三维空间中的一个位置。默认位于世界中心点（0，0，0）。游标是Blender特有的。
- 它代表一个坐标
- 它并非一个物体
- 用于物体的定位，出生点

简单来说，游标就是用来定位用的，各种各样的定位手段都要借助于游标来实现。

➡️ 游标一定是放在世界中心吗？
不是，根据场景需要，可以把它移到其它位置。

➡️ 游标的定位

1、目视定位
- shift + RMB（right mouse button，鼠标右键的意思） ，点中一个物体（不要点击虚空）

![image.png](https://upload-images.jianshu.io/upload_images/2470124-fac984d3cbb3b12f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

2、吸附定位

- 切换模式：切换到编辑模式（默认是物体模式）
![image.png](https://upload-images.jianshu.io/upload_images/2470124-53af807c35525705.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- 然后选择：点模式（第一个按钮）
![image.png](https://upload-images.jianshu.io/upload_images/2470124-9dc6ff8303f63278.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- 点选中顶点
![image.png](https://upload-images.jianshu.io/upload_images/2470124-53de474737b564b7.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

- 游标定位到选中项
![image.png](https://upload-images.jianshu.io/upload_images/2470124-1417ab5d291304a3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![image.png](https://upload-images.jianshu.io/upload_images/2470124-aaaaac9b5ee82c24.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



比如，我们想让游标精确的定位到，这个矩形的顶点上，如果使用目视定位，可能没那么精确，

![image.png](https://upload-images.jianshu.io/upload_images/2470124-e8f5c5c1a453f093.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

➡️ 游标快速归位
快捷键： Shift + C


## ✅ 原点（Origin）
原点，即物体的基准点。默认在物体的几何中心。
当执行移动、旋转、缩放时，以原点为基准点进行。
在unity中有一个叫轴心点的概念，是一样的啥意思。

![image.png](https://upload-images.jianshu.io/upload_images/2470124-7cb55a3ad685f95c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

原点的位置，可以手工指定。
Blender中有很多方法，可以指定原点的位置。
比如，我们想把原点指定到立方体左下角顶点的位置。

![image.png](https://upload-images.jianshu.io/upload_images/2470124-26a20d2e67e17808.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

第一步，可以先把游标定位到这个顶点。（上面学习过）

![image.png](https://upload-images.jianshu.io/upload_images/2470124-d12119ff26981ab5.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

第二步，回到物体模式，右键物体，选择“设置原点”，选择 ：“原点-》3D游标”

![image.png](https://upload-images.jianshu.io/upload_images/2470124-4917edf8d4f571ea.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![image.png](https://upload-images.jianshu.io/upload_images/2470124-13eeff38ea8888c3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

此时，我们再旋转物体就是绕着这个左下角为原点，进行旋转了。（平移，缩放同理）

![image.png](https://upload-images.jianshu.io/upload_images/2470124-c0bf5ba75923a3db.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## ✅ 小场景练习



