These code snippets can be copy-pasted by the mission maker in the debug console and executed to perform various tasks.

## Kill all enemy units (Server exec)
Kills all opfor and independent units.
```sqf
{if (side _x == opfor || side _x == independent) then {_x setDamage 1}} forEach allUnits;
```
## End mission (Global exec)
Ends the mission with a success (end1) or failure (end2).
```sqf
"end1" call BIS_fnc_endMission;
```
```sqf
"end2" call BIS_fnc_endMission;
```

## Heal all units (Server exec)
Will heal all units, also wakes unconscious units up.
```sqf
{[objNull, _x] call ace_medical_fnc_treatmentAdvanced_fullHealLocal} forEach allUnits;
```

## Respawn all units (Global exec)
Will force all dead players to respawn instantly.
```sqf
[] spawn fw_fnc_forceRespawn;
```

## Give zeus (Local exec)
Will give Zeus to the player executing the command.
```sqf
[player, (allCurators select 0)] remoteExec ["assignCurator", 2];
```

## Trigger debrief (Global exec)
Will delete all enemy units, give a message to players and enable the "debrief" section in the map menu.
```sqf
[] call fw_fnc_debrief;
```

## Exclude body from cleanup script
```sqf
unit setVariable ["SR_NoRemoval", true,true]
```

## Add vehicle loadout on preplaced vehicles. 
```sqf
if (isServer) then {nul= [this, 2] execVM "loadouts\_vehicle_cargo_content.sqf";};
```
2 = infantry
3 = Echo
4 = Fox

If you want to add stuff to the infantry/echo/fox loadout or have british vic that needs ammo you can do that here: 
_vehicle_cargo_content.sqf 

## Add supply loadout on preplaced supply drops. 
```sqf
if (isServer) then {nul= [this, 1] execVM "loadouts\_supply_drop_content.sqf";};
```