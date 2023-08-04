
## ✅ 万能公式

![paste-6ed56085a35cbe0568107683c3057a638909d58f](https://github.com/kepuna/Study/assets/9129983/112ffc54-2fbd-47a1-9dbe-3aed36b5a844)

**prompt ：主体内容**
画面的主体内容, 决定画面中有哪些元素：人物？物品？背景？

**prompt ：美术风格**

可以是一个艺术家、艺术作品、美术流派、一种技法、一种风格（比如水彩、油画、厚涂、3D建模…）

图片的美术风格、艺术风格，这部分决定了作品出来的质感和风格基调。
比如，Illustration style(插画风 ),  Pop mart toy style （泡泡玛特风格, 3D chibi （3D Q版）, C4D render with raytracing （C4D渲染器，有光线追踪）

就算想不出这些艺术家和美术风格也无妨,你只要看过类似的作品，它可以是电影、游戏，可以是你之前看过的各种各样的内容….都可以拿过来去做参考

**prompt ：构图与细节**

这部分是把前面两个部分内容做一个详细描述,  前面的内容只是粗略的概括, 如果需要更精细的内容时，就需要去做一些补充。

物品的材质是什么样的？
它的纹理是什么样的？
它整体的颜色？
它的构图和细节？
比如，它的镜头、光照？
比如，我需要一个超广角的镜头，那么就会得到一个很大的、一个广景的效果。
或者，我要一个特写的镜头…
还有就像光照: 可以侧面光, 可以是阳光…各种各样的蓝光绿光都OK….


如果用这个公式去生成图片, 基本上就能得到一个效果非常可控作品了。当然，这个公式里除了主体的内容一定要写，其它部分可以选择性的写，美术风格建议写一下，如果你对画面有什么特殊的要求，构图和细节可以考虑写一下…

## ✅ 输入prompts的常用工具：

midlibrary 网站： https://www.midlibrary.io/ （包含艺术家、不同艺术、美术风格）
img2prompt网站 ：https://replicate.com/methexis-inc/img2prompt

## ✅ 标准化提示词

```
delicate decorations 精致的装饰品 ; 华丽的装饰
intrisic detail 丰富的细节


illustration style(插画风 ),  
Pop mart toy style （泡泡玛特风格, 
3D chibi （3D Q版）,
C4D render with raytracing （C4D渲染器，有光线追踪）
CGgame building gsw 游戏制作技术
perfect lighting：完美的灯光
Cowboy Shot： 牛仔镜头
hyperrealism：超现实感
dramatic lighting：戏剧性灯光
sharp focus 锐利的焦点
garden background：花园的背景
```

## ✅ CGgame游戏建筑风格

![image](https://github.com/kepuna/Study/assets/9129983/b56e9043-0a57-4a24-8b17-9e0f651287ec)

直出
```
(masterpiece, best quality,  aesthetic:1.2),CGgame building gsw, (black background,best  structure:1.5), stairs, east asian architecture, no humans, shrine, 
<lora:CGgamebuilding gsw_20230706164254:1>

(low quality:2),(blurry:2.0),bad structure,  monochrome,lowres, watermark ,EasyNegative, multiple view,ng_deepnegative_v1_75t,blurry, signature, watermark, username verybadimagenegative_v1.3


Model: ReV Animated_revAnimated_v122, Sampler: Euler a ，Steps: 30 ，Size: 800x800 
```
通过“后期处理” 放大2倍：
![image](https://github.com/kepuna/Study/assets/9129983/5f828a25-0133-4c1d-ad2f-b38f04d1e6b2)

也可以 ☑️ 高分辨率修复直出高清大图
Hires steps: 20, Hires upscale: 1.65, Hires upscaler: R-ESRGAN 4x+ Anime6B

下面是不加LoRa的效果：

<img width="757" alt="image" src="https://github.com/kepuna/Study/assets/9129983/83d684b1-d560-4b46-a88e-77eb4f43df7d">


