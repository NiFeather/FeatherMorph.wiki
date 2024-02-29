*The actual behavior for permissions with an `unset` default depends on the platform you use. For most situations, it should be `op`*

### Morphing
| Node | Description | Default |
| --- | --- | --- |
| xiamomc.morph.morph | Permission for players to morph themselves | true |
| xiamomc.morph.morph.as.*[minecraft \| player].[...]* | Permission for player to morph into specific mob or player ^[1] | *unset, `true` by default* |
| xiamomc.morph.unmorph | Permission for players to unmorph themselves | true |
| xiamomc.morph.headmorph | Allows morphing into mobs or players using heads | true |
| xiamomc.morph.skill | Allows activating skills | true |
| xiamomc.morph.chatoverride | Allows using ChatOverride | true |
| xiamomc.morph.mirror | Allows activating InteractionMirror | true |
| xiamomc.morph.mirror.immune | Make a player immunes from InteractionMirror | *unset, `false` by default; `false` in 1.0.10* |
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
| xiamomc.morph.toggle | Allows changing settings using the `/fm option` command | op |
| xiamomc.morph.lookup | Allow to check a player's unlocked disguises | op |
| xiamomc.morph.skin_cache | Allow access to the `fm skin_cache` command | op |
| xiamomc.morph.switch_backend | Allow switching current disguise backend (Backend switching available for use yet) | op |

### Other
| Node | Description | Default |
| --- | --- | --- |
| xiamomc.morph.disguise_revealing | Whether a player can see disguises' holder name with Client Integration | unset; `op` in 1.0.10 |
| xiamomc.morph.can_fly | Whether a player can use the fly ability | true |
| xiamomc.morph.can_fly.always| Whether a player can always use the fly ability, ignoring the conditions | unset |
| xiamomc.morph.can_fly.in.\<world\>| Whether a player can use the fly ability in a world | *unset, `true` by default* |
