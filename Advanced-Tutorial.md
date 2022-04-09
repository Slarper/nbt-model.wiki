If you think the models is not enough, don't worry, **this mod support for loading extra models through a resource pack.**

First of all, you need a resource pack ([how to make a resource pack](https://minecraft.fandom.com/wiki/Tutorials/Creating_a_resource_pack))

Assuming we have a resource pack like this :

```
<resource pack>
├ pack.mcmeta
├ assets
	├ <your namespace>
		├ models
		│	├ item
		│		├ freezehand.json
		├ textures
			├ item
				├ freezehand.png
```

The problem is that how to load your model `item/freezehand.json` (the model path is always rooted in `models` folder) to the game?

Let's add `nbtmodel/extra/models.json` to `assets` folder like this:

```
<resource pack>
├ pack.mcmeta
├ assets
	├ <your namespace>
	│	├ models
	│	│	├ item
	│	│		├ freezehand.json
	│	├ textures
	│		├ item
	│			├ freezehand.png
	├ nbtmodel
		├ extra
			├ models.json
```

`models.json` :

```json
{
    "models":[
        "<your namespace>:item/freezehand"
    ]
}
```

Then you can use command

```
/give @p apple{Model:"<your namespace>:item/freezehand"}
```

to give you an apple with `freezehand` model.