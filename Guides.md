# Guides for common features of the mod
## How to host the resourcepack for the textures:
Patbox has recently created a complete guide for customizing the Polymer Autohost feature. It can be found [here](https://polymer.pb4.eu/latest/user/resource-pack-hosting/).


## How to construct an altar:
1. Locate the block chosen as the altar block. This can be found using `/gamerule lifesteal:altar_block`.
2. Place that block on a piece of 3x3 flat ground.
3. Place a candle on each of the 4 cardinal directions.
4. Light all four candles.
Your final construction should look like this:
 

![Capture](https://github.com/Tater-Certified/LifeSteal/assets/66036033/21a0d761-8169-4e2d-8901-1466329b676c)
## How to revive a player:
### Altar
1. Rename a heart item in an anvil to the player's username that you wish to revive.
2. Shift right-click the heart item on the altar block.
You should get an output that either says you revived the person, or that it failed. If it failed, most likely the user does not exist, or the user is still alive.
### Command
1. Hold a heart in your main hand.
2. Execute /revive <player>.
### Totem of Rebirth
1. Right-click with a Totem of Rebirth in your hand.
2. When the menu appears, right-click on the player you wish to revive.


## How to exchange hearts:
### Altars
1. Shift right-click on the altar block with an empty hand to exchange hearts for heart items. If the exchange does not work, most likely you have altars disabled or your health is too low.
### Command
1. Execute the command /withdraw <hearts>


## How to gift hearts:
### No Command
1. Exchange your hearts for a heart item and then give those items to another player
### Command
1. Execute `/gift <player> <hearts>`

## How to reset the death ban for a player:
There is an admin command to do this: `/admin-revive <player>`

## How to configure ores with a datapack:
1. Download the [Example Pack](https://github.com/Tater-Certified/LifeSteal/blob/rewrite/lifesteal-example-datapack.zip)
2. Locate `data/lifesteal/worldgen/placed_feature/heart_ore.json`
3. Open the file:
```json
{
  "feature": "lifesteal:heart_ore",
  "placement": [
    {
      "type": "minecraft:count",
      "count": 1
    },
    {
      "type": "minecraft:in_square"
    },
    {
      "type": "minecraft:height_range",
      "height": {
        "type": "minecraft:trapezoid",
        "max_inclusive": {
          "absolute": 60
        },
        "min_inclusive": {
          "absolute": -50
        }
      }
    },
    {
      "type": "minecraft:biome"
    }
  ]
}
```
4. Change the parameters:
 - `minecraft:count`: Changes the amount of ore per chunk
 - `max_inclusive`: Changes the highest y-level an ore can spawn
 - `min_inclusive`: Changes the lowest y-level an ore can spawn

5. Locate `data/lifesteal/worldgen/configured_feature/heart_ore.json`
6. Open the file:
```json
{
  "type": "minecraft:ore",
  "config": {
    "discard_chance_on_air_exposure": 0.0,
    "size": 4,
    "targets": [
      {
        "state": {
          "Name": "lifesteal:heart_ore"
        },
        "target": {
          "predicate_type": "minecraft:tag_match",
          "tag": "minecraft:stone_ore_replaceables"
        }
      },
      {
        "state": {
          "Name": "lifesteal:deepslate_heart_ore"
        },
        "target": {
          "predicate_type": "minecraft:tag_match",
          "tag": "minecraft:deepslate_ore_replaceables"
        }
      }
    ]
  }
}
```
7. Change parameters: 
- `discard_chance_on_air_exposure`: Increase this to make ores less likely to generate exposed
- `size`: Changes the max amount of ores per vein

8. Save the files and insert the datapack into the `world/datapacks` folder and do `/datapacks enable <lifesteal_datapack>` after restarting

## How to configure recipes with a datapack
1. Download the [Example Pack](https://github.com/Tater-Certified/LifeSteal/blob/rewrite/lifesteal-example-datapack.zip)
2. Locate `data/lifesteal/recipe`
3. Select the json of the item whose recipe should be changed:
```json
{
  "type": "minecraft:crafting_shaped",
  "key": {
    "#": "lifesteal:heart_crystal",
    "X": "minecraft:totem_of_undying"
  },
  "pattern": [
    " # ",
    "#X#",
    " # "
  ],
  "result": {
    "count": 1,
    "id": "lifesteal:heart"
  }
}
```
4. Change parameters:
- `type`: Changes the type of recipe; It can be either `minecraft:crafting_shaped` or `mincraft:crafting_shapeless`
- `key`: Each of the keys (`#` and `X` in this json) can be modified to represent different items. Just change the item id after the key.
Additionally keys can be added or removed just be adding or removing lines in the `key` section
- `pattern`: Change the layout of keys in the 3x3 grid. A space represents an empty slot in the crafting table. A 2x2 slot can also be used, just remove the bottom row and one column.
- `result`: Change `id` to change the output of the crafting recipe. Change the `count` to change the amount of output to receive
5. Save the files and insert the datapack into the `world/datapacks` folder and do `/datapacks enable <lifesteal_datapack>` after restarting
**Note: Recipes can also be created by adding new json files to the datapack**

## How to configure loot tables:
1. Download the [Example Pack](https://github.com/Tater-Certified/LifeSteal/blob/rewrite/lifesteal-example-datapack.zip)
2. Locate `data/lifesteal/loot_table/blocks`
3. Open the json for the block whose loot table should be edited:
```json
{
  "type": "minecraft:block",
  "pools": [
    {
      "bonus_rolls": 0.0,
      "entries": [
        {
          "type": "minecraft:alternatives",
          "children": [
            {
              "type": "minecraft:item",
              "conditions": [
                {
                  "condition": "minecraft:match_tool",
                  "predicate": {
                    "predicates": {
                      "minecraft:enchantments": [
                        {
                          "enchantments": "minecraft:silk_touch",
                          "levels": {
                            "min": 1
                          }
                        }
                      ]
                    }
                  }
                }
              ],
              "name": "lifesteal:heart_ore"
            },
            {
              "type": "minecraft:item",
              "functions": [
                {
                  "add": false,
                  "count": 1.0,
                  "function": "minecraft:set_count"
                },
                {
                  "function": "minecraft:explosion_decay"
                }
              ],
              "name": "lifesteal:heart_dust"
            }
          ]
        }
      ],
      "rolls": 1.0
    }
  ],
  "random_sequence": "lifesteal:heart_ore"
}
```
4. Loot tables can be fairly complicated, so only important parameters will be mentioned:
- `enchantments`: Drops based on a tool's enchantment can be applied here. Set `silk_touch -> levels -> min` to 2 in order to disable silk touch
- `functions`: This is where custom drop chance functions can be set. By default it is set to `minecraft:set_count`, with a `count` of `1.0`. Increase this to a different whole number to drop more when mined.
5. Save the files and insert the datapack into the `world/datapacks` folder and do `/datapacks enable <lifesteal_datapack>` after restarting

## How to configure text:
1. Download the [Example Pack](https://github.com/Tater-Certified/LifeSteal/blob/rewrite/lifesteal-example-datapack.zip)
2. Locate `data/lifesteal/lang/en_us.json`
  - If your language is not present, feel free to create your own file and translate all of the keys!
3. Open the file:
```json
{
  "item.lifesteal.heart_dust": "Heart Dust",
  "item.lifesteal.heart_crystal": "Heart Crystal",
  "item.lifesteal.heart": "Heart",

  "block.lifesteal.heart_ore": "Heart Ore",
  "block.lifesteal.deepslate_heart_ore": "Deepslate Heart Ore",

  "lifesteal.admin.revive": "%s has been revived.",

  "lifesteal.failure.unknown": "Unknown fault. If you're the server admin, check logs.",

  "lifesteal.gameplay.death": "You lost your last life. You now must be revived.",
  "lifesteal.gameplay.death_time": "You lost your last life.\nYou will be revived in %s seconds.",
  "lifesteal.gameplay.low_health": "You have insufficient health for this task.",
  "lifesteal.gameplay.max_health": "You are already at the maximum amount of health",
  "lifesteal.gameplay.update_health": "%s Health",

  "lifesteal.heart.disabled": "Hearts are disabled.",

  "lifesteal.withdraw.altar": "Please use the altar to withdraw hearts instead.",
  "lifesteal.withdraw.heart": "Converted %s health into %s hearts",
  "lifesteal.withdraw.heart.single": "Converted %s health into a heart",
  "lifesteal.gift.altar": "Please use the altar to gift hearts instead.",
  "lifesteal.gift.none": "Can't gift to nobody.",
  "lifesteal.gift.multiple": "Can't gift to multiple folks at once.",
  "lifesteal.gift.self": "%s is you, you can't gift to yourself!",
  "lifesteal.gift.over_limit": "Cannot gift more than the legal amount.",
  "lifesteal.gift.success": "Gifted %s health to %s.",
  "lifsteal.gift.received": "Received %s health from %s.",

  "lifesteal.gift.heart.disabled": "Heart gifting is disabled",
  "lifesteal.gift.heart.single": "Gifted one heart",
  "lifesteal.gift.receiver.max_health": "%s cannot accept this much health",

  "lifesteal.player.alive": "%s is still alive",
  "lifesteal.player.dead": "%s is dead",
  "lifesteal.player.revived.sender": "You have revived %s",
  "lifesteal.player.revived.receiver": "You've been resurrected from the grave by %s",
  "lifesteal.player.not_found": "%s doesn't exist",
  "lifesteal.revive.self": "%s is you, you can't revive yourself!"
}
```
4. Change the text. The text is located after the semicolon `:`. The `%s` represents data that can be inserted. Make sure not to remove a `%s` in the final text if it was already present! This could cause issues with translations.
5. Save the file and insert the datapack into the `world/datapacks` folder and do `/datapacks enable <lifesteal_datapack>` after restarting

## How to edit block tags:
1. Download the [Example Pack](https://github.com/Tater-Certified/LifeSteal/blob/rewrite/lifesteal-example-datapack.zip)
2. Locate `data/minecraft/tags/block/mineable`
3. In this directory a block can be assigned a tool by putting `tool_name.json` and filling it out with the following:
```json
{
  "replace": false,
  "values": [
    "lifesteal:heart_ore",
    "lifesteal:deepslate_heart_ore"
  ]
}
```
4. Configure the parameters:
- `replace`: Replaces all blocks that can be mined with this tool with the ones specified
- `values`: The blocks that can be mined with this tool
5. Locate `data/minecraft/tags/block`
6. In this directory a block can be assigned a minimum tool level with `need_level_tool.json`.
Tool levels include: `wood`, `stone`, `iron`, `gold`, `diamond`, and `netherite`
7. Open the file:
```json
{
  "replace": false,
  "values": [
    "lifesteal:heart_ore",
    "lifesteal:deepslate_heart_ore"
  ]
}
```
8. Configure the parameters:
`replace`: Replaces all blocks that require this tool level with the ones specified in the file
`values`: The blocks that require this tool level
9. Save the files and insert the datapack into the `world/datapacks` folder and do `/datapacks enable <lifesteal_datapack>` after restarting