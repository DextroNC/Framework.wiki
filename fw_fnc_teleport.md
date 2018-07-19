nul = [Mode, Target, Slot] spawn fw_fnc_teleport;

## Description
Teleports the initiator either to a Marker Position, Object Position or into a Vehicle.

## Parameters
* `Terminal` as `Object` - Automatically passed when executed with [addAction](https://community.bistudio.com/wiki/addAction).
* `Caller` as `Object` - Automatically passed when executed with [addAction](https://community.bistudio.com/wiki/addAction).
* `ID` as `Integer` - Automatically passed when executed with [addAction](https://community.bistudio.com/wiki/addAction).
* `Mode` as `Integer` - Mode 1: Teleport to Marker; Mode 2: Teleport to Object; Mode 3: Teleport into Vehicle.
* `Target` as `String / Object` - The Target location (Mode 1: Markername as String / Mode 2+3: as Object).
* Optional (only for Mode 3): `Slot` as `String` - Either "DRIVER", "GUNNER", "CARGO".

## Examples
Default Teleport to Marker (addAction on Terminal init line):
````sqf
this addAction ["Teleport to Marker", fw_fnc_teleport, [1,"MARKERNAME"], 0, true, true, "","",5];     
````
Into Vehicle as Gunner:
````sqf
this addAction ["Teleport to Marker", fw_fnc_teleport, [3,Vehicle,"GUNNER"], 0, true, true, "","",5];  
````