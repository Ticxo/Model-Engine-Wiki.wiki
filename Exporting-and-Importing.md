## Exporting and Importing
All there is left to do is exporting the model, and loading it into Model Engine, which is pretty easy to do.  
> **IMPORTANT**: Before exporting, make sure your model is NOT using Box UV. It will mess up the loading process.  
You can uncheck this option by heading to `Files/Project` and select `Per-face UV`.

> ![](https://github.com/Ticxo/Model-Engine-Wiki/blob/master/wiki/modeling/deselect_box_uv.png)

Afterward, you can save the model by clicking `Files/Save Project`. It should be saved under the `.bbmodel` format.  
> ![](https://github.com/Ticxo/Model-Engine-Wiki/blob/master/wiki/modeling/exporting.png)

You can finally view the model in-game! Simply drag the bbmodel file into `plugins/Model Engine/blueprints` folder.  
You can then reload the plugin by doing `/meg reload models`, and either host or copy the `resource pack` folder into Minecraft's resource pack folder. Remember, if you want to directly use the `resource pack` folder as the resource pack, be sure to add `pack.png` and `pack.mcmeta`.

## Result
> ![](https://github.com/Ticxo/Model-Engine-Wiki/blob/master/wiki/modeling/kindletronjr_in_game.gif)  
> Note: The mob is spawned through MythicMobs.