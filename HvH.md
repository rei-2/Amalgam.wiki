## Doubletap

#### Doubletap
Fire shots more quickly, after having [charged ticks](https://github.com/rei-2/Amalgam/wiki/HvH#Recharge-ticks). 

#### Warp
Move quicker, after having [charged ticks](https://github.com/rei-2/Amalgam/wiki/HvH#Recharge-ticks). 

#### Recharge ticks
Recharge ticks for use with [doubletap](https://github.com/rei-2/Amalgam/wiki/HvH#Doubletap) or [warp](https://github.com/rei-2/Amalgam/wiki/HvH#Warp). 

#### Anti-warp
Prevent moving with doubletap. 
<br>Note: only works while grounded. 

#### Tick limit
Maximum amount of ticks to use in [doubletap](https://github.com/rei-2/Amalgam/wiki/HvH#Doubletap). 

#### Warp rate
Maximum amount of ticks to use in [warp](https://github.com/rei-2/Amalgam/wiki/HvH#Warp). 

#### Recharge limit
Maximum amount of ticks to recharge to. Can help with ensuring ticks are available to choke if [this](https://github.com/rei-2/Amalgam/wiki/HvH#Recharge-limit) is under `sv_maxusrcmdprocessticks`. 

#### Passive recharge
Amount of ticks to recharge per second. 



## Fakelag

#### Fakelag
\- Off: do not fakelag. 
<br>\- Plain: fakelag based on [plain ticks](https://github.com/rei-2/Amalgam/wiki/HvH#Plain-ticks). 
<br>\- Random: fakelag based on [random ticks](https://github.com/rei-2/Amalgam/wiki/HvH#Random-ticks). 
<br>\- Adaptive: fakelag based on movement. 

#### Options
When fakelag should be active. *On unduck* activates regardless of [fakelag](https://github.com/rei-2/Amalgam/wiki/HvH#Fakelag) setting. 

#### Plain ticks
Amount of ticks to fakelag for with *Plain*. 

#### Random ticks
Range of ticks to fakelag for with *Random*. 

#### Unchoke on attack
Unchokes on attack for more ideal backtrack window and to not hold hiscan viewangles. 

#### Retain blastjump
Retains blastjump when jumping. Useful for Market Garden or Air Strike. 



## Antiaim

Obscure angles/hitboxes sent between the server and other player. 

#### Enabled
Master toggle for antiaim. 

#### Real pitch
Pitch to be used on the server. 

#### Fake pitch
Pitch to be sent to other players. 

#### Real yaw
Yaw to be used on the server. 
<br>Note: choking more ticks makes [this](https://github.com/rei-2/Amalgam/wiki/HvH#Real-yaw) value more effective. 

#### Fake yaw
Yaw to be sent to other players. 

#### Real base
Base real yaw value to be used. 

#### Fake base
Base fake yaw value to be used. 

#### Real offset
Value to be added to real yaw. 

#### Fake offset
Value to be added to fake yaw. 

#### Real value
Value used in *Edge* and *Jitter* [real yaw](https://github.com/rei-2/Amalgam/wiki/HvH#Real-yaw) modes. 

#### Fake value
Value used in *Edge* and *Jitter* [fake yaw](https://github.com/rei-2/Amalgam/wiki/HvH#Fake-yaw) modes. 

#### Spin speed
Speed in which to speed, in degrees per second. 

#### Minwalk
Makes antiaim more effective while standing still by moving slightly. 

#### Anti-overlap
Prevents real and fake yaw values from overlapping. 

#### Hide pitch on shot
Hides the real pitch of the shot when shooting. 



## Resolver

A resolver is used to correct angles/hitboxes for other players using antiaim. By default, these options are not restricted to players marked as a cheater. 

#### Enabled
Master toggle for resolver. 

#### Auto resolve
Automatically adjust resolver on targets when using hitscan aimbot. 

#### Auto resolve cheaters only
Only attempt to auto resolve cheaters. 

#### Auto resolve headshot only
Only attempt to auto resolve when going for a headshot. 

#### Auto resolve yaw
Amount to adjust yaw by when auto resolving. 

#### Auto resolve pitch
Amount to adjust pitch by after having cycled yaw when auto resolving. 

#### Cycle yaw
Manually adjust yaw on player closest to crosshair. 

#### Cycle pitch
Manually adjust pitch on player closest to crosshair. 

#### Cycle view
Manually cycle view type on player closest to crosshair. 

#### Cycle minwalk
Manually toggle minwalk on player closest to crosshair. 



## Auto Peek

#### Enabled
Automatically move back to point after attacking. Point is set when [this](https://github.com/rei-2/Amalgam/wiki/HvH#Enabled-2) is enabled, after having attacked and moved back to point, or after having landed. 



## Cheater Detection

Attempts to detect and mark players based on different heuristics. May not always be accurate. 

#### Detection methods
Which methods to use for detection. 
<br>\- Invalid pitch: detects players using out of bounds pitch (>=|90|). 
<br>\- Packet choking: detects players choking packets consistently. 
<br>\- Aim flicking: Detects players flicking to and from a target after dealing damage. 
<br>\- Duck speed: Detects players moving abormally quickly consistently while ducking. 

#### Detections required
Amount of detections required to mark a player as a cheater. Keep as 0 to disable [this](https://github.com/rei-2/Amalgam/wiki/HvH#Detections-required) functionality. 

#### Minimum choking
Minimum amount of ticks players need to choke to be detected in packet choking detection. 

#### Minimum flick angle
Minimum angle in degrees from the first angle to second to be detected in aim flick detection. 

#### Maximum flick noise
Maximum angle in degrees from the first angle to third to be detected in aim flick detection. 



## Speedhack

Move faster by using more ticks. 
<br>Note: [this](https://github.com/rei-2/Amalgam/wiki/HvH#Speedhack) only properly works on servers that allow speedhacking. 

#### Enabled
Whether or not to use speedhack. 

#### Amount
Amount of ticks to use when speedhacking. 