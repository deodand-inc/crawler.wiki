## What is an Entity
Monsters, party members. They have stats, act and react.

![an entity!](https://private-user-images.githubusercontent.com/129040252/288941113-59f67658-1bd2-4a90-9ddd-342ebb88e450.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTEiLCJleHAiOjE3MDIwMDEzMjUsIm5iZiI6MTcwMjAwMTAyNSwicGF0aCI6Ii8xMjkwNDAyNTIvMjg4OTQxMTEzLTU5ZjY3NjU4LTFiZDItNGE5MC05ZGRkLTM0MmViYjg4ZTQ1MC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBSVdOSllBWDRDU1ZFSDUzQSUyRjIwMjMxMjA4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDIzMTIwOFQwMjAzNDVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT02ZmQ1MzE5MThlODdmYjIzODVmNWFhMGM0ZTc0ZjBlMzVhZWRkOWM4Y2M5ZDI1ZGZjNzk1ZjYwOTQ2YmFiMTI3JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.tpEcPS9yuoNZ9ybWG9wc9Rbp32R-2jXPrxeTfSOe_k4)
## Monsters
A monster usually refers to entities encountered on adventures overworld and in dungeons. However encounterable humans and demi-humans are also considered monsters for simplicity. Monster does not automatically imply hostility. This will be up to their reaction in each given circumstance. 

Monsters default to a set of pre-ordained stats depending on type (eg. in an encounter with 7 goblins, each will have the same Goblin stats). HitPoints are the exception to this rule. In the example of the 7 goblins, each will have a unique value determined by 1d8 - 1. 

## Monster Stats
Template:
* MonsterType
* ArmourClass
* HitDice
* Move
* Attacks
* Damage
* No. Appearing 
* SaveAs
* Morale
* TreasureType
* Alignment

For example:
| Acolyte | 

## Party characters
These are either created by the player or hired during play. These characters are all generated with the class system.

The gear and possessions encountered will be unique but limited to their class parameters. 

Characters will not automatically default to any stat template, unlike [**monsters**](https://github.com/deodand-inc/crawler/wiki/_new#monsters). Each has the potential to be completely unique.

## Character Stats
Template:
* Name
* Class
* Ability Scores
    * Strength
    * Intelligence
    * Wisdom
    * Dexterity
    * Constitution
    * Charisma
* HitPoints
* ArmourClass
* Alignment
* Level
* ExperiencePoints
* Money
* SavingThrows
    * Poison
    * MagicWand
    * Paralysis
    * DragonBreath
    * Spells
* Equipment

## Ability Scores
Score Values will have different effects
|Strength score | adjustments to hit, damage, and open doors |
|-------|-------|
|Str 3 | -3 |
|Str 4-5 | -2 |
|Str 6-8 | -1 |
|Str 9-12 | no adjustments |
|Str 13-15 | +1 |
|Str 16-17 | +2 |
|Str 18 | +3 |

|Intelligence score | Use of Languages |
|-------|-------|
|Int 3 | Has trouble speaking, cannot read or write |
|Int 4-5 | Cannot read or write Common |
|Int 6-8 | Can write simple Common words |
|Int 9-12 | Reads and Writes native languages (usually 2*) |
|Int 13-15 | Reads and Writes native languages + 1 |
|Int 16-17 | Reads and Writes native languages + 2 |
|Int 18 | Reads and Writes native languages +3 |

|Wisdom score | adjustments on Magic based Saving Throws |
|-------|-------|
|Wis 3 | -3 |
|Wis 4-5 | -2 |
|Wis 6-8 | -1 |
|Wis 9-12 | no adjustments |
|Wis 13-15 | +1 |
|Wis 16-17 | +2 |
|Wis 18 | +3 |

|Dexterity score | adjustments to Missile Fire "to hit" rolls and AC adjustments | 
|-------|-------|
|Dex 3 | -3 | 
|Dex 4-5 | -2 |
|Dex 6-8 | -1 |
|Dex 9-12 | no adjustments |
|Dex 13-15 | +1 |
|Dex 16-17 | +2 |
|Dex 18 | +3 |

|Constitution score | Hit point adjustments per hit die | 
|-------|-------|
|Con 3 | -3 | 
|Con 4-5 | -2 |
|Con 6-8 | -1 |
|Con 9-12 | no adjustments |
|Con 13-15 | +1 |
|Con 16-17 | +2 |
|Con 18 | +3 |

|Charisma score | Adjustment to Reactions | Maximum number of retainers | Morale of retainers | 
|-------|-------|-------|-------|
|Cha 3 | -2 | 1 | 4 |
|Cha 4-5 | -1 | 2 | 5 |
|Cha 6-8 | -1 | 3 | 6 |
|Cha 9-12 | 0 | 4 | 7 |
|Cha 13-15 | +1 | 5 | 8 |
|Cha 16-17 | +2 | 6 | 9 |
|Cha 18 | +2 | 7 | 10 |

## Saving Throws

| Class | Death Ray or Poison | Magic Wand | Paralysis or turn to Stone | Dragon Breath | Rods, Staves or spells |
|-------|-------|-------|-------|-------|-------|
| Normal Man | 14 | 15 | 16 | 17 | 17 |
| Clerics | 11 | 12 | 14 | 16 | 15 |
| Dwarves & Halflings | 10 | 11 | 12 | 13 | 14 |
| Elves | 12 | 13 | 13 | 15 | 15 |
| Fighters | 12 | 13 | 14 | 15 | 16 | 
| Magic-Users | 13 | 14 | 13 | 16 | 15 |
| Thieves | 13 | 14 | 13 | 16 | 15 |

##  

## 