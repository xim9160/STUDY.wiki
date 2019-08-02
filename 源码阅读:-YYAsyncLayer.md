#### 功能流程
调用链 用户操作->[view layoutSubviews]->[view.layer setNeedsDisplay]->[layer display]-> **[layer _displayAsync]异步绘制开始** 

1. CoreGraphics 进行异步绘制->绘制完成后回调主线程
2. 启动绘制是通过对runloop进行监听， 监听了 waiting | exiting
3. 当runloop 空闲时进行绘制