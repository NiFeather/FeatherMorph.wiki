# 权限

`true`: 默认对所有人开放<br>
`false`: 默认对所有人不可用<br>
`unset`: 视平台而定，一般（Spigot、Paper）都会仅管理员可用<br>
`op`: 仅管理员可用<br>

| 权限 | 描述 | 默认值 |
| --- | --- | ---
| `xiamomc.morph.morph` | 设置某人是否可以主动伪装自己 | true
| `xiamomc.morph.unmorph` | 设置某人是否可以主动解除自己的伪装 | true
| `xiamomc.morph.mirror` | 设置某人是否可以使用操作镜像 | true
| `xiamomc.morph.mirror.immune` | 设置某人是否**免疫**操作镜像 | unset
| `xiamomc.morph.headmorph` | 设置某人是否可以通过头颅伪装 | true
| `xiamomc.morph.chatoverride` | 设置某人是否可以使用聊天覆盖 | true
| `xiamomc.morph.chatoverride.reveal` | 设置某人是否可以查看消息的真正所有者 | unset
| `xiamomc.morph.skill`| 设置某人是否可以使用伪装的主动技能 | true
| `xiamomc.morph.request.send` | 设置某人是否可以发送交换请求 | true
| `xiamomc.morph.request.accept` | 设置某人是否可以接受交换请求 | true
| `xiamomc.morph.request.deny` | 设置某人是否可以拒绝交换请求 | true
| `xiamomc.morph.query` | 设置某人是否可以查看其他人的伪装状态 | unset
| `xiamomc.morph.toggle` | 设置某人是否可以设置插件选项 | unset
| `xiamomc.morph.reload` | 设置某人是否可以重载配置 | unset
| `xiamomc.morph.manage.grant` | 设置某人是否可以给与其他人伪装 | unset
| `xiamomc.morph.manage.revoke` | 设置某人是否可以剥夺其他人的伪装 | unset
| `xiamomc.morph.manage.morph` | 设置某人是否可以强制其他人伪装 | unset
| `xiamomc.morph.manage.unmorph` | 设置某人是否可以强制取消其他人的伪装 | unset