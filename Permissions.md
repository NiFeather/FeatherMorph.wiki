### Index
- [Morphing](#Morphing)
- [Managing](#Managing)

### Morphing
| Node | Description | Default |
| --- | --- | --- |
| xiamomc.morph.morph | Permission for players to morph themselves | true |
| xiamomc.morph.morph.as.*[minecraft \| player].[...]* | Permission for player to morph into specific mob or player ^[1] | unset |
| xiamomc.morph.unmorph | Permission for players to unmorph themselves | true |
| xiamomc.morph.headmorph | Allows morphing into mobs or players using heads | true |
| xiamomc.morph.skill | Allows activating skills | true |
| xiamomc.morph.chatoverride | Allows using ChatOverride | true |
| xiamomc.morph.mirror | Allows activating InteractionMirror | true |
| xiamomc.morph.request.*<accept \| deny \| send>* | Allows *accept/deny/send* exchange requests | true |

^[1]: For example, the node for morphing into sheep (`minecraft:sheep`) is **`xiamomc.morph.morph.as.minecraft.sheep`**, and the node for morphing into player *Notch* is **`xiamomc.morph.morph.as.player.Notch`**

### Managing
| Node | Description | Default |
| --- | --- | --- |
| xiamomc.morph.manage | Allows usage for `/fm manage` command | op |
| xiamomc.morph.query | Allows checking disguise state for a player | op |
| xiamomc.morph.queryall | Allows listing all disguised players | op |
| xiamomc.morph.reload | Allows reloading the configuration | op |
| xiamomc.morph.stat | Allows usage for `/fm stat` command | op |
| xiamomc.morph.toggle.*[...]* | Allows changing settings using the `/fm option` command | op |
