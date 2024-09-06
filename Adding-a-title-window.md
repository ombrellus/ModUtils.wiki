There are two different methods to add a title window:
### [addTitleWindow](https://github.com/ombrellus/ModUtils/wiki/Documentation#void-addtitlewindowmodnamestring-name-string--icon-texture2d--iconcolor-color--splitwindows-array):

This method should be only called once when the mod is loaded, and it will create the title window automatically whenever the title is loaded

```gdscript
@onready var modUtils = get_node("/root/ModLoader/ombrellus-modutils")

func _ready():
	modUtils.addTitleWindow("yourmod","debug",icon_texture,Color.YELLOW,[load("res://mods-unpacked/yourmod/titleWindow.tscn")])
```
### [createTitleWindow](https://github.com/ombrellus/ModUtils/wiki/Documentation#titlewindow-createtitlewindowmodnamestring-name-string--icon-texture2d--iconcolor-color--splitwindows-array):

This method needs to be called everytime the title is loaded making the window creation manual, and it will also return a TitleWindow object.

```gdscript
@onready var modUtils = get_node("/root/ModLoader/ombrellus-modutils")

func _ready():
	var window:TitleWindow = modUtils.createTitleWindow("yourmod","debug",icon_texture,Color.YELLOW,[load("res://mods-unpacked/yourmod/titleWindow.tscn")])
```