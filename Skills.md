# 技能配置

## 文件结构

技能以JSON的格式存储在插件目录的`skills.json`中。

```JSON
{
    "configurations":
    [
        { ... },
        { ... }
    ],
    "version": 1
}
```

## 创建技能配置

要创建一个技能配置，你只需要在文件的`configurations`中依照下面的模板新建一个子项:

```JSON
{
    "mobId": "foo:bar", //伪装ID，可以是"ld:foo"、"minecraft:bar"、"player:bazz"中的任何一种
    "skillCooldown": 20, //技能冷却
    "skillId": "morph:skillid", //技能ID
    "projective": {}, //技能设置
    "effect": {}, //技能设置
    "explosion": {}, //技能设置
    "teleport": {} //技能设置
}
```

当前版本的插件包含一下这些技能:
| ID | 描述 | 设置
| --- | --- | ---
| `morph:fake_equip` | 显示或隐藏自身装备 | 无
| `morph:explode` | 自爆 | [爆炸设置](#爆炸设置)
| `morph:launch_projective` | 发射实体 | [弹射物设置](#弹射物设置)
| `morph:apply_effect` | 赋予状态效果 | [状态效果设置](#状态效果设置)
| `morph:teleport` | 向实现方向传送 | [传送设置](#传送设置)
| `morph:evoker` | 根据目标距离生成恼鬼或尖刺 | 无
| `morph:none` | 声明某个ID没有技能 | 无

* 配置中针对某个技能的设置如果不需要可以删除。
* 像“player:foo”、“ld:bar”这样的子ID，插件会先查询他们的ID有没有配置，然后再查询其实体类型的ID配置，因此如果想为某个子ID禁用技能，为其单独创建一个“skillId”为“morph:none”的配置就行。
    * 同理如果想为某个子ID设置特定的技能，单独为其创建配置即可。

### 弹射物设置

```JSON
{
    //...

        "projective":
        {
            "name": "minecraft:wither_skull", //要发射的实体ID
            "speed_multiplier": 1.0, //速度倍率
            "sound_name": "entity.wither.shoot", //发射时要播放的音效
            "sound_distance": 24, //音效播放距离
            "max_target_distance": 0 //最大目标距离，为0则无限制
        }

    //...
}
```

### 状态效果设置

```JSON
{
    //...

        "effect": 
        {
            "name": "minecraft:dolphins_grace", //药效ID
            "multiplier": 0, //倍率
            "duration": 180, //持续时间（单位：刻）
            "acquiresWater": true, //是否需要在水里释放
            "showGuardian": false, //释放是是否显示远古守卫者的粒子效果
            "sound": "entity.elder_guardian.curse", //释放时播放的音效
            "sound_distance": 0, //音效播放距离
            "apply_distance": 9 //效果应用距离
        }
    
    //...
}
```

### 爆炸设置

```JSON
{
    //...

        "explosion": 
        {
            "killsSelf": true, //是否为自杀式爆炸
            "strength": 3, //爆炸范围
            "setsFire": false //爆炸范围内是否起火
        }

    //...
}
```

### 传送设置

```JSON
{
    //...

        "teleport":
        {
            "max_distance": 32 //传送的最大距离
        }

    //...
}
```