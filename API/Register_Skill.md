# 主动技能

## 创建一个主动技能

创建一个组件，使其实现[IMorphSkill](https://github.com/XiaMoZhiShi/MorphPlugin/blob/master/src/main/java/xiamomc/morph/skills/IMorphSkill.java)即可。

如果你创建的这个技能没有配置，将形参设置为`NoOpConfiguration`就行，即：

```Java
public class MyAwesomeSkill implements IMorphSkill<NoOpConfiguration>
{
    //...
```

## 创建一个技能配置

创建一个组件，使其实现[ISkillOption](https://github.com/XiaMoZhiShi/MorphPlugin/blob/master/src/main/java/xiamomc/morph/storage/skill/ISkillOption.java)即可。

**注：如果`toMap`中包含你自己的类，请确保在该类中对所有要序列化、反序列化的字段打上[`@Expose`](https://www.javadoc.io/doc/com.google.code.gson/gson/2.6.2/com/google/gson/annotations/Expose.html)注解**

然后在主动技能那边你可以这样写：
```Java
//MyAwesomeSkillOption替换为你实现ISkillOption的那个类的名字
public class MyAwesomeSkill implements IMorphSkill<MyAwesomeSkillOption>
{
    //...
```

## 注册到插件

你需要通过[`MorphSkillHandler`](https://github.com/XiaMoZhiShi/MorphPlugin/blob/master/src/main/java/xiamomc/morph/skills/MorphSkillHandler.java)来把你的被动技能注册到插件：

```Java
@Resolved
private MorphSkillHandler skills;

private void registerCustomProvider()
{
    var success = skills.registerSkill(new MyAwesomeSkill());

    if (success)
        logger.info("注册成功！");
    else
        logger.warn("注册失败！");
}

```