# JSPatch
## 实现原理
JSPatch用iOS内置的JavaScriptCore.framework作为JS引擎，但没有用它JSExport的特性进行JS-OC函数互调，而是通过Objective-C Runtime，从JS传递要调用的类名函数名到Objective-C，再使用NSInvocation动态调用对应的OC方法。

## 流程描述
### OC的动态性特征
不管是WaxPatch框架还是JSPatch的方案，其根本原理都是利用OC的动态语言特性去动态修改类的方法实现。

通过runtime 提供的运行时API进行替换:
***反射类和选择器***
```objc
Class class = NSClassFromString("UIViewController");
    SEL selector = NSSelectorFromString("viewDidLoad");
```
***为某个类新增或者替换方法选择器（SEL）的实现（IMP）***
```objc
BOOL class_addMethod(Class cls, SEL name, IMP imp, const char *types);
    IMP class_replaceMethod(Class cls, SEL name, IMP imp, const char *types);
```
***在runtime中动态注册类***
```objc
  Class superCls = NSClassFromString(superClassName);
    cls = objc_allocateClassPair(superCls, className.UTF8String, 0);
    objc_registerClassPair(cls);
```
### JS如何调用OC
1. 一个是OC类对象（objc_class）的获取

JSPatch在实现中是通过Require调用在JS环境下创建一个class同名对象（js形式)，

当向OC发送alloc接收消息之后，会将OC环境中创建的对象地址保存到这个这个js同名对象中，js本身并不完成任何对象的初始化

2. 使用对象提供的接口方法
SPatch在JS环境中通过中心转发方式，所有OC方法的调用均是通过新增Object（js）原型方法_c(methodName)完成调用，

在通过JavaScriptCore执行JS脚本之前，先将所有的方法调用字符替换 _c('method')的方式；

在_c函数中通过JSContex建立的桥接函数传入参数和返回参数即完成了调用

## JS如何替换OC方法
JSPatch的实现巧妙之处在于：利用了OC的消息转发机制。
1. 替换原有selector的IMP实现为一个空的IMP实现，这样当objc_class接受到消息之后，就会进行消息转发, 另外需要将selector的初始实现进行保存
2. 将替换的JS方法构造一个JPSelector及其IMP实现（根据返回参数构造），添加到当前class中，并通过cls＋selecotr全局缓存JS方法（全局缓存并没有多大用途，但是对于后面恢复现场比较有用）;
3. 然后改写每个替换方法类的forwadInvocation的实现进行拦截，如果拦截到的Invocation的selctor转化成JPSelector能够响应，说明是一个替换方法，则从Invocation中取参数后调用JPSelector的IMP

# WaxPatch
## 实现原理
Wax/WaxPatch 调用 Objective-C 并不是简单得对 Objective-C runtime 的 API 进行 1 对 1 得封装，而是把所有的 Objective-C 的对象\类\函数\等抽象成一个 WaxInstance，对 WaxInstance 进行操作。而 WaxPatch 则对 WaxInstance 的元表的 __newindex 属性进行改写，调用 class_replaceMethod 方法改写父类的函数实现，使用 forwardInvocation 机制把针对父类的调用方法转发到 Lua 改写的类方法里面。

# 参考资料
[JSPatch – 动态更新iOS APP](http://blog.cnbang.net/works/2767/)

[JSPatch-实现原理详解 gitwiki](https://github.com/bang590/JSPatch/wiki/JSPatch-%E5%AE%9E%E7%8E%B0%E5%8E%9F%E7%90%86%E8%AF%A6%E8%A7%A3)

[JSPatch实现原理详解 1](http://blog.cnbang.net/tech/2808/)

[深入浅出只cocoa消息](https://blog.csdn.net/kesalin/article/details/6689226)

[waxPatch 实现原理](https://blog.csdn.net/lvxiangan/article/details/78456140)

[JSPatch-实现原理解读](https://www.jianshu.com/p/41ed877aa0cd)