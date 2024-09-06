## Methods

| Type                                                                                   | Name                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| *void*                                                                                 | addEnemyToPool(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), _weigth: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| *void*                                                                                 | addEnemyToPoolDirect(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), _weigth: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| *void*                                                                                 | resetModEnemies(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| *void*                                                                                 | addBossToPool(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), possibility: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 1.0, amount: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 1)                                                                                                                                                                                                                                                                                                                                                                                                           |
| *void*                                                                                 | addBossToQueue(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), pos: [int](https://docs.godotengine.org/en/stable/classes/class_int.html))                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| *void*                                                                                 | resetModBosses(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| *void*                                                                                 | resetModBossQueue(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| *void*                                                                                 | addAmbushToPool(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), chance: [float](https://docs.godotengine.org/en/stable/classes/class_float.html),  delay_minutes: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.0)                                                                                                                                                                                                                                                                                                                                                                                                      |
| *void*                                                                                 | addItemsToPool(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), upgrades: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html))                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| *void*                                                                                 | resetItemVariables()                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| *void*                                                                                 | resetModItems(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html)                   | addCustomCharacter(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), charName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), data: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), ability: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html))                                                                                                                                                                                                                                                                                                                                                                                          |
| [int](https://docs.godotengine.org/en/stable/classes/class_int.html)                   | getCharacterId(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) )                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| *void*                                                                                 | addCharacterItemIcon(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), charName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), itemName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) , iconPath: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))                                                                                                                                                                                                                                                                                                                                                                                                  |
| *void*                                                                                 | addCharacterItemName(modName : [String](https://docs.godotengine.org/en/stable/classes/class_string.html), charName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), itemName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) , newName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))                                                                                                                                                                                                                                                                                                                                                                                                  |
| *void*                                                                                 | addCustomGamemode(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), modeName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), modeIconPath: [String](https://docs.godotengine.org/en/stable/classes/class_string.html) , iconColor: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) , spawnEnemies: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, spawnBosses: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, timed: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.0, extraReadyCall: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) = func(): pass ) |
| [Window](https://docs.godotengine.org/en/stable/classes/class_window.html)             | addGameWindow(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), rad: [int](https://docs.godotengine.org/en/stable/classes/class_int.html),size: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), parent: [Node](https://docs.godotengine.org/en/stable/classes/class_node.html), camera: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)= true, z_index:  [int](https://docs.godotengine.org/en/stable/classes/class_int.html), no_drag: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html))                                                                                                                                                                          |
| *void*                                                                                 | addTitleWindow(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), name:  [String](https://docs.godotengine.org/en/stable/classes/class_string.html) , icon: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) , iconColor: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) , splitWindows: [Array](https://docs.godotengine.org/en/stable/classes/class_array.html))                                                                                                                                                                                                                                                                                                                |
| TitleWindow                                                                            | createTitleWindow(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), name:  [String](https://docs.godotengine.org/en/stable/classes/class_string.html) , icon: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) , iconColor: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) , splitWindows: [Array](https://docs.godotengine.org/en/stable/classes/class_array.html))                                                                                                                                                                                                                                                                                                             |
| [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)                 | checkCustomGamemode(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), modeName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| [PackedScene[]](https://docs.godotengine.org/en/stable/classes/class_packedscene.html) | shuffleBosses()                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
## Proprieties

| Type                                                                                 | Name              |
| ------------------------------------------------------------------------------------ | ----------------- |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)   | customUpgrades    |
| [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)   | customCharAbility |
| [Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | customBosses      |
| [Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | customBossQueue   |
| [Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | customEnemies     |
| [Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | customCharacters  |
| [Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | customGamemodes   |
| [Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) | ambushes          |
## Signals
| Args                                                                   | Name             |
| ---------------------------------------------------------------------- | ---------------- |
| [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) | enemyHit         |
| PackedScene[]                                                          | bossQueueUpdated |

# Properties description

## [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) customUpgrades

Holds the various modded upgrades data

Dictionary entry structure:

**Name of your item**
- [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) action: If true, item is an action
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) actionTrigger: Called when action is triggered
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) internalName: Internal name of the item
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) name: Returns the name of the item
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) icon: Returns the icon of the item
- [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) challenge: If true, the item will be available in challenge mode
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) challengeCost: The cost of the item in challenge mode
- [int](https://docs.godotengine.org/en/stable/classes/class_int.html) priceType: The type of price used, 0 coins, 1 tokens
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) value: Returns the value that represents your item
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) price: Returns the price of your item
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) buy: Called when item is bought
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) reset: Called when the item variable is supposed to reset
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) weight: The weight of your item
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) _weight: Idk
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) baseWeight: Idk

---

## [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) customCharAbility

Holds the various abilities data of modded characters

Dictionary entry structure:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) internalName: Internal name of the item
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) name: Returns the name of the item
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) icon: Returns the icon of the item
- [int](https://docs.godotengine.org/en/stable/classes/class_int.html) priceType: The type of price used, 0 coins, 1 tokens
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) value: Returns the value that represents your item
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) price: Returns the price of your item
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) buy: Called when item is bought
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) weight: The weight of your item
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) _weight: Idk

***
## [Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) customBosses

Holds the various modded bosses data

---

## [Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) customBossQueue

Holds the modded boss queue data

---

## [Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) customEnemies

Holds the various modded enemies data

---

## [Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) customCharacters

Holds the various modded characters data

Array entry structure:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) internalName: Internal name of the character
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) displayName: Display name of the character
- [int](https://docs.godotengine.org/en/stable/classes/class_int.html) ability: Ability id, leave as a default one
- [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) ability_icon: The icon of the character ability
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) ability_name: Display name of the character ability
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) useAbility: Called when the character ability is used
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) useCooldown: Called every update while the ability cooldown is still not finished
- [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) shopOverrides: Items icon and name overrides for the character (as of 4.0.0 beta 22 doesn't work)
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) wallShrinkSpeed: Wall shrink speed modifier
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) wallResistance: Wall resistance modifier
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) priceScale: Price modifier
- [String[]](https://docs.godotengine.org/en/stable/classes/class_string.html) skins: Available skin names 
- [int](https://docs.godotengine.org/en/stable/classes/class_int.html) baseWealth: Starting wealth
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) spritesExtension: Extension of your character top and back sprites
- [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) unlocked: If false, the character won't be unlocked

***
### [Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) customGamemodes

Holds the various modded gamemodes data

---
# Methods description

## _void_ addEnemyToPool(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), weigth: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))

Adds your custom enemy to the CustomEnemies array
Loads 2 files:

- mods-unpacked/ModName/extensions/src/enemy/EnemyName/**Enemyname.scn**: Enemy scene
- mods-unpacked/ModName/extensions/src/enemy/EnemyName/**curve.tres**: Enemy spawn curve

Takes as input 3 arguments:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name: The internal name of your enemy
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) weigth: The chance of it spawning (between 0.0-1.0)

```gdscript
addEnemyToPool("yourmod", "shooter",0.8)
```

***
## _void_ addEnemyToPoolDirect(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), weigth: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))

Adds your custom enemy to the CustomEnemies array and adds it to the enemy pool mid-game

Loads 2 files:

- mods-unpacked/ModName/extensions/src/enemy/EnemyName/**Enemyname.scn**: Enemy scene
- mods-unpacked/ModName/extensions/src/enemy/EnemyName/**curve.tres**: Enemy spawn curve

Takes as input 3 arguments:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name: The internal name of your enemy
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) weigth: The chance of it spawning (between 0.0-1.0)

```gdscript
addEnemyToPoolDirect("yourmod", "shooter",0.8)
```

---
## _void_ resetModEnemies(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Removes all enemies from a certain mod from the customEnemies array and the game enemy selection if run mid-game

Takes as input 1 argument:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod

```gdscript
resetModEnemies("yourmod")
```

---
## _void_ addBossToPool(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), possibility: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 1.0, amount: [int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 1)

Adds your custom boss to the possible boss pool after the boss queue gets shuffled

Loads 1 file:

- mods-unpacked/ModName/extensions/src/enemy/Bossname/**Bossname.tscn**: Boss scene

Takes as input 4 argument:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name: The name of your boss
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) possibility: The chance of your boss to be added in the shuffled queue (0.0-1.0)
- [int](https://docs.godotengine.org/en/stable/classes/class_int.html) amount: How many times your boss appears in the shuffled boss queue

```gdscript
addBossToPool("yourmod","the_boss",0.7,2)
```

---
## _void_ resetModBosses(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Removes all Bosses from a certain mod from being added in the shuffled boss queue

Takes as input 1 argument:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod

```gdscript
resetModBosses("yourmod")
```

---
## _void_ resetModBossQueue(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Removes all Bosses from a certain mod from being added in the boss queue

Takes as input 1 argument:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod

```gdscript
resetModBossQueue("yourmod")
```

---
## *void* addAmbushToPool(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), chance: [float](https://docs.godotengine.org/en/stable/classes/class_float.html),  delay_minutes: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.0)

Adds an ambush to the ambush pool, ambushes are random events that happen every 30 seconds after the 5 minutes mark, the time can be changed in ModUtils configs

Loads 1 file:

- mods-unpacked/ModName/extensions/src/ambush/Ambushname/**Ambushname.tscn**: Ambush scene

Takes as input 4 argument:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name: The name of your ambush
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) chance: The chance of your ambush being chosen (0.0-1.0)
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) delay_minutes: How much time in minutes has to pass before the ambush can be selected (still after the 5 minutes)

```gdscript
addAmbushToPool("yourmod","ambush",0.6,2)
```

---
## _void_ addItemsToPool(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), upgrades: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html))

Adds your custom items to the customItems array

Takes as input 2 argument:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) upgrades: The data of your items

```gdscript
addItemsToPool("yourmod",data)
```

---
## _void_ resetItemVariables()

Calls the reset callable on all custom items

```gdscript
resetItemVariable()
```

---
## _void_ resetModUpgrades(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Removes all upgrades of a certain mod from the customItems array

Takes as input 1 argument:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod

```gdscript
resetModUpgrades("yourmod")
```

---
## [int](https://docs.godotengine.org/en/stable/classes/class_int.html) addCustomCharacter(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),data:[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html),ability: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html))

Adds your custom character in the character selection menu, returns the numerical id of your character

Loads 4 files:

- mods-unpacked/ModName/extensions/src/character/Charactername/**Charactername.tscn**: Character behavior scene
- mods-unpacked/ModName/extensions/src/character/Charactername/**curve.tres**: Character spawn curve
- mods-unpacked/ModName/extensions/src/character/Charactername/**top**: Character top sprite
- mods-unpacked/ModName/extensions/src/character/Charactername/**back**: Character back sprite

Takes as input 3 argument:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) data: The data of your character
- [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) ability: The data of your character's ability

```gdscript
AddCustomCharacter("yourmod",myCharacter,charAbility)
```

---
## [int](https://docs.godotengine.org/en/stable/classes/class_int.html) getCharacterId(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Returns the numerical id of the selected custom character

Takes as input 3 argument:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name: The name of your character

```gdscript
getCharacterId("yourmod","char_internal_name")
```

---
## addCharacterItemIcon(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), charName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), itemName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), iconPath: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Changes an item icon when playing as a certain modded character.

Takes as input 4 arguments:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) charName: The internal name of your character
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) itemName: The internal name of the item
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) iconPath: The resource path of the icon

```gdscript
AddCharacterItemIcon("yourmod","character name","item name","path.svg")
```

---
## addCharacterItemName(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), charName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), itemName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), iconPath: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Changes an item name when playing as a certain modded character.

Takes as input 4 arguments:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) charName: The internal name of your character
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) itemName: The internal name of the item
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) newName: The new item name

```gdscript
AddCharacterItemIcon("yourmod","character name","item name","cool name")
```

---
## *void* addCustomGamemode(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), modeName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), modeIconPath: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), iconColor: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html), spawnEnemies: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, spawnBosses: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, timed: [float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 0.0, extraReadyCall: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) = func(): pass )

Adds a custom gamemodes in the new run menu

Takes as input 7 arguments:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modeName: The name of your gamemode
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modeIconPath: The resource path of the background icon of the gamemode window
- [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) iconColor: The color of the icons
- [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) spawnEnemies: If false, default enemy spawning will be disabled
- [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) spawnBosses: If false, default boss spawning will be disabled
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) timed: The run time lenght in minutes, if 0 it will be endless
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) extraReadyCall: Function called at the start of the run

```gdscript
modUtils.addCustomGamemode("yourmod","coolmode","res://mods-unpacked/yourname-modname/coolmode.svg",Color.YELLOW,false,true,5.0,func():print("cool gamemode"))
```

---
## _[Window](https://docs.godotengine.org/en/stable/classes/class_window.html)_ *static* addGameWindow(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), spawnPos: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), size: [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), parent: [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) = Global.gameArea, camera: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)= true, z_index:  [int](https://docs.godotengine.org/en/stable/classes/class_int.html), no_drag: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html))

Creates a game window, can only be called if in the main scene,returns said window

Takes as input 6 argument:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name: The name of the window
- [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) spawnPos: Spawn position
- [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) size: The size of the window
- [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) parent: The parent of the window
- [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) camera: Has a camera
- [int](https://docs.godotengine.org/en/stable/classes/class_int.html) z_index: The z index of the window
- [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) no_drag: If dragging the window is disabled

```gdscript
addGameWindow("debug",100,Vector2(300,300))
```

---

## [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) checkCustomGamemode(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), modeName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))

Returns true if the current gamemode is **modeName** from the mod **modName**

Takes as input 2 arguments:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modeName: The name of your gamemode

```gdscript
checkCustomGamemode("yourmod","coolmode")
```

---
## [PackedScene[]](https://docs.godotengine.org/en/stable/classes/class_packedscene.html) shuffleBosses()

Resets and shuffles the boss queue array, including custom bosses

```gdscript
shuffleBosses()
```

---
## *void* addTitleWindow(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), name:  [String](https://docs.godotengine.org/en/stable/classes/class_string.html) , icon: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) , iconColor: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) , splitWindows: [Array](https://docs.godotengine.org/en/stable/classes/class_array.html))

Adds a title window that will be created whenever the title screen loads, and when pressed will split into the splitWindows array windows

Takes as input 5 argument:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name your mod
-  [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name: The name of the window
- [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) icon: The background icons of the window
- [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) iconColor: The color of the icons
-  [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) splitWindows: The windows the window will split into

```gdscript
addTitleWindow("yourmod","debug",icon_texture,Color.YELLOW,[load("res://mods-unpacked/yourmod/titleWindow.tscn")])
```

---
## TitleWindow createTitleWindow(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), name:  [String](https://docs.godotengine.org/en/stable/classes/class_string.html) , icon: [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) , iconColor: [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) , splitWindows: [Array](https://docs.godotengine.org/en/stable/classes/class_array.html))

Creates a title window, and when pressed will split into the splitWindows array windows, returns a TitleWindow object

Takes as input 5 argument:

- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name your mod
-  [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name: The name of the window
- [Texture2D](https://docs.godotengine.org/en/stable/classes/class_texture2d.html) icon: The background icons of the window
- [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) iconColor: The color of the icons
- [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) splitWindows: The windows the window will split into

```gdscript
createTitleWindow("yourmod","debug",icon_texture,Color.YELLOW,[load("res://mods-unpacked/yourmod/titleWindow.tscn")])
```