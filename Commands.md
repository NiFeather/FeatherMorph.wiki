# 指令

## 伪装与取消伪装
| 指令 | 描述 | 权限 | 标注 |
| --- | --- | --- | --- |
| `/morph minecraft:<实体id>`<br>`/morph player:<玩家名>` | 最基础的伪装指令 | `xiamomc.morph.morph` | 你可以像这样用：<br>`/morph minecraft:allay`<br>`/morph player:Notch`
| `/morphplayer <玩家名>` | 伪装为某个玩家 | `xiamomc.morph.morph` | 此指令会自动将参数转换为对应的`/morph`指令执行。
| `/unmorph` | 取消自己的伪装 | `xiamomc.morph.unmorph`

## 交换请求
### `/request`
发送、接受或拒绝交换请求，用法为`/request <send | accept | deny> <who>`

| 子命令 | 描述 | 权限 |
| --- | --- | --- |
| `send` | 将交换请求发送给名为`<who>`的玩家 | `xiamomc.morph.request.send`
| `accept` | 接受`<who>`的交换请求。 | `xiamomc.morph.request.accept`
| `deny` | 拒绝`<who>`的交换请求。| `xiamomc.morph.request.deny`

## 插件本体
### `/featermorphmorph`
本体指令，有多种用法。

| 子命令 | 描述 | 权限 | 标注 |
| --- | --- | --- | --- |
| `reload [data \| message]` | 重载插件数据或消息 | `xiamomc.morph.reload` | 没有参数默认重载所有，重载数据时会解除所有在线玩家的伪装 |
| `help` | 显示帮助信息 | 对所有人开放
| `toggleself` | 切换自身可见性 | 对所有人开放
| `query <who>` | 查询`<who>`的伪装状态 | `xiamomc.morph.query`| 权限默认对管理员开放
| `queryall` | 查询所有人（包括离线玩家）的伪装状态 | `xiamomc.morph.query`| 权限默认对管理员开放
| `manage <grant \| revoke \| unmorph \| morph>` | 给与、剥夺、取消或强制某人伪装 | `xiamomc.manage.grant`<br>`xiamomc.manage.revoke`<br>`xiamomc.manage.unmorph`<br>`xiamomc.manage.morph` | 权限默认对管理员开放。<br>`grant`、`revoke`的ID格式与上方`/morph`的格式相同，*给与玩家伪装时只需要被给予的人在线*
| `option` | 查看或设置插件选项 | `xiamomc.morph.toggle.<...>` |