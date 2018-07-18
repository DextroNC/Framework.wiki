nul = [Unit, AreaTrigger] spawn fw_fnc_repairStation;

## Description
Vehicles will be repaired, refueled and rearmed.

## Parameters
* `Unit` as `Object` - Unit to repair.
* `Trigger` as `Object` - Area Trigger which outlines the Repair Zone.

## Examples
Trigger Condition:
````sql
player == driver (objectParent player) && vehicle player in thisList	
````
Trigger OnActivation:
````sql
nul = [player,thisTrigger] spawn fw_fnc_repairStation;
````