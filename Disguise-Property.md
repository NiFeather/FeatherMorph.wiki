# Disguise Property

## Overview

Disguise Property was first introduced in version 1.3.5, and replaced NBT for building/syncing disguises in version 2.4.0

## Usage

As of 2.4.0, Disguise Property can be applied via the `/morph` command. Its format is similar to the item stack properties newly added in Minecraft 1.20.5, i.e., `[key1=value1, key2=value2, key3=value3...]`.

For values containing spaces or special characters, they can be wrapped in double quotes `"`, for example, `entity/custom_name="Value with space"` or `armor_stand/body_rotation="[0, 0, 0]"`.

For instance, to morph into a small armor stand with arms:

```
/morph minecraft:armor_stand [armor_stand/show_arms=true, armor_stand/small=true]
```

All properties currently supported by the plugin are listed below.

## Currently Supported Properties

*PS: The `^` symbol indicates that this property accepts the same input type as the previous one.*

| Property ID | Type | Accepted Input |
| --- | --- | --- |
| `player/main_hand` | Hand | `right` or `left` |
| `entity/stucked_arrows` | Integer | Integer from 0 to 100 |
| `entity/custom_name` | String | Any MiniMessage-parsable string |
| `entity/custom_name_visible` | Boolean | `true` or `false` |
| `axolotl/variant` | Axolotl Variant | Any axolotl variant supported by the server |
| `armor_stand/show_arms` | Boolean | `true` or `false` |
| `armor_stand/has_base_plate` | Boolean | ^ |
| `armor_stand/small` | Boolean | ^ |
| `armor_stand/head_rotation` | Float Array | A float array formatted as `"[x, y, z]"`, which can be shortened to `"[x, y]"` or `"[x]"`. If an element is not set or is set to a non-finite value, it will fallback to *zero* |
| `armor_stand/body_rotation` | Float Array | ^ |
| `armor_stand/left_arm_rotation` | Float Array | ^ |
| `armor_stand/right_arm_rotation` | Float Array | ^ |
| `armor_stand/left_leg_rotation` | Float Array | ^ |
| `armor_stand/right_leg_rotation` | Float Array | ^ |
| `cat/collar_color` ( Added in 2.4.1 ) | Dye Color | Values from [DyeColor](https://jd.papermc.io/paper/1.21.8/org/bukkit/DyeColor.html) |
| `cat/variant` | Cat Variant | Any cat variant supported by the server |
| `cat/owner` | UUID | A valid UUID string |
| `chicken/variant` | Chicken Variant | Any chicken variant supported by the server |
| `cow/variant` | Cow Variant | Any cow variant supported by the server |
| `creeper/charged` | Boolean | `true` or `false` |
| `ender_dragon/dragon_phase` | Integer | Integer from 0 to 10 |
| `fox/variant` | Fox Variant | `red` or `snow` |
| `frog/variant` | Frog Variant | Any frog variant supported by the server |
| `goat/has_left_horn` | Boolean | `true` or `false` |
| `goat/has_right_horn` | Boolean | ^ |
| `happy_ghast/ghastling` | Boolean | `true` or `false` |
| `hoglin/is_baby` | Boolean | `true` or `false` |
| `zoglin/is_baby` | Boolean | `true` or `false` |
| `horse/color` | Horse Color | Values from [Horse.Color](https://jd.papermc.io/paper/1.21.8/org/bukkit/entity/Horse.Color.html) |
| `horse/style` | Horse Style | Values from [Horse.Style](https://jd.papermc.io/paper/1.21.8/org/bukkit/entity/Horse.Style.html) |
| `llama/color` | Dye Color | Values from [DyeColor](https://jd.papermc.io/paper/1.21.8/org/bukkit/DyeColor.html)|
| `mooshroom/variant` | Mooshroom Variant | `red` or `brown` |
| `panda/main_gene` | Panda Gene | Values from [Panda.Gene](https://jd.papermc.io/paper/1.21.8/org/bukkit/entity/Panda.Gene.html) |
| `panda/hidden_gene` | Panda Gene | Values from [Panda.Gene](https://jd.papermc.io/paper/1.21.8/org/bukkit/entity/Panda.Gene.html) |
| `parrot/variant` | Parrot Variant | Values from [Parrot.Variant](https://jd.papermc.io/paper/1.21.8/org/bukkit/entity/Parrot.Variant.html) |
| `phantom/size` | Integer | Integer from 1 to 10 |
| `pig/variant` | Pig Variant | Any pig variant supported by the server |
| `rabbit/variant` | Rabbit Variant | Values from [Rabbit.Type](https://jd.papermc.io/paper/1.21.8/org/bukkit/entity/Rabbit.Type.html) |
| `sheep/color` | Dye Color | Values from [DyeColor](https://jd.papermc.io/paper/1.21.8/org/bukkit/DyeColor.html)|
| `shulker_color` | Dye Color | ^ (Leave unset for no-color variant) |
| `slime_magma/size` | Integer | Integer from 1 to 4 |
| `snow_golem/pumpkin` | Boolean | `true` or `false` |
| `tropical_fish/body_color` | Dye Color | Values from [DyeColor](https://jd.papermc.io/paper/1.21.8/org/bukkit/DyeColor.html) |
| `tropical_ffish/pattern_color` | Dye Color | ^ |
| `tropical_fish/pattern` | Tropical Fish Pattern | Values from [TropicalFish.Pattern](https://jd.papermc.io/paper/1.21.8/org/bukkit/entity/TropicalFish.Pattern.html) |
| `villager/type` | Villager Type | Any villager type supported by the server |
| `villager/profession` | Villager Profession | Any villager profession supported by the server |
| `villager/level` | Integer | Integer from 1 to 6 |
| `wolf/collar_color` ( Added in 2.4.1 ) | Dye Color | Values from [DyeColor](https://jd.papermc.io/paper/1.21.8/org/bukkit/DyeColor.html) |
| `wolf/owner` | UUID | A valid UUID string |
| `wolf/variant` | Wolf Variant | Any wolf variant supported by the server |
| `zombie/is_baby` | Boolean | `true` or `false` |
| `zombie_villager/is_baby` | Boolean | `true` or `false` |
| `zombie_villager/type` | Villager Type | Any villager type supported by the server |
| `zombie_villager/profession` | Villager Profession | Any villager profession supported by the server |
| `zombie_villager/level` | Integer | Integer from 1 to 6 |