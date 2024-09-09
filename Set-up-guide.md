## Add dependencies

Add ombrellus-modutils as a dependency in your mod manifest.json

```json
{
	"name": "yourmod",
	"namespace": "you",
	"version_number": "1.0.0",
	"description": "Your modddddd",
	"website_url": "",
	"dependencies": ["ombrellus-modutils"],
	"extra": {
		"godot": {
			"authors": ["you"],
			"tags": ["tag"],
			"description_rich": "",
			"optional_dependencies": [],
			"load_before": [],
			"incompatibilities": [],
			"compatible_mod_loader_version": ["6.2.0"],
			"compatible_game_version": ["3.2.0"],
			"config_schema": {}
		}
	}
}

```

## Add ModUtils variable

```gdscript
@onready var modUtils = get_node("/root/ModLoader/ombrellus-modutils")
```

pretty self explanatory idk it's the first time i do something like this

## Other resources

Documentation: https://github.com/ombrellus/ModUtils/wiki/Documentation

Other guides:
* [Custom enemy](https://github.com/ombrellus/ModUtils/wiki/Custom-enemy-guide)
* [Custom character](https://github.com/ombrellus/ModUtils/wiki/Custom-character-guide)
* [Custom item](https://github.com/ombrellus/ModUtils/wiki/Custom-item-guide)
* [Custom currency and shop](https://github.com/ombrellus/ModUtils/wiki/Custom-currency-and-shop)
* [Title window](https://github.com/ombrellus/ModUtils/wiki/Adding-a-title-window)