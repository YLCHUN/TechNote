# iOS 列表优化：UITableView 与 UICollectionView 的流畅度与多线程实践

在 iOS 开发中，**列表（UITableView/UICollectionView）** 是承载大量数据展示的核心控件（如商品列表、聊天记录、新闻流），但其性能瓶颈极易导致 "滑动卡顿""数据错乱""内存飙升" 等问题 —— 尤其是当列表包含复杂 cell（多图片、自定义绘制）或高频数据更新（实时弹幕、直播榜单）时。本文将从 "流畅度优化" 和 "多线程数据同步" 两大维度，提供可落地的优化方案与避坑指南。

## 一、列表性能瓶颈根源：先搞懂渲染与数据逻辑

在优化前，需先明确列表的核心工作流 ——**"数据准备→cell 创建 / 复用→cell 绘制→屏幕显示"**，其性能瓶颈主要集中在三个环节：

### 1. 主线程阻塞
cell 复杂绘制（如`drawRect:`）、数据模型解析、图片同步解码等 CPU 密集操作，导致滑动时主线程无法及时响应触摸事件

### 2. cell 复用失控
复用逻辑不规范（如未重置 cell 状态）、复用池管理不当，导致数据错乱或重复创建 cell

### 3. 多线程数据冲突
子线程异步加载数据（如网络请求、数据库读取）后，未安全更新主线程列表，导致 "数据未刷新" 或 "崩溃"

优化的核心目标是：**让主线程仅负责 "cell 布局与显示"，子线程承担 "数据处理与资源准备"，同时规范复用逻辑，避免无效计算与内存浪费**。

## 二、流畅度优化：从 cell 到渲染的全链路提效

列表滑动流畅的关键是 "确保每帧耗时＜16.67ms（60Hz 屏幕）"，需从 "cell 设计""绘制逻辑""资源加载" 三个层面拆解优化：

### 1. 基础优化：规范 cell 复用与布局

#### （1）复用逻辑：避免重复创建 cell

**问题**：未正确注册 cell（如`registerClass:forCellReuseIdentifier:`），或复用标识（reuseIdentifier）混乱，导致系统频繁创建新 cell（每个 cell 创建需消耗 CPU 计算布局、初始化子视图）

**优化方案**：

```objc
// UITableView注册示例
- (void)viewDidLoad {
    [super viewDidLoad];
    
    // 注册cell（复用标识与cell类绑定）
    [self.tableView registerClass:[GoodsCell class] forCellReuseIdentifier:@"GoodsCell"];
    
    // 关闭多余分割线（减少绘制）
    self.tableView.separatorStyle = UITableViewCellSeparatorStyleNone;
    
    // 固定行高（避免动态计算）
    self.tableView.rowHeight = 120;
}
```

```objc
@implementation GoodsCell

- (void)prepareForReuse {
    [super prepareForReuse];
    
    // 重置图片（避免复用旧图）
    self.iconImageView.image = [UIImage imageNamed:@"placeholder"];
    
    // 重置文本（避免复用旧文本）
    self.titleLabel.text = @"";
    
    // 取消图片下载请求（避免"图片错位"）
    [self.iconImageView cancelImageRequest];
}

@end
```

**关键要点**：
- 提前注册 cell：UITableView/UICollectionView 必须通过`register`方法注册 cell，禁止在`cellForRowAtIndexPath:`中用`[[Cell alloc] init]`创建
- 复用标识唯一化：不同类型的 cell（如 "商品 cell""广告 cell"）需用不同复用标识，避免复用错误
- 复用前重置状态：在`prepareForReuse`中清空 cell 子视图状态（如图片、文本、选中态），防止数据残留

#### （2）布局优化：减少主线程计算

**问题**：在`cellForRowAtIndexPath:`中动态计算布局（如用 AutoLayout 约束、`CGRectMake`计算子视图位置），每滑动一帧都需重复计算，消耗 CPU

**优化方案**：

```objc
// 数据模型预计算高度
@interface GoodsModel : NSObject

@property (nonatomic, copy) NSString *title;
@property (nonatomic, assign) CGFloat cellHeight; // 缓存cell高度

@end

@implementation GoodsModel

- (void)setTitle:(NSString *)title {
    _title = title;
    
    // 预计算标题高度（仅计算一次，缓存起来）
    CGFloat titleHeight = [title boundingRectWithSize:CGSizeMake(200, MAXFLOAT)
                                            options:NSStringDrawingUsesLineFragmentOrigin
                                         attributes:@{NSFontAttributeName: [UIFont systemFontOfSize:16]}
                                            context:nil].size.height;
    
    // 累加其他子视图高度，得到cell总高度
    self.cellHeight = 20 + titleHeight + 30; // 图标高度+标题高度+底部间距
}

@end

// tableView直接读取缓存高度
- (CGFloat)tableView:(UITableView *)tableView heightForRowAtIndexPath:(NSIndexPath *)indexPath {
    GoodsModel *model = self.dataArray[indexPath.row];
    return model.cellHeight; // 无需重复计算，直接返回缓存值
}
```

**关键要点**：
- 固定行高 / 列宽：若 cell 高度固定，直接设置`tableView.rowHeight`或`collectionViewLayout.itemSize`，避免调用`heightForRowAtIndexPath:`（系统默认会提前调用该方法计算所有 cell 高度，导致卡顿）
- 预计算布局：若 cell 高度动态（如文本长度可变），在 "数据模型解析时" 提前计算并缓存高度（如存入`model.cellHeight`），`heightForRowAtIndexPath:`直接读取缓存值
- 用 Frame 布局替代 AutoLayout：AutoLayout 的约束解析需消耗额外 CPU，复杂 cell 建议用 Frame 手动布局（如子视图位置在`layoutSubviews`中一次性计算）

### 2. 进阶优化：cell 绘制与资源加载提效

#### （1）减少 cell 绘制开销：避免过度绘制

**问题**：cell 包含多层半透明视图（如`UIImageView`叠加`UIView`）、自定义`drawRect:`绘制复杂图形，导致 GPU 过度合成，触发离屏渲染

**优化方案**：
- **合并静态视图**：将 cell 中不变的元素（如背景图、固定文本）合并为一张图片（如用`UIGraphicsBeginImageContextWithOptions`绘制后作为 cell 背景），减少图层数量。注意`合成参数、时机、缓存`。
- **避免`drawRect:`滥用**：除非必须自定义绘制（如矢量图形），否则优先用 "子视图组合" 实现（`drawRect:`会触发离屏渲染）；若使用`drawRect:`，需避免在其中调用`setNeedsDisplay`（导致无限重绘）
- **关闭透明通道**：非透明的子视图（如背景 View）设置`opaque = YES`，减少 GPU 的 Alpha 混合计算（内存占用降低 25%）

#### （2）图片加载优化：异步解码 + 缓存

**问题**：在`cellForRowAtIndexPath:`中同步加载图片（如`[UIImage imageNamed:@"xxx"]`）或未解码直接设置，导致主线程阻塞（图片解码默认在主线程执行）

**优化方案**：

```objc
// 自定义子线程解码示例
dispatch_async(dispatch_get_global_queue(DISPATCH_QUEUE_PRIORITY_DEFAULT, 0), ^{
    // 1. 读取图片文件数据（仅读取，未解码）
    NSData *imageData = [NSData dataWithContentsOfFile:filePath];
    if (!imageData) {
        dispatch_async(dispatch_get_main_queue(), ^{
            completion(nil);
        });
        return;
    }
    
    // 2. 创建图片源（指定格式，提升解码效率）
    CGImageSourceRef imageSource = CGImageSourceCreateWithData((__bridge CFDataRef)imageData, nil);
    if (!imageSource) {
        dispatch_async(dispatch_get_main_queue(), ^{
            completion(nil);
        });
        return;
    }
    
    // 3. 设置解码选项（禁用缩略图，确保解码完整尺寸）
    NSDictionary *decodeOptions = @{
        (id)kCGImageSourceShouldCache: @NO, // 禁用系统缓存，避免重复缓存
        (id)kCGImageSourceShouldAllowFloat: @NO, // 禁用浮点像素，减少内存
        (id)kCGImageSourceCreateThumbnailWithTransform: @NO
    };
    
    // 4. 触发软解码（CGImageSourceCreateImageAtIndex会执行完整解码）
    CGImageRef decodedCGImage = CGImageSourceCreateImageAtIndex(imageSource, 0, (__bridge CFDictionaryRef)decodeOptions);
    UIImage *decodedImage = [[UIImage alloc] initWithCGImage:decodedCGImage scale:[UIScreen mainScreen].scale orientation:UIImageOrientationUp];
    
    // 5. 释放资源，主线程返回结果
    CFRelease(decodedCGImage);
    CFRelease(imageSource);
    dispatch_async(dispatch_get_main_queue(), ^{
        completion(decodedImage);
    });
});
```

**关键要点**：
- **异步解码**：用图片加载框架（如 SDWebImage、Kingfisher）或自定义子线程解码，避免主线程解码
- **图片缓存**：按 "URL 哈希值" 或 "图片名称" 缓存图片（内存缓存 + 磁盘缓存），避免重复下载 / 解码（SDWebImage 默认支持三级缓存：内存、磁盘、网络）
- **图片尺寸适配**：服务器返回与 cell 显示尺寸匹配的图片（如 cell 图标显示 80x80，服务器返回 80x80 图片），避免 "下载大图片→缩放显示"（减少解码与内存开销）

### 3. 高级优化：列表渲染机制优化

#### （1）开启预加载：提前准备下一页数据

**问题**：滑动到列表底部时才触发网络请求，导致 "空白等待"

**优化方案**：设置 "预加载阈值"，当滑动到 "当前屏幕最后一行 + 阈值行" 时，触发下一页数据请求（如列表共 100 行，当前显示到第 80 行时，请求第 2 页数据）

```objc
- (void)scrollViewDidScroll:(UIScrollView *)scrollView {
    // 计算当前滚动位置
    CGFloat offsetY = scrollView.contentOffset.y;
    CGFloat contentHeight = scrollView.contentSize.height;
    CGFloat screenHeight = scrollView.bounds.size.height;
    
    // 预加载阈值：距离底部100px时触发请求
    if (offsetY + screenHeight + 100 >= contentHeight && !self.isLoading) {
        self.isLoading = YES;
        
        // 子线程请求下一页数据
        [self requestNextPageData];
    }
}
```

#### （2）减少重绘：避免无效刷新

**问题**：调用`reloadData`刷新整个列表，导致所有可见 cell 重新创建 / 绘制，消耗大量 CPU

**优化方案**：

```objc
// 仅刷新第0行cell（数据变化时）
NSIndexPath *indexPath = [NSIndexPath indexPathForRow:0 inSection:0];
[self.tableView reloadRowsAtIndexPaths:@[indexPath] withRowAnimation:UITableViewRowAnimationNone];
```

**关键要点**：
- **局部刷新**：仅刷新数据变化的 cell，用`reloadRowsAtIndexPaths:withRowAnimation:`或`reloadItemsAtIndexPaths:`
- **关闭动画**：刷新时用`UITableViewRowAnimationNone`关闭动画（动画会增加 GPU 合成开销）
- **批量刷新**：多组数据变化时，用`beginUpdates`和`endUpdates`包裹刷新操作，减少系统布局计算次数

## 三、多线程数据同步：避免错乱与崩溃

列表的 "数据加载"（如网络请求、数据库读取）通常在子线程执行，而 "列表更新"（如`reloadData`、`cellForRowAtIndexPath:`）必须在主线程执行 —— 若线程协作不当，会导致 "数据未刷新""数组越界""野指针崩溃" 等问题，需遵循 "子线程准备数据，主线程更新 UI" 的核心原则。

### 1. 数据同步核心流程（以网络请求为例）

#### （1）安全的数据流转逻辑

```mermaid
flowchart TD
    A[用户滑动列表/进入页面] --> B[主线程触发数据请求]
    B --> C[子线程执行网络请求<br/>AFNetworking/Alamofire]
    C --> D[子线程解析数据<br/>JSON→Model，预计算cell高度]
    D --> E[子线程更新数据缓存<br/>如存入数组self.dataArray]
    E --> F[主线程刷新列表<br/>调用reloadData或局部刷新]
    F --> G[主线程复用cell<br/>cellForRowAtIndexPath:读取self.dataArray]
    
    C1[注意：子线程禁止直接操作self.dataArray（需加锁）]
    F1[注意：必须在主线程刷新列表（否则崩溃）]
    G1[注意：cell复用前需判断indexPath是否有效]
    
    C -.-> C1
    F -.-> F1
    G -.-> G1
```

#### （2）关键实现：线程安全与数据保护

**问题 1：子线程与主线程同时操作数据数组（如`self.dataArray`），导致数据竞争**

```objc
// 用串行队列保护数据数组（推荐，比互斥锁更轻量）
@interface ListViewController ()

@property (nonatomic, strong) dispatch_queue_t dataQueue; // 数据操作队列
@property (nonatomic, strong) NSMutableArray *dataArray; // 列表数据源

@end

@implementation ListViewController

- (instancetype)init {
    self = [super init];
    if (self) {
        // 创建串行队列（确保数据读写顺序执行）
        self.dataQueue = dispatch_queue_create("com.xxx.ListDataQueue", DISPATCH_QUEUE_SERIAL);
        self.dataArray = [NSMutableArray array];
    }
    return self;
}

// 子线程更新数据（安全写入）
- (void)updateDataWithNewModels:(NSArray *)newModels {
    dispatch_async(self.dataQueue, ^{
        [self.dataArray addObjectsFromArray:newModels];
        
        // 写入完成后，主线程刷新列表
        dispatch_async(dispatch_get_main_queue(), ^{
            [self.tableView reloadData];
        });
    });
}

// 主线程读取数据（安全读取）
- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath {
    __block GoodsModel *model = nil;
    
    // 串行队列读取数据（避免读取时子线程正在写入）
    dispatch_sync(self.dataQueue, ^{
        if (indexPath.row < self.dataArray.count) {
            model = self.dataArray[indexPath.row];
        }
    });
    
    GoodsCell *cell = [tableView dequeueReusableCellWithIdentifier:@"GoodsCell" forIndexPath:indexPath];
    [cell configureWithModel:model]; // 配置cell数据
    return cell;
}

@end
```

**解决方案**：用 "串行队列" 或 "互斥锁" 保护数据读写，确保同一时间只有一个线程操作数组

**问题 2：网络请求回调时，列表已销毁（如用户返回上一页），导致`self.tableView`野指针崩溃**

```objc
// 弱引用self，避免循环引用与野指针
__weak typeof(self) weakSelf = self;

[AFHTTPSessionManager GET:url parameters:params progress:nil success:^(NSURLSessionDataTask *task, id responseObject) {
    __strong typeof(weakSelf) strongSelf = weakSelf;
    
    // 判断列表是否已销毁（避免访问strongSelf.tableView）
    if (!strongSelf || strongSelf.isViewDisappeared) {
        return;
    }
    
    // 解析数据并更新列表（后续逻辑同上）
} failure:^(NSURLSessionDataTask *task, NSError *error) {
    // 失败处理
}];

// 视图消失时标记状态
- (void)viewWillDisappear:(BOOL)animated {
    [super viewWillDisappear:animated];
    self.isViewDisappeared = YES;
    
    // 取消所有未完成的网络请求
    [self.sessionManager invalidateSessionCancelingTasks:YES];
}
```

**解决方案**：用 "弱引用 + 判断" 避免访问已销毁的对象，或取消未完成的请求

**问题 3：多页数据请求并发，导致 "数据顺序错乱"（如第 2 页请求比第 1 页先返回）**

```objc
@interface ListViewController ()

@property (nonatomic, strong) NSURLSessionDataTask *currentTask; // 当前请求任务

@end

- (void)requestPageData:(NSInteger)page {
    // 取消上一次未完成的请求（避免顺序错乱）
    if (self.currentTask && self.currentTask.state == NSURLSessionTaskStateRunning) {
        [self.currentTask cancel];
    }
    
    // 创建新请求
    self.currentTask = [self.sessionManager GET:url parameters:@{@"page": @(page)} success:^(NSURLSessionDataTask *task, id responseObject) {
        // 解析数据并更新（此时确保是当前页数据）
    } failure:nil];
}
```

**解决方案**：用 "请求标识" 或 "取消旧请求" 确保数据顺序，如每次请求前取消上一次未完成的同类型请求

### 2. 多线程数据同步时序图

```mermaid
sequenceDiagram
    participant 主线程(UI)
    participant 子线程(网络)
    participant 数据队列(串行)
    participant 列表控件(UITableView)
    
    %% 首次请求数据
    主线程(UI)->>子线程(网络): 触发第1页数据请求（用户进入页面）
    子线程(网络)->>子线程(网络): 执行网络请求（t=0-300ms）
    子线程(网络)->>子线程(网络): 解析JSON→Model（t=300-310ms）
    子线程(网络)->>数据队列(串行): 写入第1页数据到dataArray
    数据队列(串行)->>主线程(UI): 数据写入完成，通知主线程
    主线程(UI)->>列表控件(UITableView): 调用reloadData（t=315ms）
    列表控件(UITableView)->>数据队列(串行): 读取dataArray数据（t=315-320ms）
    数据队列(串行)->>列表控件(UITableView): 返回Model数据
    列表控件(UITableView)->>主线程(UI): 复用cell并显示（t=320-325ms）
    
    %% 滑动触发第2页请求（多线程协作）
    主线程(UI)->>主线程(UI): 用户滑动列表到阈值（t=1000ms）
    主线程(UI)->>子线程(网络): 触发第2页数据请求
    子线程(网络)->>子线程(网络): 执行网络请求（t=1000-1200ms）
    主线程(UI)->>列表控件(UITableView): 滑动时复用cell（t=1000-1200ms，主线程未阻塞）
    子线程(网络)->>数据队列(串行): 写入第2页数据到dataArray（t=1200ms）
    数据队列(串行)->>主线程(UI): 通知主线程
    主线程(UI)->>列表控件(UITableView): 局部刷新新增cell（t=1205ms）
    
    note over 主线程(UI),子线程(网络): 子线程处理数据时，主线程可正常响应滑动，无阻塞
```

## 四、核心注意点（避坑指南）

### 1. 禁止在`cellForRowAtIndexPath:`中做耗时操作
如网络请求、数据库读写、大图片解码等，这些操作会阻塞主线程，导致滑动卡顿；所有耗时操作必须在子线程提前完成（如数据请求时解析 Model，预加载图片）

### 2. 避免 cell 子视图过多
一个 cell 的子视图数量建议控制在 10 个以内（如合并多个文本标签为一个`UILabel`，用富文本显示），过多子视图会增加 GPU 合成开销

### 3. 内存管控：及时释放资源
列表销毁时，清空数据源（`self.dataArray = nil`）、取消未完成的网络请求、释放图片缓存（避免内存泄漏）
长列表（如 1000 + 行）可采用 "数据分页缓存"，仅保留当前屏幕前后 10 行数据，避免内存飙升

### 4. 适配暗黑模式与屏幕旋转
若支持暗黑模式，cell 的颜色、图片需用 "动态资源"（如`UIColor.systemRed`、`UIImage(named: "icon", in: nil, compatibleWith: traitCollection)`），避免刷新时颜色错乱
屏幕旋转时，提前计算新的 cell 高度并更新`tableView.rowHeight`，避免布局错位

## 五、优化效果验证：用 Instruments 监控

优化后需通过**Instruments 工具**验证效果，重点关注以下指标：

### 1. Time Profiler
监控主线程 CPU 占用率，滑动时主线程 CPU 占用应＜70%（避免满负荷）

### 2. Core Animation
- **FPS**：滑动时稳定在 60 帧（120Hz 屏幕稳定在 120 帧），无掉帧
- **Offscreen Rendered Pixels**：离屏渲染像素占比＜10%（避免过度离屏渲染）

### 3. Allocations
内存占用稳定，无持续增长（避免内存泄漏）

### 4. Leaks
无内存泄漏（如未释放的网络请求、cell 强引用控制器）

## 六、总结：列表优化的核心原则

iOS 列表优化的本质是 "**减少主线程负担，规范线程协作，避免无效计算**"，可总结为三大原则：

### 1. 主线程轻量
仅负责 "cell 复用、布局、显示"，所有耗时操作（数据解析、图片解码、网络请求）转移到子线程

### 2. 数据预准备
提前计算 cell 高度、预加载图片、预解析 Model，避免滑动时临时计算

### 3. 线程安全
用串行队列或互斥锁保护数据源，禁止子线程直接操作 UI，确保数据同步无冲突

遵循这些原则，即使是包含复杂 cell 的长列表，也能实现 "丝滑滑动" 与 "稳定体验"。
