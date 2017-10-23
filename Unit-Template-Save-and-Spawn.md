# Save Template
_/Mission Folder/7R/Template/fn_saveTemplate.sqf_
* Saves a group as a Template
* Each Template needs a unique Number
* For Infantry => Execute on Group Leader Unit Init Line `nul = [this, tempalte number] spawn fw_fnc_saveTemplate;`
* For Vehicles => Execute on Vehicle Init Line `nul = [this, tempalte number] spawn fw_fnc_saveTemplate;`
* Example: `nul = [this, 1] spawn fw_fnc_saveTemplate;` - Saves Group as Template 1

# Spawn Template
_/Mission Folder/7R/Template/fn_spawnTemplate.sqf_

* Spawns Template Group and passes it to Patrol Script
* It has multiple Modes depeding on what you want

## Garrison Mode
Parameters:
* Spawn Location as String of Marker Name
* Mode = "GARRISON" as String
* Template Number as Integer
* Array of Additional Parameters:
  * Range as Integer (-1 = only closest building)
  * Units placed on Roofs as Boolean (default: false)
  * Equal Spreading of Units as Boolean (default: false)

Examples:
```` 
// Equal Spreading with Rooftops over 200m Radius from Spawn Location for Template 3
nul=["a1","GARRISON",3,[200,true,true]] spawn fw_fnc_spawnTemplate;

// Closest Building from spawn location for Template 4 without Rooftops and Equal Spreading
nul=["a2","GARRISON",4,[-1,false,false]] spawn fw_fnc_spawnTemplate;
````

## Patrol Mode
Parameters:
* Spawn Location as String of Marker Name
* Mode = "PATROL" as String
* Template Number as Integer
* UPSMON Parameters (without 1st Parameters (this)) inside an Array
  * Patrol Zone Marker Name as String
  * Additional UPSMON Parameters as String
* Optional: Force Waypoint Parameter as Boolean (default: false)

*Force Waypoint Parameter results in the Group receiving a Waypoint within the UPSMON Patrol Zone, without getting passed to UPSMON from the start. Once the group reaches the Waypoint (gets close to it) it will get passed to UPSMON. Goal is having them spawn away from their Patrol Zone and have them charging towards it, before getting passed to UPSMON. Used for infantry-based Counter Attacks.*

Examples:
```` 
// Default Patrol Parameters spawning Template 5 inside the Patrol Zone which they will Patrol
nul=["a1","PATROL",5,["a1","SAFE","LIMITED","NOFOLLOW"]] spawn fw_fnc_spawnTemplate;

// Infantry Counter Attack spawned outside of Patrol Zone with forced Waypoint, using Template Unit 7
nul=["is1","PATROL",7,["a0","AWARE","FULL"],true] spawn fw_fnc_spawnTemplate;
````

## Vehicle Mode