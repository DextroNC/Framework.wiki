nul = [Helipad, Type, Callsign, Delay, [CrewType]] spawn fw_fnc_reinfInit;

## Description
Spawns a Reinforcement Helicopter which stands by to transport players to the "REINF" marker.

## Parameters
* `Helipad` as `Object` - Helipad on which the Helicopter will spawn, it is also used as a logic.
* `Type` as `String` - Classname of the Helicopter.
* `Callsign` as `String` - Callsign of the Helicopter Group.
* `Delay` as `Integer` - Delay for the Helicopter spawn.
* `CrewType` as `Array of Strings` - Classnames for the Pilots and Crew [PilotClass, CrewClass].

## Examples
Default (Helipad init line):
````sql
nul = [this,"RHS_CH_47F","RODEO 1-1",0,["B_Helipilot_F", "B_Helicrew_F"]] spawn fw_fnc_reinfInit;
````