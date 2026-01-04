# Old Version Feature Documentation
This page goes over all removed or renamed features in previous updates.
They are labeled as such:
### Feature Name
**Last Version**

This is a description of the feature


---

## GameRules

### Gamerule: lifesteal:giftHearts

**2.2.1**

Allows gifting hearts to other players using the altar or command. This gamerule was replaced by `lifesteal:giftMethod` in version
2.3.0.

---

### Gamerule: lifesteal:enableAltars

**2.2.1**

Whether to enable using altars, or instead use the corresponding commands. This gamerule was replaced by multiple gamerules in version
2.3.0.

---

### Gamerule: lifesteal:playerKillOnly

**2.2.1**

Whether to enforce losing hearts from only PVP. This gamerule was replaced by `lifesteal:deathCriteria` in version
2.3.0.

---

### Gamerule: lifesteal:banWhenMinHealth

**1.3.2**

This gamerule forced players to be banned when they hit the minimum health
allowed. This gamerule was replaced by `lifesteal:deathAction ban` in version
1.4.0.

---

### Gamerule: lifesteal:spectateWhenMinHealth

**1.3.2**

This gamerule forced players into spectator mode when they hit the minimum health
allowed. This gamerule was replaced by `lifesteal:deadAction spectator` in version
1.4.0.

---

### Gamerule: lifesteal:unbanOnRevival

**1.4.3**

This gamerule helped migrate player data from 1.3.x by unbanning players with that
player data that matched that version's format. This was removed in preparation
for the complete rewrite of LifeSteal.

---

### Gamerule: lifesteal:healthFromHeart

**2.3.0**

Sets the amount of health to receive from a heart item. This was removed as hearts should only give 1 heart (2 health).

---

### Gamerule: lifesteal:minPlayerHealth

**2.3.0**

Sets the minimum amount of health a player can have. This gamerule was replaced by `lifesteal:min_player_hearts` in version
2.4.0.

---

### Gamerule: lifesteal:maxPlayerHealth

**2.3.0**

Sets the maximum amount of health a player can have. This gamerule was replaced by `lifesteal:max_player_hearts` in version
2.4.0.

---

## Other

### Vein Config

**1.2.0**

This config option allowed the user to set the `Vein Size` and `Veins Per Chunk`. 
`Vein Size` set how many ores were in each vein on average. `Veins Per Chunk` set
how many of that type of ore was allowed to spawn per chunk. This has been replaced
with datapack configuration.

---


### Ritual Block Config

**1.4.3**

This config option allowed the user to set the `Ritual Block` to be used as the altar
for reviving players and exchanging hearts. This has been replaced with the gamerule 
`lifesteal:altarBlock` in version 2.0.0.

