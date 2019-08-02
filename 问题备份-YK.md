#### 自我介绍
#### 学校经历
#### 安全SDK

 1. 为什么要做这样一个安全SDK
 2. 如何发现方法被hook掉
   - - gitgub:发现被重签名的app
   - - 日志异常
 3. 越狱检测
   - - 路径检测
   - - DYLD检测
 4. 攻击者如果hook路径检测方法， 如何发现
   - - 对几个关键方法进行检测和hook(通过路径检测等方式，确保地址是原始地址)
 5. 如果再次被hook呢？
   - - 为了防止C方法被 hook, 我们还增加了对C方法的检测
   - - 部分方法， 例如退出等， 为了避免被hook 使用 汇编编写， 检测异常直接退出
 6. **签名的校验过程**
 7. 和github上其他安全方案的不同点
   - - 对关键方法进行hook, 无法被多次attach
   - - 重签名的校验， 相关的校验都是放在服务端， 避免本地 teamid 被修改
   - - 下发公钥
   - - 使用内联函数(inLine), 无法被再次提黄
 8. fishhook 原理 》》》》》》》》？？？？？

#### YYText 原理和性能优化的点
 1. 异步渲染
 2. 控制并发数
 3. 布局缓存

#### runloop 及 Mode
 1. trackMode defaultMode CommonMode(并非真实存在的mode) ConnectMode ModalMode 
 
 2. trackMode 能解决那些问题？
 - - 滑动时计时器不准确
 - - tableView 延迟加载

#### 性能优化
 1. tableview 优化
 2. 圆角优化
 3. 复杂页面结构的优化

#### autoreleasePool
 1. 其数据结构
 2. 其实现原理

#### 设计模式
#### 进程同步的方式
 - - 锁
 - - GCD
 - - NSOperation
#### weak的实现
 - - 全局存放了一个weak表， 当一个对象被释放时， 会从weak表中找到这个对象， 并对其进行置空的操作
#### @dynamic 的作用
 1. 什么场景下使用 @dynamic 
 - - @dynamic 告诉编译器 setter 和 getter 自己实现, 
 - - 不影响编译， 但是没有实现的话, 运行时会崩溃
 2. 其他关键字 @property  @synthesize
 - - @property 自动生成存取器
 - - 可以通过点语法进行访问
 - - 默认的属性是 (rw, atomic)

 - - @synthesize 是别名, 为属性生成一个实例变量及其 setter 和 getter 
 - - 如果某属性已经生成setter 和 getter 了 可以使用 @dynamic 避免覆盖
 - - @protocal 中 如果需要生成属性的话, 使用 @synthesize 进行声明
#### KVO 的实现
 - - isa-swizzing 通过动态的创建子类, 修改其set方法，在其中增加 willChange 和 didChange ,并将 isa指针指向原有的类, 避免外部察觉。
 