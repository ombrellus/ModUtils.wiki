## File structure

ModUtils will automatically load and use the files in your mod, so your mod has to respect a constant file structure.

Create a new enemy folder in extensions/src

![Pasted image 20240412173307](https://github.com/ombrellus/ModUtils/assets/51714864/d1d1a356-d45d-4f9e-bdb0-936082e1ab54)

In here, make a folder with the internal name of your enemy.
Inside this new folder you will need 2 neccesary files:
- The enemy scene file named as your enemy internal name
- A curve resource that represents the enemy spawning curve named "curve"

![Pasted image 20240412173644](https://github.com/ombrellus/ModUtils/assets/51714864/a18bc0be-948a-4a4a-a35e-c21af2cfa63a)

## Enemy scene structure

![Pasted image 20240412174021](https://github.com/ombrellus/ModUtils/assets/51714864/6725dc77-fc0f-4d76-80e1-822eb4dd94e1)
> The Triangle scene

The scene root must be in the group "enemy" and must have a script attached 

Script template:
```gdscript
extends Node2D
var args := {
	targetPlayer = null
}
var targetPlayer:Node2D

# coins given on death
var coins := 2
# enemy base
@onready var enemy = $Enemy

var delta := 0.0

var knockbackVel := Vector2.ZERO
var bellowKnockback := Vector2.ZERO
var frozen := false
# velocity multiplier
var drainSpeed := 1.0

func _ready():
	if args.targetPlayer:
		targetPlayer = args.targetPlayer
	else:
		targetPlayer = Global.player
	enemy.spawn()

func _physics_process(delta):
	delta *= Global.timescale
	self.delta = delta

func kill(soft := false):
	if not soft:
		Audio.play(preload("res://src/sounds/enemyDie.ogg"), 0.8, 1.2)
	#for i in 4:
		#Utils.spawn(preload("res://src/particle/enemy_pop/enemy_pop.tscn"), position, get_parent(), {color = line_2d.default_color})
	if Global.options.pEnemyPop:
		Utils.spawn(preload("res://src/particle/enemy_pop/enemy_pop2.tscn"), position, get_parent(), {color = Color(1, 0.792, 0.122)})
	
	Stats.stats.totalEnemiesKilled += 1
	Stats.metaStats.totalEnemiesKilled += 1
	
	queue_free()

func knockback(from:Vector2, power := 1.0, reset := false):
	var new = power*2000.0 * (position - from).normalized()
	knockbackVel = new if reset else knockbackVel + new
	enemy.flash()
```

The enemy scene requires 2 nodes:
- A node that holds the enemy.gd script or a script that extends it, called "Enemy"
- An Area2D node with collision layer of 7 and a collision mask of 5 and 6

![Pasted image 20240412175457](https://github.com/ombrellus/ModUtils/assets/51714864/2520d4e4-7247-4e4b-9e52-d3ccc89ae637)

## Loading the enemy

To load the enemy you just need to use the [addEnemyToPool](https://github.com/ombrellus/ModUtils/wiki/Documentation#voidaddenemytopoolmodnamestring-namestring-weigthfloat) or [addEnemyToPoolDirect](https://github.com/ombrellus/ModUtils/wiki/Documentation#voidaddenemytopooldirectmodnamestring-namestring-weigthfloat) methods of ModUtils.

```gdscript
@onready var modUtils = get_node("/root/ModLoader/ombrellus-modutils")

func _ready():
	modUtils.addEnemyToPool(AUTHORNAME_MODNAME_DIR,"cool_enemy",0.5)
```

[addEnemyToPool](https://github.com/ombrellus/ModUtils/wiki/Documentation#voidaddenemytopoolmodnamestring-namestring-weigthfloat) should only be called once until the game is closed or your mod enemies are removed from the pool with [resetModEnemies](https://github.com/ombrellus/ModUtils/wiki/Documentation#voidresetmodenemiesmodname-string), if you want to load your custom enemy during a run, you can use [addEnemyToPoolDirect](https://github.com/ombrellus/ModUtils/wiki/Documentation#voidaddenemytopooldirectmodnamestring-namestring-weigthfloat).