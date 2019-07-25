# JSPatch
## 实现原理
JSPatch用iOS内置的JavaScriptCore.framework作为JS引擎，但没有用它JSExport的特性进行JS-OC函数互调，而是通过Objective-C Runtime，从JS传递要调用的类名函数名到Objective-C，再使用NSInvocation动态调用对应的OC方法。


# WaxPatch
## 实现原理
Wax/WaxPatch 调用 Objective-C 并不是简单得对 Objective-C runtime 的 API 进行 1 对 1 得封装，而是把所有的 Objective-C 的对象\类\函数\等抽象成一个 WaxInstance，对 WaxInstance 进行操作。而 WaxPatch 则对 WaxInstance 的元表的 __newindex 属性进行改写，调用 class_replaceMethod 方法改写父类的函数实现，使用 forwardInvocation 机制把针对父类的调用方法转发到 Lua 改写的类方法里面。

# 参考资料
[JSPatch – 动态更新iOS APP](http://blog.cnbang.net/works/2767/)

[JSPatch-实现原理详解 gitwiki](https://github.com/bang590/JSPatch/wiki/JSPatch-%E5%AE%9E%E7%8E%B0%E5%8E%9F%E7%90%86%E8%AF%A6%E8%A7%A3)

[JSPatch实现原理详解 1](http://blog.cnbang.net/tech/2808/)

[深入浅出只cocoa消息](https://blog.csdn.net/kesalin/article/details/6689226)

[waxPatch 实现原理](https://blog.csdn.net/lvxiangan/article/details/78456140)