nul = [PickUp, Spawn, Type, Callsign, Delay, GroundTime] spawn fw_fnc_recoverCall;

## Description
Spawns a Helicopter on playerSide which will fly to a pick-up-point and wait until players tell him to lift off. If present it will fly to the DropOff point, land and unload all players, otherwise it will fly to the Spawn and it will be deleted.

_! Note only one Helicopter can be called at a time. It requires `ExfilHelolock = false;` to start which it will set to `true` during its run. Allowing only one working at a time. !_

## Parameters
* `Target` as `String` - Pick up Location (Markername).
* `Spawn` as `String` - Spawn Location of the Helicopter (Markername).
* `Type` as `String` - Classname of the Helicopter.
* `Callsign` as `String` - Callsign for the Helicopter Group.
* `Delay` as `Integer` - Additional delay between Execution and Helicopter spawn.
* Optional (default: nil): `DropOff` as `String` - DropOff Point where the Helicopter will unload its Cargo.

## Examples
Simple Call:
````sqf
nul = ["EXFIL", "STARTSPAWN", "RHS_UH60M", "Rodeo 2-1", 0] spawn fw_fnc_exfilCall;
````
