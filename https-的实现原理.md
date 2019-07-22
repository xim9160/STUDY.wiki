# 概述
https 本质上是 http + ssl,
流程:
0. 客户端向服务端发起请求
   1. 携带支持的协议版本
   2. 支持的加密及压缩算法
   3. 产生一个随机数
   4. hello
1. 服务器下发证书, 和rsa公钥
   1. 确认协议版本及加密算法
   2. 服务器证书
   3. 服务器随机数
   4. hello
2. 客户端校验证书, 校验通过后 生成随机数种子， 使用公钥加密, 上传给服务端
   1. 随机数(使用公钥加密)
   2. 编码改变通知
   3. 握手结束通知
3. 服务端私钥解密, 获得随机数种子，并以此作为后续通信的对称秘钥
   1. 编码改变通知
   2. 握手结束通知

# 实现原理
https = http + ssl

# SSL (Secure Socket Layer, 安全套接字层)
用于在实际的数据传输开始前，通讯双方进行身份认证、协商加密算法、交换加密密钥等
# TLS
用于两个应用程序之间提供保密性和数据完整性

# https 实现原理
![https实现原理](https://user-gold-cdn.xitu.io/2018/5/18/16373d8ede1dbf66?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)
![https](https://user-gold-cdn.xitu.io/2018/5/18/16373d9ffd1ce286?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)
![tls](https://user-gold-cdn.xitu.io/2018/5/18/16373dced1faa393?imageView2/0/w/1280/h/960/format/webp/ignore-error/1)

# 拓展内容
## SSL 和 TLS 的关系
SSL是由网景公司发明的，后来由于应用广发，IETF就把SSL进行标准化，并把标准化后的SSL改名为TLS。所以，TLS可以说是SSL的加强版，两者是同一个东西的不同阶段。

# 参考链接
[菜鸟学网络——HTTPS是怎么实现的](https://juejin.im/post/5afe23756fb9a07ac90d7080)
[https的实现youtube](https://www.youtube.com/watch?v=_p-LNLv49Ug)