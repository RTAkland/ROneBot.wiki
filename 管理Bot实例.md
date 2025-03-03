Bot实例被存储在一个名为`ROneBotFactory.botManager`的属性内, 你可以通过`ROneBotFactory.botManager`来获取Bot实例管理器

```kotlin
suspend fun main() {
    val manager: BotManager = ROneBotFactory.botManager
}
```

然后你可以根据Bot的QQ号来获取对应的实例

```kotlin
suspend fun main() {
    // 444444444是Bot的QQ号， 后面需要接上一个拓展属性`.ID`
    val bot: BotInstance = ROneBotFactory.botManager[444444444.ID]
}
```

> 获取到Bot实例之后可以访问bot实例的`.action`对象来操作API