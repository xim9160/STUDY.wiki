//todo list 

# runloop 简述
RunLoop 是什么？
RunLoop 还是比较顾名思义的一个东西，说白了就是一种循环，只不过它这种循环比较高级。

一般的 while 循环会导致 CPU 进入忙等待状态，而 RunLoop 则是一种“闲”等待。

从代码上看，RunLoop其实就是一个对象。
**一个RunLoop对象，主要包含了一个线程，若干个Mode，若干个commonMode，还有一个当前运行的Mode**
```Obj-c
struct __CFRunLoop {
    CFRuntimeBase _base;
    pthread_mutex_t _lock;  /* locked for accessing mode list */
    __CFPort _wakeUpPort;   // used for CFRunLoopWakeUp 内核向该端口发送消息可以唤醒runloop
    Boolean _unused;
    volatile _per_run_data *_perRunData; // reset for runs of the run loop
    pthread_t _pthread;             //RunLoop对应的线程
    uint32_t _winthread;
    CFMutableSetRef _commonModes;    //存储的是字符串，记录所有标记为common的mode
    CFMutableSetRef _commonModeItems;//存储所有commonMode的item(source、timer、observer)
    CFRunLoopModeRef _currentMode;   //当前运行的mode
    CFMutableSetRef _modes;          //存储的是CFRunLoopModeRef
    struct _block_item *_blocks_head;//doblocks的时候用到
    struct _block_item *_blocks_tail;
    CFTypeRef _counterpart;
};
```
# runloop 流程
1. notifi_entry
----
2. notifi_timer
3. notifi_Source0
4. deal_Source0
5. check_Source1 if yes jump 9
6. notifi_willSleep
7. sleep
- - timer
- - Source0
- - 其他外部事件
8. notifi_wake_up
9. deal_Source1 and timer  jump 2
-----
10. exit

# runloopMode
![runloopMode](https://user-gold-cdn.xitu.io/2018/4/8/162a5b8324495699?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

苹果文档中提到的 Mode 有五个，分别是：

* NSDefaultRunLoopMode  默认Mode 也是我们使用最多的mode
* NSConnectionReplyMode NSConnect 回调的对象
* NSModalPanelRunLoopMode  标识模态面板的事件
* NSEventTrackingRunLoopMode 鼠标拖动， 或者界面跟踪期间限制传入事件的mode
* NSRunLoopCommonModes 虚拟mode, 包含 default tracking 和 modal Mode

iOS 中公开暴露出来的只有 NSDefaultRunLoopMode 和 NSRunLoopCommonModes。

NSRunLoopCommonModes 实际上是一个 Mode 的集合，默认包括 NSDefaultRunLoopMode 和 NSEventTrackingRunLoopMode

![几种mode](https://user-gold-cdn.xitu.io/2018/4/8/162a5b83246a80e8?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

# 参考资料
[RunLoopManagement](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/Multithreading/RunLoopManagement/RunLoopManagement.html#//apple_ref/doc/uid/10000057i-CH16-SW23)