## Introduction
In Infinitum the player can gain XP and Multiplier XP to level up. Both are infinite and can be pushed whatever player want.<br>
For now all XP is global, so if you play in multiplayer all XP that any player can gain is gained for all other players, but any player have their own `Multiplier XP` so only the base XP is send to the players.

Infinitum has 2 types of levels, Actual level named as `Level` and total level wich is how much is spend on this [set](#sets).

XP is applied following next formula: `XP * (XP Multiplier * Global Multiplier)`.<br>
Global Multiplier can be modified by a `ModPrefix` of an item (and more items like potions, difficulty in future).

In order to gain XP or Multiplier XP the player can do a lot of stuff:
* [Mining](https://github.com/iperfectfurius/Infinitum/wiki/Items).
* Exploration (Crystal Hearts, WoodCutting, Pots, etc...).
* Destroying any Tile.
* Killing boses in HardMode/Master Mode.
* Fishing.

## Leveling ([v0.79.13-alpha](https://github.com/iperfectfurius/Infinitum/releases/tag/v0.79.13-alpha))

* Level has a base XP of `60.000 XP` (Level 0).
* Each level increases by `6 XP` or `0.0001% of Base XP`. Scale linearly.
* Skill points required can scale different depending on what does that skill.
* The player can create their own <span id="sets">sets</span> of skills and 