nul = [Vehicle,[Route],SpeedLimit,[UPSMON]] spawn fw_fnc_vehiclePatrol;

## Description
A vehicle will follow a patrol path. When in contact with players the unit will be switch into UPSMON.

## Parameters
* `Vehicle` as `Object` - The Vehicle which should patrol.
* `Route` as `Array of Strings` - Points it will base its Patrol Route off (Markernames as Strings).
* `SpeedLimit` as `Integer` - Speedlimit the vehicle will not surparss in km/h.
* `UPSMON` as `Array of Strings` - [UPSMON Parameters](https://github.com/DextroNC/Framework/wiki/UPSMON.sqf)s (without the Unit itsself, e.g. Zone + Additional Optional Parameters).

## Examples
Standard Vehicle Patrol (Vehicle init line):
````sqf
nul = [this,["m1","m2","m3"],50,["p0","AWARE"]] spawn fw_fnc_vehiclePatrol;
````