# Mechanics
Currently, you can only view models through Mythic Mobs, a plugin that edits mob behavior.  

## Model
Apply the model to the target entity.
| Attribute  | Aliases       | Description                              | Default        |
|------------|---------------|------------------------------------------|----------------|
| modelid    | m, mid, model | The model id of the model                |                |
| hitbox     | h             | Should the model override the hitbox     | true           |
| remove     | r             | Is this mechanic used for removing model | false          |
| killowner  | ko            | Remove: Should the base entity be killed | true           |
| invisible  | i, invis      | Should the base entity be invisible      | true           |
| damagetint | d, tint       | Should the model flash red when damaged  | true           |
| nametag    | n, name       | Should the name tag be shown             | false          |
| driver     |               | Can this model be driven                 | false          |
| ride       |               | Can this model have passengers           | false          |
| mode       |               | What animation mode should it use        | Config default |
| lockpitch  | lp, lpitch    | Should the model's pitch be locked       | false          |
| lockyaw    | ly, lyaw      | Should the model's yaw be locked         | false          |
### Example
`- model{mid=kindletronjr} @self ~onSpawn`  
This will apply the model to the caster when it spawns, but there will be no nametag.

***

## State
Tell the model to start or stop playing an animation.
| Attribute  | Aliases       | Description                                                      | Default |
|------------|---------------|------------------------------------------------------------------|---------|
| modelid    | m, mid, model | The model receiving a state change                               |         |
| state      | s             | The state                                                        |         |
| remove     | r             | Is this mechanic used for removing state                         | false   |
| speed      | sp            | Speed multiplier of the state                                    | 1       |
| lerpin     | li            | Transition tick before playing the animation                     | 0       |
| lerpout    | lo            | Transition tick after playing the animation                      | 1       |
| ignorelerp | i             | Remove: Should the state be instantly removed without transition | false   |
### Example
`- state{mid=kindletronjr;s=attack;li=3;lo=3} @self ~onAttack`  
This will add an `attack` state to the specified model, and gives it 3 ticks to transition in and out of the animation.

***

## MountModel
If the model has driver/passenger bones, mount entities to those bones.
| Attribute   | Aliases  | Description                                                                                                                                                                                                                                                  | Default |
|-------------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| driver      | d, drive | Is this mechanic mounting a driver                                                                                                                                                                                                                           | true    |
| force       | f        | Should the target be forced to mount on the bone<br>Driver: dismount the original driver and mount the target<br>Passenger: find a seat with the least passengers and mount the target                                                                       | false   |
| damagemount | dmg      | Can the mounted entity damage the mount                                                                                                                                                                                                                      | false   |
| mode        | m        | What mount mode should the mounted entity use<br>Walking: WASD ground controller<br>Flying: WASD aerial controller<br>Force_Walking: Same as Walking, but mounted entity cannot dismount<br>Force_Flying: Same as Flying, but mounted entity cannot dismount | walking |
| pbone       | p        | Not Driver: A list of seats searched when mounting entities<br>Format: pbone=seat1,seat2,seat3<br>If force is not enabled, this will fill all the seats until no more passengers can be mounted.                                                            |         |
### Example

***

## DismountModel
Dismount the target from the model.
| Attribute | Aliases  | Description                                                                                       | Default |
|-----------|----------|---------------------------------------------------------------------------------------------------|---------|
| driver    | d, drive | Is this mechanic dismounting a driver                                                             | true    |
| pbone     | p        | Not Driver: A list of seats searched when dismounting entities<br>Format: pbone=seat1,seat2,seat3 |         |
### Example

***

## DismountAll
Dismount all passengers on the model. To dismount a driver, see [DismountModel](https://github.com/Ticxo/Model-Engine-Wiki/wiki/Mechanics#dismountmodel).
| Attribute | Aliases | Description                                                                           | Default |
|-----------|---------|---------------------------------------------------------------------------------------|---------|
| pbone     | p       | A list of seats searched when dismounting entities<br>Format: pbone=seat1,seat2,seat3 |         |
### Example

***

## Tint
Tint certain parts of the model to said color. Damage tint will not reset this tint.
| Attribute  | Aliases          | Description                                                                                                                                                                                        | Default |
|------------|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| modelid    | m, mid, model    | The model being tinted                                                                                                                                                                             |         |
| partid     | p, pid, part     | The part being tinted                                                                                                                                                                              |         |
| color      | c                | The color in hex<br>Format: `FFFFFF`/`#FFFFFF`                                                                                                                                                         | FFFFFF  |
| exactmatch | em, exact, match | Does the part need to match the partid completely<br>If set to false, this will tint all parts with IDs containing partid<br>Example: pid=arm;em=false<br>This will tint both leftarm and rightarm | true    |
### Example

***

## Enchant
Enchant or disenchant certain parts of the model.
| Attribute  | Aliases          | Description                                                                                                                                                                                        | Default |
|------------|------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|
| modelid    | m, mid, model    | The model being tinted                                                                                                                                                                             |         |
| partid     | p, pid, part     | The part being tinted                                                                                                                                                                              |         |
| enchant    | en               | Is this mechanic enchanting part or disenchanting                                                                                                                                                  | true    |
| exactmatch | em, exact, match | Does the part need to match the partid completely<br>If set to false, this will tint all parts with IDs containing partid<br>Example: pid=arm;em=false<br>This will tint both leftarm and rightarm | true    |
### Example

***

## SwapModel
Macro mechanic for adding and removing models at the same time.
| Attribute  | Aliases          | Description                 | Default |
|------------|------------------|-----------------------------|---------|
| modelid    | m, mid, model    | The model being removed     |         |
| newmodelid | n, nid, newmodel | The new model being applied |         |
### Example

***

## ChangePart
Set the part to display a part from a different model. This will not change the location of the bone, only visually change the model.
| Attribute  | Aliases            | Description                      | Default |
|------------|--------------------|----------------------------------|---------|
| modelid    | m, mid, model      | The targeted model               |         |
| partid     | p, pid, part       | The targeted part                |         |
| newmodelid | nm, nmid, newmodel | The model of the new part        |         |
| newpartid  | np, npid, newpart  | The new part id replacing partid |         |
### Example

***

## SubModel
Add or remove a part of a different model to the targeted model. This will create all child bones contained in the substitution, with the offset and rotation taken from the model.
| Attribute  | Aliases            | Description                                                                                                      | Default |
|------------|--------------------|------------------------------------------------------------------------------------------------------------------|---------|
| modelid    | m, mid, model      | The targeted model                                                                                               |         |
| partid     | p, pid, part       | The targeted part                                                                                                |         |
| submodelid | sm, smid, submodel | The model of the new part                                                                                        |         |
| subpartid  | sp, spid, subpart  | The new part                                                                                                     |         |
| customid   | c, cid             | Optional: Give the substitution a unique part id<br>Afterwards, when manupulating this part, this id can be used |         |
| remove     | r                  | Is this mechanic removing a part                                                                                 |         |
### Example

***

## Petrify
Create a statue of the model. This model will no longer be able to change or move.
| Attribute  | Aliases            | Description                      | Default |
|------------|--------------------|----------------------------------|---------|
| modelid    | m, mid, model      | The targeted model               |         |
### Example

***

## DefaultState
Set the default state to a different state. This is for changing automatic states such as idle animation.
| Attribute | Aliases       | Description                                                                     | Default |
|-----------|---------------|---------------------------------------------------------------------------------|---------|
| modelid   | m, mid, model | The targeted model                                                              |         |
| type      | t             | The targeted default state<br>Available default states: IDLE, WALK, JUMP, DEATH |         |
| state     | s             | The new default state                                                           |         |
### Example

***

## BodyClamp
Set the maximum head rotation before rotating the body. This effect can be seen on player models, where the body will stay stationary before the head rotates beyond 50 degrees.
| Attribute | Aliases       | Description                                                   | Default |
|-----------|---------------|---------------------------------------------------------------|---------|
| modelid   | m, mid, model | The targeted model                                            |         |
| clamp     | c, angle      | The maximum head rotation before the body moves with the head | 50      |
### Example

***

## SetModelName
Set the name displayed on the name tag of the model.
| Attribute | Aliases | Description    | Default |
|-----------|---------|----------------|---------|
| name      |         | The name! Duh! |         |
### Example

***

## SetModelNameVisible
Set the visibility of the name tag of the model.
| Attribute | Aliases | Description                    | Default |
|-----------|---------|--------------------------------|---------|
| visible   | v       | The visibility of the name tag | false   |
### Example

***

## Disguise
Disguise the targeted player to the model.
| Attribute | Aliases       | Description                           | Default |
|-----------|---------------|---------------------------------------|---------|
| modelid   | m, mod, model | The model id of the disguise          |         |
| seeself   | s, see        | Can the player see their own disguise | true    |
### Example

***

## Undisguise
Remove the model disguise of the targeted player.
| Attribute | Aliases       | Description                           | Default |
|-----------|---------------|---------------------------------------|---------|
### Example

***

## LockHead
Lock the pitch and yaw rotation of the model.
| Attribute | Aliases       | Description                           | Default |
|-----------|---------------|---------------------------------------|---------|
### Example

***

## ChangeParent
Force a part of the model to be child bone of another part. This will not create any new part.
| Attribute | Aliases       | Description                      | Default |
|-----------|---------------|----------------------------------|---------|
| modelid   | m, mod, model | The model id of the model        |         |
| parent    | p             | The new parent of the child part |         |
| child     | c             | The targeted child part          |         |
### Example

***

## PartVisibility
Set the visibility of a part of the model. This will not remove or add any part.
| Attribute  | Aliases       | Description                | Default |
|------------|---------------|----------------------------|---------|
| modelid    | m, mod, model | The model id of the model  |         |
| partid     | p, pid, part  | The targeted part          |         |
| visibility | v, visible    | Should the part be visible | false   |
### Example

***