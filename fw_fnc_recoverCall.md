nul = [PickUp, Spawn, Type, Callsign, Delay, GroundTime] spawn fw_fnc_recoverCall;

## Description
Spawns a Helicopter on playerSide which will fly to a pick-up-point and wait until players tell him to lift off. Once it lifted off, it will set a Variable to the units inside (_unit setVariable ["SR_Recovered",true,true]).

_! Note only one Helicopter can be called at a time. It requires `RecoverLock= false;` to start which it will set to `true` during its run. Allowing only one working at a time. !_

## Parameters
* `Target` as `String` - Pick up Location (Markername).
* `Spawn` as `String` - Spawn Location of the Helicopter (Markername).
* `Type` as `String` - Classname of the Helicopter.
* `Callsign` as `String` - Callsign for the Helicopter Group.
* `Delay` as `Integer` - Additional delay between Execution and Helicopter spawn.
* Optional (default: 240): `GroundTime` as `Integer` - Maximum Time before Helicopter will lift off automatically.

## Examples
Simple Call:
````sqf
nul = ["Recover", "STARTSPAWN", "RHS_UH60M_ESSS", "Guardian 1-1", 0] spawn fw_fnc_recoverCall;
````

## Practical Usage
* Create a Pick up Location Marker (e.g. name `pickup`)
* Create a Area Trigger to allow calling a Recover Helicopter (e.g. variable name `pick_area`)
initPlayerLocal.sqf
````sqf
_condition= {(leader player == player) && player inArea pick_area};

_selfaction = ["7R_EZ","Call Recover","",{nul = ["pickup", "STARTSPAWN", "RHS_UH60M_ESSS", "Guardian 1-1", 0,90] spawn fw_fnc_recoverCall;},_condition] call ace_interact_menu_fnc_createAction;
[(typeOf player), 1, ["ACE_SelfActions", "7R_Header"], _selfaction ] call ace_interact_menu_fnc_addActionToClass;

````