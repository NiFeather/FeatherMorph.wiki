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
    "settings": {} //技能设置
}
```

例如, 如果想为`player:Notch`创建一个可以每3秒发射一只村民, 并且拥有飞行和火焰抗性, 那么可以这么写:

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
            "name": "minecraft:villager",
            "speed_multiplier": 1.0
        }
    }
}
```

* 配置中针对某个技能的设置如果不需要可以删除。
* 像“player:foo”、“ld:bar”这样的子ID，插件会先查询他们的ID有没有配置，然后再查询其实体类型的ID配置，因此如果想为某个子ID禁用技能，为其单独创建一个“skillId”为“morph:none”的配置就行。
    * 同理如果想为某个子ID设置特定的技能，单独为其创建配置即可。

## 技能

### 主动技能

当前版本的插件包含以下这些技能可用，这些技能需要玩家主动触发才会工作：
| ID | 描述 
| --- | --- 
| `morph:fake_equip` | 显示或隐藏自身装备
| `morph:explode` | 自爆
| `morph:launch_projective` | 发射实体
| `morph:apply_effect` | 赋予状态效果
| `morph:teleport` | 向实现方向传送
| `morph:evoker` | 根据目标距离生成恼鬼或尖刺
| `morph:none` | 声明某个ID没有技能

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
| `morph:reduce_fall_damage` | 减少摔落伤害
| `morph:reduce_magic_damage` | 减少魔法伤害
| `morph:snowy` | 雪傀儡（
| `morph:warden_less_aware` | 更不容易被真的监守者咆哮
| `morph:chat_override` | 聊天覆盖
| `morph:bossbar` | 显示Bossbar

## 设置技能

技能在`settings`中设定，其格式应像下面这样：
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

目前插件自带的技能支持以下这些设置值：

### 主动技能

<details close>

<summary>爆炸设置 -- morph:explode</summary>

```JSONC
"morph:explode":
{
    "strength": 1.0, //爆炸强度（范围）
    "sets_fire": false, //爆炸范围内是否要起火
    "kills_self": false //自爆后玩家是否也要同归于尽?
}
```

</details>

<details close>

<summary>弹射物设置 -- morph:launch_projective</summary>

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

<summary>状态效果设置 -- morph:apply_effect</summary>

```JSONC
"morph:apply_effect":
{
    "name": "minecraft:speed", //状态ID
    "multiplier": 0, //状态倍率（实际等级为 1 + multiplier ）
    "duration": 180, //持续时间（按游戏刻计算）
    "apply_distance": 9.0, //应用范围
    "acquires_water": false, //玩家是否需要在水里才能释放？
    "show_guardian": false, //是否要向被应用的玩家显示远古守卫者效果?
    "sound": "", //应用时的音效ID
    "sound_distance": 0 //音效范围
}
```

</details>

<details>

<summary>传送设置 -- morph:teleport</summary>

```JSONC
"morph:teleport":
{
    "max_distance": 32.0 //传送的最大距离
}
```

</details>

### 被动技能
<details close>

<summary>飞行 -- morph:can_fly</summary>

```JSONC
"morph:can_fly":
{
    "fly_speed": 0.1 //飞行速度，0.1为正常玩家的飞行速度
}
```

</details>

<details close>

<summary>聊天覆盖 -- morph:chat_override</summary>

```JSONC
"morph:chat_override":
{
    "message_pattern": "<who> --> <message>" //覆盖的消息格式，支持MiniMessage，需要在配置中启用自定义消息格式
}
```

</details>

<details close>

<summary>遇水受伤 -- morph:takes_damage_from_water</summary>

```JSONC
"morph:takes_damage_from_water":
{
    "damage": 1.0 //玩家接触水时要受到多少点伤害？
}
```

</details>

<details close>

<summary>减伤被动</summary>

```JSONC
"morph:reduce_magic_damage":
{
    "amount": 0.15, //要降低多少伤害？
    "is_percentage": true //是否要按百分比计算？启用后，实际伤害将为（伤害 * (1 - amount)）
}
```

```JSONC
"morph:reduce_fall_damage":
{
    "amount": 0.15, //要降低多少伤害？
    "is_percentage": true //是否要按百分比计算？启用后，实际伤害将为（伤害 * (1 - amount)）
}
```

</details>

<details close>

<summary>显示Bossbar -- morph:bossbar</summary>

```JSONC
"morph:bossbar":
{
    "name": "<name>", //Bossbar的显示名称，支持MiniMessage
    "distance": 80.0, //此Bossbar的显示距离
    "color": "purplr", //此Bossbar的color属性
    "style": "progress", //此Bossbar的style属性
    "flags": //此Bossbar的附加属性
    [
        "darken_screen"
    ]
}
```

Bossbar的附加属性支持以下两种：
- `darken_screen`: 让天色暗淡
    - ![](./assets/Skills/flag_darken.webp)
- `create_world_flag`: 创建末影龙那样的Boss迷雾
    - ![](./assets/Skills/flag_fog.webp)

你可以将不同的flag添加到一起，例如：
- ![](./assets/Skills/flag_fog_and_darken.webp)

</details>