# Base

if you want to make a ender_eye look like a apple, how to do it?



use the command : 

```
/give @p minecraft:ender_eye{Model:apple}
```
![image](https://user-images.githubusercontent.com/98243861/162554809-05c66f59-c5c2-4657-a5fd-8c9e1a5d37a7.png)


This command will give you a ender_eye with the apple model and ender_eye's action.

![image](https://user-images.githubusercontent.com/98243861/162554833-f5a9ea57-16e1-4388-b42b-78a246cd35ab.png)
![image](https://user-images.githubusercontent.com/98243861/162554839-43228e11-9f22-4998-ade5-eb8b59795da4.png)
![image](https://user-images.githubusercontent.com/98243861/162554846-9beeda41-846c-43a4-9eeb-adf472b1127f.png)


So let's show its nbt by command

```
/data get entity @s SelectedItem
```
![image](https://user-images.githubusercontent.com/98243861/162554862-3d96fcd3-8cb2-4555-95fa-31832a73dfa2.png)

![image](https://user-images.githubusercontent.com/98243861/162554865-1c78530e-1320-46f8-a692-0491eb07fdaf.png)


Its nbt :

```
{id:"minecraft:ender_eye",Count:1b,tag:{Model:"apple"}}
```

Its "tag" contains a key-value pair `Model:"apple"`, that is why my mod render it by the apple model.

In general, you can make a item look like another item by adding `Model:"<namespace>:item_id"` to its "tag".

This is effective to any items, including items from other mods.

By the way, if an item is a vanilla item which has the "minecraft" namespace, its `<namespace>` can be omitted. And if its id doesn't contains "/" or "_" (like "apple" instead of "ender_eye"), you don't need to put it in a pair of `"`. This is why we use `Model:apple` instead of `Model:"minecraft:apple"` above.