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
|void|resetModUpgrades(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html))|
|void|AddCustomCharacter(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),charName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),data:[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html),ability:[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html))|
|void|addCustomCursor(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), name:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), _center:Vector2 = Vector2(100,100)|
|void|addCustomToggleOption(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),optionMenuName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),page:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), optionInternal:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),startsEnabled:bool=false, extraActivationCallable:Callable=func(val):pass)|
|void|addCustomToggleOptionDirectToMenu(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),optionMenuName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),page:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), optionInternal:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),startsEnabled:bool=false, extraActivationCallable:Callable=func(val):pass)|
|void|addCustomSliderOption(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),optionMenuName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),page:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), optionInternal:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),sliderSettings:Vector4= Vector4(0,50,25,1), extraActivationCallable:Callable=func(val):pass)|
|void|addCustomSliderOptionDirectToMenu(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),optionMenuName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),page:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), optionInternal:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),sliderSettings:Vector4 = Vector4(0,50,25,1), extraActivationCallable:Callable=func(val):pass)|
|void|addCustomChoiceOption(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),optionMenuName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),page:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), optionInternal:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),choices:[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), defaultChoice:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),extraActivationCallable:Callable=func(val):pass|
|void|addCustomChoiceOptionDirectToMenu(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),optionMenuName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),page:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), optionInternal:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),choices:[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), defaultChoice:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),extraActivationCallable:Callable=func(val):pass)|
|bool|isTitle(node:[Node](https://docs.godotengine.org/en/stable/classes/class_node.html))|
|bool|isMain(node:[Node](https://docs.godotengine.org/en/stable/classes/class_node.html))|
|bool|isShop(node:[Node](https://docs.godotengine.org/en/stable/classes/class_node.html))|
|[Window](https://docs.godotengine.org/en/stable/classes/class_window.html)|addGameWindow(name:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),rad:[int](https://docs.godotengine.org/en/stable/classes/class_int.html),size:Vector2,parent:[Node](https://docs.godotengine.org/en/stable/classes/class_node.html),camera:bool=true,onTop:bool=true)|
|[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)|addTitleWindow(name:StringName,pos:Vector2i,buttonArgs={"has"=false,"name"="button"})|
## Signals
|Args|Name|
|---|---|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|onTitle|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|onMain|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|onShop|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|onOptions|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|enemySpawned|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|bossSpawned|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|coinSpawned|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|tokenSpawned|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|enemyDied|
|[Node](https://docs.godotengine.org/en/stable/classes/class_node.html)|bossDied|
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
> To-Do Dictionary structure

***

## [Window](https://docs.godotengine.org/en/stable/classes/class_window.html) optionPage
Stores the option window

***

### [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) gameScene
Stores the main scene

***

# Methods description

### *void* addEnemyToPool(modName: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), name: [String](https://docs.godotengine.org/en/stable/classes/class_string.html), _weigth: [float](https://docs.godotengine.org/en/stable/classes/class_float.html))
Adds custom enemy from the pool of enemies that can be spawned in game, should be called in ready/postReady

Loads 2 files:
- Modres/Modname/Enemies/Enemyname/**Enemyname.scn**: Enemy scene
- Modres/Modname/Enemies/Enemyname/**curve.tres**: Enemy spawn curve

Takes as input 3 arguments:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name: The internal name of your enemy
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) _weigth: the possibility of it spawning (between 0.0-1.0)

```gdscript
modUtils.addEnemyToPool("yourmod", "shooter",0.8)
```

***

### *void* resetModEnemies(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html))
Removes all enemies from a certain mod from being added in the game enemy pool

Takes as input 1 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
```gdscript
modUtils.resetModEnemies("yourmod")
```

***

### *void* addBossToPool(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), name:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), possibility:[float](https://docs.godotengine.org/en/stable/classes/class_float.html) = 1.0, amount:[int](https://docs.godotengine.org/en/stable/classes/class_int.html) = 1)
Adds your custom boss to the possible boss pool after the boss queue gets shuffled, should be called in ready/postReady

Loads 1 file:
- Modres/Modname/Bosses/Bossname/**Bossname.scn**: Boss scene

Takes as input 4 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name: The name of your boss
- [float](https://docs.godotengine.org/en/stable/classes/class_float.html) possibility: The chance of your boss to be added in the shuffled queue (0.0-1.0)
- [int](https://docs.godotengine.org/en/stable/classes/class_int.html) amount: How many times your boss appears in the shuffled boss queue

```gdscript
modUtils.addBossToPool("yourmod","the_boss",0.7,2)
```

***

### *void* addBossToQueue(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), name:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), pos:[int](https://docs.godotengine.org/en/stable/classes/class_int.html))
Adds your custom boss to the boss pool in a certain position, should be called in ready/postReady

Loads 1 file:
- Modres/Modname/Bosses/Bossname/**Bossname.scn**: Boss scene

Takes as input 3 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) name: The name of your boss
- [int](https://docs.godotengine.org/en/stable/classes/class_int.html) pos: The position in the queue

```gdscript
modUtils.addBossToQueue("yourmod","the_boss",3)
```

***

### *void* resetModBosses(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html))
Removes all Bosses from a certain mod from being added in the shuffled boss queue

Takes as input 1 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
```gdscript
modUtils.resetModBosses("yourmod")
```

***

### *void* resetModBossQueue(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html))
Removes all Bosses from a certain mod from being added in the boss queue

Takes as input 1 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
```gdscript
modUtils.resetModBossQueue("yourmod")
```

***

### *void* addUpgradesToPool(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html), upgrades:[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html))
Adds your custom upgrades to the upgrades pool, should be called in ready/postReady

Takes as input 2 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) upgrades: The data of your upgrades

```gdscript
modUtils.addUpgradesToPool("yourmod",data)
```

***

### *void* addDirectUpgradesToPool(upgrades:[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html), shop:[Window](https://docs.godotengine.org/en/stable/classes/class_window.html))
> Deprecated

Adds your custom upgrades to the upgrades pool directly, needs to be called when the shop loads

Takes as input 2 argument:
- [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) upgrades: The data of your upgrades
- [Window](https://docs.godotengine.org/en/stable/classes/class_window.html) shop: The shop window

```gdscript
modUtils.addDirectUpgradesToPool(data,Global.shop)
```

***

### *void* resetModUpgrades(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html))
Removes all upgrades of a certain mod from being added in the shop pool

Takes as input 1 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
```gdscript
modUtils.resetModUpgrades("yourmod")
```

***

### *void* addCustomCharacter(modName:[String](https://docs.godotengine.org/en/stable/classes/class_string.html),data:[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html),ability:[Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html))
Adds your custom character into the character selection menu, should be called in ready/postReady

Loads 4 files:
- Modres/Modname/Characters/Charactername/**Charactername.scn**: Character behavior scene
- Modres/Modname/Characters/Charactername/**curve.tres**: Character spawn curve
- Modres/Modname/Characters/Charactername/**top.svg or top.png**: Character top sprite
- Modres/Modname/Characters/Charactername/**back.svg or back.png**: Character back sprite

Takes as input 3 argument:
- [String](https://docs.godotengine.org/en/stable/classes/class_string.html) modName: The name of your mod
- [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) data: The data of your character
- [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) ability: The data of your character's ability

```gdscript
modUtils.AddCustomCharacter("yourmod",myCharacter,charAbility)
```