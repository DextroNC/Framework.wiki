nul = [Trigger,Excluded Units] spawn spawn fw_fnc_rampageArea;

## Description
Makes all AI in the area of the trigger rampage. Excludes units given in the optional array. 

## Parameters
* `Trigger` as `Object` - Trigger defining the Area.
* `Excluded Units` as `Array` - Units which will not be deleted.

## Examples
Rampages all Units (onActivation of Trigger which also Defines Area):
```sqf
nul = [thisTrigger] spawn fw_fnc_rampageArea;
```
Delete Units excluding VIPs (onActivation of Trigger which also Defines Area):
```sqf
nul = [thisTrigger,[vip1,vip2]] spawn fw_fnc_rampageArea;
```

Optional trigger setting:
* `Condition`: Phase==2
* `Activation`: nul = [thisTrigger] spawn fw_fnc_rampageArea;

Trigger can only be activated after Phase 2 of the Mission manager has been activated/spawned.

