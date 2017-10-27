_/Mission Folder/7R/Teleport/fn_teleport.sqf_

Used together with [addAction](https://community.bistudio.com/wiki/addAction).

Create a teleporter, usually the addAction is placed on a flagpole.

Parameters:
* Mode as Integer
    * 1: Teleport to Marker
    * 2: Teleport to Object
    * 3: Teleport into Vehicle
* Depeding on Mode selected
    * 1: Markername as String
    * 2: Object as Object
    * 3: Vehicle as Object
    * 3: Positionname as String (Driver, Commander, Gunner, Cargo)

Examples:
```` 
// Teleport to Marker
this addAction ["Teleport to Marker", fw_fnc_teleport, [1,"MARKERNAME"], 0, true, true, "","",5];   

// Teleport to Object
  this addAction ["Teleport to Object", fw_fnc_teleport, [2,ObjectVariableName], 0, true, true, "","",5];  

// Teleport into Vehicle as Driver
this addAction ["Teleport into Vehicle", fw_fnc_teleport, [3,VehicleObject,"Driver"], 0, true, true, "","",5];  

// Teleport into Vehicle as Gunner
this addAction ["Teleport into Vehicle", fw_fnc_teleport, [3,VehicleObject,"Gunner"], 0, true, true, "","",5];
````  