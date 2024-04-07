nul = [Unit, [EscapeRoute], SurrenderRange, useVehicles] spawn fw_fnc_hvt;

## Description
The HVT will start fleeing along the EscapeRoute when players are nearby (when array of markers provided) or will display ambient animation (if provided integer animationn number). He will surrender if a player is within the `SurrenderRange`.

The HVT will not be removed from the auto corpse removal.

## Parameters
* `Unit` as `Object` - The HVT.
* `EscapeRoute` as `Array of Strings` - The route the fleeing HVT will take (Markernames) OR `Ambient Animation` as `Integer` [Animation Options](https://github.com/DextroNC/Framework/wiki/fw_fnc_ambientAnimation)
* `SurrenderRange` as `Integer` - If a player is within this range to the HVT, the HVT will surrender.
* Optional (default: false): `useVehicles` as `Bool` - If true the HVT will use Vehicles on his escape.

## Additional Information
If the HVT reached his last EscapeRoute Point the HVT will following variable assigned as true `Unit setVariable ["SR_HVT_Escaped", true];`

This can be used on a trigger to evaluate weither the HVT succesfully fled (`hvt getVariable ["SR_HVT_Escaped", false]`)

## Examples
Default without Vehicles (HVT init line):
````sqf
nul = [this, ["f1","f2","f3","f4"],20] spawn fw_fnc_hvt;
````
Default with Vehicles (HVT init line):
````sqf
nul = [this, ["f1","f2","f3","f4"],20,true] spawn fw_fnc_hvt;
````
Default without fleeing, but with animation (squatting)
````sqf
nul = [this, 3,20] spawn fw_fnc_hvt;
````