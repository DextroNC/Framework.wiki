nul = Terminal, Caller, ID, [Type, Pad, Cargo]] spawn fw_fnc_vehicleSpawn;

## Description
Allows spawning a Vehicle at a Pad. Before spawning the Pad will be cleared.

## Parameters
* `Terminal` as `Object` - Automatically passed when executed with [addAction](https://community.bistudio.com/wiki/addAction).
* `Caller` as `Object` - Automatically passed when executed with [addAction](https://community.bistudio.com/wiki/addAction).
* `ID` as `Integer` - Automatically passed when executed with [addAction](https://community.bistudio.com/wiki/addAction).
* `Type` as `String` - Classname of the Vehicle.
* `Pad` as `Object` - Pad the Vehicle is spawned at.
* Optional (default: 0): `Cargo` as `Integer` - deploys case from vehicle loadout file `loadouts\VehicleCargoContent.sqf`.

## Examples
Default (addAction on Terminal init line):
````sqf
this addaction ["Spawn Vehicle RG33", fw_fnc_vehicleSpawn,["rhsusf_rg33_wd",v_pad]];
````