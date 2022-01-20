# !!! WARNING !!! 
**Before building a large structure, read the basic documentation so that there are no problems.**

# The principle of operation

Creating blueprints adheres to logic - no work with files. <br>
This means that it is BETTER to create blueprints through a special BlueprintCreator. However, you can work directly with files, no one forbids you to do this.

# Beginnings 

First you need to find the item in the modifications tab -'Blueprint Creator'. And then just right click to open the GUI.

To select an area for palette types, left-click on the first point, and then also left-click on the second point. You will have a selection grid of your structure displayed, which will be displayed while you hold the 'Blueprint Creator' in your hand.

To change the grid, you need to understand how it works.

When you have selected the base 2 points (this is mandatory) you will have 2 cubes in addition to the main grid (they will not necessarily be displayed where you clicked).

To change the position of the grid, you need to navigate by these squares. <br>
If you click on the block again with the left mouse button, then the edge of the cube closest to you will move to this position (I will remind you there are only 2 of them). That is, visually you can understand which edge will move to you. If you hold Alt and press the button above, the reverse operation will be performed - the farthest edge will move.

The option in the config file - 'translucentMesh' enables displaying the grid through all objects.

![Mesh](https://github.com/Sleepwalkerx/Architect-s-Dream/blob/main/images/img4.jpg)

# Blueptins Files

All your files created with the help of the 'Blueprint Creator' are located in the root folder of your game in the directory - 'blueprints'. <br>
For example: 
> C:\Users\Sleepwalker\AppData\Roaming\.minecraft\blueprints\

In order for the drawings that you have created to take effect, you need to create a separate data folder for them called 'blueprints'.<br>
For example:
> ~\resources\data\architectsdream\blueprints\

If you don't know how to work with a datafile and don't know how it works, I advise you to read the official documentation about it.

# Configuring the Config

The client's config file contains a lot of interesting things that will help you simplify the creation of your drawing. You should study it, although all this will be told in the course of the documentation.

# What's next?

Learn the basic knowledge about 'Render Prop.' to avoid problems (you don't need to read everything, just understand what can go wrong) -> [Render Prop.](https://github.com/Sleepwalkerx/Architect-s-Dream/wiki/Component-Render-Properties)

You need to study the basic components to understand how to make your first drawing. Start with -> [GuiBasic](https://github.com/Sleepwalkerx/Architect-s-Dream/wiki/GUI-Basics-and-MainSettings)

Later, you can explore all the possible components available at the moment.
