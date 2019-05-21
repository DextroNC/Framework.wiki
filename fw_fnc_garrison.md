nul = [Position,[Units],Radius,Mode] spawn fw_fnc_garrison;

## Description
Makes the units garrison random buildings within the given radius.

## Parameters
* `Position` as `Array` - Zone in which civilians spawn and operate (rectangle Area-Marker Name).
* `Units` as `Array of Objects` - Classnames of civilians on which the script randomly draws.
* `Radius` as `Integer` - Amount of Civilians spawned ("real" Civilians only).
* Optional (default: 0): `Mode` as `Integer` - 0: even filling, 1: building by building, 2: random filling.

## Examples  

Init line of a Units Leader:
````sqf
nul = [markerPos "p0",units group this,50] spawn fw_fnc_garrison;
````

Recommended for Bunkers (Position next to Bunker):
````sqf
nul = [markerPos "p0",units group this,5,1] spawn fw_fnc_garrison;
````




