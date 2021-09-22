## ModelPart
Tell the model to start or stop playing an animation.
| Attribute  | Aliases          | Description                                                                                                                                                                                                       | Default |
|------------|------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| modelid    | m, mid, model    | The targeted model                                                                                                                                                                                                |         |
| partid     | p, pid, part     | The targeted part                                                                                                                                                                                                 |         |
| offset     | o, off           | Offset mode used to calculate the offsets<br>LOCAL: Local axis of the targeted part<br>MODEL: Local axis of the target model<br>GLOBAL: World axis                                                                | LOCAL   |
| x          |                  | Offset on X axis                                                                                                                                                                                                  | 0       |
| y          |                  | Offset on Y axis                                                                                                                                                                                                  | 0       |
| z          |                  | Offset on Z axis                                                                                                                                                                                                  | 0       |
| exactmatch | em, exact, match | Does the part need to match the partid completely<br>If set to false, this will get the location of all parts with IDs containing partid<br>Example: pid=arm;em=false<br>This will tint both leftarm and rightarm | true    |

***

## MountedModel
Get the model mounted by the caster.
| Attribute  | Aliases       | Description                                                      | Default |
|------------|---------------|------------------------------------------------------------------|---------|

***

## ModelDriver
Get the driver of this model.
| Attribute  | Aliases       | Description                                                      | Default |
|------------|---------------|------------------------------------------------------------------|---------|

***

## ModelPassengers
Tell the model to start or stop playing an animation.
| Attribute  | Aliases       | Description                                                      | Default         |
|------------|---------------|------------------------------------------------------------------|-----------------|
| pbone      | p             | A list of seats to search.<br>Format: pbone=seat1,seat2,seat3    | Check all seats |

***