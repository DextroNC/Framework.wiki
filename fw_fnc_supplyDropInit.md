nul = [Target, Spawn, Type, Callsign, Count, Mode] spawn fw_fnc_supplyDropInit;

## Description
Spawns a plane which will paradrop the supply boxes over the Target.

## Parameters
* `Target` as `String` - Drop location (Markername).
* `Spawn` as `String` - Plane will spawn on a line from Spawn to Target (Markername).
* `Type` as `String` - Plane Classname.
* `Count` as `Integer` - Amount of Boxes to drop (1-3).
* `Mode` as `Integer` - Mode 1: Infantry Supply Box; Mode 2: Vehicle Supply Box; Mode 3: Fortify Box; Mode 4: Special Supply Box

## Examples:
Default 2 Infantry Supply Boxes:
````sqf
nul = ["SD_DZ", "STARTSPAWN", "RHS_C130J", "Pegasus 1-1", 2, 1] spawn fw_fnc_supplyDropInit;
````
