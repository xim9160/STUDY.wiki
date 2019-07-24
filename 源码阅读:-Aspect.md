//todo 抽空简单读了下， 先备注下关键信息
# 实现原理
methodSwizzing 和 消息转发

# 基本流程如下
1. allowAndTrack 验证是否可以track, 如果可以track的话, 则生成track并递归更新 sellectorNamesToSubclassTrackers set

2. 通过 runtime 的 getAssociatedObject 获取 管理的 AspectsContainer container 是一个对象, 通过三个数组(option)存储了当前 hook的 AspectIdentifity

3. 通过入参信息生成identify, 包含了 selector, block, blockSignature， option, object

4. 如果 identify 可用， 则按照 option 添加到 container 中， 并 通过 forwardInvacation replaceMethod 替换掉对应的方法

# 关键类
```
AspectTracker
- Class *trackedClass
- NSString * selectName
- NSSet *selectorNames
- NSSet *selectorNamesToSubclassTrackers
```

```
Container (runtime获取 getAssociatedObject)
- NSArray *beforeAspects
- NSArray *instedAspects
- NSArray *afterAspects
```
```
AspectIndetifier(new 本次track的内容 和 container 中包含的内容)
- SEL selector
- id block
- NSMethodSignature *blockSignatrue
- id object
- AspectOptions options

```

