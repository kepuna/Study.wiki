### NSURLSession有两种使用方式：

**方式一**

```objc
NSURLSession *session = [NSURLSession sharedSession]

NSURLSessionDownloadTask *downloadTask = [session downloadTaskWithURL:url completionHandler:^(NSURL * _Nullable location, NSURLResponse * _Nullable response, NSError * _Nullable error) {
}];

```
此方式没有设置`NSURLSession`的`delegate`，因此不会走代理接口，所以若要实现有意义的功能，在创建各种`Tas`k的时候，需要使用带`completionHandler`的接口

**方式二**

```objc
NSURLSession *session = [NSURLSessionsessionWithConfiguration:[NSURLSessionConfiguration
            defaultSessionConfiguration]delegate:selfdelegateQueue:nil];
```

此方式已经设置`NSURLSession的delegate`，因此期望会对返回的响应及数据走代理方式进行处理，但是，需要注意的是，如果在创建Task的时候，使用了带有`completionHandler`参数的方式，则响应仍然会在`completionHandler`的`block`中进行处理，并且不会走代理接口。因此，若保证响应走代理接口，则要使用不带`completionHandler`参数的接口，或者将`completionHandler`的block置为nil

## 响应的执行线程问题

* 1.对于创建的task，如果其响应处理的方式为通过上述`completionHandler`中block的方式处理：
	* 若创建`session = [NSURLSession sharedSession]` 则不管session执行的线程为主线程还是子线程，`block`中的代码执行线程均为任意选择的子线程
	* 若创建`session = [NSURLSession sessionWithConfiguration:[NSURLSessionConfiguration
            defaultSessionConfiguration] delegate:self delegateQueue:nil]` 
            
            若delegateQueue = nil，则不管session执行的线程为主线程还是子线程，block中的代码执行线程均为任意选择的子线程；
            若delegateQueue = [NSOperationQueue mainQueue],则不管session执行的线程为主线程还是子线程，则block中的代码执行线程为主线程中执行；
            若delegateQueue = [[NSOperationQueue alloc]init]，则不管session执行的线程为主线程还是子线程，block中的代码执行线程均为任意选择的子线程；

* 2.对于创建的task，如果其响应处理的方式为通过上述delegate代理借口的方式处理：

若`delegateQueue = nil`，则不管session执行的线程为主线程还是子线程，block中的代码执行线程均为任意选择的子线程；

若`delegateQueue = [NSOperationQueue mainQueue]`,则不管session执行的线程为主线程还是子线程，则block中的代码执行线程为主线程中执行；

若`delegateQueue = [[NSOperationQueue alloc] init]`，则不管session执行的线程为主线程还是子线程，block中的代码执行线程均为任意选择的子线程；

对于`NSURLSession`，当其在子线程中开启任务，并通过代理方式进行响应的处理时，此处不需要手动开启此线程的`runloop`，这一点不同于`NSURLConnection`