//todo list
检测功能:
1. 当前经常是否是bug模式
2. 反动态调试
3. 获取证书的identifity
4. 检测是否越狱
5. 检测动态注入
6. 验证指定方法是否被hook
7. 使用80中断汇编的方式进行强制退出程序, 防止 exit() 函数被修改

安全SDK：

app被重签名，可以校验teamid

反调试：ptrace:跟踪进程，提供了父进程观察控制子线程的能力，所有发给子进程的信号转发给父进程，子进程触发SIGTRAP
反调试可以用ptrace中苹果新增的pt_deny_attach，因为一个线程只能被附加一次。

反反调试：加入动态库fishhook掉ptrace，多个hook，那么调整link binary libraries加载顺序。最终手段是修改macho，让ptrace失效。
不想被符号断点断住，可以用asm（）汇编调用

ptrace可以在执行每一条指令前阻塞进程

sysctl： sysctl命令被用于在内核运行时动态地修改内核的运行参数
当进程被调试，可以通过sysctl去查看当前进程的信息，检查调试标记量，检测到调试器就执行退出。

syscall: 所有的系统调用可以通过他来。

反反调试：
1. fishhook ptrace，如果是request=31（pt_deny_attach）就return
2. hook sysctl，把调试标记改掉
3. hook syscall，防止ptrace通过这种方式调用
4. hook dlsys防止通过这种方式调用ptrace

用dump decrypted砸壳
Class dump 导出头文件，原理是，mach-o里的data部分有类名称和方法名

monkey dev继承了创建动态库hook方法，动态库注入，重签名ipa

同花顺实现：
1. sysctl检查p_flag是否有调试标记
2. 防止fishhook，我们直接使用dlopen，dlsym直接打开系统的动态库，找到ptrace，在request=31下调用
3. 获取teamid，校验合法性
4. 防止动态库注入：
   在 Xcode Build Settings 中 other link flags 添加 -Wl,-sectcreate,__RESTRICT,__restrict,/dev/null，原理是给编译后的二进制 MachO 文件添加一个空的 __RESTRICT,__restrict 段，dlopen 源码中会检测这个端，如果有则不会加载 dylib。 
    DYLD_INSERT_LIBRARIES：环境变量，通过修改此变量来实现注入的话，这个变量存有动态库的地址
5. 检查某个C函数是否被替换，可以用dladdr获取地址，进行比对
6. 检查某个OC方法是否被替换，也可以用dladdr，比对方法地址是否是指定的地址
7. inline的作用是加大攻击者绕过的难度