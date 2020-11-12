nul = [PickUp, Spawn, Type, Callsign, Delay, DropOff] spawn fw_fnc_exfilCall

## Description
Spawns a Helicopter on playerSide which will fly to a pick-up-point and wait until players tell him to lift off. If present it will fly to the DropOff (default marker name "dropoff") point, land and unload all players, otherwise it will fly to the Spawn and it will be deleted. After picking up units, it set following variable on the units "SR_Recovered" (_unit setVariable ["SR_Recovered",true,true]) which can be used on triggers to check VIP extraction (_unit getVariable ["SR_Recovered", false]). The command to lift off can be given by ace interaction with the helicopter both from the outside and the inside of the helicopter.

_! Note only Helicopters have a 90 seconds cooldown between calls. !_

## Parameters
* `Target` as `String` - Pick up Location (Markername).
* `Spawn` as `String` - Spawn Location of the Helicopter (Markername).
* `Type` as `String` - Classname of the Helicopter.
* Optional (default: nil): `DropOff` as `String` - DropOff Point where the Helicopter will unload its Cargo.

## Examples
Simple Call:
````sqf
nul = ["EXFIL", "STARTSPAWN", "RHS_UH60M", "dropoff"] spawn fw_fnc_exfilCall;
````

Trigger Condition for VIP extraction:
````sqf
VIP getVariable ["SR_Recovered",false]
````