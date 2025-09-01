# iOS 异步渲染：从 CALayer 切入的实现与优化

在 iOS 渲染体系中，**同步渲染（默认模式）** 会将 "绘制逻辑" 与 "主线程事件处理" 绑定 —— 当视图包含复杂自定义绘制（如矢量图形、动态图表）时，`drawRect:`或`drawInContext:`的 CPU 密集操作会阻塞主线程，导致界面卡顿。而**异步渲染**的核心是 "将 CALayer 的绘制工作转移到子线程"，通过线程分工减轻主线程压力，本文将从 CALayer 机制切入，详解其实现过程、优化策略与风险点。

## 一、异步渲染的核心目标：解决 CPU 绘制瓶颈

在[iOS 图像渲染流程](https://github.com/YLCHUN/DevDoc/blob/main/iOS%E5%9B%BE%E5%83%8F%E6%B8%B2%E6%9F%93%EF%BC%9A%E4%BB%8EUIView%E5%88%B0%E5%B1%8F%E5%B9%95%E6%98%BE%E7%A4%BA.md)中，同步渲染存在一个关键痛点：**CPU 绘制（生成位图）必须在主线程执行**，具体流程如下：

1. 主线程触发`setNeedsDisplay`，CALayer 标记为待更新；
2. RunLoop 唤醒时，主线程执行`drawInContext:`生成位图；
3. 主线程将位图上传至 GPU，后续进入合成流程。

若绘制逻辑复杂（如绘制复杂图表、自定义UI绘制、富文本排版等），主线程会因 CPU 占用过高阻塞，错过 VSync 信号导致掉帧。而**异步渲染**通过 "子线程承担绘制工作" 重构流程，让主线程仅负责 "触发绘制" 和 "更新图层内容"，核心目标是：

* 剥离主线程的 CPU 绘制压力；
* 避免绘制操作阻塞用户交互（如点击、滑动）；
* 与图像解码、数据计算形成 "子线程流水线"，提升整体渲染效率。

## 二、从 CALayer 切入：异步渲染的实现原理

CALayer 是渲染的 "载体"，其`display`方法是异步渲染的核心入口 —— 系统默认的`display`会触发主线程绘制，而我们通过**重写 CALayer 的**`display`**方法**，将绘制逻辑转移到子线程，完整实现分为 5 个关键步骤：

### 1. 核心前提：理解 CALayer 的`display`与`drawInContext:`

CALayer 的渲染触发链路为：

```
setNeedsDisplay → needsDisplay = YES → RunLoop触发display → 若未重写display，则调用drawInContext:（主线程）
```

异步渲染的关键是**重写**`display`**方法**，跳过系统默认的 "主线程 drawInContext:"，改为：

* 子线程执行 "绘制逻辑" 生成位图；
* 安全更新 CALayer 的`contents`属性（位图载体）；
* 由系统自动完成后续 "纹理上传→GPU 合成" 流程。

### 2. 完整实现流程（含示例代码）

以 "自定义异步绘制图层（AsyncLayer）" 为例，实现步骤如下：

#### 步骤 1：定义 AsyncLayer，重写`display`方法

```objc
#import <QuartzCore/QuartzCore.h>

@interface AsyncLayer : CALayer

// 绘制数据源（存储绘制所需数据，确保线程安全）
@property (nonatomic, strong) id<AsyncLayerDataSource> dataSource;

@end

@implementation AsyncLayer

// 重写display，接管绘制逻辑
- (void)display {
    // 1. 从数据源获取绘制所需数据（如颜色、路径、文本等）
    id<AsyncLayerDataSource> dataSource = self.dataSource;
    if (!dataSource) {
        self.contents = nil;
        return;
    }
    
    CGSize size = [dataSource asyncLayerSize:self];
    CGFloat scale = [UIScreen mainScreen].scale;
    
    // 2. 开启子线程执行绘制（用GCD串行队列避免并发冲突）
    dispatch_async(dispatch_queue_create("com.xxx.AsyncLayer.queue", DISPATCH_QUEUE_SERIAL), ^{
        // 3. 创建离屏绘制上下文（生成位图的关键）
        UIGraphicsBeginImageContextWithOptions(size, NO, scale);
        CGContextRef context = UIGraphicsGetCurrentContext();
        
        // 4. 子线程执行自定义绘制逻辑（由数据源提供）
        [dataSource asyncLayer:self drawInContext:context size:size];
        
        // 5. 从上下文生成位图（UIImage）
        UIImage *image = UIGraphicsGetImageFromCurrentImageContext();
        UIGraphicsEndImageContext(); // 关闭上下文，避免内存泄漏
        
        // 6. 主线程更新CALayer.contents（UI相关属性建议主线程更新）
        dispatch_async(dispatch_get_main_queue(), ^{
            // 防止图层已被释放（弱引用self）
            __weak typeof(self) weakSelf = self;
            if (weakSelf) {
                weakSelf.contents = (__bridge id)image.CGImage;
            }
        });
    });
}

@end

// 定义数据源协议，解耦绘制逻辑
@protocol AsyncLayerDataSource <NSObject>

- (CGSize)asyncLayerSize:(AsyncLayer *)layer;
- (void)asyncLayer:(AsyncLayer *)layer drawInContext:(CGContextRef)context size:(CGSize)size;

@end
```

#### 步骤 2：使用 AsyncLayer 实现自定义绘制

```objc
// 控制器中使用AsyncLayer
@interface ViewController () <AsyncLayerDataSource>

@property (nonatomic, strong) AsyncLayer *customLayer;

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    
    // 初始化异步图层
    self.customLayer = [[AsyncLayer alloc] init];
    self.customLayer.frame = CGRectMake(50, 100, 300, 200);
    self.customLayer.dataSource = self; // 设置数据源
    [self.view.layer addSublayer:self.customLayer];
    
    // 触发绘制（无需调用setNeedsDisplay，可主动触发或数据变化时触发）
    [self.customLayer setNeedsDisplay];
}

// 数据源方法：返回图层尺寸
- (CGSize)asyncLayerSize:(AsyncLayer *)layer {
    return layer.bounds.size;
}

// 数据源方法：子线程执行绘制（复杂逻辑如绘制图表、多段路径）
- (void)asyncLayer:(AsyncLayer *)layer drawInContext:(CGContextRef)context size:(CGSize)size {
    // 示例：绘制红色矩形+蓝色文字
    CGContextSetFillColorWithColor(context, [UIColor redColor].CGColor);
    CGContextFillRect(context, CGRectMake(0, 0, size.width, size.height));
    
    NSString *text = @"异步渲染测试";
    NSDictionary *attrs = @{NSFontAttributeName: [UIFont systemFontOfSize:20],
                           NSForegroundColorAttributeName: [UIColor blueColor]};
    [text drawAtPoint:CGPointMake(50, 80) withAttributes:attrs];
}

@end
```

## 三、异步渲染的关键优化点

异步渲染的核心是 "高效分工"，需通过以下优化减少线程开销与内存风险：

### 1. 线程池复用：避免频繁创建子线程

* **问题**：每次`display`都创建新队列（如示例中`dispatch_queue_create`），会导致线程频繁创建 / 销毁，增加 CPU 开销；
* **优化**：使用全局串行线程池或单例队列，复用线程资源：

```objc
// 全局线程池（单例）
+ (dispatch_queue_t)asyncLayerQueue {
    static dispatch_queue_t queue;
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
        queue = dispatch_queue_create("com.xxx.AsyncLayer.globalQueue", DISPATCH_QUEUE_SERIAL);
    });
    return queue;
}

// 在display中使用全局队列
dispatch_async([AsyncLayer asyncLayerQueue], ^{
    // 绘制逻辑...
});
```

### 2. 绘制数据预准备：减少子线程等待

* **问题**：子线程若需等待主线程数据（如网络请求结果），会导致绘制延迟；
* **优化**：主线程提前准备好绘制所需数据（如预处理路径、文本属性），存入`dataSource`，确保子线程可直接使用，避免跨线程数据依赖。

### 3. 位图尺寸与格式优化：控制内存占用

* **问题**：异步绘制生成的位图若尺寸过大（如 2000x2000，RGBA8888 格式占 16MB），会导致内存飙升；
* **优化**：
  * 按图层实际显示尺寸绘制（避免 "绘制大尺寸→缩放显示"）；
  * 非透明图层设置`UIGraphicsBeginImageContextWithOptions`的`opaque`为`YES`，减少 Alpha 通道（内存占用降低 25%）；
  * 复杂绘制可分块处理，避免一次性生成超大位图。

### 4. 缓存复用：避免重复绘制

* **问题**：若图层内容未变化（如静态图表），每次`setNeedsDisplay`仍会触发子线程绘制；
* **优化**：给`AsyncLayer`增加 "缓存标识"，仅当绘制数据变化时才重新绘制：

```objc
@interface AsyncLayer ()

@property (nonatomic, copy) NSString *cacheKey; // 缓存标识（如数据哈希值）
@property (nonatomic, strong) UIImage *cachedImage; // 缓存位图

@end

@implementation AsyncLayer

- (void)display {
    id<AsyncLayerDataSource> dataSource = self.dataSource;
    NSString *newCacheKey = [dataSource asyncLayerCacheKey:self]; // 数据源提供新缓存键
    
    // 若缓存键不变，直接复用缓存位图
    if ([newCacheKey isEqualToString:self.cacheKey] && self.cachedImage) {
        self.contents = (__bridge id)self.cachedImage.CGImage;
        return;
    }
    
    // 否则执行子线程绘制（后续流程同上，绘制完成后更新cacheKey和cachedImage）
}

@end
```

## 四、异步渲染的核心注意点（避坑指南）

### 1. 线程安全：禁止子线程操作 UI 元素

* **风险**：子线程绘制时若访问主线程 UI 元素（如`self.view.frame`、`UILabel.text`），会导致数据竞争或崩溃；
* **规则**：
  * 绘制所需的所有数据（尺寸、颜色、文本）必须在主线程预准备好，通过`dataSource`传递给子线程；
  * 子线程仅负责 "基于数据绘制"，不依赖任何 UI 状态。

### 2. 避免过度异步：区分 CPU/GPU 瓶颈

* **误区**：认为异步渲染可解决所有卡顿，实则仅针对**CPU 绘制瓶颈**（如复杂`drawRect:`）；
* **判断方法**：
  * 用 Instruments 的`Core Animation`工具监控：
    * 若 "CPU Time" 过高（＞16.67ms / 帧），适合异步渲染；
    * 若 "GPU Time" 过高（如过度图层合成、离屏渲染），异步渲染无效，需优化 GPU 逻辑（如合并图层）。

### 3. 控制离屏渲染：避免双重开销

* **风险**：异步渲染需创建 "离屏上下文"（`UIGraphicsBeginImageContextWithOptions`），本身属于 "可控离屏渲染"，若再叠加系统离屏渲染（如`cornerRadius + masksToBounds`），会导致双重性能损耗；
* **优化**：
  * 异步绘制时直接将圆角、阴影等效果融入绘制逻辑（如用`CGContextAddArc`绘制圆角矩形），避免依赖 CALayer 的属性触发系统离屏渲染；
  * 若需阴影，子线程绘制时直接用`CGContextSetShadow`绘制阴影，替代`layer.shadow*`属性。

### 4. 内存管控：及时释放无效资源

* **风险**：异步绘制生成的位图若未及时释放（如列表滑动时 cell 复用），会导致内存泄漏；
* **措施**：
  * 图层销毁时清空缓存（`cachedImage = nil`）；
  * 列表 cell 复用前，重置`AsyncLayer`的`dataSource`和`cacheKey`，避免旧数据残留。

### 5. 绘制时机：避免频繁触发绘制

* **风险**：若`setNeedsDisplay`调用过于频繁（如每秒触发几十次），会导致多个`display`方法被调用，子线程绘制队列中堆积过多任务，反而导致延迟；
* **优化**：
  * 用 "节流"（Throttle）控制绘制频率（如 16ms 内仅触发一次）；
  * 数据变化时批量更新，而非每次变化都触发绘制。

## 五、异步渲染流程可视化

### 1. 异步渲染核心流程图

```mermaid
flowchart TD
    A["触发绘制请求\nsetNeedsDisplay/数据变化"] --> B["主线程准备绘制数据\n通过dataSource传递"]
    B --> C{缓存是否有效?}
    C -- 是 --> D["主线程复用缓存位图\n更新layer.contents"]
    C -- 否 --> E[子线程创建离屏上下文]
    E --> F[子线程执行自定义绘制逻辑]
    F --> G[生成位图UIImage并缓存]
    G --> H[主线程更新layer.contents]
    D --> I[GPU上传纹理]
    H --> I
    I --> J[GPU合成帧缓冲区]
    J --> K[屏幕显示VSync同步]
    
    %% 优化点说明
    B1["优化：预准备数据\n避免子线程等待"] -.-> B
    C1["优化：缓存复用\n减少重复绘制"] -.-> C
    F1["注意：子线程\n禁止访问UI元素"] -.-> F
    I1["注意：避免叠加\n系统离屏渲染"] -.-> I
```

### 2. 异步渲染时序图（对比同步渲染）

```mermaid
sequenceDiagram
    participant 主线程(UI)
    participant 子线程(绘制)
    participant GPU
    participant 屏幕(VSync)
    
    %% 异步渲染时序（子线程分担CPU压力）
    屏幕(VSync)->>主线程(UI): 第1帧VSync信号（t=0ms）
    主线程(UI)->>主线程(UI): 准备绘制数据（t=0-2ms）
    主线程(UI)->>子线程(绘制): 下发绘制任务（t=2ms）
    主线程(UI)->>主线程(UI): 处理用户交互（空闲，t=2-16.67ms）
    子线程(绘制)->>子线程(绘制): 执行绘制（t=2-12ms）
    子线程(绘制)->>主线程(UI): 返回位图（t=12ms）
    主线程(UI)->>GPU: 更新layer.contents→上传纹理（t=12-14ms）
    GPU->>GPU: 合成帧缓冲区（t=14-16ms）
    
    屏幕(VSync)->>GPU: 第2帧VSync信号（t=16.67ms）
    GPU->>屏幕(VSync): 输出第1帧图像（t=16.67ms）
    note over 主线程(UI): 主线程无绘制阻塞，可流畅处理交互
    
    %% 同步渲染时序（主线程阻塞）
    屏幕(VSync)->>主线程(UI): 第3帧VSync信号（t=33.33ms）
    主线程(UI)->>主线程(UI): 执行drawRect:（阻塞，t=33.33-45ms）
    主线程(UI)->>GPU: 上传纹理（t=45-47ms）
    GPU->>GPU: 合成帧缓冲区（t=47-49ms）
    
    屏幕(VSync)->>GPU: 第4帧VSync信号（t=49.99ms）
    GPU->>屏幕(VSync): 输出第3帧图像（t=49.99ms）
    note over 主线程(UI): 主线程阻塞11.67ms，错过1次VSync→掉帧
```

## 六、异步渲染的适用场景

| 适用场景                           | 不适用场景                        |
| ---------------------------------- | --------------------------------- |
| 复杂自定义绘制（图表、矢量图形、多文本排版） | GPU 瓶颈（过度合成、大纹理）       |
| 频繁更新的视图（列表自定义 cell、实时数据面板） | 简单视图（如纯色 UIView、UIImageView） |
| 主线程 CPU 占用高的场景（如同时执行绘制 + 数据计算） | 静态视图（无需频繁重绘）           |

## 七、成熟框架参考：AsyncDisplayKit（Texture）

本文的实现思路与开源框架**AsyncDisplayKit（Texture）** 核心一致 ——Texture 通过自定义`ASDisplayNode`（封装 CALayer），将绘制、解码、布局等操作全部转移到子线程，是异步渲染的工业级解决方案。若项目需复杂异步渲染，可直接集成 Texture，避免重复造轮子；若需轻量级方案，可基于本文的`AsyncLayer`实现。
