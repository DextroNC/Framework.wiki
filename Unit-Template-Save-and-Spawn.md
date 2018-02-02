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
* When a Marker is an Area Marker, it will select a random position within the Marker Area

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

Force Waypoint Parameter:
*Results in the Group receiving a Waypoint within the UPSMON Patrol Zone, without getting passed to UPSMON from the start. Once the group reaches the Waypoint (gets close to it) it will get passed to UPSMON. Goal is having them spawn away from their Patrol Zone and have them charging towards it, before getting passed to UPSMON. Used for infantry-based Counter Attacks.*

Examples:
```` 
// Default Patrol Parameters spawning Template 5 inside the Patrol Zone which they will Patrol
nul=["a1","PATROL",5,["a1","SAFE","LIMITED","NOFOLLOW"]] spawn fw_fnc_spawnTemplate;

// Infantry Counter Attack spawned outside of Patrol Zone with forced Waypoint, using Template Unit 7
nul=["is1","PATROL",7,["a0","AWARE","FULL"],true] spawn fw_fnc_spawnTemplate;
````

## Vehicle Mode
Parameters:
* Spawn Location as String of Marker Name
* Mode = "VEHICLE" as String
* Template Number as Integer
* Parameter Array:
  * Insertion Waypoint Marker Name as String
  * Limited Speed (insertion) as Boolean
  * UPSMON Parameters (without 1st Parameters (this)) inside an Array
    * Patrol Zone Marker Name as String
    * Additional UPSMON Parameters as String
  * Optional: UPSMON Parameters 2 (without 1st Parameters (this)) inside an Array
    * Patrol Zone Marker Name as String
    * Additional UPSMON Parameters as String

**Insertion:**
*The Vehicle will drive to the Insertion Waypoint and if the vehicle does not have Weaponry all units will disembark and get passed to UPSMON.*

**Optional 2nd UPSMON Parameter Array:**
*If the Vehicle has Weaponry the Crew mandatory to man keep the Vehicle Functional (Driver, Gunner, Commander) will remain in the vehicle and will be passed to UPSMON with Parameter Array 1. The Cargo of the Vehicle will split into a second group and will be passed to UPSMON with Parameter Array 2. If Array 2 is not present, the Cargo will get passed with Array 1.*

Examples:
```` 
// Default Vehicle Parameters spawning Template 9
nul=["vs1","VEHICLE",9,["is1",false,["a1","SAFE"]]] spawn fw_fnc_spawnTemplate;

// Vehicle Parameters spawning Template 11 with an mixed Vehicle and Optional Parameter for Cargo Group
nul=["vs2","VEHICLE",11,["is2",false,["a2","SAFE"],["a2","SAFE","LIMITED","NOFOLLOW"]]] spawn fw_fnc_spawnTemplate;
````


## Air Mode
Parameters:
* Spawn Location as String of Marker Name
* Mode = "PATROL" as String
* Template Number as Integer
* Air Parameters inside an Array
  * Waypoint Marker Name as String
  * Waypoint Type as String ("Move", "Loiter", "Sentry", "SAD", ...)
  * Waypoint Bevavior as String ("SAFE", "AWARE", ...)
  * Optional: Patrol Zone Marker as String

Patrol Zone Parameter:
*Overwrite all other settings and let the Aircraft patrol in the marker area.*

Examples:
```` 
// Enemy on the Hunt
nul=["a1","AIR",5,["a1","SAD","AWARE"]] spawn fw_fnc_spawnTemplate;

// Air Patrol
nul=["a1","AIR",5,["a1","SAD","AWARE","a1"]] spawn fw_fnc_spawnTemplate;
```
