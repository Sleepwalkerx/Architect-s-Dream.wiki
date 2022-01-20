![Block Type Screen](https://github.com/Sleepwalkerx/Architect-s-Dream/blob/main/images/blueprint_creator_block_type.png)

The list contains all the blocks that are in the selection grid. 

## Property

If some type of blocks has properties, 'Property' will be displayed. 

You can choose the mode you want:
* **CONSIDER_FOR_SCHEME** -> Takes into account the properties only for a properly beautiful display for the user. The player will not need to observe the properties of the block.
* **CONSIDER** -> (Not recommended) The player will need to observe the properties of the block.
* **IGNORE** ->  Properties will not be recorded

!!! **Enum 'CONSIDER' Problems** !!!

It is quite raw and is not recommended for use. 

Due to the mechanics of the modification engine, at the moment it was not possible to properly configure the function of blocks that have a property depending on the side they are looking at (west, north, east, south, rotation angle). If the block has these properties don't USE THEM!!! In other cases, everything works fine.

## Tag
If the block has tags, you will see the text - 'tag'. By clicking on it on the right you will see a list of available tags. Choose what you need and they are automatically saved.

## Consider Air
By default, the air block is not taken into account, however, you can force the player to make a structure with air blocks.

