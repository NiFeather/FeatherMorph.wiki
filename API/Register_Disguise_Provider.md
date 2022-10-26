# 注册一个伪装提供器

## 创建一个伪装提供器

创建一个组件，使其继承[DisguiseProvider](https://github.com/XiaMoZhiShi/MorphPlugin/blob/master/src/main/java/xiamomc/morph/providers/DisguiseProvider.java)并实现其中的方法即可。

## 注册到伪装管理器

首先你需要通过依赖管理器获得MorphManager的实例，然后：

```Java
//...

@Resolved
private MorphManager morphs;

private void registerCustomProvider()
{
    var success = morphs.registerProvider(new MyFirstProvider());

    if (success)
        logger.info("注册成功！");
    else
        logger.warn("注册失败！");
}

//...
```

其中`MyFirstProvider`可以是任何一个继承了`DisguiseProvider`的对象。

注册成功后任何符合提供器ID的伪装ID都将发给此提供器构建伪装。