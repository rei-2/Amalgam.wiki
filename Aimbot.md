Automatically manipulate viewangles, fire shots, and more. 



## General

[Hitscan](https://github.com/rei-2/Amalgam/wiki/Aimbot#Hitscan), [projectile](https://github.com/rei-2/Amalgam/wiki/Aimbot#Projectile), and [melee](https://github.com/rei-2/Amalgam/wiki/Aimbot#Melee) all use general aimbot settings, like [aim FOV](https://github.com/rei-2/Amalgam/wiki/Aimbot#Aim-FOV) and [target](https://github.com/rei-2/Amalgam/wiki/Aimbot#Target). You can use binds to change them per weapon type. 

#### Aim type
\- Off: aimbot is disabled. 
<br>\- Plain: aimbot will snap to target when attacking. 
<br>\- Smooth: aimbot will smooth view to target based on assist strength. 
<br>\- Silent: aimbot will flick to target and hide flick.* 
<br>\- Locking: aimbot will lock onto target but hide from local view. 
<br>\- Assistive: aimbot will redirect mouse movement to target based on assist strength. 
<br>\* Does not hide flick for other players when using hitscan *or* when ticks can't be choked. 
<br>Note: [this](https://github.com/rei-2/Amalgam/wiki/Aimbot#Aim-type) is recommended to be bound when using an aimbot bind. 

#### Target selection
\- FOV: use closest to crosshair. 
<br>\- Distance: use closest to character. 
<br>\- Hybrid: use closest to character, resize to max targets, then use closest to crosshair. 
<br>Note: [melee](https://github.com/rei-2/Amalgam/wiki/Aimbot#Melee) always uses distance. 

#### Target
Entities for aimbot to target. 

#### Ignore
Targetted entities to ignore. 

#### Aim FOV
Only target entities within [this](https://github.com/rei-2/Amalgam/wiki/Aimbot#Aim-FOV) FOV to crosshair. 

#### Max targets
Maximum amount of entities to check for aimbot in 1 tick. Lower this if you are experiencing lag from aimbot. 

#### Ignore invisible
If invisible is selected in [ignore](https://github.com/rei-2/Amalgam/wiki/Aimbot#Ignore), ignore invisibility levels at or over this threshold. 

#### Assist strength
Strength value for smooth and assistive [aim types](https://github.com/rei-2/Amalgam/wiki/Aimbot#Aim-type). 

#### Tick tolerance
Don't target players that haven't been simulated within this number of ticks. This can help with lag compensation breaking. 

#### Auto shoot
Have the aimbot automatically shoot when a valid target is found. 

#### FOV circle
Whether or not to draw an [FOV](https://github.com/rei-2/Amalgam/wiki/Aimbot#Aim-FOV) circle. Color controlled by the color picker to the side. 

#### Lead and restrict
Target entities outside of the [FOV](https://github.com/rei-2/Amalgam/wiki/Aimbot#Aim-FOV) but keep final shot within the [FOV](https://github.com/rei-2/Amalgam/wiki/Aimbot#Aim-FOV). 

#### No spread
Attempt to nullify any spread applied. 
<br>Note: for projectile weapons, [this](https://github.com/rei-2/Amalgam/wiki/Aimbot#No-spread) will work 100% of the time. 
<br>Note: for hitscan weapons, [this](https://github.com/rei-2/Amalgam/wiki/Aimbot#No-spread) is only possible through seed prediction, which won't work 100% of the time, but works better in servers with higher uptime. 
<br>Note: [this](https://github.com/rei-2/Amalgam/wiki/Aimbot#No-spread) uses viewangle manipulation, if ticks can't be choked or hitscan is being used [this](https://github.com/rei-2/Amalgam/wiki/Aimbot#No-spread) will be visible to other players. 



## Hitscan

#### Hitboxes
Which hitboxes to target. 

#### Multipoint hitboxes
Which hitboxes to use with multipoint. 

#### Modifiers
Changes to hitscan aimbot behavior. 

#### Multipoint scale
Extra points to target on hitboxes, higher values being further out. Use lower values for more accurate shots. 

#### Tapfire distance
If tapfire is selected in [modifiers](https://github.com/rei-2/Amalgam/wiki/Aimbot#Modifiers), if distance to target is above [this](https://github.com/rei-2/Amalgam/wiki/Aimbot#Tapfire-distance), delay shots to guarantee perfect spread. 



## Projectile

#### Predict
Changes to how the movement simulation predicts players. 

#### Splash
\- Off: splash bot is disabled. 
<br>\- Include: splash bot points will be included but prefer direct points. 
<br>\- Prefer: splash bot points will be included and preferred. 
<br>\- Only: only splash bot points will be included. 

#### Auto detonate
Projectiles to automatically detonate on selected [targets](https://github.com/rei-2/Amalgam/wiki/Aimbot#Target). Invisible can be separately ignored if they aren't selected in [ignore](https://github.com/rei-2/Amalgam/wiki/Aimbot#Ignore). 

#### Auto airblast
Automatically airblast enemy projectiles away with a flamethrower. 
<br>\- Redirect: can be used to target and redirect projectiles better. 
<br>\- Ignore FOV: can be used to ignore the [aim FOV](https://github.com/rei-2/Amalgam/wiki/Aimbot#Aim-FOV). 

#### Hitboxes
Which direct points to target. 
<br>\- Auto: automatically prioritize/target specific hitboxes based on weapon/settings. 

#### Modifiers
Changes to projectile aimbot behavior. 
<br>\- Charge shot: charges the shot for weapons like the stickybomb launcher, loose cannon, and huntsman. 
<br>\- Cancel charge: automatically cancels the charge if a shot can't be made and/or the aimtype is disabled. 
<br>\- Use arm time: account for delay in ability to detonate stickies. 
<br>\- Air splash: generate and use airborne points for weapons that can auto detonate. 
<br>\- Lob angles: utilize higher angles for arching projectiles when possible. 

#### Max simulation time
Maximum amount of time to simulate players/projectiles for. 

#### Hit chance
Extrapolates a chance to hit based on current and past movement, and avoids shooting if above [this](https://github.com/rei-2/Amalgam/wiki/Aimbot#Hit-chance). 

#### Autodet radius
Percentage of detonation radius to use in [auto detonate](https://github.com/rei-2/Amalgam/wiki/Aimbot#Auto-detonate). 

#### Splash radius
Percentage of splash radius to use in [splash bot](https://github.com/rei-2/Amalgam/wiki/Aimbot#Splash). 

#### Auto release
Automatically release stickies after [this](https://github.com/rei-2/Amalgam/wiki/Aimbot#Auto-release) percentage. 



## Melee

#### Auto backstab
Built into [melee](https://github.com/rei-2/Amalgam/wiki/Aimbot#Melee), this avoids attacking with knives unless a backstab will hit. 
<br>Note: due to the fact that viewangles are not properly lag compensated and character collision weirdness, it is not a guarantee that backstabs will land 100% of the time. 

#### Ignore razorback
With [auto backstab](https://github.com/rei-2/Amalgam/wiki/Aimbot#Auto-backstab) enabled, [this](https://github.com/rei-2/Amalgam/wiki/Aimbot#Ignore-razorback) prevents attacking players with the razorback equipped and ready. 

#### Swing prediction
Attempts to simulate local and target to account for the swing delay and to swing early and hit sooner. 

#### Whip team
With the Disciplinary Action equipped, target teammates to hit and give a speedboost. 



## Backtrack

Manipulate lag compensation to hit targets more favorably. Set all 3 vars to 0 to effectively disable backtrack. 

#### Fake latency
Fakes sent latency and shifts lag compensation window back, hitting targets further in the past. Takes effect immediately. 

#### Fake interp
Fakes sent interp and shifts lag compensation window back, hitting targets further in the past. Only takes effect on spawn. 

#### Window
Backtrack window to include. Values higher than 185 not recommended since the window is not always able to be accurately predicted by the client. 



## Crit Hack

#### Force crits
Force a random crit. Crits cannot be forced for every shot. More info [here](https://www.youtube.com/watch?v=vr5wP5ysBXw). 

#### Avoid random crits
Avoid firing random crits. 

#### Always melee crit
When used with aimbot, [this](https://github.com/rei-2/Amalgam/wiki/Aimbot#Always-melee-crit) will always force a crit on melees. 

#### Crit effects
When attempting to force a valid crit, the weapon will have crit effects visible. 



## Healing

#### Heal priority
How to include heal targets for the following features. 

#### Danger ignore
What targets to ignore when handling danger calculations. 

#### Auto heal
Automatically heal targets with the Medi Gun. Built into [general aimbot](https://github.com/rei-2/Amalgam/wiki/Aimbot#General) but ignores [target](https://github.com/rei-2/Amalgam/wiki/Aimbot#Target) and [ignore](https://github.com/rei-2/Amalgam/wiki/Aimbot#Ignore). 

#### Auto arrow
Automatically heal targets with the Crusader's Crossbow. Built into [general aimbot](https://github.com/rei-2/Amalgam/wiki/Aimbot#General) but ignores [target](https://github.com/rei-2/Amalgam/wiki/Aimbot#Target) and [ignore](https://github.com/rei-2/Amalgam/wiki/Aimbot#Ignore). 

#### Auto repair
Automatically repair and upgrade buildings. Built into [general aimbot](https://github.com/rei-2/Amalgam/wiki/Aimbot#General) but ignores [target](https://github.com/rei-2/Amalgam/wiki/Aimbot#Target) and [ignore](https://github.com/rei-2/Amalgam/wiki/Aimbot#Ignore). 

#### Auto sandvich
Automatically throw the sandvich at teammates. Built into [general aimbot](https://github.com/rei-2/Amalgam/wiki/Aimbot#General) but ignores [target](https://github.com/rei-2/Amalgam/wiki/Aimbot#Target) and [ignore](https://github.com/rei-2/Amalgam/wiki/Aimbot#Ignore). 

#### Auto vaccinator
Automatically cycle and pop resistances based on surrounding dangers. 

#### Activate on voice
Automatically uses uber when heal target uses 'Activate Charge!' voice line. 