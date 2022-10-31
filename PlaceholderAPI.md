# [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)集成

目前插件自带以下Placeholder:
- `morph_state_id`
    - 获取某个玩家当前的伪装ID（例如：`minecraft:armor_stand`）
    - 如果玩家没有伪装，则会返回”无“
- `morph_state_name`
    - 获取某个玩家当前的伪装名称（例如：`盔甲架`）
    - 如果玩家没有伪装，则会返回”无“
- `morph_avaliable_count`
    - 获取某个玩家拥有的伪装数量（例如：`5`）
- `morph_avaliable_name`
    - 获取某个玩家拥有的伪装列表（例如：`悦灵, 盔甲架, Notch, Random_LibsDisguise_Saved_Disguise, foo:bar`）
    - 某个伪装要如何显示取决于其提供器提供的名称
    - 如果某个伪装没有提供器，则会显示其原始ID