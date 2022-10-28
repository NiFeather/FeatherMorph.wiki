# 被动技能

## 创建一个被动技能

创建一个组件，使其实现[IMorphAbility](https://github.com/XiaMoZhiShi/MorphPlugin/blob/master/src/main/java/xiamomc/morph/abilities/IMorphAbility.java)即可。

和主动技能一样，如果你创建的这个被动没有配置，将形参设置为`NoOpConfiguration`就行，即：

```Java
public class MyAwesomeAbility implements IMorphAbility<NoOpConfiguration>
{
    //...
```

*一开始上手可以选择继承[MorphAbility](https://github.com/XiaMoZhiShi/MorphPlugin/blob/master/src/main/java/xiamomc/morph/abilities/MorphAbility.java)，里面会自动帮你处理一些事情，降低上手难度。*

所有被动在添加时都会向服务器注册为Listener，因此你可以用`@EventHandler`来监听服务器事件。

## 创建一个被动技能配置

创建一个组件，使其实现[ISkillOption](https://github.com/XiaMoZhiShi/MorphPlugin/blob/master/src/main/java/xiamomc/morph/storage/skill/ISkillOption.java)即可。

**注：如果`toMap`中包含你自己的类，请确保在该类中对所有要序列化、反序列化的字段打上[`@Expose`](https://www.javadoc.io/doc/com.google.code.gson/gson/2.6.2/com/google/gson/annotations/Expose.html)注解**

然后在主动技能那边你可以这样写：
```Java
//MyAwesomeAbilityOption替换为你实现ISkillOption的那个类的名字
public class MyAwesomeAbility implements IMorphAbility<MyAwesomeAbilityOption>
{
    //...
```

## 注册到插件

你需要通过[`AbilityHandler`](https://github.com/XiaMoZhiShi/MorphPlugin/blob/master/src/main/java/xiamomc/morph/abilities/AbilityHandler.java)来把你的被动技能注册到插件：

```Java
@Resolved
private AbilityHandler abilities;

private void registerCustomProvider()
{
    var success = abilities.registerAbility(new MyAwesomeAbility());

    if (success)
        logger.info("注册成功！");
    else
        logger.warn("注册失败！");
}

```