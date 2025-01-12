# [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)集成

目前插件自带以下Placeholder:
- `feathermorph_state_id`
    - 获取某个玩家当前的伪装ID（例如：`minecraft:armor_stand`）
    - 如果玩家没有伪装，则会返回`not_disguised`
- `feathermorph_state_name`
    - 获取某个玩家当前的伪装名称（例如：`盔甲架`）
    - 如果玩家没有伪装，则会返回`not_disguisednot_disguised`
- `feathermorph_state_provider_is?<namespace>`
    - 用于确认玩家伪装的命名空间，可以用来检测玩家是否伪装成了生物或其他玩家
    - 例如：`feathermorph_state_provider_is?player` 会在玩家伪装成其他玩家时返回true
    - 参数不正确时，会返回`invalid_provider_param`
- `feathermorph_state_id_is?<namespace>`
    - 用于检测玩家是否正在使用特定ID的伪装
    - 例如：`feathermorph_state_provider_is?minecraft:creaking` 会在玩家伪装成嘎枝时返回true
    - 参数不正确时，会返回`invalid_id_param`
- `feathermorph_avaliable_count`
    - 获取某个玩家拥有的伪装数量（例如：`5`）
- `feathermorph_avaliable_name`
    - 获取某个玩家拥有的伪装列表（例如：`悦灵, 盔甲架, Notch, foo:bar`）
    - 某个伪装要如何显示取决于其提供器提供的名称
    - 如果某个伪装没有提供器，则会显示其原始ID