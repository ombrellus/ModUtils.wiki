## Item data dictionary

In order to load your custom item into the shop you just need a simple dictionary with the data of the item:
```gdscript
var customItems = {
	cool_item = {
		action = false,
		actionTrigger = (func():
			print("action activated")
			),
		internalName = "cool_item",
		name = (func()->Array:
			return ["cool item"]
			),
		icon = (func()->Array:
			return [preload("icon path")]
			),
		priceType = 0,
		challenge = true,
		challengeCost = 1.4,
		reset = (func():
			Global.cool_item = 0
			),
		value = (func(): 
			return Global.cool_item
			),
		price = (func(): 
			var total := 0
			for d in Players.details:
				#total += round(pow((Global.cool_item+1), 1.25) * 24.0) * Players.charData[d.char].priceScale
				total += round((10 + pow(2, 1.8*pow(Global.cool_item, 0.5) + 3.0)) * Players.charData[d.char].priceScale)
			return total
			),
		buy = (func():
			Global.cool_item += 1
			),
		weight = 0.13,
		_weight = 0.13,
		baseWeight = 0.13,
	}
}
```
Go [here](https://github.com/ombrellus/ModUtils/wiki/Documentation#dictionarycustomupgrades) for a description of every field.
## Items in challenge mode

In order for items to work in challenge mode, your item variable must be located in the global.gd script by extending it, and the name of the variable must be equal to the internal name of the upgrade.
If your item isn't getting added in the challenge mode, you can use a variable from your mod_main.
## Loading the item

To add the item in the item pool you just need to use the [addItemsToPool](https://github.com/ombrellus/ModUtils/wiki/Documentation#voidadditemstopoolmodname-string-upgrades-dictionary)method.

```gdscript
@onready var modUtils = get_node("/root/ModLoader/ombrellus-modutils")

func _ready():
	modUtils.addItemsToPool(AUTHORNAME_MODNAME_DIR,customItems)
```

[addItemsToPool](https://github.com/ombrellus/ModUtils/wiki/Documentation#voidadditemstopoolmodname-string-upgrades-dictionary) should only be called once until the game is closed.