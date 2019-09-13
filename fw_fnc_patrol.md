nul = [Leader,Zone,Mode,Paramters] spawn fw_fnc_patrol;

## Description
Adds a Unit to the Patrol Module and based on the Parameters provided.

## Parameters
* `Leader` as `Object` - Leader of the Unit (if Unit is inside a vehicle it is the vehicle).
* `Zone` as `String` - Patrol Zone based on a marker. In some cases the input can be point marker.
* `Mode` as `String` - Patrol mode, for details see below (Default: "P").
* Optional: `Parameters` - Optional Parameters which are determined by the Mode. Some Modes do not have additional Parameters.

## Patrol Modes
* Mode "P" - Unit will Patrol in the provided Area (`Zone`).    
* Mode "R" - Unit will rush to its first waypoint in the Area (`Zone`), afterwards it transfers into Mode "P" automatically.    
* Mode "G" - Unit will move to a random position in the Area (`Zone`) and will search for and occupy nearby buildings.    
* Mode "H" - Unit will move to a random position in the Area (`Zone`) and hold.    
* Mode "RP" - Unit will enter Rampage Mode and hunt nearby players.    

## Examples  

Mode "P" - Patrol (Init Line Leader):
````sqf
nul = ["this",p0] spawn fw_fnc_patrol;
````
Alternate:
````sqf
nul = [this ,"p0","P"] spawn fw_fnc_patrol;
````

Mode "R" - Patrol (Init Line Leader):
````sqf
nul = ["this",p0,"R"] spawn fw_fnc_patrol;
````

Mode "RP" - Patrol (Init Line Leader):
````sqf
nul = ["this",p0,"RP"] spawn fw_fnc_patrol;
````


