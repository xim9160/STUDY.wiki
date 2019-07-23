//todo list
# 两者的异同
CoaoaPods 是一套**整体解决方案**，我们在 Podfile中指定好我们需要的第三方库。然后 CocoaPods 就会进行**下载，集成，然后修改或者创建**我们项目的 workspace文件，这一系列整体操作。

相比之下，Carthage就要轻量很多，它也会一个叫做 Cartfile描述文件，但 Carthage不会对我们的项目结构进行任何修改，更不多创建 workspace。**它只是根据我们描述文件中配置的第三方库，将他们下载到本地，然后使用 xcodebuild构建成 framework文件**。然后由我们自己将这些库集成到项目中。**Carthage使用的是一种非侵入性的哲学**。

# CoaoaPods 

# Carthage 