## Groups

This is what is used to select entities and what to draw on them. This is meant to be a more customizeable system than a simple set of checkboxes/dropdowns. If an entity qualifies for multiple groups, the latest group will have priority. Groups will set all options of ESP, chams, glow, etc. non-exclusively. 

[![Groups](https://raw.githubusercontent.com/rei-2/Amalgam/master/.github/assets/wiki/ESP.png)](https://raw.githubusercontent.com/rei-2/Amalgam/master/.github/assets/wiki/ESP.png)

Note: not everything is applicable to every entity, like backtrack to non-players or ESP to ragdolls. 

#### Active groups
Elements within groups are not able to be bound, but groups themselves are with [this](https://github.com/rei-2/Amalgam/wiki/ESP#Active-groups) var. [This](https://github.com/rei-2/Amalgam/wiki/ESP#Active-groups) can also act as a quick toggle for groups. 
<br>Note: because of the way this var works to control groups, no more than 32 can be created. 



## Color

#### Group color
Controls color for [ESP](https://github.com/rei-2/Amalgam/wiki/ESP#ESP)'s box and glow. The alpha value also controls [ESP](https://github.com/rei-2/Amalgam/wiki/ESP#ESP)'s transparency. 

#### Tags override color
Whether or not tags are allowed to override the group color. 



## Targets

#### Targets
Which entities to target. Extra visuals like *Fake angle* are also here. 



## Conditions

#### Conditions
Which [targetted](https://github.com/rei-2/Amalgam/wiki/ESP#Targets-1) entities to further include. 
<br>Note: as an example, to target all enemies, all *Enemy*, *BLU*, and *RED* will need to be selected. 
<br>Note: if *Dormant* is selected, any non-dormant entities will be excluded, and vice versa. 
<br>Note: local player is not exempt from any conditions, so to ignore the local player from team, a separate group will need to be created. 

#### Players
Which players to further include. By default this is all players if no options are selected, and all classes if no classes are selected, or all conditions of no conditions are selected. 

#### Buildings
Which buildings to further include. By default this is all buildings if no options are selected. 

#### Projectiles
Which projectiles to further include. By default this is all projectiles if no options are selected. 



## ESP

#### Draw
Which elements to draw in [ESP](https://github.com/rei-2/Amalgam/wiki/ESP#ESP). Not all options are available and apply to every entity. 



## Chams

#### Visible material
How to draw [target](https://github.com/rei-2/Amalgam/wiki/ESP#Targets)'s visible 3D model. 

#### Occluded material
How to draw [target](https://github.com/rei-2/Amalgam/wiki/ESP#Targets)'s occluded 3D model. 



## Glow

#### Stencil scale
Size of solid glow. Disabled if 0. 

#### Blur scale
Size of blur glow. Disabled if 0. 



## Misc

#### Offscreen arrows
Draws arrows to [target](https://github.com/rei-2/Amalgam/wiki/ESP#Targets) if offscreen. 

#### Pickup timer
Draws time until [targetted](https://github.com/rei-2/Amalgam/wiki/ESP#Targets) pickup respawns again. 

#### Backtrack
Whether or not to draw player backtrack models. 
<br>\- Last/First: which models to draw. All of neither are selected. 
<br>\- Always: draws regardless of weapon type if enabled. 

#### Trajectory
Draws radius and/or trajectory for [targetted](https://github.com/rei-2/Amalgam/wiki/ESP#Targets) projectiles. 
<br>\- Predict: sets enabled visuals to use the predicted landing position rather than the current position of the projectile. 

#### Sightlines
Draws sightline for player if scoped or charging a shot. 