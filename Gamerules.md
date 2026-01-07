# Gamerule Descriptions
**Note:** In Lifesteal 2.4.0, all gamerules were renamed slight. Capital letters were replaced with an underscore and a lowercase letter.
Ex: `deathCriteria` -> `death_criteria`. These changes are reflected below.
## Player
- `lifesteal:death_criteria`: The criteria required for hearts to be removed
  - `PLAYER_ONLY`: Only being killed by a player removes hearts
  - `ANY_DEATH`: Any death will remove hearts (destroy hearts)
  - `ANY_DEATH_DROP_HEART`: Any death will remove a heart and drop it as an item
- `lifesteal:death_action`: Type of punishment for reaching the minimum health
  - `ban`: Bans the player
  - `revive`: Automatically revives the player
  - `spectator`: Puts the player into spectator mode
  - `uninitialized`: For debug purposes only; do not use!
- `lifesteal:revive_method`: The method used to revive another player
  - `NONE`: Disables reviving
  - `COMMAND`: Revive with the /revive command
  - `ALTAR`: Revive with the altar multi-block
  - `TOTEM`: Revive using the totem of rebirth
- `lifesteal:gift_method`: The method used to gift hearts to another player
  - `COMMAND`: Gift with the /gift command
  - `MANUAL`: Gift by dropping hearts to other players manually
- `lifesteal:withdrawMethod`: The method used to withdraw hearts into heart items
  - `NONE`: Disables withdrawing hearts
  - `COMMAND`: Withdraw with the /withdraw command
  - `ALTAR`: Withdraw with the altar multi-block
- `lifesteal:min_player_hearts`: The threshold to be considered "dead". It is measured in hearts with a minimum limit of 1.
- `lifesteal:max_player_hearts`: The maximum number of hearts a player can have. The minimum limit is 1.
- `lifesteal:auto_revival_seconds`: The amount of seconds till a player is automatically revived. If set to 0, this feature is disabled.
- `lifesteal:revival_invulnerability_seconds`: The amount of time a player is invulnerable after being revived in seconds. Set to 0 to disable.
- `lifesteal:limited_heart_crafting_type`: How limited crafting of hearts works.
  - `NONE`: Disables limited heart crafting
  - `FOREVER`: Enables a limit that lasts forever
  - `UNTIL_BANNED`: Enables a limit that resets when they lose all their hearts
  - `HEART_BASED`: Enables a limit that is based on their current max hearts
- `lifesteal:limited_heart_crafting_amount`: The value/limit of limited crafting. It changes meaning depending on the limited crafting gamerule.
## Health
- `lifesteal:steal_amount`: The amount of hearts "stolen" from a player when killing them. The minimum limit is 0.
- `lifesteal:enable_anti_heart_dupe`: Prevents getting hearts from players that are already at the minimum hearts.
## Altar Block
- `lifesteal:altar_block`: What block to set as the altar center
- `lifesteal:altar_animations`: If the altar should play particle animations
## World
- `lifesteal:heart_craft_in_crafter`: If a heart item can be crafted in a crafter.




