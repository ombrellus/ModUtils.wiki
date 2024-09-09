## Currency data dictionary

In order to add your custom currenct into the shop you just need a simple dictionary with the data of the currency:

```gdscript
var testVariable:int = 120

var testCoins:=
{
	color = Color.AQUAMARINE,
	name = "Test coins",
	show = true,
	shop = false,
	icon = preload("res://src/ui/shop/bubble.svg"),
	check = func():return testVariable,
	use = func(amount): testVariable -= amount,
	reset = func(): testVariable = 0
}
```
Go [here](https://github.com/ombrellus/ModUtils/wiki/Documentation#dictionarycustomcurrencies) for a description of every field.
## Loading and adding items

To load your currency you just need to use the [addCustomCurrency](https://github.com/ombrellus/ModUtils/wiki/Documentation#intaddcustomcurrencymodname-string-data-dictionary) method, and use the returned currency id to load the items that use the custom currency.

```gdscript
@onready var modUtils = get_node("/root/ModLoader/ombrellus-modutils")

func _ready():
	var currency:int = modUtils.addCustomCurrency(AUTHORNAME_MODNAME_DIR, testCoins)
	modUtils.addItemsToPool(AUTHORNAME_MODNAME_DIR, testUpgrades, currency)
```

[addCustomCurrency](https://github.com/ombrellus/ModUtils/wiki/Documentation#intaddcustomcurrencymodname-string-data-dictionary) should only be called once until the game is closed.
## Custom shop

To create a custom shop you just need to set the shop field in your currency data as true, this will create a unique shop when the currency is loaded.

To add items into a custom shop item pool, instead of using [addItemsToPool](https://github.com/ombrellus/ModUtils/wiki/Documentation#voidadditemstopoolmodname-string-upgrades-dictionary), you need to use [addItemsToCustomShop](https://github.com/ombrellus/ModUtils/wiki/Documentation#voidadditemstocustomshopmodname-string-upgrades-dictionary-currencyid-int-upgradescurrency-int---1), using the currency id to indicate what shop the items need to be added to.

```gdscript
@onready var modUtils = get_node("/root/ModLoader/ombrellus-modutils")

func _ready():
	var currency:int = modUtils.addCustomCurrency(AUTHORNAME_MODNAME_DIR, testCoins)
	modUtils.addItemsToCustomShop(AUTHORNAME_MODNAME_DIR, testUpgrades, currency, currency)
```

> [!NOTE] 
> Items in a custom shop aren't forced to use the shop currency, and can use any type, including built in coins and custom currencies
