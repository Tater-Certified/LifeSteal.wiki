# Gamerule Descriptions
## Removed Gamerules:
- `lifesteal:banWhenMinHealth`: Replaced by `lifesteal:deathAction`
- `lifesteal:spectateWhenMinHealth`: Replaced by `lifesteal:deathAction`
- `lifesteal:unbanOnRevival`: Allows the revival and unbanning of pre-1.4.0 deaths
## Player
- `lifesteal:playerKillOnly`: Whether to enforce losing hearts from only PVP
- `lifesteal:deathAction`: Type of punishment for reaching the minimum health
  - `ban`: Bans the player
  - `revive`: Automatically revives the player
  - `spectator`: Puts the player into spectator mode
  - `uninitialized`: For debug purposes only; do not use!
- `lifesteal:minPlayerHealth`: The threshold to be considered "dead". It is measured in health points with a minimum limit of 1.
- `lifesteal:maxPlayerHealth`: The maximum amount of health points a player can have. The minimum limit is 1.
## Health
- `lifesteal:healthPerUse`: The amount of health points a player should receive when consuming a heart item. The minimum limit is 0.
- `lifesteal:stealAmount`: The amount of health points "stolen" from a player when killing them. The minimum limit is 0.
- `lifesteal:enableAntiHeartDupe`: Prevents getting health from players that are already at the minimum health.
## Feature Toggles
- `lifesteal:enableAltars`: Whether to enable using altars, or instead use the corresponding commands.
- `lifesteal:giftHearts`: Allows gifting hearts to other players using the altar or command.
## Altar Block
- `lifesteal:altarBlock`: What block to set as the altar center
