nul=[Flag, [MarkerParameters]] spawn fw_fnc_flag;

## Description
Changes a Flag to a 7R-Flag and creates a Marker.

## Parameters
* `Flag` as `Object` - Flag to change.
* Optional: `MarkerParameters` as `Array` - [Name, Description, Color, Type]
** `Name` as `String` - Name of the Marker (can be used as teleport target).
** `Description` as `String` - Marker Description shown on the map.
** Optional (default: "ColorBLUFOR"): `Color` as `String` - [Marker Color](https://community.bistudio.com/wiki/CfgMarkerColors_Arma_3).
** Optional (default: "hd_join"): `Type` as `String` - [Marker Type](https://community.bistudio.com/wiki/cfgMarkers).

## Example
Default:
````sqf
nul=[flag1, ["farm", "Farm House"]] spawn fw_fnc_flag;
````