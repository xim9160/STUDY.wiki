# UDP 协议简介
UDP是一个不安全的协议, 
TCP协议复杂，但传输可靠。UDP协议简单，但传输不可靠。

# UDP的工作流程
UDP的数据包同样分为头部(header)和数据(payload)两部分。UDP是传输层(transport layer)协议，这意味着UDP的数据包需要经过IP协议的封装(encapsulation)，然后通过IP协议传输到目的电脑。随后UDP包在目的电脑拆封，并将信息送到相应端口的缓存中。


# 实现流程

![UDP 工作流程](http://hi.csdn.net/attachment/201112/9/0_1323398200rzV7.gif)

# 参考链接
[UDP工作总结](https://www.cnblogs.com/HPAHPA/p/7737531.html)

[TCPUDP的协议编程实现](https://www.jianshu.com/p/d77c11befe6f)