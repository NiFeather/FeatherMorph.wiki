# Skills/Abilities configuration

## 存储位置
技能和天赋配置存储在`skills`目录下，按照其命名空间分布在不同的子目录中。

例如羊（`minecraft:sheep`）的位置就是`skills > minecraft > sheep.json`，玩家伪装的配置位置在`skills > player > xxx.json`。

若要配置某一命名空间下的默认设定，创建并编辑`@default.json`，并按照技能配置的标准格式进行配置。

## 格式
一般地，技能以以下格式进行保存：

```JSONC
{
  "skillCooldown": 1234,
  "skillId": "...",
  "abilities":
  [
    // ...
  ],
  "settings":
  {
    // ...
  }
}
```

其中，`skillCooldown`是技能施放后的默认冷却时间，其大小在`0 ~ 32767`之间，`skillId`则是对应技能的ID。

`abilities`里包含的是此伪装所拥有的所有天赋的ID，`settings`则用来存放天赋和所有技能的设置。

若要查看当前可用的技能，请前往[此处](./AvailableSkills)查看。