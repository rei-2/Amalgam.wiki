## Logging

Controls outputting of information related to the game. 



#### Logs
Which types of events to output information for. 

#### Notification position
Where to position toasts. 

#### Notification time
Duration to keep notifications for

#### Log to
Where to output information to. 

#### Vote Start
#### Vote Cast
#### Class Change
#### Damage
#### Cheat Detection
#### Tags
#### Aliases
#### Resolver
Individual options for [log to](https://github.com/rei-2/Amalgam/wiki/Logging#Log-to). 



## Cheater Detection

Attempts to detect and mark players based on different heuristics. May not always be accurate. 

#### Detection methods
Which methods to use for detection. 
<br>\- Invalid pitch: detects players using out of bounds pitch (>=|90|). 
<br>\- Packet choking: detects players choking packets consistently. 
<br>\- Aim flicking: Detects players flicking to and from a target after dealing damage. 
<br>\- Duck speed: Detects players moving abormally quickly consistently while ducking. 

#### Detections required
Amount of detections required to mark a player as a cheater. Keep as 0 to disable [this](https://github.com/rei-2/Amalgam/wiki/Logging#Detections-required) functionality. 

#### Minimum choking
Minimum amount of ticks players need to choke to be detected in packet choking detection. 

#### Minimum flick angle
Minimum angle in degrees from the first angle to second to be detected in aim flick detection. 

#### Maximum flick noise
Maximum angle in degrees from the first angle to third to be detected in aim flick detection. 