nul = [Terminal, Caller, ID, [Target, Spawn, Height, Callsign, Static]] spawn fw_fnc_paraDrop;

## Description
Teleports all Players close to the Terminal into the Plane which will fly over the Target and drop them out. Plane will fly a straight line from the Spawn over the Target to the despawn point. The Spawn is used to calculate the actual spawn point. The plane will fly along the direction from the Spawn to Target.

## Parameters
* `Terminal` as `Object` - Automatically passed when executed with [addAction](https://community.bistudio.com/wiki/addAction).
* `Caller` as `Object` - Automatically passed when executed with [addAction](https://community.bistudio.com/wiki/addAction).
* `ID` as `Integer` - Automatically passed when executed with [addAction](https://community.bistudio.com/wiki/addAction).
* `Target` as `String` - Location where it will start dropping out players (Markername).
* `Spawn` as `String` - Used to calculate the Spawnpoint of the Plane (Markername).
* `Height` as `Integer` - Height the Plane flys at (above sea level).
* `Callsign` as `String` - Callsign of the Plane Group.
* Optional (default: false): `Static` as `Bool` - Players will be attached to a static line parachute when dropped out (only works if they do not have parachutes equipped). Height will not take effect.

## Examples
Default Execution with addAction attached to an Object (Object init line):
````sql
this addAction ["<t color='#FF0000'>Start Paradrop All Near Units</t>",{nul = _this spawn fw_fnc_paraDrop}, ["dz","paraStart",2500,"Windrunner 1-1"], 0, true, true, "", "leader player == player", 3];  
````
Static Line Drop (Object init line):
````sql
this addAction ["<t color='#FF0000'>Start Paradrop All Near Units</t>",{nul = _this spawn fw_fnc_paraDrop}, ["dz","paraStart",2500,"Windrunner 1-1",true], 0, true, true, "", "leader player == player", 3];  
````