### Attributes
PlayerEx adds some attributes to the game. By default these attributes are only present on the player, but attributes with the **Applicable Entity** of type `LivingEntity` can be attached to any living entity with datapacks - see [Data Attributes](https://github.com/CleverNucleus/DataAttributes/wiki).

#### New Attributes

| **Attribute** | **Registry Key** | **Applicable Entity** | **Stacking Behaviour** | **Description** |
|:--------------|:-----------------|:----------------------|:-----------------------|:----------------|
| Evasion | `playerex:evasion` | `LivingEntity` | `DIMINISHING` | The chance to dodge projectiles. |
| Lifesteal | `playerex:lifesteal` | `LivingEntity` | `DIMINISHING` | A percentage of melee and ranged damage dealt is healed. |
| Health Regeneration | `playerex:health_regeneration` | `LivingEntity` | `DIMINISHING` | Health passively healed every second. |
| Heal Amplification | `playerex:heal_amplification` | `LivingEntity` | `DIMINISHING` | All healing is amplified by this amount. |
| Melee Crit Damage | `playerex:melee_crit_damage` | `PlayerEntity` | `DIMINISHING` | Attack damage is multiplied by this amount on a melee critical hit. |
| Melee Crit Chance | `playerex:melee_crit_chance` | `PlayerEntity` | `DIMINISHING` | The chance for a melee attack to be a critical hit. |
| Ranged Crit Damage | `playerex:ranged_crit_damage` | `LivingEntity` | `DIMINISHING` | Projectile damage is multiplied by this amount on a ranged critical hit. |
| Ranged Crit Chance | `playerex:ranged_crit_chance` | `LivingEntity` | `DIMINISHING` | The chance for a projectile fired to result in a critical hit. |
| Ranged Bonus Damage | `playerex:ranged_damage` | `LivingEntity` | `FLAT` | Damage added to projectile base damage. |
| Fire Resistance | `playerex:fire_resistance` | `LivingEntity` | `DIMINISHING` | Reduces fire damage by the amount (100% is immunity). |
| Freeze Resistance | `playerex:freeze_resistance` | `LivingEntity` | `DIMINISHING` | Reduces freeze damage by the amount (100% is immunity). |
| Lightning Resistance | `playerex:lightning_resistance` | `LivingEntity` | `DIMINISHING` | Reduces lightning damage by the amount (100% is immunity). |
| Poison Resistance | `playerex:poison_resistance` | `LivingEntity` | `DIMINISHING` | Reduces poison damage by the amount (100% is immunity). |
| Wither Resistance | `playerex:wither_resistance` | `LivingEntity` | `DIMINISHING` | Reduces wither damage by the amount (100% is immunity). |
| Breaking Speed | `playerex:breaking_speed` | `PlayerEntity` | `FLAT` | Defines the base block breaking speed. |
| Level | `playerex:level` | `LivingEntity` | `FLAT` | An RPG like level value attribute; does nothing. |
| Constitution | `playerex:constitution` | `LivingEntity` | `FLAT` | An RPG like stat value used to increase other attributes:<br>+1 Max Health</br><br>+0.1 Knockback Resistance</br><br>+0.1 Poison Resistance</br> |
| Strength| `playerex:strength` | `LivingEntity` | `FLAT` | An RPG like stat value used to increase other attributes:<br>+0.25 Melee Attack Damage</br><br>+0.5 Armor</br><br>+0.01 Health Regeneration/s</br> |
| Dexterity| `playerex:dexterity` | `LivingEntity` | `FLAT` | An RPG like stat value used to increase other attributes:<br>+0.1 Attack Speed</br><br>+0.25 Ranged Damage</br><br>+5% Melee Crit Damage</br><br>+0.1 Lightning Resistance</br> |
| Intelligence| `playerex:intelligence` | `LivingEntity` | `FLAT` | An RPG like stat value used to increase other attributes:<br>+2% Heal Amplification</br><br>+5% Ranged Crit Damage</br><br>+0.1 Wither Resistance</br> |
| Luckiness| `playerex:luckiness` | `LivingEntity` | `FLAT` | An RPG like stat value used to increase other attributes:<br>+0.1 Luck</br><br>+2% Evasion</br><br>+2% Melee Crit Chance</br><br>+2% Ranged Crit Chance</br> |

PlayerEx also changes some vanilla attributes:

#### Modified Vanilla Attributes
| **Attribute** | **Registry Key** | **Modification** |
|:--------------|:-----------------|:-----------------|
| Armor | `minecraft:generic.armor` | Increased max value from 30 to Integer.MAX_VALUE. |
| Armor Toughness | `minecraft:generic.armor_toughness` | Increased max value from 20 to Integer.MAX_VALUE. |
| Knockback Resistance | `minecraft:generic.knockback_resistance` | Changed stacking behaviour from FLAT (default) to DIMINISHING. |
| Max Health | `minecraft:generic.max_health` | Increased max value from 1024 to Integer.MAX_VALUE. |
