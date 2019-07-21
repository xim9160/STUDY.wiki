**KVO 的实现**
KVO是通过isa-swizzling技术实现的.
运行时根据原类创建一个中间类, 中间类是原类的子类, 并动态修改当前对象的 isa 指向中间类.
并且将 class 方法重写, 返回原类的 Clas.



# 参考链接
1. [如何手动实现 KVO](https://tech.glowing.com/cn/implement-kvo/)