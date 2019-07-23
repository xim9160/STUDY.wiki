# 什么是block
带 上下文的匿名函数/结构体/对象。

# block的区分
- 全局block
- 栈block
- 堆block

## 全局block
未使用外部变量的block，
比如:
```obj-c
int a = 111;
// block without captured variable
block_type block = ^{
    int b = 0;
    printf("a : %d, globalVar:%d", b, globalVar);//此处使用了block内部的局部变量和全局变量
};
NSLog(@"block with no captured auto variable :%@", block);// block with no captured variable :<__NSGlobalBlock__: 0x1000020b8>
```

## 堆block 和 栈block
在ARC的运行环境下, 编译器会执行copy, 因此使用实例 strong 和 copy 已经无关紧要， 但是实际上作为概念区分, 一般还是使用copy。
block 捕获外部变量之初, 会先生成 栈block, 然后通过copy 将block 从栈区 拷贝到 堆区。

# weakSelf 和 strongSelf 

问题:
1. block如何实现捕获局部变量？

_block会将局部变量拷贝一份，作为自己的成员变量_

2. 为什么直接捕获的局部变量不能修改，而使用__block修饰的变量则可以被修改？

_block会将局部变量包一层，可以认为包成了一个结构体，然后将结构体的指针作为block的成员变量_

3. 使用weakSelf来避免循环引用时，是不是一定要配合strongSelf使用？

strongSelf 是为了避免过早释放， 

## 栈block拷贝到堆中
ARC环境和系统API几乎为我们做了绝大多数copy工作：

1. 当block被赋值给强引用时
2. 当函数返回的是block时
3. Cocoa框架中方法名含有usingBlock
4. 一些没有usingBlock的系统方法也可以比如上面的网络请求
5. GCD所有的方法
6. 显示地对block执行copy方法

# 参考链接
[谈Objective-C block的实现](http://blog.devtang.com/2013/07/28/a-look-inside-blocks/)
