nul = [Trigger, Door Chance, Building Chance, Excluded Buildings] spawn fw_fnc_debrief;

## Description
Randomly locks a number door in the defined trigger using the provided "Door Chance" and "Building Chance" parameters.

## Parameters
* `Trigger` as `Object` - Trigger defining the Area.
* `Door Chance` as `Number` (optional, default: .1) - Number defining the probability any door within a selected building will be locked.
* `Building Chance` as `Number` (optional, default: 1) - Number defining the probability any building within the trigger area will be selected.
* `Excluded Buildings` as `Array` (optional, default: "[]") - Buildings which will never have any locked doors.

## Examples
Example Call (Executed Within Trigger):
```sqf
nul = [thisTrigger,0.33,0.5] spawn fw_fnc_lockAreaDoors;
```

Lock All Doors within Area (Executed Within Trigger):
```sqf
nul = [thisTrigger,1,1] spawn fw_fnc_lockAreaDoors;
```