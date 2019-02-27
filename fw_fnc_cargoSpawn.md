nul = [Mode,Pad] spawn fw_fnc_cargoSpawn;

## Description
Spawns a Support Box at the Pad.

## Parameters
* `Mode` as `Integer` - based on contents of `loadouts\upplyDropContent.sqf`.
* `Pad` as `Object` - Helipad which serves as the Spawn Location.

## Examples
Default Infantry Supply Box (`slingpad` is the default hard-coded Pad):
````sqf
nul = [1,slingpad] spawn fw_fnc_cargoSpawn;
````

`slingpad` is hardcoded Pad. Pilot self-interaction allows to spawn all boxes at `slingpad`.