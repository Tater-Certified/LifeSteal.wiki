# Gamerule Descriptions
## Player
- `lifesteal:playerKillOnly`: Whether to enforce losing hearts from only PVP. **<u>Removed in 2.3.0**
- `lifesteal:deathCriteria`: The criteria required for hearts to be removed
  - `PLAYER_ONLY`: Only being killed by a player removes hearts
  - `ANY_DEATH`: Any death will remove hearts (destroy hearts)
  - `ANY_DEATH_DROP_HEART`: Any death will remove a heart and drop it as an item
- `lifesteal:deathAction`: Type of punishment for reaching the minimum health
  - `ban`: Bans the player
  - `revive`: Automatically revives the player
  - `spectator`: Puts the player into spectator mode
  - `uninitialized`: For debug purposes only; do not use!
- `lifesteal:reviveMethod`: The method used to revive another player
  - `NONE`: Disables reviving
  - `COMMAND`: Revive with the /revive command
  - `ALTAR`: Revive with the altar multi-block
  - `TOTEM`: Revive using the totem of rebirth
- `lifesteal:giftMethod`: The method used to gift hearts to another player
  - `NONE`: Disables gifting
  - `COMMAND`: Gift with the /gift command
  - `ALTAR`: Gift with the altar multi-block
- `lifesteal:withdrawMethod`: The method used to withdraw hearts into heart items
  - `NONE`: Disables withdrawing hearts
  - `COMMAND`: Withdraw with the /withdraw command
  - `ALTAR`: Withdraw with the altar multi-block
- `lifesteal:minPlayerHealth`: The threshold to be considered "dead". It is measured in health points with a minimum limit of 1.
- `lifesteal:maxPlayerHealth`: The maximum amount of health points a player can have. The minimum limit is 1.
- `lifesteal:autoRevivalSeconds`: The amount of seconds till a player is automatically revived. If set to 0, this feature is disabled.
## Health
- `lifesteal:healthPerUse`: The amount of health points a player should receive when consuming a heart item. The minimum limit is 0.
- `lifesteal:stealAmount`: The amount of health points "stolen" from a player when killing them. The minimum limit is 0.
- `lifesteal:enableAntiHeartDupe`: Prevents getting health from players that are already at the minimum health.
## Feature Toggles
- `lifesteal:enableAltars`: Whether to enable using altars, or instead use the corresponding commands. **<u>Removed in 2.3.0**
- `lifesteal:giftHearts`: Allows gifting hearts to other players using the altar or command. **<u>Removed in 2.3.0**
## Altar Block
- `lifesteal:altarBlock`: What block to set as the altar center
