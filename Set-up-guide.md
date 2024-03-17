# Set-up guide for modders

## Requirements
**[Gumm](https://github.com/KoBeWi/Godot-Universal-Mod-Manager)** 
- Needed to load and create mods.

**[Game decompiler](https://github.com/bruvzg/gdsdecomp)** 
- The decopiled game will be used as reference to make mods.

**[ModUtils](https://gamebanana.com/mods/500748)** 
- Library the mods in the tutorial will be based off.

**[Godot Engine 4.3 dev](https://godotengine.org/download/archive/4.3-dev4/)** 
- The engine that will be used to see the game code, edit scripts, make custom content and export your assets

## Set up template script

If the download of the template script isn't available, or you want to understand how it works, follow the next steps:

### Create mod class in mod.gd
This class will be the class that is gonna be added with the other autoload scripts.


```gdscript
class YourMod extends Node:
	var gumm
	var modUtils
	var modName:String = "yourmod"
```

The class in gonna need 3 variables:
- A variable to call GUMM_mod.gd functions (gumm)
- A variable to access ModUtils (modUtils)
- A variable that represents the mod internal name (modName)

## Instantiate your class

```gdscript
 func _initialize(scene_tree):
	var spawner = YourMod.new()
	spawner.gumm = self
	scene_tree.root.call_deferred("add_child", spawner)
```
 The class will be instantiated in the root folder of the game.

### Export your assets into pack.pck
> this section can be skipped if your mod doesn't require any asset
 
 ModUtils works based on loading all your assets from a .pck zip and finding them when needed   directly in the Resource folder.

 In your editor, your file structure should look like this:
```
res://modres/yourmod
```
 After putting all your assets inside your folder, you'll need to export your mod folder AND ONLY YOUR MOD FOLDER.

 Export it as "pack.pck" and place it inside the folder of your mod.gd.

 After you're done exporting your assets, you can load them in the ready function of your mod class:
```gdscript
	func _ready():
		ProjectSettings.load_resource_pack(gumm.get_full_path("mod://pack.pck"))
```
> load_resources_pack returns a bool to check if the loading was succesful, you can use that to test it

### Find ModUtils class
 In this final step you'll need to find the ModUtils class, that, depending on the mods hierarchy, will be instantiated before or after your mod.

```gdscript
	func _ready():
		ProjectSettings.load_resource_pack(gumm.get_full_path("mod://pack.pck"))
		get_tree().node_added.connect(on_new_node)
		for i in get_tree().root.get_children():
			if i.name == "OMmodUtils":
				modUtils = i
		if modUtils == null:return
		#only call from here if modUtils existed before this mod
		postReady()
	
	func on_new_node(node:Node):
		if node.name == "OMmodUtils" and modUtils==null:
			modUtils = node
			#only call from here if modUtil is instantiated after this mod
			postReady()
		elif modUtils==null:
			return
	
	func postReady():
		#rest of ready code goes here
```
> Note: postReady works like an extension of the _ready function, but with longers mod lists, if modUtils is not loaded first, postReady might be called after _process, so try to check for such possibility

In the ready function we will check if ModUtils was loaded before this mod, if not, we will see when it's loaded, and after we find the mod, we save it as modUtils for later use, and call the function postReady to run the rest of the ready code

### Documentation
https://github.com/ombrellus/ModUtils/wiki/Documentation

### Guides on how to make various elements
 ~To-do~