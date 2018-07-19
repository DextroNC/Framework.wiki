nul = [Terminal, Caller, ID, [Type, Pad, Cargo,[PylonArray]]] spawn fw_fnc_heloSpawn;

## Description
Allows spawning a Helicopter at a Pad. Before spawning the Pad will be cleared.

## Parameters
* `Terminal` as `Object` - Automatically passed when executed with [addAction](https://community.bistudio.com/wiki/addAction).
* `Caller` as `Object` - Automatically passed when executed with [addAction](https://community.bistudio.com/wiki/addAction).
* `ID` as `Integer` - Automatically passed when executed with [addAction](https://community.bistudio.com/wiki/addAction).
* `Type` as `String` - Helicopter Classname.
* `Pad` as `Object` - Helipad on which the Helicopter will spawn.
* Optional (default: false): `Cargo` as `Bool` - Helipad on which the Helicopter will spawn.
* Optional: `PylonArray` as `Array` - [Check BIS Wiki](https://community.bistudio.com/wiki/setPylonLoadOut)
** `pylonNameIndex` as `String`
** `magazineName` as `String`
** `forced` as `Bool`
** `turret` as `Integer`

## Examples


Wildcat with custom Pilons for Pilot Turret:
````sqf
this addaction ["Spawn 7R AW159 Armed Heavy", fw_fnc_heloSpawn,["SR_AW159_A_Black",pad,false,[["PylonRight1","PylonRack_3Rnd_LG_scalpel",true]]]];
```` 