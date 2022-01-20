# The principle of operation

Creating blueprints adheres to logic - no work with files. <br>
This means that it is BETTER to create blueprints through a special BlueprintCreator. However, you can work directly with files, no one forbids you to do this.

# Beginnings 

First you need to find the item in the modifications tab -'Blueprint Creator'. And then just right click to open the GUI.

# How to work with GUI

![About GUI](https://github.com/Sleepwalkerx/Architect-s-Dream/blob/main/images/blueprint_creator_start.png)

## 1 - Basic file settings
Here you can register all the most basic settings concerning the file

### Registration ID And Name 

These two text fields are closely related: <br>
**Name** - how your structure will be called. <br>
**Registration ID** - id of the drawing. <br>

By default, for convenience, when you start writing a name for a structure, it is duplicated in Reg ID, observing the format. For example, if you write "Block for sand" it will be duplicated in RegID as "block_for_sand". <br>

If you start typing RegID, it will not be duplicated in Name, take this into account! <br>

There may also be a situation when you do not want to duplicate the name in the RegID, to do this, disable this option in the mod's Config file.

Also, for the convenience of translation, after creating a file (read about this below), a translation is created in the directory with your files.json, where i18n names are written. <br>

When translating, existing translations may be duplicated, so in order not to engage in self-repetition, you can register the name of the drawing referring to another translation. It does this in this way: <br>
> "blueprint.architectsdream.netherite_ingot.name": "${item.minecraft.netherite_ingot}"