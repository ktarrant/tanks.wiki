# Overview

Unlike in many RTS or turn-based strategy games, this game focuses less on the training and management of many units and more on the upgrading and continued of use of individual units. The general goals of the Unit management is to:

- Encourage the reuse and upgrading of individual units. It should be beneficial to keep the very first units the player has alive.
- Create an experience system that encourages "training up" individual units, but maintains balance and discourages the strategy of using very few or just one unit with very high experience.
- Fortifies a player's emotional bond with a unit - make it so you want to keep a unit for a very long time; reward the unit for kicking major butt.
- Makes acquiring new units a rewarding and exciting experience

# Hierarchy of Data

Unit data can be divided into "static" and "instance" data. Static data is information about a certain type of unit, that is true for all units of the same type. For example, a certain class of units could be of Fire type. That unit cannot be anything other than Fire type, so it is a static property. Instance data is information about a specific, currently existing unit. For example, we could have a unit on the battlefield with 50 health points left. This could change as gameplay goes on, and doesn't affect any of the other units.

# Types of Units

There will be three types of units:

## Minions

- Minions are the "soldiers" of the game. They are used in a battle, and for the most part are only used by the user in the BattleScreen
- Minions are similar to Pokemon. They have a fixed set of moves they can learn. They gain experience. They can kill, or be killed in combat. They have attributes such as Strength, Max Health, Defense that affect their performance in battle.
- Minions can be acquired by being captured or by being bred.

Static Minion Data:

- `ElementalTypeA`
- `ElementalTypeB`
- `BaseMaxHealth`
- `BaseAttack`
- `BaseDefense`
- `BaseRange`
- `BaseRangeAttack`
- `BaseRangeDefense`
- `BaseSpeed`
- `PerLevelMaxHealth`
- `PerLevelAttack`
- `PerLevelDefense`
- `PerLevelRange`
- `PerLevelRangeAttack`
- `PerLevelRangeDefense`
- `PerLevelSpeed`
- `LearnableMoveSet`
- `TeachableMoveSet`
- `LearnablePowerSet`
- `TeachablePowerSet`

Instance Minion Data:

- `Level`
- `Experience`
- `Health`
- `ExtraHealth`
- `ExtraAttack`
- `ExtraDefense`
- `ExtraRange`
- `ExtraRangeAttack`
- `ExtraRangeDefense`
- `ExtraSpeed`
- `MoveSet`
- `PowerSet`
- `HeldItem`

## Trainers

- Minions are the "commanders" of the game. They carry a finite number of Minions around with them, and when they enter battle with an enemy Trainer or a wild Minion, they will use their Minions in the BattleScreen.
- Trainers will have unique Bonuses and Powers that they can use. 
- Each player starts with at least one Trainer at the beginning of the game, and that Trainer will always start with at least one Minion.
- Trainers can build buildings. Some buildings can be built by certain kinds of Trainers, but not others. Some buildings require a certain Minion to be in the Trainer's party to be built.
- Trainers can carry items, which can be used for a variety of things.

Static Trainer Data:

- `MaxMinionCapacity`
- `MaxItemCapacity`
- `PowerSet`
- `BonusSet`
- `BuildingSet`
- `BaseStamina`

Instance Trainer Data:

- `MinionSet`
- `ItemSet`
- `ExtraStamina`

## Buildings

- Buildings are used to perform a variety of functions in game. They are used for creating and upgrading Trainers, breeding and upgrading Minions, and other special functions.
- Buildings have Defensive capabilities, and can garrison Trainers and/or Minions.
- Buildings can be destroyed or captured by enemy Trainers.

Static Building Data:

- `MaxGarrisonCapacity`
- `MaxHealth`
- `FunctionSet`
- `ConstructRequirements`
- `BaseDefense`
- `BaseRange`
- `BaseRangeDefense`
- `BaseRangeAttack`

Instance Building Data:

- `Health`
- `ExtraDefense`
- `ExtraRange`
- `ExtraRangeDefense`
- `ExtraRangeAttack`

# Upgrading Minions

TODO: Add content