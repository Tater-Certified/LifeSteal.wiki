# Old Version Feature Documentation
This page goes over all removed or renamed features in previous updates.
They are labeled as such:
### Feature Name
**From Version - To Version**

This is a description of the feature


---

### Gamerule: lifesteal:giftHearts

**1.0.0 - 2.2.1**

Allows gifting hearts to other players using the altar or command. This gamerule was replaced by `lifesteal:giftMethod` in version
2.3.0.

---

### Gamerule: lifesteal:enableAltars

**1.0.0 - 2.2.1**

Whether to enable using altars, or instead use the corresponding commands. This gamerule was replaced by multiple gamerules in version
2.3.0.

---

### Gamerule: lifesteal:playerKillOnly

**1.0.0 - 2.2.1**

Whether to enforce losing hearts from only PVP. This gamerule was replaced by `lifesteal:deathCriteria` in version
2.3.0.

---

### Gamerule: lifesteal:banWhenMinHealth

**1.0.0 - 1.3.2**

This gamerule forced players to be banned when they hit the minimum health
allowed. This gamerule was replaced by `lifesteal:deathAction ban` in version
1.4.0.

---

### Gamerule: lifesteal:spectateWhenMinHealth

**1.0.0 - 1.3.2**

This gamerule forced players into spectator mode when they hit the minimum health
allowed. This gamerule was replaced by `lifesteal:deadAction spectator` in version
1.4.0.

---

### Gamerule: lifesteal:unbanOnRevival

**1.4.0 - 1.4.3**

This gamerule helped migrate player data from 1.3.x by unbanning players with that
player data that matched that version's format. This was removed in preparation
for the complete rewrite of LifeSteal.

---

### Vein Config

**1.0.0 - 1.2.0**

This config option allowed the user to set the `Vein Size` and `Veins Per Chunk`. 
`Vein Size` set how many ores were in each vein on average. `Veins Per Chunk` set
how many of that type of ore was allowed to spawn per chunk. This has been replaced
with datapack configuration.

---


### Ritual Block Config

**1.2.0 - 1.4.3**

This config option allowed the user to set the `Ritual Block` to be used as the altar
for reviving players and exchanging hearts. This has been replaced with the gamerule 
`lifesteal:altarBlock` in version 2.0.0.

