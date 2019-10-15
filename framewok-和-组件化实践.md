# 工程(旧) 组件化
## 任务背景
    旧工程iOS 项目计划重做. 考虑到资源及排期, 整个重做计划会分为几期, 其中第一期是重做首页和专栏, 其余模块先选择复用.
此时有一个场景需要处理, 整个新项目计划新建工程, 并且按照模块化实现, 旧项目的复用存在困难, 因此决定将旧项目进行组件化, 新项目只在其中调用部分开放的工具块
## 使用技术
    1. 基于iOS framework 技术
    2. 通过 bundle 对资源文件进行管理
    3. 使用 cocoapods 对第三方库进行管理
## 实现流程
### bundle 进行资源管理
    1. 打开现有工程 旧工程.xcworkspace
    2. 新建target (点击左侧导航栏顶部 -> 点击电脑顶部 Editor -> 选择 AddTarget)
    3. 选择 bundle 并按照提示完成新建 暂命名为 oldBundle
    4. 将所有用到的资源文件添加到 bundle 的 Compile Sources (图片资源(.jpg .png ...), 数据资源(.json .sqlite) ..)
    5. 如果使用了 .asset 更佳, 将 .asset 也加入 Compile Sources 
    6. 编译

### framework 创建
    1. 打开现有工程 旧工程.xcworkspace
    2. 新建target (点击左侧导航栏顶部 -> 点击电脑顶部 Editor -> 选择 AddTarget)
    3. 选择 framework 并按照提示完成新建 暂命名为 oldSDK
    4. 删除自动生成的 .h .m 文件
    5. 修改最低支持的版本(选择新的target: oldSDK > Deployment Info > Deployment Target) 
    6. 修改build setting 配置:
        * 修改支持的架构 (build setting -> Architectures 删除armv7 armv7s 增加 arm64)
        * 修改 Dead Code Stripping NO
        * 修改 Mach-O Type 为 static Library
    7. 修改build Phases (定位到 oldSDK > Build Phases，将 .m 文件拖到 <font color="#dd0000">Compile Sources<font>, 将需要公开的 .h 文件拖到Headers > Pulic,需要私有的拖到Headers > Project: )
    8. 将上一步生成的 .bundle 添加到 copy bundle Resource 上
    9. 编译 并且按照提示解决问题, 直到编译成功
    10. 模拟器/真机各编译一次, 合并 `lipo - create PATH1 PATH2 -output PATH3`
    11. 提供 SDK 到其他工程进行测试

## 遇到的问题
    Q0:部分库的依赖失败导致framework编译失败
    A0:修改 build setting -> search paths

    Q1:file not found, 或者 部分宏定义, 函数找不到      
    A1:旧工程中是否使用了 .pch, 存在的话 framework Target 中也需要导入 .pch 增加相关的配置 
        (ps:如果pch对该project下的所有target使用，可以直接选择project)
        (ps:build setting -> prcompile Prefix Header  build setting -> Prefix Header)

    Q2:使用了bundle后, 如何不修改代码替换所有使用图片的地方
    A2:使用了 宏 .pch 结合的方式:
        1.选择 主工程, Editor -> add build Setting 例如 MAIN_TARGET = TRUE
        2.在 .pch 上通过 ```#ifdef MAIN_TARGET #end``` 实现图片读取方法的替换

    Q3:使用framework的时候报错, 未能找到对应的库的实现
    A3:请确认编译的时候已经将对应的实现文件添加到 Compile Sources  而不是 Header 中

    Q4: Undefined symbols for architecture x86_64:"_Decoder_Interface_Decode", referenced from:
    A4: 
        方法: 在调用的工程中 添加libopencore-amrnb.a、libopencore-amrwb.a这两个库, 其他相关的报错 也是同此处理

    Q5: bundle 相关的问题
    A5: 使用 inBundles 系列的方法, 包括图片和其他资源文件

    Q6: 从旧工程创建 framework, 旧工程编译失败了, 提示 deplicate interface
    A6: General->Frameworks, librarys, and Embedded Content 删除新创建的 framework
        猜测原因:Embedded Content 存在时, 主工程和 framework存在依赖关系, 主工程编译时会有相关的编译流程

    Q7: 使用的工程 Build Success 后 因为部分资源问题,发生crash
    Q7_1: 修改 General->Frameworks, librarys, and Embedded Content 为 sign_in
    Q7_2: 请检查是否是bundle 中资源确实, 是的话请添加上
        
## 使用时相关的依赖
### 直接依赖
├── BMKLocationkit.framework        
├── BaiduMapAPI_Base.framework      
├── BaiduMapAPI_Map.framework       
├── GTSDK.framework     
├── HeWeather.framework     
├── HyphenateLite.framework     
├── MOBFoundation.framework     
├── QQConnector.framework       
├── ShareSDK.framework      
├── ShareSDKConfigFile.framework        
├── ShareSDKConnector.framework     
├── ShareSDKExtension.framework     
├── ShareSDKUI.framework        
├── ShiZhiFengYunForum.framework        
├── SinaWeiboConnector.framework        
├── TencentOpenAPI.framework        
├── UMAnalytics.framework       
├── UMCommon.framework      
├── UMCommonLog.framework       
├── WechatConnector.framework       
├── libGInsightSDK.a        
├── libGTCommonSDK.a        
├── libGTCountSDK.a     
├── libWeChatSDK.a      
├── libWeiboSDK.a       
├── libcrypto.a     
├── libopencore-amrnb.a     
├── libopencore-amrwb.a     
└── libssl.a    
### cocoapods依赖
```Ruby
  pod 'AFNetworking'
  pod 'SDWebImage', '~> 4.0'
  pod 'SDWebImage/GIF'
  pod 'FLAnimatedImage'
  pod 'SVProgressHUD'
  pod 'MBProgressHUD'

  # MOB主模块(必须)
  pod 'mob_smssdk'
  pod 'mobAPI'
  pod "AGEmojiKeyboard"
  pod 'JSONModel'
  pod 'YYModel'
  pod 'MJExtension'
  pod 'ReactiveObjC', '~> 2.1.0'
  pod 'Masonry'
  pod 'IQKeyboardManager'
  pod 'TYAttributedLabel', '~> 2.6.2'
  pod 'YYText'
  pod 'TTTAttributedLabel'
  pod 'YYModel'
  pod 'XXNibBridge', '~> 2.3.0'
  pod 'YBPopupMenu', '~> 1.1.2'
```
## todo
0. 目前是直接手动打包, 后续将打包流程加入 jenkines 
1. 修改 old 旧工程 xcconfig HyphenateLite.framework 依赖路径, 自动区分debug 和 release
2. framework 还存在 滑动时 部分资源报错, 需要排查 (线上问题)
3. 滑动时存在部分约束报错, 需要排查

## 参考文章

[iOS打包封装Framework-在工程中直接制作framework(三)](https://my.oschina.net/Jerod/blog/663880?p={{currentPage-1}})

[项目中增加 .pch](https://www.jianshu.com/p/08bbe962f83a)

[如何打包一个依赖第三方framework](https://www.jianshu.com/p/eb78d42f9e97)

[打包包含.a的framework ](https://www.jianshu.com/p/a9c6922ad0b4)
