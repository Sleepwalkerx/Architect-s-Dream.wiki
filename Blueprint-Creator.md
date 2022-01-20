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

### Namespace (Located in the config)
If you want, you can change the namespace for your drawings. By default, this is the id of the modification itself, but you can replace it with your own in the config file.

### Author 
The author of the building. In order not to change the name every time, just write it in the modification Config file.

### File Format 
It is recommended to use NBT, but you can change to Json. In order not to change the type every time, specify it in the modification config file.

### Mode Mesh Selection 
Structure validators. At the moment there is only one validator, so you can not touch this function, it is made for the future.

### Number Of Use 
Bluerpint may have usage restrictions.

## 2 - Connecting the Components

By default, there are immutable components in your drawing that cannot be removed, however, the drawing may have mutable components to set some logic and meaning of all this. Just click on the component you selected with the mouse button to connect it.

## 3 - List of components

This is the usual list of all the components that are linked to your drawing. You can switch between them and delete them.<br>
Delete - RightMouseButton <br>
Switch - LeftMouseButton <br>
Here you can register all the most basic settings concerning the file. <br>
Be careful! Do not delete the component you need by accident, at the moment there is no such thing as 'ctrl + z'. <br>

## 4 - Create File

Creates a file of your structure that you can work with.  
The file is located in the 'blueprints' folder, which is located in the root folder of your game. For example:
> C:\Users\Sleepwalker\AppData\Roaming\.minecraft\blueprints\
