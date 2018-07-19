nul = [Mode,Pad] spawn fw_fnc_cargoSpawn;

## Description
Spawns a Support Box at the Pad.

## Parameters
* `Mode` as `Integer` - Mode 1: Infantry Supply Box; Mode 2: Vehicle Supply Box; Mode 3: Fortification Box; Mode 4: Special Supply Box.
* `Pad` as `Object` - Helipad which serves as the Spawn Location.

## Examples
Default Infantry Supply Box (`slingpad` is the default hard-coded Pad):
````sqf
nul = [1,slingpad] spawn fw_fnc_cargoSpawn;
````

`slingpad` is hardcoded Pad. Pilot self-interaction allows to spawn all boxes at `slingpad`.