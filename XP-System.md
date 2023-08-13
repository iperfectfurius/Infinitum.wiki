## Introduction
In Infinitum the player can gain XP and Multiplier XP to level up. Both are infinite and can be pushed whatever player want.
<div> XP gained is displayed as CombatText under player character.<img src="https://i.ibb.co/j5V2ZWD/XP-Wiki.png" alt="XP-Wiki" height="18">(Can be disabled with UI)</div><br>

For now all **XP** is **global**, so if you play in multiplayer all XP that any player can gain is gained for all other players, but any player have their own `Multiplier XP` so only the base XP is send to the players.

Infinitum has 2 types of levels, **Actual level** named as `Level` (You can spend this for gain buffs) and `Total level` wich is total levels that player have without any level spended.

### Formulas

**XP** is applied following next formula: `XP * (XP Multiplier * Global Multiplier)`.<br>
[XP from NPCs](#killing-mobs--npcs).

Global Multiplier can be modified by a `ModPrefix` of an item (and more items like potions, difficulty in future).
<br>

In order to gain XP or Multiplier XP the player can do a lot of stuff:
* [Mining](#Mining--Exploring).
* Exploration (Life Crystals, WoodCutting, Pots, etc...).
* Destroying any Tile.
* Killing any type of NPCs (including passive and friendly NPCs)
* Killing boses in HardMode/Master Mode.
* Fishing.

## Leveling ([v0.81.2-alpha](https://github.com/iperfectfurius/Infinitum/releases/tag/v0.81.2-alpha))

* Level has a base XP of `30.000 XP` (Level 0).
* Each level increases by `15 XP` or `0.05% of Base XP`. Scale linearly.
* Skill points required can scale different depending on what does that [Skill](https://github.com/iperfectfurius/Infinitum/wiki/Skills-buffs).
* The player can create their own sets of skills and change it anytime with a hotkey.(c for default)

## Sources

As mentioned before the player have a lot of sources to `gain XP`:

### Mining / Exploring
Mining is one of the early basic stuff that player can do.<br>
#### Vanilla Tiles
<details>
  <summary>Ore/Gems XP Values</summary>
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
|       Mythril      | 42.5 |
|     Orichalcum     | 42.5 |
|     Adamantite     | 47.5 |
|      Titanium      | 47.5 |
|     Chlorophyte    | 52.5 |
|   [Sanjacobo's Ore](https://github.com/iperfectfurius/Infinitum/wiki/Items-and-new-stuff#Sanjacobos)  | 52.5 |
| Lunar Ore/Luminite (Modded) |  55  |
|  Amethyst           |  100  |
|  Topaz              |  110  |
|  Sapphire           |  110  |
|  Emerald            |  115  |
|  Ruby               |  120  |
|  Diamond            |  130  |

</details>

<details>
<summary>Chances of Stars <img src="https://i.ibb.co/R048QpY/Multiplier-Star22-X22.png" alt="Multiplier-Star22-X22"> <img src="https://i.ibb.co/XyjVhmx/ExpStar.png" alt="ExpStar" height="22"> <br> </summary>

<br>

|               Type              |       Chance <img src="https://i.ibb.co/R048QpY/Multiplier-Star22-X22.png" alt="Multiplier-Star22-X22">       | Chance <img src="https://i.ibb.co/XyjVhmx/ExpStar.png" alt="ExpStar" height="22"><br> |   XP |
|:-------------------------------:|:------------------:|:---------------:|:---------------:|
| All [Ores](https://terraria.fandom.com/wiki/Ores?so=search)(Including Modded Ores) |   `0,57% (1/175)`  | `0,04% (1/2500)` |
| All [Trees](https://terraria.fandom.com/wiki/Trees?so=search)(Not Including Modded Trees) |   `0,40% (1/250)`  |  `0,028% (1/3500)`  |    |
|   [Sanjacobo's Ore](https://github.com/iperfectfurius/Infinitum/wiki/Items-and-new-stuff#Sanjacobos)  | `0,57% (1/175)` + `1% (1/100)` |  `0,04% (1/2500)` + `0,05% (1/2000)`  |  52.5  |
|          [Life Crystal](https://terraria.fandom.com/wiki/Life_Crystal)       |  `12,5% (1/8)` * 4 |  `1% (1/100)` * 4   |   2000  |
|        [Any type of Altars](https://terraria.fandom.com/wiki/Altars?so=search)       |  `8,3% (1/12)` * 4 |  `0,25% (1/400)` * 4  |   2000    |
|         [Any type of Orb](https://terraria.fandom.com/wiki/Shadow_Orb?so=search)      |   `25% (1/4)` * 4  |  `0,40% (1/250)` * 4  |    1000  |
|           [Vanilla Pots](https://terraria.fandom.com/wiki/Pot?so=search)       |   `2% (1/50)` * 4  | `0,20% (1/500)` * 4   |   30   |
|   Any [Tile](https://terraria.fandom.com/wiki/Tile_IDs?so=search) not mention before   | `0.0228% (1/4375)` |  `0,004% (1/25.000)`  |   0   |

</details>

<br>

#### Modded Mining
- The XP formula for **Modded ores** if are registered as ore is: `Pickaxe Power to break * 0.5` and applies regular drop of [Multiplier Star](https://github.com/iperfectfurius/Infinitum/wiki/Items-and-new-stuff) <img src="https://i.ibb.co/R048QpY/Multiplier-Star22-X22.png" alt="Multiplier-Star22-X22"> and [Exp Star](https://github.com/iperfectfurius/Infinitum/wiki/Items-and-new-stuff)<img src="https://i.ibb.co/XyjVhmx/ExpStar.png" alt="ExpStar" height="22">. <br>
- Ores not registered as ores or Tiles like Pots <img src="https://static.wikia.nocookie.net/terraria_gamepedia/images/5/54/Pot.png/revision/latest?cb=20161018104558&format=original" height="20"> that have light when [Spelunker](https://terraria.fandom.com/wiki/Spelunker_Potion?so=search) is active give **1 Base XP**.

### Woodcutting

Woodcutting is one of the early basic stuff that player can do.<br>

#### Vanilla Trees

<details>
  <summary>XP from Trees</summary>

|       Type      |           XP           |
|:---------------:|:----------------------:|
| Any normal tree |  1.5 * Number of tiles |
|  Amethyst Tree  |  35 * Number of tiles  |
|    Topaz Tree   | 37.5 * Number of tiles |
|  Sapphire Tree  | 38.5 * Number of tiles |
|   Emerald Tree  |  40 * Number of tiles  |
|    Ruby Tree    | 42.5 * Number of tiles |
|    Amber Tree   |  50 * Number of tiles  |
|   Diamond Tree  |  50 * Number of tiles  |

</details>

For now Modded Trees only applies regular drop of [Multiplier Star](https://github.com/iperfectfurius/Infinitum/wiki/Items-and-new-stuff) <img src="https://i.ibb.co/R048QpY/Multiplier-Star22-X22.png" alt="Multiplier-Star22-X22">

### Killing Mobs / NPCs

How XP is calculated from NPC:
- **XP formula** from NPC will be: `((Defense * 0.025) + 0.5) * (NPCLife / 5.5)`.<br>
- **Defense** is capped at 120, so if any NPC have more than 120, only 120 counts for the formula.<br>

<details>
  <summary>XP from NPC example:</summary>
<br>
Player have:

* `+ 36.5% XP Multiplier` (136.5% total)
* ` + 0% Global Multiplier` (100% total)

Zombie example:

<img src="https://i.ibb.co/sC7hKfj/image.png" alt="image"><br>
Killing a [Zombie](https://terraria.fandom.com/wiki/Zombie?so=search) in Expert pre-Hardmode with [balance changes](https://github.com/iperfectfurius/Infinitum/wiki/Balance-Changes) stats will be:
* 6 Defense (Only if is more than 10 buff is applied)
* 112 Life (`90 * 1.25`)


`((6 * 0.025) + 0.5) * (112 / 5.5)` = **13.23 Base XP**<br>
Then we apply the multipliers formula: `13.23 * (1.365 * 1)` = **18.06 XP** (Displayed as 18.1 XP)
</details><br>

<details>
<summary>Chances of Multipliers Stars <img src="https://i.ibb.co/R048QpY/Multiplier-Star22-X22.png" alt="Multiplier-Star22-X22"> <img src="https://i.ibb.co/s1RN21Q/Superior-Multiplier-Star.png" alt="Superior-Multiplier-Star" height="22"> </summary>

|      Difficulty     |    Type   |      Chance <img src="https://i.ibb.co/R048QpY/Multiplier-Star22-X22.png" alt="Multiplier-Star22-X22"> <img src="https://i.ibb.co/s1RN21Q/Superior-Multiplier-Star.png" alt="Superior-Multiplier-Star" height="22">    |
|:-------------------:|:---------:|:---------------:|
|        Normal       | NPCs/Mobs | <img src="https://i.ibb.co/R048QpY/Multiplier-Star22-X22.png" alt="Multiplier-Star22-X22">  `0.4% (1/250)` |
|        Normal       |    Boss   | <img src="https://i.ibb.co/R048QpY/Multiplier-Star22-X22.png" alt="Multiplier-Star22-X22">  `0.4% (1/250`  |
|    Expert/Master    | NPCs/Mobs | <img src="https://i.ibb.co/R048QpY/Multiplier-Star22-X22.png" alt="Multiplier-Star22-X22"> `0.57% (1/175)` |
|    Expert/Master    |    Boss   | <img src="https://i.ibb.co/R048QpY/Multiplier-Star22-X22.png" alt="Multiplier-Star22-X22"> `0.57% (1/175)` |
| HardMode(Any Diff.) | Npcs/Mobs | <img src="https://i.ibb.co/s1RN21Q/Superior-Multiplier-Star.png" alt="Superior-Multiplier-Star" height="22">  `0.2% (1/500)` |
</details>

#### Bosses

In normal mode all bosses give nothing more than XP when die. However in Expert/Master Mode all [Treasure Bags](https://terraria.fandom.com/wiki/Treasure_Bag) give 1 [Mini Exp Star](https://github.com/iperfectfurius/Infinitum/wiki/Items-and-new-stuff#Mini-EXP-Star) <img src="https://i.ibb.co/GTqp524/Mini-Exp-Star.png" alt="Mini-Exp-Star" border="0" height="22">.<br>
Bosses that have multiple parts count as many parts they have. So not always more difficult bosses give more XP.

### Fishing

Fishing XP depends on the looted items when catch anything.<br>
**XP formula** for fishing is: `(((FishRarity * 5) + 1 )* 3.5) + (FishValue / 250)) * Quantity` .

<details>
<summary>Chances of Stars <img src="https://i.ibb.co/R048QpY/Multiplier-Star22-X22.png" alt="Multiplier-Star22-X22"> </summary>

| Name | Chance |
|:---:|:---:|
|<img src="https://i.ibb.co/R048QpY/Multiplier-Star22-X22.png" alt="Multiplier-Star22-X22"> Multiplier Star | `4% (1/25)` |
|<img src="https://i.ibb.co/XyjVhmx/ExpStar.png" alt="ExpStar" height="22"> Exp Star | `0,57% (1/175)` |
</details>