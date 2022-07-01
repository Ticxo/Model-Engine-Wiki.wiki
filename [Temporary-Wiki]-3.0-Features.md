# MM Mechanics
## BodyClamp
Configure the rotational interaction between the head bone and body bone.
| Attribute | Aliases | Description | Default |
|:---:|:---:|---|:---:|
| headuneven | hu, head | Is the head clamp uneven (used while model is walking) | false |
| maxhead | mh, mxh | Maximum angle the head can rotate | 50 |
| minhead | mnh | Minimum angle the head can rotate | -maxhead |
| bodyuneven | bu, body | Is the body clamp uneven (used while model is idling) | false |
| maxbody | mb, mxb | Maximum angle the body can rotate | 50 |
| minbody | mnb | Minimum angle the body can rotate | -maxbody |
| playermode | m, mode, player | Should the body reorient itself like vanilla mobs | false |
| stable | s | Stable angle before the body rotates<br>E.g. if `maxbody` = 50, and `stable` = 15, the <br>head can rotate freely until it passes 65 degrees,<br>then the body would snap back to be 50 degrees <br>apart from the head. | 15 |
| rdelay | rde | Delay in ticks before the body reorient itself | 10 |
| rduration | rdu | How long in ticks would the body take to reorient itself | 10 |

***

## DefaultState
Configure the default states of a model.
| Attribute | Aliases | Description | Default |
|:---:|:---:|---|:---:|
| modelid | m, mid, model | The model being changed |  |
| type | t | The default state getting changed |  |
| state | s | Animation name |  |
| lerpin | li | Lerp in tick | prev |
| lerpout | lo | Lerp out tick | prev |
| speed | sp | Speed modifier | prev |

***

## Leash
**Visually** link a leash bone to the target.
| Attribute | Aliases | Description | Default |
|:---:|:---:|---|:---:|
| modelid | m, mid, model | The model being changed |  |
| partid | p, pid, part | Leash bone |  |
| leash | l | Is leashed to target |  |

***

## LeashSelf
Link a leash bone to another.
| Attribute | Aliases | Description | Default |
|:---:|:---:|---|:---:|
| modelid | m, mid, model | The model being changed |  |
| sourceid | s, sid, src, source | The leash bone being leashed |  |
| destid | d, did, dest | The leash bone holding the leash |  |
> The leash would be visible as long as the destination is in view, or it will disappear. Double leash if you need it to be always visible (leash A to B, then leash B to A)