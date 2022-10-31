# 访问Morph的依赖管理器

有两种方式来获得MorphPlugin的依赖：

## 基于PluginBase

您可以通过此方式把MorphPlugin依赖管理器的内容cache到自己的依赖管理器中:

```Java
@Override
public void onEnable()
{
    //...

    var morphDepMgr = DependencyManager.getInstance(MorphPlugin.getNameSpace());

    dependencies.cache(morphDepMgr.get(SomeRandomClass1.class));
    dependencies.cache(morphDepMgr.get(SomeRandomClass2.class));

    //...
}
```

然后在其他地方通过这些方法获取（需要直接或间接继承PluginObject）：

```Java
//...

//这个字段会在组件被创建的下一个游戏刻自动赋值
@Resolved
private SomeRandomClass1 randomName1;

//这个字段会在组件被创建时立即自动赋值
@Resolved(shouldSolveImmediately = true)
private SomeRandomClass2 randomName2;

//非必须依赖，可以是null
@Nullable
@Resolved(allowNull = true)
private SomeRandomClass3 randomName3;

//load中的参数会自动补全并在组件被创建的下一个游戏刻自动执行
//字段会先被解析，然后再执行load
@Initializer
private void load(SomeRandomClass1 class1)
{
    //...
}

//...
```

## 不基于PluginBase

您可以通过此方式获取MorphPlugin的依赖管理器，并以此获取依赖：

```Java
//...

private DependencyManager morphDepMgr;

@Nullable
private SomeRandomClass2 randomName2;

//获取依赖管理器
private void getMorphPluginDependencies()
{
    morphDepMgr = DependencyManager.getInstance(MorphPlugin.getNameSpace());

    //第二个参数(throwOnNotFound)如果为false则在找不到依赖时返回null
    //反之抛出异常
    //不带参数默认值为true
    randomName2 = morphDepMgr.get(SomeRandomClass2.class, false);
}

//从依赖管理器获取依赖
private void someRandomMethod1()
{
    //...

    var var1000 = morphDepMgr.get(SomeRandomClass.class);

    //...
}

//...

```

我们建议在您插件本体获取依赖管理器，然后就可以在其他地方通过插件本体获得依赖管理器从而进一步获得其中已经注册的依赖。

*我们不建议从外部往插件的依赖管理器里注册对象，这可能会导致意外发生。*