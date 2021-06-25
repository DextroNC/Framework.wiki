# Helo Spawn
_/Mission Folder/7R/Spawn/fn_heloSpawn.sqf_

Used together with [addAction](https://community.bistudio.com/wiki/addAction).

Allows the spawning of Helicopters, allowing a unified Inventory.

Parameters:
* Classname as String
* Spawn Position Object as Object
* Optional: Unified Inventory as Boolean (default: false)
* Optional: Pylon Details as Array ````[[pylon name, magazine name, forced, turret],[pylon name, magazine name, forced, turret]]````

Example:
````
// pad = landing pad invisible

// UH 60 Blackhawk without Unified Inventory
this addaction ["<t color='#00FF00'>" +"Spawn UH-60", fw_fnc_heloSpawn,["RHS_UH60",pad]];

// Wildcat Heavy Version with without Unified Inventory
this addaction ["<t color='#00FF00'>" +"Spawn 7R AW159 Armed Heavy", fw_fnc_heloSpawn,["SR_AW159_A_Black",pad,false,[["PylonRight1","PylonRack_3Rnd_LG_scalpel",true]]]]; 
````
Changing Pylons

To allow for the pylons of Helicopters or Jets to be changed by the pilots, an ammo truck is needed. You can use any truck that has Ammo in the name or you can set a truck's attributes to is Ammo in the ACE settings menu. The vehicle does not need to be manned but it does need to be quite close to the Helicopter or Jet.

# Vehicle Spawn
_/Mission Folder/7R/Spawn/fn_vehicleSpawn.sqf_

Used together with [addAction](https://community.bistudio.com/wiki/addAction).

Allows the spawning of Vehicles, allowing a unified Inventory.

Parameters:
* Classname as String
* Spawn Position Object as Object
* Optional: Unified Inventory as Boolean (default: false)

Example:
````
// vpad = landing pad invisible

// Spawn Vehicle without Unified Loadout
this addaction ["<t color='#00FF00'>" +"Spawn Vehicle", fw_fnc_vehicleSpawn,["B_T_LSV_01_armed_F",v_pad]];

// Spawn Vehicle with Unified Loadout
this addaction ["<t color='#00FF00'>" +"Spawn Vehicle", fw_fnc_vehicleSpawn,["B_T_LSV_01_armed_F",v_pad]];
````

# Unified Loadout
_/Mission Folder/7R/VehicleCargoContent.sqf_

Edit the Vehicle Cargo Content File. It will resemble the Unified Inventory Content.
