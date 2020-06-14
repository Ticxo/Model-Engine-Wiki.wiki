# Model
Modeling plays a big role in Model Engine. Without models, you cannot use Model Engine. 

## Tools
ModelEngine is designed to work seamlessly with [BlockBench](https://blockbench.net/). It is a free modeling tool that supports Bedrock Entity modeling and animating. However, you can use any modeling software that supports Bedrock Entity. In this tutorial, we will be using BlockBench.

To start modeling, simply create a new Bedrock Model project in the start page. And fill in `File Name`. `File Name` would be the ID of the model in Model Engine, so choose wisely.
> ![](https://github.com/Ticxo/Model-Engine/blob/master/wiki/modeling/create_project.png)
> ![](https://github.com/Ticxo/Model-Engine/blob/master/wiki/modeling/create_project_2.png)

Before moving any further, there are a few very essential concepts you must learn.

## Bones and Cubes
When modeling, it is important to know the differences between `Bone` and `Cube`.
To put it simply: Cubes create Bone; Bones create Model.
A model is assembled through multiple armor stands, and each armor stand represents a bone, which holds an item model.

Hence, `Cube` obeys the laws and restrictions of Minecraft Item Modeling:
* Could only rotate in 22.5 degrees increment
* Angles could only be within 45 to -45
* Could only rotate in one axis
* Could not be larger than 48x48x48 (Referring to the combined cubes, NOT individual cube)

However, `Bone` has no such restriction:
* Could rotate freely
* Could rotate in more than one axis
* Could be larger than 48x48x48 (Referring to the combined bones, NOT the cubes within the bone)

You can build the entire model with only bones, but since each bone represents an armor stand, it is wise to keep a balance between `Bone` and `Cube`.

In Blockbench, you can create a `Bone` by adding a folder/group to the outliner. Then, you can start adding cubes into the bone.  
> ![](https://github.com/Ticxo/Model-Engine/blob/master/wiki/modeling/bone_and_cube.png)

Let's make a simple humanoid model. Meet Kindletron JR.  
> ![](https://github.com/Ticxo/Model-Engine/blob/master/wiki/modeling/ME-Model-1.png)

When modeling, make sure you look at the grid in Blockbench and see if your model is facing North. Model Engine uses North as the default forward direction.

> Note: Conveniently, the grid is also exactly the ground level of Minecraft. If you want the model to be standing, make sure the feet are touching that grid!

## Parenting
No, this has nothing to do with teaching children.  
Parenting, in Model Engine, means adding a separate bone — Child Bone, to another bone — Parent Bone, such that the child bone moves and rotates according to the parent bone. It might sound unnecessary, but it becomes a life-saver when [animating](https://github.com/Ticxo/Model-Engine/wiki/Everything-about-animating) the model.

It is a nice practice to create a parent-child bone hierarchy, so that when animating, bones will stay at the correct position.  
Usually, bones are paired according to their connection. For example, connecting `Arm`(child) to `Body`(parent) so that `Arm` will stick to `Body`, no matter how `Body` moves or rotates.

Let's do this to Kindletron JR. as well.  
> ![](https://github.com/Ticxo/Model-Engine/blob/master/wiki/modeling/ME-Model-2.png)

## Pivot
Each bone has a pivot. It determines where the part rotates. For instance, the `Arm` bone would be rotating near the side of the `Body` bone, so you place the pivot next to the body. All bones should have a proper pivot point, or else, the part will rotate wrongly when you animate it.

You can set a bone's pivot in BlockBench selecting the pivot tool, select the bone folder (NOT Cube), and drag the pivot point.
> ![](https://github.com/Ticxo/Model-Engine/blob/master/wiki/modeling/ME-Model-3.png)

## Head Rotation
When a creature looks at you, the head turns toward you, but the body stays still and only catch up after a second. You can do this in Model Engine too!  
All bones rotate like a body by default. If you want a bone to rotate like a head, all you need to do is find the bone, and add `h_` in front. Model Engine will interpret this as a head bone, remove the `h_`, and move this part like a normal head.  
A model can have multiple head bones, so you can create models with multiple heads. Head bone can also have child bones, but all child bones would also need the `h_` flag in front.

We can do this to Kindletron JR. too. I will set `head` bone as the head.
> ![](https://github.com/Ticxo/Model-Engine/blob/master/wiki/modeling/ME-Model-4.png)

## Hitbox and Head Height
After creating the model, all there is left is assigning a hitbox and head height to the model.  
The `Hitbox` works exactly like how vanilla hitboxes do. You can hit it, shoot arrows at it, and the model will get stuck if trying to pass through a gap too small for it.  
`Head Height`, on the other hand, tells Model Engine how tall is the model. When a creature is short, it tends to look up at you. When it is tall, they look down on you. `Head Height` allows you to set the exact height of your model, so the model looks at you correctly.

You can set both options by creating a bone called `hitbox` with a cube inside. Set the hitbox by resizing the cube's width and height, and set the head height by moving the pivot point's Y value of the `hitbox` bone.  
Due to Minecraft's limitation, the width and depth of the hitbox must be the same. Therefore, Model Engine would only read the X size of the cube, and ignore the Z size.  
> ![](https://github.com/Ticxo/Model-Engine/blob/master/wiki/modeling/ME-Model-5.png)

That's it! You have created your first model!

## Exporting and Importing
All there is left to do is exporting the model, and loading it into Model Engine, which is pretty easy to do.  
> **IMPORTANT**: Before exporting, make sure your model is NOT using Box UV. It will mess up the loading process.  
You can uncheck this option by heading to `Files/Project` and uncheck `Box UV`.

> ![](https://github.com/Ticxo/Model-Engine/blob/master/wiki/modeling/deselect_box_uv.png)

Afterward, you can export the model as Bedrock Geometry by clicking `Files/Export/Export Bedrock Geometry`, and export the JSON file with the file name formatted as `<model id>.json`. If you have drawn the texture for the model, save the image as well with the file name formatted as `<model id>.png`.  
> ![](https://github.com/Ticxo/Model-Engine/blob/master/wiki/modeling/exporting.png)

You can finally view the model in-game! Simply drag the json file into `resource pack/assets/<namespace>/entities` and the texture file into `resource pack/assets/<namespace>/textures/entity`.  
You can then reload the plugin by doing `/me reload models`, and either host or copy the `resource pack` folder into Minecraft's resource pack folder. Remember, if you want to directly use the `resource pack` folder as the resource pack, be sure to add `pack.png` and `pack.mcmeta`.

## Result
> ![](https://github.com/Ticxo/Model-Engine/blob/master/wiki/modeling/kindletronjr_in_game.gif)
> Note: The mob is spawned through MythicMobs.