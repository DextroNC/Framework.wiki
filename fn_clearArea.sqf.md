nul = [_trigger,[_excludedUnits]] spawn fw_fnc_clearArea;

## Description
Deletes all AI from an the area of a trigger excluding the units given in an optional array and players.

## Parameters
* `Trigger` as `Object` - Trigger defining the Area.
* `Excluded Units` as `Array` - Units which will not be deleted.

## Examples
Delete all Units (onActivation of Trigger which also Defines Area):
```sqf
nul = [thisTrigger] spawn fw_fnc_clearArea;
```
Delete Units excluding VIPs (onActivation of Trigger which also Defines Area):
```sqf
nul = [thisTrigger,[vip1,vip2]] spawn fw_fnc_clearArea;
```
