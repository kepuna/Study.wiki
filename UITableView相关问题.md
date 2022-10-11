## ✅ 关于UITableView的重用机制

通过重用池实现重用,来**运用dvUITableView的重用机制** & 理解重用机制的原理

### 实现重用机制的类
```objc
/// 实现重用机制的类
@interface ViewReusePool : NSObject

/// 从重用池中取出一个可重用的view
- (UIView *)dequeueReuseableView;
/// 向重用池中添加一个view
- (void)addUsingView:(UIView *)view;
/// 重置方法, 将当前可重用视图移动到可重用队列当中
- (void)reset;

@end

@interface ViewReusePool ()
/// 等待使用的队列
@property (nonatomic, strong) NSMutableSet *waitUsedQueue;
/// 使用中的队列
@property (nonatomic, strong) NSMutableSet *usingQueue;
@end
@implementation ViewReusePool

- (instancetype)init{
    self = [super init];
    if (self) {
        _waitUsedQueue = [NSMutableSet set];
        _usingQueue = [NSMutableSet set];
    }
    return self;
}

- (UIView *)dequeueReuseableView {
    UIView *view = [_waitUsedQueue anyObject];
    if (!view) { return nil; }
    // 进行队列移动
    [_waitUsedQueue removeObject:view];
    [_usingQueue addObject:view];
   return view;
}

- (void)addUsingView:(UIView *)view {
    [_waitUsedQueue addObject:view];
}

- (void)reset {
    UIView *view = nil;
    while ((view = [_usingQueue anyObject])) {
        // 从使用中队列移除
        [_usingQueue removeObject:view];
        // 移入等待使用的队列
        [_waitUsedQueue addObject:view];
    }
}

@end


```

### 自定义可重用TableView
```objc
@protocol IndexedTableViewDatasource <NSObject>

// 获取一个TableView的字母索引条数据的方法
- (NSArray<NSString *> *)indexTitlesForIndexTableView:(UITableView *)tableView;

@end

@interface IndexedTableView : UITableView
@property (nonatomic, weak) id<IndexedTableViewDatasource> indexDatasource;
@end


@interface IndexedTableView () {
    UIView *containerView;
    ViewReusePool *reusePool; // 重用池
}
@end
@implementation IndexedTableView

- (void)reloadData {
    [super reloadData];

    if (containerView == nil) { // 懒加载
        containerView = [[UIView alloc] initWithFrame:CGRectZero];
        containerView.backgroundColor = [UIColor whiteColor];
        // 避免索引条随着table滚动
        [self.superview insertSubview:containerView aboveSubview:self];
    }
    
    if (reusePool == nil) {
        reusePool = [[ViewReusePool alloc] init];
    }
    
    [reusePool reset]; // 标记索引视图为可重用状态
    [self relaodIndexBar]; // relaod字母索引条
}

- (void)relaodIndexBar {
    NSArray <NSString *> *arrayTitles = nil; // 获取字母索引条的显示内容
    if ([self.indexDatasource respondsToSelector:@selector(indexTitlesForIndexTableView:)]) {
       arrayTitles = [self.indexDatasource indexTitlesForIndexTableView:self];
    }
    // 判断字母索引条是否为空
    if (!arrayTitles || arrayTitles.count <=0) {
        [containerView setHidden:YES];
        return;
    }
    
    NSInteger count = arrayTitles.count;
    CGFloat buttonWidth = 60;
    CGFloat buttonHeight = self.frame.size.height / count;
    
    for (int i=0; i<arrayTitles.count; i++) {
        NSString *title = [arrayTitles objectAtIndex:i];
        // 从重用池中取出一个button
        UIButton *button = (UIButton *)[reusePool dequeueReuseableView];
        // 如果没有可重用的button就重新创建一个
        if (button == nil) {
            button = [[UIButton alloc] initWithFrame:CGRectZero];
            button.backgroundColor = [UIColor whiteColor];
            
            // 注册button到重用池中
            [reusePool addUsingView:button];
            NSLog(@"新建了一个button");
        } else {
            NSLog(@"button重用了");
        }
        // 添加buttong到父控件
        [containerView addSubview:button];
        [button setTitle:title forState:UIControlStateNormal];
        [button setTitleColor:[UIColor blackColor] forState:UIControlStateNormal];
        
        // 设置button的坐标
        [button setFrame:CGRectMake(0, i*buttonHeight, buttonWidth, buttonHeight)];
    }
    [containerView setHidden:NO];
    containerView.frame = CGRectMake(self.frame.origin.x + self.frame.size.width - buttonWidth, self.frame.origin.y, buttonWidth, self.frame.size.height);
}
@end


```

### 测试使用

```objc
@interface TestViewController ()<UITableViewDelegate, UITableViewDataSource, IndexedTableViewDatasource> {
    IndexedTableView *tableView; // 带有索引条的tableView
    UIButton *button;
    NSMutableArray *dataSource;
}
@end

@implementation TestViewController
- (void)viewDidLoad {
    [super viewDidLoad];
    
    tableView = [[IndexedTableView alloc] initWithFrame:CGRectMake(0, 60, self.view.frame.size.width, self.view.frame.size.height -60) style:UITableViewStylePlain];
    tableView.delegate = self;
    tableView.dataSource = self;
    tableView.indexDatasource = self;
    
    [self.view addSubview:tableView];
    
//    创建一个按钮
    button = [[UIButton alloc] initWithFrame:CGRectMake(0, 20, self.view.frame.size.width, 40)];
    button.backgroundColor = [UIColor redColor];
    [button setTitle:@"reloadTable" forState:UIControlStateNormal];
    [button addTarget:self action:@selector(doAction:) forControlEvents:UIControlEventTouchUpInside];
    [self.view addSubview:button];
    
    // 数据源
    dataSource = [NSMutableArray array];
    for (int i=0; i<100; i++) {
        [dataSource addObject:@(i+1)];
    }
}

- (NSArray<NSString *> *)indexTitlesForIndexTableView:(UITableView *)tableView {
    // 奇数次调用返回6个字母,偶数次调用返回11个
    static BOOL change = NO;
    if (change) {
        change = NO;
        return @[@"A",@"B",@"C",@"D",@"E",@"F",@"G",@"H",@"I",@"J",@"K"];
    } else {
        change = YES;
        return @[@"A",@"B",@"C",@"D",@"E",@"F"];
    }
}

- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section {
    return [dataSource count];
}

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    
    UITableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:@"cell" forIndexPath:indexPath];
    if (cell == nil) {
        cell = [[UITableViewCell alloc] initWithStyle:UITableViewCellStyleDefault reuseIdentifier:@"cell"];
    }
    cell.textLabel.text = [[dataSource objectAtIndex:indexPath.row] stringValue];
    return cell;
}

- (CGFloat)tableView:(UITableView *)tableView heightForRowAtIndexPath:(NSIndexPath *)indexPath {
    return 40;
}

- (void)doAction:(UIButton *)sender {
    NSLog(@"relaod data");
    [tableView reloadData];
}
```

## ✅ UITableView 数据源同步问题

数据源同步问题在信息流的app中很常见, 比如我们要删除信息流中的一个广告视图, 一般删除都是在主线程中, 删除后一般又回执行一个loadMore的刷新操作

![image](https://user-images.githubusercontent.com/9129983/195067123-be059c26-f361-4680-9a6e-234f4d023ee2.png)

Q : 这其实就是 UITableView在对线程环境下访问或修改它的数据源时,需要怎么处理的问题??

答: 有2种解决方案

### 第1种: 并发访问、数据拷贝
![image](https://user-images.githubusercontent.com/9129983/195067178-7ab42f06-60bd-4502-b429-427ac1108c14.png)

在主线程中进行数据拷贝, 拷贝之后会把拷贝的结果给子线程使用。

同时在子线程中进行新数据的网络请求, 数据解析,预排版等操作,  在子线程做这些操作的同时,主线程 可能删除了一行数据并刷新了UI, 可能还做了一些其他的工作, 之后子线程任务结束,返回结果刷新UI。

由图可以看出, 如果子线程使用的数据是来自主线程的数据拷贝, 那么**拷贝的操作**必须要**在删除一行数据之前**。

也就是说子线程中返回给主线程的数据源列表当中,仍然包含删除之前在主线程中删除的那行数据, 此时就会产生异常, 发现我们之前删除的数据,reloadUI之后又重新出现了。

![image](https://user-images.githubusercontent.com/9129983/195067454-ab4c4ac6-35a5-4369-84a0-a611c7f1a92e.png)
为了解决这种数据源的同步问题, 在**主线程进行删除一行数据时我们可以把它记录下来**, 之后在子线程将要返回数据源去更新主线程UI的时候,在子线程中同步一下删除操作(即: 把从主线程中获得的数据拷贝做一次同步删除操作) , 然后再回到主线程去reload ui 

上面这种方案就是 并发访问,数据拷贝的方式

### 第2种 : 串行访问
![image](https://user-images.githubusercontent.com/9129983/195067746-6a4f38e9-239a-4aa3-be9a-9a6ee3ebf56a.png)

这种方式会 使用到GCD的串行队列. 比如, 此时子线程中正在进行网络请求, 数据解析, 然后将结果在串行队列中进行预排版, 如果此时要在主线程中删除一条数据的话, 它是以sync同步的方式,在串行队列中进行处理。

 如果此时串行队列正在执行新增数据预排版的任务, 那么同步删除任务就需要等待一会,等到上面的任务执行完,再执行同步删除任务, 任务执行完之后,  在主线程中reload ui。

这种串行队列的方式就保证 : 不管是主线程,还是子线程,我们对数据源的操作都是在串行队列中进行的,这样就保证了数据源的同步问题, 避免UI刷新不正确的现象。
