
`ImageIO` 框架提供了不透明数据类型（`opaque data types`）通过`CGImageSourceRef`获取图片数据，将图片数据写入到`CGImageDestinationRef`目标。

`ImageIO`支持广泛的图像类型，包括标准的网络图片、动态图、相机原始数据。

## ✅ ImageIO的一些其它特性

* MAC平台最快速图片编码和解码操作
* 加载多张图片的功能
* 支持图片元数据
* 有效的缓存

**Create image source and image destination objects方式**

* `URLs：`在Image I/O中，路径是通过Core Foundation 的数据类型`CFURLRef`。
* `Core Foundation`的对象`CFDataRef和CFMutableDataRef`
* 通过`Quartz data consumer(CGDataConsumerRef)` 和 `data provider (CGDataProviderRef) objects`.

## ✅ 支持的图片格式

```objc
// 可以通过以下方式来获取支持的图片格式
CFArrayRef mySourceTypes = CGImageSourceCopyTypeIdentifiers();
CFShow(mySourceTypes);
CFArrayRef myDestinationTypes = CGImageDestinationCopyTypeIdentifiers();
CFShow(myDestinationTypes);
```

`JPEG`, `JPEG2000`, `RAW`, `TIFF`, `BMP`,`GIF`,`PICT` and `PNG`等都支持。

## ✅ Image Sources

### 1、创建和使用Image Source

`Image Source类`抽象了数据访问的任务，并且消除了你需要管理原始数据的需求。

一个`Image Source对象`可以包含一个以上图片、缩略图、每一个图像的属性和图像的文件.

创建一个`CGImageSource`后可以通过提供的方法，就可以获取到图像、缩略图、图像属性、图像其他信息

### 2、从一个Image Source中生成图像

例子展示了如何从根据一个路径名来创建一个Image Source并且提取图片
```objc
- (void)viewDidLoad {
    [super viewDidLoad];
    NSString *path = [[NSBundle mainBundle] pathForResource:@"huoche" ofType:@"png"];
    UIImage *image = [self getImageWithPath:path];
    UIImageView *imageView = [[UIImageView alloc]initWithImage:image];
    imageView.frame = CGRectMake(20, 20, 50, 50);
    [self.view addSubview:imageView];

}

- (UIImage *)getImageWithPath:(NSString *)imagePath {
    // 生成url根据传过来的图片路径
    NSURL *fileURL = [NSURL fileURLWithPath:imagePath];
    // 因为ImageIO框架是一个C语言框架所以我们应该使用Core Foundation，对NSURL进行转化
    CFURLRef fileCFURL = (__bridge CFURLRef)fileURL;
    
    NSDictionary *dic = @{(__bridge_transfer NSString *)kCGImageSourceShouldAllowFloat: @YES,
                          (__bridge_transfer NSString *)kCGImageSourceShouldCache: @YES};
    
    
    CFDictionaryRef options =(__bridge_retained CFDictionaryRef)dic;
    
    //CFURLRef url,这是图片的资源标识
    //CFDictionaryRef options。这个参数表示对source的设置。像我们在上文提到过的时候创建缩略图、是否缓存。
    // 查看 CGImageProperties Reference
    CGImageSourceRef source = CGImageSourceCreateWithURL(fileCFURL, options);
    CFRelease(options);
    
    CGImageRef imageRef = CGImageSourceCreateImageAtIndex(source, 0, nil);
    CFRelease(source);

    if (!imageRef) {
        NSLog(@"Error");
        return  nil;
    }
    UIImage *image = [UIImage imageWithCGImage:imageRef];
    return image;
}
```

* 必须需要制定一个下标，因为一个`Image Source`中可以包含多个图片。当`Image Source`中只包含一个图片，可以传一个 0

* 方法`CGImageSourceGetCount`可以查找出来`Image Source`中包含几张图片

### 3、创建缩略图从Image Source
```objc
CGImageRef imageRef = CGImageSourceCreateThumbnailAtIndex(source, 0, options);
CFRelease(source);
```

### 4、逐步加载图片

当图片从网络中获取的时候，可能由于过大，数据缓慢，这时候就需要渐进式加载图片来显示。主要通过`CFData对象` 和 `CGImageSourceCreateIncremental、CGImageSourceUpdateData、CGImageSourceCreateImageAtIndex`来实现

> 函数`CGImageSourceUpdateData`需要Data来更新图片，这里就用`NSURLSessionDataTask`来进行图片的下载，主要用到`NSURLSessionDataDelegate`的`URLSession:dataTask:dataTask didReceiveData:`来获取下载中的数据


* 通过方法`CGImageSourceCreateIncremental`创建一个逐步的Image Source
* 创建一个`CFData`来累计图片数据
* 增加接收到的`图片data`到`CFData`
* 调用`方法CGImageSourceUpdateData`,传送`CFData对象`和一个`布尔值`，这个布尔值用来说明CFData参数是否包含整个图片数据内容
* 通过`CGImageSourceGetStatusAtIndex`方法可以检查是否接受完全部的数据。如果返回`kCGImageSourceComplete`说明数据已经全部加载完成

* 通过`CGImageSourceCreateImageAtIndex`,逐步渲染图片

* 最后释放Image Source对象

```objc
- (void)touchesBegan:(NSSet<UITouch *> *)touches withEvent:(UIEvent *)event {
    self.incrementalImageSource = CGImageSourceCreateIncremental(NULL);
    self.recieveData = [[NSMutableData alloc] init];
    
    NSURL *url = [NSURL URLWithString:@"http://c.hiphotos.baidu.com/zhidao/pic/item/7aec54e736d12f2e0bd5528c48c2d5628435680e.jpg"];
    NSURLSession *session = [NSURLSession sessionWithConfiguration:[NSURLSessionConfiguration defaultSessionConfiguration] delegate:self delegateQueue:nil];
    NSURLSessionDataTask *task = [session dataTaskWithURL:url];
    [task resume];
}

#pragma mark - NSURLSessionDelegate
// 接收到服务器的响应
- (void)URLSession:(NSURLSession *)session dataTask:(NSURLSessionDataTask *)dataTask didReceiveResponse:(NSURLResponse *)response completionHandler:(void (^)(NSURLSessionResponseDisposition))completionHandler {
    // 允许处理服务器的响应，才会继续接收服务器返回的数据
    completionHandler(NSURLSessionResponseAllow);
    self.expectedLeght = response.expectedContentLength;
    NSLog(@"_expectedLeght   %lld",self.expectedLeght);
}

// 2.接收到服务器的数据（可能调用多次）
- (void)URLSession:(NSURLSession *)session dataTask:(NSURLSessionDataTask *)dataTask didReceiveData:(NSData *)data {
    [self.recieveData appendData:data];
    BOOL isloadFinish = NO;
    if (self.expectedLeght == self.recieveData.length) {
        isloadFinish = YES;
    }
    CFDataRef dataRef = (__bridge CFDataRef)self.recieveData;
    CGImageSourceUpdateData(self.incrementalImageSource, dataRef, isloadFinish);

    CGImageSourceStatus status = CGImageSourceGetStatusAtIndex(self.incrementalImageSource, 0);
    CGImageRef imageRef = CGImageSourceCreateImageAtIndex(self.incrementalImageSource, 0, NULL);
    UIImage *image = [UIImage imageWithCGImage:imageRef];
    dispatch_async(dispatch_get_main_queue(), ^{
      self.imageView.image = image;
    });
    CGImageRelease(imageRef);
    if (status == kCGImageStatusComplete) {
        NSLog(@"下载完成");
    }
}

// 3.请求成功或者失败（如果失败，error有值）
- (void)URLSession:(NSURLSession *)session task:(NSURLSessionTask *)task didCompleteWithError:(NSError *)error {
    // 请求完成,成功或者失败的处理
}

```

### 5、展示图片的属性
数字图片含有丰富的信息,这些信息是非常有用的对于图片的处理和编辑
> 包括图片尺寸、图片分辨率、图片方向、图片颜色轮廓、光圈、计算模式、焦距、创建时间，关键字、标题和更多信息

* 方法`CGImageSourceCopyPropertiesAtIndex`将`ImageSource`中一个`图片的属性信息`以`字典`的方式返回回来 
* 可以遍历这个字典，查到图片属性的信息，并且把它们展示出来


## ✅ Image Destinations(图像目标)的使用

一个`Image Destinations` 抽象出来了数据写入，并且消除了用户通过原始数据流来处理数据的需求。
一个 `Image Destinations`相当于一张图片或者一组图片。
通过（URL, CFData,Quartz data consumer）创建`CGImageDestination对象`之后.可以向里面添加图片数据和设置图片属性。
设置完成之后，调用`CGImageDestinationFinalize函数`来结束。

**设置Image Destinations的属性**

该函数`CGImageDestinationSetProperties`将`CFDictionaryRef`属性（键值对）的字典添加到`图像目标`中的图像。尽管设置属性是可选的，但在许多情况下都需要设置它们。

例如，如果您的应用程序允许用户向图像添加关键字或更改饱和度，曝光度或其他值，则需要将该信息保存在选项字典中。

ImageIO定义了一组广泛的键，用于指定诸如`压缩质量，背景合成颜色，Exif词典键，颜色模型值，GIF词典键，尼康和佳能相机键`等内容。请[参阅CGImageProperties参考](https://developer.apple.com/documentation/imageio/cgimageproperties)。

设置字典时，有两种选择。您可以创建`CFDictionary对象`，也可以创建`NSDictionary对象`，然后`CFDictionaryRef`在将`options字典`传递给函数时将其强制转换为`CGImageDestinationSetProperties`

> 清单3-1   设置图像目标的属性

```objc
float compression = 1.0; //设置压缩比
int orientation = 4; // 设置朝向bottom, left.
CFStringRef myKeys[3];
CFTypeRef   myValues[3];
CFDictionaryRef myOptions = NULL;
myKeys[0] = kCGImagePropertyOrientation;
myValues[0] = CFNumberCreate(NULL, kCFNumberIntType, &orientation);
myKeys[1] = kCGImagePropertyHasAlpha;
myValues[1] = kCFBooleanTrue;
myKeys[2] = kCGImageDestinationLossyCompressionQuality;
myValues[2] = CFNumberCreate(NULL, kCFNumberFloatType, &compression);
myOptions = CFDictionaryCreate( NULL, (const void **)myKeys, (const void **)myValues, 3,
                      &kCFTypeDictionaryKeyCallBacks, &kCFTypeDictionaryValueCallBacks);
// 记得Release不需要的变量
```

**将图像写入图像目的地**

* 通过`CGImageDestinationCreateWithURL`，`CGImageDestinationCreateWithData`或`CGImageDestinationCreateWithDataConsumer`创建图像目标对象
* 创建图像目标后，可以通过调用`CGImageDestinationAddImage或CGImageDestinationAddImageFromSource函数`向其中添加`图像`。如果图像目标文件的格式支持多张图像，则可以重复添加图像
* 调用`CGImageDestinationFinalize`函数发出ImageIO信号，表明已完成添加图像，完成后，您将无法再向图像目标添加任何数据

例子 3-2  A method that writes an image to a URL

```objc
- (void) writeCGImage: (CGImageRef) image toURL: (NSURL*) url withType: (CFStringRef) imageType andOptions: (CFDictionaryRef) options
{
   CGImageDestinationRef myImageDest = CGImageDestinationCreateWithURL((CFURLRef)url, imageType, 1, nil);
   CGImageDestinationAddImage(myImageDest, image, options);//添加数据和图片
   CGImageDestinationFinalize(myImageDest);//最后调用，完成数据写入
   CFRelease(myImageDest);
}
```

[移动端图片格式调研](https://blog.ibireme.com/2015/11/02/mobile_image_benchmark/)
[图片处理：Image I/O 学习笔记](https://www.jianshu.com/p/4dcd6e4bdbf0)

[ImageIO官方文档](https://developer.apple.com/library/archive/documentation/GraphicsImaging/Conceptual/ImageIOGuide/ikpg_dest/ikpg_dest.html#//apple_ref/doc/uid/TP40005462-CH219-SW3)