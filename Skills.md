# 技能配置

## 文件结构

技能以JSON的格式存储在插件目录的`skills.json`中。

```JSONC
{
    "configurations":
    [
        //在此存储技能配置
    ],
    "version": 1
}
```

## 创建技能配置

要创建一个技能配置，你只需要在文件的`configurations`中依照下面的模板新建一个子项:

```JSONC
{
    "mobId": "foo:bar", //伪装ID，可以是"ld:foo"、"minecraft:bar"、"player:bazz"中的任何一种
    "skillCooldown": 20, //技能冷却（单位：刻）
    "skillId": "morph:skillid", //技能ID
    "abilities": [], //此伪装拥有的所有被动技能
    "projective": {}, //技能设置
    "effect": {}, //技能设置
    "explosion": {}, //技能设置
    "teleport": {} //技能设置
}
```

例如, 如果想为`player:Notch`创建一个可以每3秒发射一只村民, 并且拥有飞行和火焰抗性, 那么可以这么写:

```JSONC
{
    "mobId": "player:Notch",
    "skillCooldown": 60,
    "skillId": "morph:launch_projective",
    "projective":
    {
        "name": "minecraft:villager",
        "speed_multiplier": 1.0
    },
    "abilities":
    [
        "morph:can_fly",
        "morph:fire_resistance"
    ]
}
```

* 配置中针对某个技能的设置如果不需要可以删除。
* 像“player:foo”、“ld:bar”这样的子ID，插件会先查询他们的ID有没有配置，然后再查询其实体类型的ID配置，因此如果想为某个子ID禁用技能，为其单独创建一个“skillId”为“morph:none”的配置就行。
    * 同理如果想为某个子ID设置特定的技能，单独为其创建配置即可。

## 技能

### 主动技能

当前版本的插件包含以下这些技能可用，这些技能需要玩家主动触发才会工作：
| ID | 描述 | 设置
| --- | --- | ---
| `morph:fake_equip` | 显示或隐藏自身装备 | 无
| `morph:explode` | 自爆 | [爆炸设置](#爆炸设置)
| `morph:launch_projective` | 发射实体 | [弹射物设置](#弹射物设置)
| `morph:apply_effect` | 赋予状态效果 | [状态效果设置](#状态效果设置)
| `morph:teleport` | 向实现方向传送 | [传送设置](#传送设置)
| `morph:evoker` | 根据目标距离生成恼鬼或尖刺 | 无
| `morph:none` | 声明某个ID没有技能 | 无

### 被动技能

当前版本的插件包含以下这些被动技能可用，这些技能会自动触发：
| ID | 描述
| --- | ---
| `morph:can_fly` | 飞行
| `morph:breathe_under_water` | 水下呼吸
| `morph:fire_resistance` | 火焰抗性
| `morph:burns_under_sun` | 阳光下暴露时自燃
| `morph:takes_damage_from_water` | 接触到水时受伤
| `morph:night_vision` | 持续夜视
| `morph:normal_jump_boost` | 持续获得跳跃提升II
| `morph:small_jump_boost` | 持续获得跳跃提升I
| `morph:speed` | 持续获得速度III
| `morph:feather_falling` | 持续获得缓降
| `morph:no_fall_damage` | 免疫摔落伤害
| `morph:reduce_fall_damage` | 减少10点摔落伤害
| `morph:reduce_magic_damage` | 减少85%的魔法伤害
| `morph:snowy` | 雪傀儡（
| `morph:warden_less_aware` | 更不容易被真的监守者咆哮
| `morph:chat_override` | 聊天覆盖（格式在config.yml中配置）

## 设置技能

<details close>

<summary>弹射物设置</summary>

```JSONC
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

<summary>插件默认的主动技能</summary>

</details>

<details close>

<summary>状态效果设置</summary>

```JSONC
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

</details>

<details close>

<summary>爆炸设置</summary>

```JSONC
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
</details>

<details close>

<summary>传送设置</summary>

```JSONC
{
    //...

        "teleport":
        {
            "max_distance": 32 //传送的最大距离
        }

    //...
}
```

</details>