## Introduction
In Infinitum the player can gain XP and Multiplier XP to level up. Both are infinite and can be pushed whatever player want.
<div> XP gained is displayed as CombatText under player character.<img src="https://i.ibb.co/j5V2ZWD/XP-Wiki.png" alt="XP-Wiki" height="18">(Can be disabled with UI)</div><br>

For now all **XP** is **global**, so if you play in multiplayer all XP that any player can gain is gained for all other players, but any player have their own `Multiplier XP` so only the base XP is send to the players.

Infinitum has 2 types of levels, **Actual level** named as `Level`(You can spend this for gain buffs) and `Total level` wich is how much is spend on this set.

XP is applied following next formula: `XP * (XP Multiplier * Global Multiplier)`.<br>
Global Multiplier can be modified by a `ModPrefix` of an item (and more items like potions, difficulty in future).

In order to gain XP or Multiplier XP the player can do a lot of stuff:
* [Mining](#Mining--Exploring).
* Exploration (Crystal Hearts, WoodCutting, Pots, etc...).
* Destroying any Tile.
* Killing any type of NPCs (including passive and friendly NPCs)
* Killing boses in HardMode/Master Mode.
* Fishing.

## Leveling ([v0.79.13-alpha](https://github.com/iperfectfurius/Infinitum/releases/tag/v0.79.13-alpha))

* Level has a base XP of `60.000 XP` (Level 0).
* Each level increases by `6 XP` or `0.0001% of Base XP`. Scale linearly.
* Skill points required can scale different depending on what does that [Skill](https://github.com/iperfectfurius/Infinitum/wiki/Skills-buffs).
* The player can create their own sets of skills and change it anytime with a hotkey.(c for default)

## Sources

As mentioned before the player have a lot of sources to gain XP:

#### Mining / Exploring
Mining is one of the early basic stuff that player can do.<br>
Chances of obtaining a [Multiplier Star](https://github.com/iperfectfurius/Infinitum/wiki/Items) <img src="https://i.ibb.co/PDMvzfx/Multiplier-Star.png" height="22" alt="Multiplier-Star"  style="display: block; margin: 0 auto"> from mining and exploring followed as:

<details>
  <summary>Chances of Multiplier Star</summary>

<br>

|               Type              |       Chance       |
|:-------------------------------:|:------------------:|
| All Ores(Including Modded Ores) |   `0,57% (1/175)`  |
|          [Life Crystal](https://terraria.fandom.com/wiki/Life_Crystal)       |  `12,5% (1/8)` * 4 |
|        Any type of Altars       |  `8,3% (1/12)` * 4 |
|         Any type of Orb         |   `25% (1/4)` * 4  |
|           Vanilla Pots          |   `2% (1/50)` * 4  |
|   Any Tile not mention before   | `0.0228% (1/4375)` |

</details>
- All ores (included registered modded ores) have a `0,0057% (1/175)` chance to obtain a [Multiplier Star](https://github.com/iperfectfurius/Infinitum/wiki/Items) <img src="https://i.ibb.co/PDMvzfx/Multiplier-Star.png" height="22" alt="Multiplier-Star"  style="display: block; margin: 0 auto">

- All tiles have a `0.000228% (1/4375)` chance to obtain a [Multiplier Star](https://github.com/iperfectfurius/Infinitum/wiki/Items) <img src="https://i.ibb.co/PDMvzfx/Multiplier-Star.png" height="22" alt="Multiplier-Star"  style="display: block; margin: 0 auto">

XP Values of Terraria ores are hardcoded and followed as:

<details>
  <summary>Ore XP Values</summary>
<br>

|         Ore        |  XP  |
|:------------------:|:----:|
|       Copper       | 12.5 |
|         Tin        | 12.5 |
|        Lead        |  15  |
|        Iron        |  15  |
|       Silver       | 17.5 |
|      Tungsten      |  20  |
|        Gold        | 22.5 |
|      Platinum      |  25  |
|      Meteorite     | 27.5 |
|      Demonite      |  30  |
|      Crimtane      | 32.5 |
|      Hellstone     |  35  |
|       Cobalt       | 37.5 |
|      Palladium     | 37.5 |
|   [Sanjacobo's Ore](https://github.com/iperfectfurius/Infinitum/wiki/Items#Sanjacobos)  | 37.5 |
|       Mythril      | 42.5 |
|     Orichalcum     | 42.5 |
|     Adamantite     | 47.5 |
|      Titanium      | 47.5 |
|     Chlorophyte    | 52.5 |
| Lunar Ore/Luminite |  55  |

</details>

##### Vanilla Tiles


##### Modded Mining
- The formula XP for **Modded ores** if are registered as ore is: `Pickaxe Power to break * 0.5` and applies regular drop of [Multiplier Star](https://github.com/iperfectfurius/Infinitum/wiki/Items) <img src="https://i.ibb.co/PDMvzfx/Multiplier-Star.png" height="22" alt="Multiplier-Star"  style="display: block; margin: 0 auto"><br>
- Ores not registered as ores or Tiles like Pots <img src="https://static.wikia.nocookie.net/terraria_gamepedia/images/5/54/Pot.png/revision/latest?cb=20161018104558&format=original" height="20">

