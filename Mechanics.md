# Mechanics
Currently, you can only view models through Mythic Mobs, a plugin that edits mob behavior.
Here is the full list of mechanics.

## Model
The `Model` mechanics is the most important mechanic in Model Engine. It applies a model to the mob casting the skill.
| Attribute  | Aliases       | Description                                                                                                                                                                             | Default |
|------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| modelid    | m, mid, model | The model id of the model                                                                                                                                                               |         |
| hitbox     | h             | If this model uses custom hitbox                                                                                                                                                        | true    |
| remove     | r             | If this mechanic removes a model\. Provide modelid to specify which model should be removed                                                                                             | false   |
| killowner  | ko            | When removing the model, should it kills the model owner as well                                                                                                                        | true    |
| invisible  | i, invis      | If remove is false, this will not the set owner to invisible when applied\. If remove is true and this is false, this will remove the invisibility of the owner when removing the model | true    |
| damagetint | d, tint       | Will the model flash red when damaged                                                                                                                                                   | true    |
| nametag    | n             | Should the nametag be showing                                                                                                                                                           | true    |
### Example
`- model{mid=kindletronjr;n=false} @self ~onSpawn`  
This will apply the model to the caster when it spawns, but there will be no nametag.

***

## State
If you want your model to play some custom animations, you must use this mechanic. It controls how the animation should be played, and help you remove one when you want it to stop.
| Attribute  | Aliases       | Description                                                                                              | Default |
|------------|---------------|----------------------------------------------------------------------------------------------------------|---------|
| modelid    | m, mid, model | The model targeted to be assigned with a state                                                           |         |
| state      | s             | The name of the state                                                                                    |         |
| remove     | r             | If this mechanic removes a state\. Provide modelid to specify which model should it removes a state from | false   |
| startframe | f, frame      | The start frame of the animation in ticks                                                                | 0       |
| lerpin     | li            | How many ticks are provided to transition to the added state                                             | 0       |
| lerpout    | lo            | How many ticks are provided to exit this state                                                           | 0       |
| ignorelerp | i             | Should lerpout be ignored when manually removing state                                                   | false   |
### Example
`- state{mid=kindletronjr;s=attack;li=3;lo=3} @self ~onAttack`  
This will add an `attack` state to the specified model, and gives it 3 ticks to transition in and out of the animation.