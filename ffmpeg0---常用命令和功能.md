## FFmpeg 都能干啥？

* FFmpeg是一个优秀的多媒体框架，用来处理音视频数据。
* 可以解码、编码、转码、复用、解复用、过滤音视频数据。
* 它是跨平台的，可以运行在Linux、Windows、Mac 等平台。

FFmpeg的`bin目录`中提供了3个命令行工具（可执行程序），每个命令行工具都有很多命令，可以直接在终端`通过命令的方式`对音视频资源进行操作和处理。
FFmpeg同时内置了一些库，并向开发者提供一系列API，通过这些API开发者就可以在IDE中`通过代码的方式`对音视频资源进行操作和处理。 [FFmpeg API文档地址](https://ffmpeg.org/doxygen/4.1/index.html)

![image](https://user-images.githubusercontent.com/9129983/175194146-e09e9a51-1605-4d85-afdb-1582c2ac10a3.png)

* 命令行工具1 `ffmpeg`
* 命令行工具2 `ffplay`
* 命令行工具3 `ffprobe` ：查看音视频的参数信息 （例如查看MP3文件的采样率、比特率、时长等信息 `ffprobe xx.mp3`）

## FFmpeg 命令行工具常用命令分类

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

### FFmpeg基本信息查询命令
