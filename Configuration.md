You can configure a handful of options in `config.yml`. Here is a detailed explanation of all the options.

## Model Engine
Options under this category handle the functions in-game.

### Active-Range
Setting this value to a positive integer will deactivate any models with no players within set range. Deactivated models would not stop mobs from moving, but only stop the model from moving. When a player approaches the frozen model or the mob, it will activate itself again and continue moving.

### Marker-Tick
Setting this value to a positive integer will specify how many ticks the plugin will wait before setting the armor stand back to marker, after exiting a block.
If you see any weird behaviors, such as model forever darkened, or there are errors in the console. Set the value to -1 and disable this function.

### Force-Update-Tick
Setting this value to a positive integer will activate this function, which sends a force update packet every said tick. The lower the value, the more update packets it will send, which causes models to be laggier/choppy, but fixes any rotational error as soon as possible.  
Note that this option **DOES NOT** fix the client-side desync. It will only alleviate the desync.

### Force-Clear-Tick
Setting this value to a positive integer will activate this function, which removes all bugged models every set interval.

### Animation
Tell Model Engine the default animation for the 5 listed states: `idle`, `walk`, `fall`, `land` and `death`. Default values are the same as the states.

### Animation-Mode
The animation mode used when rotating models. Stable is more precise but also more choppy. Smooth is smoother but inconsistent.

## Model Generator
This category handles the functions for the generator

### Generate On Start
Enabling this option will have the generator generates a new set of configs every time it starts. If disabled, use `/me reload models` to regenerate the model files.

### Namespace
The namespace used to generate the folder of all model files. Usually, it will be your server name.

### Enable Error
If enabled, provides useful logs on why your model is not working properly.

## Experimental Options
Contains togglable features that are generally considered to be unsafe. Use them at your own risk.

### Use ProtocolLib
If ProtocolLib is present and this option is enabled, Model Engine would use ProtocolLib's packet handler instead. Enable this option when Model Engine is crashing with other plugins, it **might** fix them.

### Hyper Accurate Model
**This function is super dangerous**  
When enabled, Model Engine will remove all client-side position and rotation lags. **However, this would also create massive glitching on models.**