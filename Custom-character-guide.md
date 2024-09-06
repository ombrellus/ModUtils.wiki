## File structure

ModUtils will automatically load and use the files in your mod, so your mod has to respect a constant file structure.

Create a new character folder in extensions/src

![Pasted image 20240906160016](https://github.com/user-attachments/assets/7c2ffec5-ba16-4523-b989-0358a293b9c1)

In here, make a folder with the internal name of your character. Inside this new folder you will need 4 neccesary files:

- The character scene file named as your character internal name
- A curve resource that represents the character spawning curve named "curve"
- The back sprite of the character called "back"
- The top sprite of the character called "top"

![Pasted image 20240906160339](https://github.com/user-attachments/assets/fff9be0a-1d1a-456d-8c02-d80b8b6fa604)
## Character scene structure

![Pasted image 20240906160828](https://github.com/user-attachments/assets/df062a12-0bc1-461b-a9aa-e16857fa9173)

> [!NOTE]
> The character template scene

The scene root must have a script attached
Script template:
```gdscript
extends Node2D

var root:Node2D
@onready var canvas = $canvas
@onready var flash_canvas = $flashCanvas
@onready var char_bg = $canvas/charBG
@onready var char_fg = $canvas/charFG
@onready var char_flash_bg = $flashCanvas/charFlashBG
@onready var char_flash_fg = $flashCanvas/charFlashFG

@onready var Bullet = preload("res://src/element/bullet/bullet.tscn")

@onready var mod = get_node("/root/ModLoader/yourname-modname")

var shootTimer = 0.0

func init():
	pass

func _ready():
	#canvas.draw.connect(draw)
	#flash_canvas.draw.connect(draw)
	updateChar()

func updateChar():
	#sprite.modulate = root.color
	#char_bg.modulate = root.bgColor
	#canvas.queue_redraw()
	#flash_canvas.queue_redraw()
	pass

func updateAttack(delta):
	shootTimer -= 1.0 * delta
	if shootTimer <= 0.0 and root.shooting > 0.0:
		#shootTimer = 1.0 / (0.36 * (Global.fireRate - 1.0 * Global.multiShot) + (1.0 / 0.4))
		#shootTimer = 1.0 / (0.36 * (Global.fireRate) + (1.0 / 0.4))
		if Global.torrentActive:
			shootTimer = 0.2 - 0.1 * TorCurve.smoothCorner(Global.fireRate/15.0, 1.0, 1.0, 4.0)
		else:
			shootTimer = 0.95 / (0.3 * pow(Global.fireRate, 1.15) + (1.0 / 0.4))
			shootTimer *= 1.0 + (0.33 * pow(Global.multiShot + Global.multiShotExtra, 0.75))
		
		var count := float(Global.multiShot + Global.multiShotExtra) + 1.0
		var spread = min(TAU, (0.8*(count-0.66)) * TAU / 32.0)
		
		Audio.play(preload("res://src/sounds/shoot2.ogg"), 0.8, 1.2)
		for i in count:
			var a = 0.0
			if count > 1:
				a = ((i) / (count - 1.0)) - 0.5
			var angle2 = root.aimAngle.rotated(a * spread)
			Utils.spawn(Bullet, root.position, root.get_parent(), {angle = angle2})
			Stats.stats.totalBulletsFired += 1
			Stats.metaStats.totalBulletsFired += 1
		

func updateMove(delta):
	root.velocity = Utils.lexp(root.velocity, root.moveDir * root.max_speed, 20.0 * delta)

#func draw():
	#if not (Global.save.specialFace and Global.options.showFace):
		#canvas.draw_circle(Vector2.ZERO, 16.0, root.bgColor)
		#canvas.draw_arc(Vector2.ZERO, 16.0, 0.0, TAU, 30, Color.BLACK, 10.0, true)
		#canvas.draw_arc(Vector2.ZERO, 16.0, 0.0, TAU, 30, root.color, 3.3, true)
```
## Character data

In order to load your character, you first have to define your character data and it's ability, the character and ability data is enstablished with a dictionary in your mod_main.
### Character dictionary:

```gdscript
var coolAbilityCount:int = 0

var myCharacter:Dictionary ={
		internalName = "cool_character",
		displayName = "Cool",
		ability_name = "Cool ability",
		ability_icon = preload("res://src/player/bubbleBig.png"),
		useAbility = Callable(useAbilityFunction),
		abilityCooldown = func(delta):
			Global.abilityCooldown -= 1.0/(25.0 - TorCurve.smoothCorner(max(1, coolAbilityCount), 19.0, 1.8, 2.8)) * delta,
		wallShrinkSpeed = 1,
		wallResistance = 1,
		priceScale = 1.0,
		shopOverrides = {},
		# leave blank
		skins = [""],
		baseWealth = 0,
		spritesExtension = ".svg",
		unlocked = true,
	}
```
Go [here](https://github.com/ombrellus/ModUtils/wiki/Documentation#dictionarycustomcharacters) for a description of every field.

useAbility function:

```gdscript
func useAbilityFunction(abilityNum, player):
	if coolAbilityCount > 0:
		if Global.escaped:
			return
		if (Global.abilityCooldown > 0.0 and Global.refreshStack <= 0):
			return
		var time:float = 140.0
		Global.abilityTimer = time
		Global.abilityCooldown = 1.0
		Global.curAbility = abilityNum
		Global.main.useAbility(abilityNum)
```
### Character dictionary:

In order to have your character ability to show in the shop it needs a data dictionary as well:

```gdscript
var charAbility:Dictionary={
		internalName = "cool",
		name = (func()->Array:
			return ["Cool ability"]
			),
		icon = (func()->Array:
			return [load("res://src/player/bubbleBig.png")]
			),
		priceType = 1,
		value = (func():
			return coolAbilityCount
			),
		price = (func(): 
			return (coolAbilityCount+1)
			),
		buy = (func():
			coolAbilityCount += 1
			Global.abilityCount += 1
			Global.usableAbilityCount += 1
			),
		description = (func():
			var list = [
				"1",
				"2",
				"3"
			]
			if coolAbilityCount < list.size():
				return list[coolAbilityCount]
			return ""
			),
		weight = 1.0,
		_weight = 1.0
	}
```
Go [here](https://github.com/ombrellus/ModUtils/wiki/Documentation#dictionarycustomcharability) for a description of every field.
## Loading the character

To load the character you just need to use the [addCustomCharacter](https://github.com/ombrellus/ModUtils/wiki/Documentation#intaddcustomcharactermodname-stringdatadictionaryability-dictionary) method.

```gdscript
@onready var modUtils = get_node("/root/ModLoader/ombrellus-modutils")
var charId:int

func _ready():
	charId = modUtils.addCustomCharacter(AUTHORNAME_MODNAME_DIR,myCharacter,charAbility)
```

 [addCustomCharacter](https://github.com/ombrellus/ModUtils/wiki/Documentation#intaddcustomcharactermodname-stringdatadictionaryability-dictionary) should only be called once until the game is closed.