# 技能配置

## 格式

技能以JSON的格式存储在插件目录的`skills.json`中:

```JSONC
{
    "configurations":
    [
        //在此存储技能配置
    ],
    "version": 1
}
```

若要创建一个技能配置，你需要在`configurations`中依照下面的模板新建一个子项:

```JSONC
{
    "mobId": "foo:bar", //伪装ID，可以是"minecraft:foo"或"player:bar"
    "skillCooldown": 20, //技能冷却（单位: 刻）
    "skillId": "morph:skillid", //技能ID
    "abilities":
    [
        //此伪装拥有的所有被动技能
    ], 
    "settings":
    {
        //技能设置
    }
}
```

例如, 如果想为`minecraft:ghast`创建一个可以每3秒发射一个火球, 并且拥有飞行和火焰抗性, 那么可以这么写:

```JSONC
{
    "mobId": "player:Notch",
    "skillCooldown": 60,
    "skillId": "morph:launch_projective",
    "abilities":
    [
        "morph:can_fly",
        "morph:fire_resistance"
    ],
    "settings":
    {
        "morph:launch_projective":
        {
            "name": "minecraft:fireball"
        }
    }
}
```

如果想给某一类伪装设置默认配置，只需要将`mobId`从`foo:bar`改为`foo:@default`就行: 

```JSONC
{
    "mobId": "player:@default", //为所有玩家伪装设置默认配置
    //...
}
```

* 配置中针对某个技能的设置如果不需要可以删除。
* 如果某一个ID没有设置技能，插件会尝试查询他们的默认配置。

## 技能

### 主动技能

当前版本的插件包含以下这些技能可用，这些技能需要玩家主动触发才会工作: 
| ID | 描述 
| --- | --- 
| `morph:fake_equip` | 显示/隐藏自身装备
| `morph:explode` | 自爆
| `morph:launch_projective` | 发射实体
| `morph:apply_effect` | 赋予状态效果
| `morph:teleport` | 向视线方向传送
| `morph:evoker` | 根据目标距离生成恼鬼或尖刺
| `morph:none` | 声明某个ID没有技能

### 被动技能

当前版本的插件包含以下这些被动技能可用，这些技能会自动触发: 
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
| `morph:feather_falling` | 持续获得缓降
| `morph:no_fall_damage` | 免疫摔落伤害
| `morph:reduce_fall_damage` | 降低受到的摔落伤害
| `morph:reduce_magic_damage` | 降低受到的魔法伤害
| `morph:snowy` |  在路径上留下雪迹，免疫冰冻伤害，并在高温群系自燃
| `morph:warden_less_aware` | 降低监守者愤怒值的增长速度
| `morph:chat_override` | 聊天覆盖
| `morph:bossbar` | 显示Bossbar
| `morph:attribute_modify` | 属性修饰符

## 设置技能

技能在`settings`中设定，其格式应类似于下面这样: 
```JSONC
//...

"settings":
{
    "foo:bar": //技能ID
    {
        "option1": 0, //设置项及其对应的值
        "option2": "value2"
    },
    "bar:bazz": //同上
    {
        //...
    }
}

//...
```

目前插件自带的技能支持以下这些设置: 

<details close>

<summary>morph:explode</summary>

```JSONC
"morph:explode":
{
    "strength": 1.0, //爆炸强度（范围）
    "sets_fire": false, //爆炸范围内是否要起火
    "kills_self": false //自爆后玩家是否也要同归于尽
}
```

</details>

<details close>

<summary>morph:launch_projective</summary>

```JSONC
"morph:launch_projective":
{
    "name": "minecraft:fireball", //发射物的ID
    "speed_mulitplier": 1.0, //速度倍率
    "max_target_distance": 0.0, //最大目标距离，设置为0则不限制
    "sound_name": "", //发射时的音效ID
    "sound_distance": 0.0 //音效范围
}
```

</details>

<details close>

<summary>morph:apply_effect</summary>

```JSONC
"morph:apply_effect":
{
    "name": "minecraft:speed", //状态ID
    "multiplier": 0, //状态倍率（实际等级为 1 + multiplier ）
    "duration": 180, //持续时间（按游戏刻计算）
    "apply_distance": 9.0, //应用范围
    "acquires_water": false, //玩家是否需要在水里才能释放
    "show_guardian": false, //是否要向被应用的玩家显示远古守卫者粒子
    "sound": "", //应用时的音效ID
    "sound_distance": 0 //音效范围
}
```

</details>

<details>

<summary>morph:teleport</summary>

```JSONC
"morph:teleport":
{
    "max_distance": 32.0 //传送的最大距离
}
```

</details>

<details close>

<summary>morph:can_fly</summary>

```JSONC
"morph:can_fly":
{
    "fly_speed": 0.1 //飞行速度，0.1为正常玩家的飞行速度
}
```

</details>

<details close>

<summary>morph:chat_override</summary>

```JSONC
"morph:chat_override":
{
    "message_pattern": "[<who>] <message>" //覆盖的消息格式，支持MiniMessage，需要在配置中启用自定义消息格式
}
```

</details>

<details close>

<summary>morph:takes_damage_from_water</summary>

```JSONC
"morph:takes_damage_from_water":
{
    "damage": 1.0 //玩家接触水时每tick要受到多少点伤害
}
```

</details>

<details close>

<summary>morph:reduce_magic_damage / morph:reduce_fall_damage</summary>

```JSONC
"morph:reduce_magic_damage":
{
    "amount": 0.15, //要降低多少伤害
    "is_percentage": true //是否要按百分比计算: 启用后，实际伤害将为（伤害 * (1 - amount)）
}
```

```JSONC
"morph:reduce_fall_damage":
{
    "amount": 0.15, //要降低多少伤害
    "is_percentage": true //是否要按百分比计算: 启用后，实际伤害将为（伤害 * (1 - amount)）
}
```

</details>

<details close>

<summary>morph:bossbar</summary>

```JSONC
"morph:bossbar":
{
    "name": "<name>", //Bossbar的显示名称，支持MiniMessage
    "distance": 80.0, //此Bossbar的显示距离
    "color": "purple", //此Bossbar的color属性
    "style": "progress", //此Bossbar的style属性
    "flags": //此Bossbar的附加属性
    [
        "darken_screen",
        //...
    ]
}
```

Bossbar的附加属性支持以下两种: 
- `darken_screen`: 使天色变暗
- `create_world_flag`: 生成末影龙的Boss迷雾

</details>

<details close>

<summary>morph:attribute_modify</summary>

```JSONC
"morph:attribute_modify":
[
    {
        "name": "minecraft:generic.movement_speed", //目标属性的名称
        "type": "multiply_base", //运算模式
        "value": 0.5 //修饰值
    },
    {
        //...
    }
]
```

有关属性的名称和运算模式，请参考[Minecraft Wiki](https://minecraft.fandom.com/zh/wiki/%E5%B1%9E%E6%80%A7#%E5%B1%9E%E6%80%A7)

</details>