# Guides for common features of the mod
## How to host the resourcepack for the textures:
Patbox has recently created a complete guide for customizing the Polymer Autohost feature. It can be found [here](https://polymer.pb4.eu/latest/user/resource-pack-hosting/).


## How to construct an altar:
1. Locate the block chosen as the altar block. This can be found using `/gamerule lifesteal:altarBlock`.
2. Place that block on a piece of 3x3 flat ground.
3. Place a candle on each of the 4 cardinal directions.
4. Light all four candles.
Your final construction should look like this:
 

![Capture](https://github.com/Tater-Certified/LifeSteal/assets/66036033/21a0d761-8169-4e2d-8901-1466329b676c)
## How to revive a player:
1. Rename a heart item in an anvil to the player's username that you wish to revive.
2. Shift right-click the heart item on the altar block.
You should get an output that either says you revived the person, or that it failed. If it failed, most likely the user does not exist, or the user is still alive.


## How to exchange hearts:
Shift right-click on the altar block with an empty hand to exchange hearts for heart items. If the exchange does not work, most likely you have altars disabled or your health is too low.


## How to gift hearts:
- Standard way: Exchange your hearts for a heart item and then give those items to another player
- Command way: Use `/gift <player>` to directly give them health points from your health. This is measured in health points, not hearts. 1 heart = 2 HP


## How to reset the death bans:
There is an admin command to do this: `/revive <player>`