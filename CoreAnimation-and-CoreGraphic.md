//todo list
//画 K 线的话使用哪个? coranimation 因为是基于硬件加速的 并且避免了 drawrect

!!! drawRect 属于 coreGraphic 宽假, 占用 COU 性能消耗大
!!! CAShapeLayer 属于 CoreAnimation 框架, 通过 GPU 渲染图形, 节省性能