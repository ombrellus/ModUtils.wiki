## Properties
|Type|Description|
|---|---|
|[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)|customUpgrades|
|[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)|customCharAbility|
|[Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)|customOptions|
|[Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)|customBosses|
|[Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)|customBossQueue|
|[Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)|customEnemies|
|[Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)|customCharacters|
|[Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)|customGamemodes|
|[String[]](https://docs.godotengine.org/en/stable/classes/class_string.html)|customTabs|
|[Window](https://docs.godotengine.org/en/stable/classes/class_window.html)|optionPage|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|gameScene|
## Functions
|Type|Description|
|---|---|
|void|addEnemyToPool(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), name:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), _weigth:[float](https://docs.godotengine.org/en/stable/classes/class_float.html))|
|void|resetModEnemies(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html))|
|void|addBossToPool(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), name:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), possibility:[float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 1.0, amount:[int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 1)|
|void|addBossToQueue(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), name:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), pos:[int](https://docs.godotengine.org/en/stable/classes/class_int.html))|
|void|resetModBosses(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html))|
|void|resetModBossQueue(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html))|
|void|addUpgradesToPool(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), upgrades:[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html))|
|void|addDirectUpgradesToPool(upgrades:[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), shop:[Window](https://docs.godotengine.org/en/stable/classes/class_window.html))|
|void|resetModUpgrades(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))|
|void|addCustomGamemode(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), modeName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), spawnEnemy: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)= true, spawnBosses: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, timed: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)=0.0, extraReadyCall: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html)=func():pass)|
|void|AddCustomCharacter(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),charName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),data:[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html),ability:[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html))|
|void|addCustomCursor(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), name:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), _center:[Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) = [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)(100,100))|
|void|addCustomToggleOption(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),optionMenuName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), page: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), optionInternal:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), startsEnabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)=false, extraActivationCallable: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html)=func(val):pass)|
|void|addCustomToggleOptionDirectToMenu(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),optionMenuName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),page:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), optionInternal:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),startsEnabled:[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)=false, extraActivationCallable:[Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html)=func(val):pass)|
|void|addCustomSliderOption(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),optionMenuName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),page:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), optionInternal:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),sliderSettings:[Vector4](https://docs.godotengine.org/en/stable/classes/class_vector4.html)= [Vector4](https://docs.godotengine.org/en/stable/classes/class_vector4.html)(0,50,25,1), extraActivationCallable:[Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html)=func(val):pass)|
|void|addCustomSliderOptionDirectToMenu(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),optionMenuName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),page:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), optionInternal:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),sliderSettings:[Vector4](https://docs.godotengine.org/en/stable/classes/class_vector4.html) = [Vector4](https://docs.godotengine.org/en/stable/classes/class_vector4.html)(0,50,25,1), extraActivationCallable:[Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html)=func(val):pass)|
|void|addCustomChoiceOption(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),optionMenuName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),page:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), optionInternal:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),choices:[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), defaultChoice:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),extraActivationCallable:[Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html)=func(val):pass|
|void|addCustomChoiceOptionDirectToMenu(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),optionMenuName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),page:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), optionInternal:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),choices:[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), defaultChoice:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),extraActivationCallable:[Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html)=func(val):pass)|
|void|addCustomOptionTab(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))|
|[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)|checkCustomGamemode(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), gamemode: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))|
|[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)|isTitle(node: [Node](https://docs.godotengine.org/en/stable/classes/class_node.html))|
|[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)|isMain(node: [Node](https://docs.godotengine.org/en/stable/classes/class_node.html))|
|[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)|isShop(node: [Node](https://docs.godotengine.org/en/stable/classes/class_node.html))|
|[Window](https://docs.godotengine.org/en/stable/classes/class_window.html)|addGameWindow(name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), rad: [int](https://docs.godotengine.org/en/stable/classes/class_int.html),size:[Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html), parent: [Node](https://docs.godotengine.org/en/stable/classes/class_node.html), camera: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)=true, onTop: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)=true)|
|[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)|addTitleWindow(name:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),pos:[Vector2i](https://docs.godotengine.org/en/stable/classes/class_vector2i.html),buttonArgs={"has"=false,"name"="button"})|
## Signals
|Args|Name|
|---|---|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|onTitle|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|onMain|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|onShop|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|onOptions|
|void|onEscape|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|enemySpawned|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|bossSpawned|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|coinSpawned|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|tokenSpawned|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|enemyDied|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|bossDied|
|[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)|itemBought|
|[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)|upgradeBought|
|PackedScene[]|bossQueueUpdated|

# Properties description

## [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) customUpgrades
Holds the various modded upgrades data
> To-Do Dictionary structure

***

## [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) customCharAbility
Holds the various abilities data of modded characters
> To-Do Dictionary structure

***

## [Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) customOptions
Holds the various modded options data
> To-Do Dictionary structure

***

## [Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) customBosses
Holds the various modded bosses data
> To-Do Dictionary structure

***

## [Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) customBossQueue
Holds the modded boss queue data
> To-Do Dictionary structure

***

## [Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) customEnemies
Holds the various modded enemies data
> To-Do Dictionary structure

***

## [Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) customCharacters
Holds the various modded characters data

``

***

## [Dictionary[]](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) customGamemodes
Holds the various modded gamemodes data

- **mod** = Your mod name
- **name** = Gamemode name
- **call** = Extra callback that runs at the start of the game
- **enemy** = If enemy spawning is enabled
- **boss** = If boss spawning is enabled
- **timer** = How long run lasts, leave as 0.0 for endless


***
## [String[]](https://docs.godotengine.org/en/stable/classes/class_string.html) customTabs
Holds the various custom tabs' names 

***

## [Window](https://docs.godotengine.org/en/stable/classes/class_window.html) optionPage
Stores the option window

***

## [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) gameScene
Stores the main scene

***

# Methods description

## *void* addEnemyToPool(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), _weigth: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))
Adds custom enemy from the pool of enemies that can be spawned in game, should be called in ready/postReady

Loads 2 files:
- modres/Modname/enemies/Enemyname/**Enemyname.scn**: Enemy scene
- modres/Modname/enemies/Enemyname/**curve.tres**: Enemy spawn curve

Takes as input 3 arguments:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name: The internal name of your enemy
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) _weigth: the possibility of it spawning (between 0.0-1.0)

```gdscript
modUtils.addEnemyToPool("yourmod", "shooter",0.8)
```

***

## *void* resetModEnemies(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html))
Removes all enemies from a certain mod from being added in the game enemy pool

Takes as input 1 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
```gdscript
modUtils.resetModEnemies("yourmod")
```

***

## *void* addBossToPool(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), name:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), possibility:[float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 1.0, amount:[int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 1)
Adds your custom boss to the possible boss pool after the boss queue gets shuffled, should be called in ready/postReady

Loads 1 file:
- modres/Modname/bosses/Bossname/**Bossname.scn**: Boss scene

Takes as input 4 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name: The name of your boss
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) possibility: The chance of your boss to be added in the shuffled queue (0.0-1.0)
- [int](https://docs.godotengine.org/en/stable/classes/class_int.html) amount: How many times your boss appears in the shuffled boss queue

```gdscript
modUtils.addBossToPool("yourmod","the_boss",0.7,2)
```

***

## *void* addBossToQueue(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), name:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), pos:[int](https://docs.godotengine.org/en/stable/classes/class_int.html))
Adds your custom boss to the boss pool in a certain position, should be called in ready/postReady

Loads 1 file:
- modres/Modname/bosses/Bossname/**Bossname.scn**: Boss scene

Takes as input 3 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name: The name of your boss
- [int](https://docs.godotengine.org/en/stable/classes/class_int.html) pos: The position in the queue

```gdscript
modUtils.addBossToQueue("yourmod","the_boss",3)
```

***

## *void* resetModBosses(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html))
Removes all Bosses from a certain mod from being added in the shuffled boss queue

Takes as input 1 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
```gdscript
modUtils.resetModBosses("yourmod")
```

***

## *void* resetModBossQueue(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html))
Removes all Bosses from a certain mod from being added in the boss queue

Takes as input 1 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
```gdscript
modUtils.resetModBossQueue("yourmod")
```

***

## *void* addUpgradesToPool(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), upgrades:[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html))
Adds your custom upgrades to the upgrades pool, should be called in ready/postReady

Takes as input 2 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) upgrades: The data of your upgrades

```gdscript
modUtils.addUpgradesToPool("yourmod",data)
```

***

## *void* addDirectUpgradesToPool(upgrades:[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), shop:[Window](https://docs.godotengine.org/en/stable/classes/class_window.html))
> Deprecated

Adds your custom upgrades to the upgrades pool directly, needs to be called when the shop loads

Takes as input 2 argument:
- [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) upgrades: The data of your upgrades
- [Window](https://docs.godotengine.org/en/stable/classes/class_window.html) shop: The shop window

```gdscript
modUtils.addDirectUpgradesToPool(data,Global.shop)
```

***

## *void* resetModUpgrades(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html))
Removes all upgrades of a certain mod from being added in the shop pool

Takes as input 1 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
```gdscript
modUtils.resetModUpgrades("yourmod")
```

***

## *void* addCustomGamemode(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), modeName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), spawnEnemy: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)= true, spawnBosses: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) = true, timed: [float](https://docs.godotengine.org/en/stable/classes/class_float.html)=0.0, extraReadyCall: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html)=func():pass)
Adds a custom gamemode that can be accessible from the new run title window

Takes as input 6 arguments:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modeName: The name of your gamemode
- [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) spawnEnemy: Check if enemy spawning is enabled
- [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) spawnBosses: Check if boss spawning is enabled
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) timed: How long the run lasts in minutes, leave as 0.0 if endless
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) extraReadyCall: Callback that runs when game starts
```gdscript
modUtils.addCustomGamemode("yourmod","gamemode",false,true,5.0,func():print("game started"))
```

***

## *void* addCustomCharacter(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),data:[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html),ability:[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html))
Adds your custom character into the character selection menu, should be called in ready/postReady

Loads 4 files:
- modres/Modname/characters/Charactername/**Charactername.scn**: Character behavior scene
- modres/Modname/characters/Charactername/**curve.tres**: Character spawn curve
- modres/Modname/characters/Charactername/**top.svg or top.png**: Character top sprite
- modres/Modname/characters/Charactername/**back.svg or back.png**: Character back sprite

Takes as input 3 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) data: The data of your character
- [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) ability: The data of your character's ability

```gdscript
modUtils.AddCustomCharacter("yourmod",myCharacter,charAbility)
```

***

## *void* addCustomCursor(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), name:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), _center:[Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) = [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html)(100,100))
Adds your custom cursor into the custom cursor menu, should be called in ready/postReady

Loads 1 files:
- modres/Modname/cursors/**CursorName.png**: Cursor image

Takes as input 3 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name: The name of your cursor
- [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) _center: The center of your cursor

```gdscript
modUtils.AddCustomCursor("yourmod","cursor_name",Vector2(50,50))
```

***

## *void* addCustomToggleOption(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),optionMenuName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),page: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), optionInternal: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),startsEnabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)=false, tip: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), extraActivationCallable: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html)=func(val):pass)
Adds a custom toggle option into the desired option page, the value it changes will be automatically saved and can be accessed from Global.options[option name], should be called in ready/postReady

Takes as input 7 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) optionMenuName: The visual name of your option
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) optionInternal: The internal name of your option
- [String](https://docs.godotengine.org/en/stable/classes/class_vector2.html) page: The page the options should be in
- [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) startsEnabled: pretty self explanatory
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) tip: The option tooltip, leave it as "." to show the mod internal name
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) extraActivationCallable: The callable that gets executed when the option is updated
```gdscript
modUtils.addCustomToggleOption("yourmod","Test option","general","testOption",true,"tooltip",func(val):
print("touched"))
```

***

## *void* addCustomToggleOptionDirectToMenu(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),optionMenuName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),page: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), optionInternal: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),startsEnabled: [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)=false, tip: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), extraActivationCallable: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html)=func(val):pass)
Adds a custom toggle option into the desired option page directly, the value it changes will be automatically saved and can be accessed from Global.options[option name], should be called when option window is loaded

Takes as input 7 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) optionMenuName: The visual name of your option
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) optionInternal: The internal name of your option
- [String](https://docs.godotengine.org/en/stable/classes/class_vector2.html) page: The page the options should be in
- [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) startsEnabled: pretty self explanatory
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) tip: The option tooltip, leave it as "." to show the mod internal name
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) extraActivationCallable: The callable that gets executed when the option is updated
```gdscript
modUtils.addCustomToggleOptionDirectToMenu("yourmod","Test option","general","testOption",true,"tooltip",func(val):
print("touched"))
```

***

## *void* addCustomSliderOption(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),optionMenuName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),page: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), optionInternal: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),sliderSettings: [Vector4](https://docs.godotengine.org/en/stable/classes/class_vector4.html)= [Vector4](https://docs.godotengine.org/en/stable/classes/class_vector4.html)(0,50,25,1), tip: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),extraActivationCallable: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html)=func(val):pass)
Adds a custom slider option into the desired option page, the value it changes will be automatically saved and can be accessed from Global.options[option name], should be called in ready/postReady

Takes as input 7 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) optionMenuName: The visual name of your option
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) optionInternal: The internal name of your option
- [String](https://docs.godotengine.org/en/stable/classes/class_vector2.html) page: The page the options should be in
- [Vector4](https://docs.godotengine.org/en/stable/classes/class_vector4.html) sliderSettings: The settings of the slider (x = min value, y = max value, z = default value, w = step)
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) tip: The option tooltip, leave it as "." to show the mod internal name
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) extraActivationCallable: The callable that gets executed when the option is updated
```gdscript
modUtils.addCustomSliderOption("yourmod","Test option","general","testOption",Vector4(0,80,40,1),"tooltip",func(val):
print("touched"))
```

***

## *void* addCustomSliderOptionDirectToMenu(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),optionMenuName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),page: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), optionInternal: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),sliderSettings: [Vector4](https://docs.godotengine.org/en/stable/classes/class_vector4.html)= [Vector4](https://docs.godotengine.org/en/stable/classes/class_vector4.html)(0,50,25,1), tip: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),extraActivationCallable: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html)=func(val):pass)
Adds a custom slider option into the desired option page directly, the value it changes will be automatically saved and can be accessed from Global.options[option name], should be called when option window is loaded

Takes as input 7 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) optionMenuName: The visual name of your option
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) optionInternal: The internal name of your option
- [String](https://docs.godotengine.org/en/stable/classes/class_vector2.html) page: The page the options should be in
- [Vector4](https://docs.godotengine.org/en/stable/classes/class_vector4.html) sliderSettings: The settings of the slider (x = min value, y = max value, z = default value, w = step)
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) tip: The option tooltip, leave it as "." to show the mod internal name
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) extraActivationCallable: The callable that gets executed when the option is updated
```gdscript
modUtils.addCustomSliderOptionDirectToMenu("yourmod","Test option","general","testOption",Vector4(0,80,40,1),"tooltip",func(val):
print("touched"))
```

***

## *void* addCustomChoiceOption(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),optionMenuName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),page: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), optionInternal: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),choices: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), defaultChoice: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), tip: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),extraActivationCallable: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html)=func(val):pass)
Adds a custom choice option into the desired option page, the value it changes will be automatically saved and can be accessed from Global.options[option name], should be called in ready/postReady

Takes as input 8 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) optionMenuName: The visual name of your option
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) optionInternal: The internal name of your option
- [String](https://docs.godotengine.org/en/stable/classes/class_vector2.html) page: The page the options should be in
- [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) choices: The list of possible choices ("internal name" = "Visible name")
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) defaultChoice: The default choice
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) tip: The option tooltip, leave it as "." to show the mod internal name
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) extraActivationCallable: The callable that gets executed when the option is updated
```gdscript
modUtils.addCustomChoiceOption("yourmod","Choice Test option","general","choiceTestOption",{"worst"="Worst :(" ,"default" = "Default","cool" = "So cool"},"default","tooltip",func(val): 
print("touched"))
```

***

## *void* addCustomChoiceOptionDirectToMenu(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),optionMenuName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),page: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), optionInternal: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),choices: [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), defaultChoice: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),tip: [String](https://docs.godotengine.org/en/stable/classes/class_string.html),extraActivationCallable: [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html)=func(val):pass)
Adds a custom choice option into the desired option page directly, the value it changes will be automatically saved and can be accessed from Global.options[option name], should be called when option window is loaded

Takes as input 8 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) optionMenuName: The visual name of your option
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) optionInternal: The internal name of your option
- [String](https://docs.godotengine.org/en/stable/classes/class_vector2.html) page: The page the options should be in
- [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) choices: The list of possible choices ("internal name" = "Visible name")
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) defaultChoice: The default choice
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) tip: The option tooltip, leave it as "." to show the mod internal name
- [Callable](https://docs.godotengine.org/en/stable/classes/class_callable.html) extraActivationCallable: The callable that gets executed when the option is updated
```gdscript
modUtils.addCustomChoiceOptionDirectToMenu("yourmod","Choice Test option","general","choiceTestOption",{"worst"="Worst :(" ,"default" = "Default","cool" = "So cool"},"default","tooltip",func(val): 
print("touched"))
```

***

## **void** addCustomOptionTab(name:[String](https://docs.godotengine.org/en/stable/classes/class_string.html))
Adds a custom tab into the option menu, should be called in ready/postReady

takes as input 1 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name: The name of the tab
```gdscript
modUtils.addCustomOptionTab("test")
```

***

## *[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)* checkCustomGamemode(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), gamemode: [String](https://docs.godotengine.org/en/stable/classes/class_string.html))
Checks if a custom gamemode is currenly selected, returns bool

Takes as input 2 argument:
-[String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
-[String](https://docs.godotengine.org/en/stable/classes/class_string.html) gamemode: The name of the gamemode
```gdscript
modUtils.checkCustomGamemode("yourmod","test_gamemode")
```

***

## *[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)* isTitle(node:[Node](https://docs.godotengine.org/en/stable/classes/class_node.html))
Checks if a node is the title, returns bool

Takes as input 1 argument:
- [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) node: The node
```gdscript
modUtils.isTitle(node)
```

***

## *[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)* isMain(node:[Node](https://docs.godotengine.org/en/stable/classes/class_node.html))
Checks if a node is the game scene (main), returns bool

Takes as input 1 argument:
- [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) node: The node
```gdscript
modUtils.isMain(node)
```

***

## *[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)* isShop(node:[Node](https://docs.godotengine.org/en/stable/classes/class_node.html))
Checks if a node is the shop, returns bool

Takes as input 1 argument:
- [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) node: The node
```gdscript
modUtils.isShop(node)
```

***

## *[Window](https://docs.godotengine.org/en/stable/classes/class_window.html)* addGameWindow(name:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),rad:[int](https://docs.godotengine.org/en/stable/classes/class_int.html),size:[Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html),parent:[Node](https://docs.godotengine.org/en/stable/classes/class_node.html) = Global.gameArea,camera:[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)=true,onTop:[bool](https://docs.godotengine.org/en/stable/classes/class_bool.html)=true)
Creates a game window, can only be called if in the main scene,returns said window

Takes as input 6 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name: The name of the window
- [int](https://docs.godotengine.org/en/stable/classes/class_int.html) rad: Possible spawning radius
- [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) size: The size of the window
- [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) parent: The parent of the window
- [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) camera: Has a camera
- [bool](https://docs.godotengine.org/en/stable/classes/class_bool.html) onTop: Is on top
```gdscript
modUtils.addGameWindow("debug",100,Vector2(300,300))
```

***

## *[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)* addTitleWindow(name:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),pos:[Vector2i](https://docs.godotengine.org/en/stable/classes/class_vector2i.html),buttonArgs={"has"=false,"name"="button"})
Creates a title window, can only be called if in the title scene, returns a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) with the structure {"window" = The window object, "button"= The button object}

Takes as input 3 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name: The name of the window
- [Vector2](https://docs.godotengine.org/en/stable/classes/class_vector2.html) pos: The position of the window
- [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) buttonArgs: Dictionary with structure {"has"= if true, create button, "name" = name of the button}

```gdscript
modUtils.addTitleWindow("debug",Vector2(100,200),{"has"=true,"name"="test"})
```

***