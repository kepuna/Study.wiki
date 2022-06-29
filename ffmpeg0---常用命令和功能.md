## 一、FFmpeg 都能干啥？

* FFmpeg是一个优秀的多媒体框架，用来处理音视频数据。
* 可以解码、编码、转码、复用、解复用、过滤音视频数据。
* 它是跨平台的，可以运行在Linux、Windows、Mac 等平台。

FFmpeg的`bin目录`中提供了3个命令行工具（可执行程序），每个命令行工具都有很多命令，可以直接在终端`通过命令的方式`对音视频资源进行操作和处理。
FFmpeg同时内置了一些库，并向开发者提供一系列API，通过这些API开发者就可以在IDE中`通过代码的方式`对音视频资源进行操作和处理。 [FFmpeg API文档地址](https://ffmpeg.org/doxygen/4.1/index.html)

![image](https://user-images.githubusercontent.com/9129983/175194146-e09e9a51-1605-4d85-afdb-1582c2ac10a3.png)

* 命令行工具1 `ffmpeg`
* 命令行工具2 `ffplay`
* 命令行工具3 `ffprobe` ：查看音视频的参数信息 （例如查看MP3文件的采样率、比特率、时长等信息 `ffprobe xx.mp3`）

## 二、FFmpeg 命令行工具常用命令分类

* 1-基本信息查询命令
* 2-录制命令
* 3-分解/复用命令
* 4-处理原数据命令
* 5-裁剪与合并命令
* 6-图片/视频互转命令
* 7-直播相关命令
* 8-各种滤镜命令

```shell

# 终端查看帮助文档的快捷命令
ffmpeg -h      #简易版
ffmpeg -h long #详细版
ffmpeg -h full # 完整版

# ffmpeg命令的使用格式是
ffmpeg [options] [[infile options] -i infile]... {[outfile options] outfile}...

# 简化一下，常用格式是：
ffmpeg arg1 arg2 -i arg3 arg4 arg5
```
* arg1：全局参数
* arg2：输入文件参数
* arg3：输入文件
* arg4：输出文件参数
* arg5：输出文件

## 三、FFmpeg处理音视频的流程

FFmpeg处理音视频的流程,可以理解成一张地图. 掌握主线,包括了5个大的节点和中间的一些动作.

<img width="890" alt="image" src="https://user-images.githubusercontent.com/9129983/175755702-2376d3a7-4761-4a97-9c9e-0af0864ecb07.png">


* 首先要有一个输入文件,常见
的`输入文件`(比如mp4、flv等等),这些文件都是封装好的格式。我们可以理解为一个封装好内容的盒子📦.
* 我们想看看盒子里真实的内容是什么就要打开盒子,打开盒子这个动作就是`demuxer`,也叫做`解封装`.
* 打开盒子后暴露给我们的音频数据、视频数据等叫做`编码数据`,因为它们是压缩后的数据,拿到这些压缩数据之后要对它们进行`decoder`,也就是`解码`.
* 拿到`解码后的数据`(可以认为解码后的数据就是`原始数据`）,拿到原始数据之后我们就可以对它进行各种各样的处理
       * 比如拿到的是一个720p的视频帧,想把它变成480p的.
* 原始数据处理完之后想要拿给别人看的话,还需要再将原始数据进行`encoder`, 也就是重新编码压缩成`编码数据`.
* 然后,再将编码数据封装成我们想要的格式(比如mp4...), 这个封装的动作就是`muxer`.
* 最后,拿到的mp4文件就是`输出文件`.

**case1: 有一个mp4文件,如果想要转成flv该如何操作?**

将输入文件`demuxer`之后拿到编码数据, 然后直接再进行`muxer`就可以了.

**case2: 将一个1808p的mp4文件,如果想要转成480p的mp4该如何操作?**

将输入文件`demuxer`之后拿到编码数据, 然后在对编码数据进行decoder,拿到解码后数据,然后处理成480p之后, 再对数据进行encoder成编码数据,再将编码数据进行`muxer`就可以了.

我们可以举**各种各样的case, 只要我们熟练的掌握了FFmpeg处理音视频流程这张图**,你就知道整个流程应该是怎样处理的. 中介步骤是可以省,还是不可以省.

## 四、FFmpeg基本信息查询命令

这一类的命令比较简单,下面的表格展示了所有的基本信息查询命令.

| 命令 | 描述  |
| --- | --- |
| -version | 显示版本 |
| -demuxers | 显示可用的demuxers  |
| -muxers | 显示可用的muxers |
| -devices | 显示可用的设备 |
| -codecs | 显示所有编解码器 |
| -decoders  | 显示所有可用的解码器  |
| -encoders | 显示所有可用的编码器 |
| -bsfs | 显示比特流filter |
| -formats | 显示可用的格式 |
| -protocols | 显示可用的协议 |
| -filters | 显示可用的过滤器 |
| -pix_fmts | 显示可用的像素格式 |
| -sample_fmts | 显示可用的采样格式 |
| -layouts | 显示channel名称 |
| -colors | 显示识别的颜色名称 |

```shell
# 查询可用格式
ffmpeg -formats | more   ##（｜ more 是分页显示）

# 列出avfoundation支持的所有设备
ffmpeg -f avfoundation -list_devices true -i “"

# 查询PCM
ffmpeg -formats | grep PCM
```

## 五、FFmpeg常用的录制命令

录制命令是ffmpeg中经常使用的一类命令.

```shell
# 1.录制屏幕命令
ffmpeg -f avfoundation -i1 -r30 out.yuv

#-f : 指定使用 avfoundation 采集数据
#-i : 指定从哪儿采集数据，它是一个文件索引号 (输入)
#-r : 指定帧率
#out.yuv : 指定输出(yuv是一种原始数据格式,非常大)

# 2.录音命令
ffmpeg -f avfoundation -i :0 out.wav
#:0 代表音频设备
```
<img width="875" alt="image" src="https://user-images.githubusercontent.com/9129983/175763614-a3bbde6f-27f3-4e47-b8c3-2f278c28d6d8.png">

可以使用快捷键 `ctrl+c` 终止录音

## 六、FFmpeg分解与复用命令

**什么是分解与复用命令?**
说白了,其实就是`文件格式的转换`, 比如将mov文件转成mp4文件, 或者将mp4文件转成mov文件, mp4<->flv... **各种各样的多媒体格式之间互相转换的命令**,都属于分解与复用命令.
格式转换、将音视频单独分离出来、合成等操作都属于分解与复用.

<img width="889" alt="image" src="https://user-images.githubusercontent.com/9129983/175764858-ce62ed75-213f-41d4-9902-1236e12d75ed.png">

```shell
# mov转mp4
ffmpeg -i demo.mov -vcodec copy -acodec copy demo.mp4
#-i: 输入文件
#-vcodec copy: 视频编码处理方式
#-acodec copy: 音频编码处理方式 

# mp4转flv
ffmpeg -i demo.mp4 -vcodec copy -acodec copy demo.flv
```

## 七、FFmpeg处理原始数据的命令
这里所说的原始数据,就是指ffmpeg解码后的数据,对于音频就是`PCM`数据,对于视频就是`YU`V数据.

### FFmpeg提取YUV数据

```shell
ffmpeg -i test1.mp4 -an -c:v rawvideo -pix_fmt yuv420p  out.yuv
-an中的a代表audio, n代表no, 这个参数表明这条命令输出的结果中是不包含音频的
-c:v 代表对视频进行编码,  rawvideo代表对视频原始数据进行编码, 既然是原始数据,我们就必须给它指定一个像素格式
这里指定的像素格式就是 yuv420p (即yuv4:2:0, 也是做音视频处理中最常用的一种像素格式, yuv4:4:4, yuv4:2:2都不是特别常用)

#  Stream #0:0[0x1](und): Video: h264 (Main) (avc1 / 0x31637661), yuv420p(tv, smpte170m/smpte170m/bt709, progressive), 320x176, 300 kb/s, 25 fps, 25 tbr, 90k tbn (default)  
#抽取yuv数据的像素 320x176

# 使用ffplay播放一下yuv, 必须通过-s指定像素大小
ffplay -s 320x176 out.yuv

# Input #0, rawvideo, from 'out.yuv':
   Duration: 00:00:10.00, start: 0.000000, bitrate: 16896 kb/s
   Stream #0:0: Video: rawvideo (I420 / 0x30323449), yuv420p, 320x176, 16896 kb/s, 25 tbr, 25 tbn
```

### FFmpeg提取PCM数据

```shell
ffmpeg -i test1.mp4 -vn -ar 44100 -ac 2 -f s16be out.pcm

#-vn 这个参数表明这条命令输出的结果中是不包含视频的
#-ar a代表audio, r代表的是rate采样率 44100
#-ac2 a代表audio, c代表channel声道, 2代表双声道(左声道和右声道)
#-f 指定数据存储格式 s16le

ffplay -ar 44100 -ac 2 -f s16be out.pcm
```

## 八、FFmpeg 滤镜命令

滤镜命令是ffmpeg八大类命令中,**最复杂的命令**.
为什么它非常复杂, 因为它可以实现各种各样复杂的效果. 比如,视频加水印、去水印、画中画、视频的裁剪、音频倍速等等这些都可以通过滤镜完成.

### 滤镜命令的工作原理

学习滤镜的工作原理之前,必须非常清楚之前说的**ffmpeg处理音视频流程那张图**.所有滤镜的处理,其实都是对`解码后的数据帧`进行处理.
![image](https://user-images.githubusercontent.com/9129983/176378991-20ddc83e-7a2d-4306-845e-ecec040ef21b.png)


```shell
# 使用滤镜crop做裁剪
ffmpeg -i test1.mp4 -vf crop=in_w-200:in_h-200 -c:v libx264 -c:a copy out.mp4

#-vf 代表视频滤镜
#crop代表滤镜
#in_w-200 代表将宽度减少200
#in_h-200 代表将高度减少200
#-c:v 告诉ffmpeg使用的视频编码器是 libx264
#-c:a 是指定音频编码器 copy是代表不对音频做特殊处理
```

## 九、FFmpeg裁剪与合并命令

### FFmpeg音视频裁剪

```shell
ffmpeg -i in.mp4 -ss 00:00:00 -t 10 out.ts

-ss 指定裁剪的起始位置
-t 指定裁剪多长时间 10 秒
```
### FFmpeg音视频合并
### FFmpeg视频转图片
### FFmpeg图片转视频
