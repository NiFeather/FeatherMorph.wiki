## Common
* `messsage_pattern`: The message pattern(template) used for this plugin to display messages to players
    * Accepts: `String`
    * Default: `<color:#dddddd>≡ FM » <message>`

* `modify_bounding_boxes`: Modify players' bounding boxes depending on their disguise
    - *Some glitches may occur when moving around if the disguise has a smaller bounding box than the player*
    - *Sadly there's no way (at least for me) to fix them since it happens somewhere that is out of our control*
    - ***Requires client integration to fully work***
    - Accepts: `Boolean (true|false)`
    - Default: `false`

* `armorstand_show_arms`: Should Armor Stand disguises show arms by default?
    - Accepts: `Boolean (true|false)`
    - Default: `true`

* `unmorph_on_death`: Unmorph players when they die
    - Accepts: `Boolean (true|false)`
    - Default: `true`

* `allowHeadMorph`: Should we allow players to disguise themselves using skulls/heads?
    - *Hold a skull then **Shift + Right Click** to activate this feature*
    - Accepts: `Boolean (true|false)`
    - Default: `true`

* `piglin_brute_ignore_disguises`: Should Piglin Brutes ignore players' disguises?
    - Accepts: `Boolean (true|false)`
    - Default: `true`

* `bannedDisguises`: Disguises that won't be available to anyone
    - *For example:*
    - ```yaml
      bannedDisguises:
        - 'player:Notch'
        - 'minecraft:enderman'
        - 'minecraft:any' # Disable all disguises under `minecraft` namespace (Before 0.11.3)
        - 'minecraft:@default' # Disable all disguises under `minecraft` namespace (After 0.11.3)
    - Accepts: `String list`
    - Default: `[] (Empty list)`

## ChatOverride
* `allowOverride`: Enable ChatOverride or not.
    - Accepts: `Boolean (true|false)`
    - Default: `true`

* `UseCustomRenderer`: Should we try to override any existing chat plugins?
    - *If you have a proxy-side chat plugin, you may want to add this plugin to the whitelist or something that passes chat to the server.*
    - *However, leaving this off might be a better choice if there aren't any chat plugins.*
    - Accepts: `Boolean (true|false)`
    - Default: `true`

* `default_pattern`: The default pattern(template) for ChatOverride
    - Accepts: `String`
    - Default: `<<who>> <message>`

## Language
* `code`: Sets the default language for this plugin
    - Accepts: `String`
    - Default: `en_us` *(May change depends on the system language)*

* `single_language`: Should we always use the default language to send messages?
    - Accepts: `Boolean (true|false)`
    - Default: `false`

## Skill
* `cooldown_on_damage`: Defines how many ticks should a player wait at least before they activate the skill again when they get damaged
    - Accepts: `Integer`
    - Default: `15`

* `skill_item`: Or *Action Item*, the item that players should use to disguise/undisguise or activate skills
    - *Sneak + Right Click ↦ Disguise / Activate Skill*
    - *Sneak + Left Click ↦ Toggle SelfView*
    - *Sneak + Left Click (If looking down) ↦ Undisguise*
    - Accepts: `String`
    - Default: `minecraft:feather`

## Health Scaling
* `enabled`: Should we enable this feature?
    - Accepts: `Boolean (true|false)`
    - Default: `true`

* `max_health`: Maximum base health
    - *We will try to cap the player's base health to the configured value if they exceed it*
    - Accepts: `Integer`
    - Default: `60`

## Bossbar
* `enabled`: Should bossbar abilities display bossbars to players?
    - Accepts: `Boolean`
    - Default: `true`

## Fly ability options
* `exhaustion_base`: The base distance for Hunger consumption
    - *Player's Hunger will drop one level (Half of a drumstick) once they have traveled this far*
    - Accepts: `A valid number`
    - Default: `200.0`

* `idle_consumption`: Add a minimal consumption limit (20% of the configured consumption speed) as an "Idle consumption" for players per tick
    - Accepts: `Boolean (true|false)`
    - Default: `true`

## InteractionMirror
* `normalDistance`: Maximum affect distance
    - *Set to 0 to disable this feature, or -1 to disable the limit*
    - Accepts: `Integer`
    - Default: `-1 (Unlimited)`

* `ignore_disguised`: Should we ignore disguised players?
    - *This will filter out targets disguised as something else*
    - Accepts: `Boolean`
    - Default: `true`

* `destroy_timeout`: How many ticks should we wait to reset progress when simulating block destroy if there's no operation?
    - *Values that are too small may cause the progress to reset repeatedly with a lousy network*
    - Accepts: `Integer`
    - Default: `20 (1 second)`

* `selection_mode`: The selection mode used for this plugin to search targets
    - *by_name ↦ Search for the specific player who matches our disguised name*
    - *by_sight ↦ Search for the nearest player who matches our disguise target within 5 blocks in sight. A player disguised as our target can also be selected*
    - Accepts: `(by_name|by_sight)`
    - Default: `by_name`

* `log_operations`: Should we log any InteractionMirror operations performed by players?
    - *Logs can be found under `logs` directory*
    - Accepts: `Boolean (true|false)`
    - Default" `false`

* `log_cleanup`: Delete logs that are older than the configured days
    - *Set to 0 to disable this feature*
    - Accepts: `Integer`
    - Default: `7`

#### InteractionMirror behaviors
* `simulate_interactions`: Copy the action (*Left Click / Right Click*) to the controlled player
    - Accepts: `Boolean (true|false)`
    - Default: `true`

* `sneak`
    - Accepts: `Boolean (true|false)`
    - Default: `true`

* `swap_hands`
    - Accepts: `Boolean (true|false)`
    - Default: `false`

* `allow_drop`: Make the controlled player drop items from its main hand when the controller does the same thing while sneaking
    - Accepts: `Boolean (true|false)`
    - Default: `false`

* `hotbar`: Syncs the selected hotbar slot.
    - Accepts: `Boolean (true|false)`
    - Default: `false`

## NBT Blacklists
* `patterns`: Any tag that matches one of these patterns will not send to the client.
    - Accepts: `String list`
    - Default: [*`config.yml#L132`*](https://github.com/XiaMoZhiShi/MorphPlugin/blob/1.19.4/src/main/resources/config.yml#L132)

* `names`: Any tag with one of these names in this list will not send to the client.
    - Accepts: `String list`
    - Default: [*`config.yml#L144`*](https://github.com/XiaMoZhiShi/MorphPlugin/blob/1.19.4/src/main/resources/config.yml#L144)

## Client integration
* `allow_client_mod`: Should we enable client integrations?
    - Accepts: `Boolean (true|false)`
    - Default: `true`

* `log_incoming_packets`: Log packets coming from clients
    - Accepts: `Boolean (true|false)`
    - Default: `false`

* `log_outgoing_packets`: Logs packets sent to clients
    - Accepts: `Boolean (true|false)`
    - Default: `false`

* `force_version`: Kick players if their client mod doesn't match our API version
    - Accepts: `Boolean (true|false)`
    - Default: `false`