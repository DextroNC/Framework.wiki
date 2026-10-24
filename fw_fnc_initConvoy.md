SR_Convoy = [_initialMarker, _convoyTemplates, _waypointMarkers] call fw_fnc_initConvoy;

## Description
Given a list of vehicle templates and waypoints, this spawns a convoy of AI vehicles that will drive together to the given destination, realistically responding to contact along the path and maintaining the convoy by managing speed and spacing

## Parameters
* `_initialMarker` as `String` - The marker from where the convoy will initially start.
* `_convoyTemplates` as `Array of Integers` - An array of vehicle templates as defined by `fw_fnc_saveTemplate`. This defines which vehicles form the convoy and their order (first in the array is first in the convoy, second is second, etc.)
* `_waypointMarkers` as `Array of Strings` - This defines the path the convoy will take.
* Optional (default: 35): `_spacing` as `Integer` - The spacing in meters for the vehicles in the convoy.
* Optional (default: 60): `_speed` as `Integer` - The maximum speed in kph for the vehicles in the convoy.

## Additional Information
The data for the convoy is saved to a logic entity who is returned by this function. To access this data, the convoy needs to be saved to a variable, and the broadcast to all clients with the publicVariable command.

When a convoy reaches its intended destination, it sets a flag to true. To access this flag: 
```sqf
(SR_Convoy getVariable ["leadVic",objNull]) getVariable ["convoy_arrived", false]
```

When a convoy is stopped (either from contact or reaching its destiantion), it sets a flag to true. To access this flag: 
```sqf
(SR_Convoy getVariable ["leadVic",objNull]) getVariable ["convoy_terminate", false]
```

You can combine these to check for an ambush:
```sqf
((SR_Convoy getVariable ["leadVic",objNull]) getVariable ["convoy_terminate", false]) && 
!((SR_Convoy getVariable ["leadVic",objNull]) getVariable ["convoy_arrived", false])
```

If for whatever reason you need to retrieve the list of vehicles in the convoy, use:
```sqf
SR_Convoy getVariable ["convVehicles",[]]
```

For example, you can use this to check if certain number of vehicles have been destroy, damaged, or abandoned for an objective:
```sqf
{
	!alive _x || (damage _x > 0.8) || (crew _x isEqualTo [])
} count (SR_Convoy getVariable ["convVehicles",[]]) >= <number of disabled vics for obj to succeed>
```

For more information on how to use the convoy in a mission see [the Convoy Ambush section in Mission Objectives](https://github.com/DextroNC/Framework/wiki/Mission-Objectives#Convoy_Ambush:~:text=%3A,-Condition%20%28Convoy).

## Examples
Default (in a mission manager case):
```sqf
SR_Convoy = [
	"convoy_spawn", // spawn marker
	[6,5,4,3,2,6], // convoy definition
	["wp_0","wp_1","wp_2"] // convoy path
] call fw_fnc_initConvoy;
publicVariable "SR_Convoy"; // Remember to broadcast!
```
Default with Optional Spacing and Speed Parameters Defined (in a mission manager case):
```sqf
SR_Convoy = [
	"convoy_spawn", // spawn marker
	[6,5,4,3,2,6], // convoy definition
	["wp_0","wp_1","wp_2"], // convoy path
	35, // convoy spacing (meters)
	60, // convoy speed (kph)
] call fw_fnc_initConvoy;
publicVariable "SR_Convoy"; // Remember to broadcast!
```