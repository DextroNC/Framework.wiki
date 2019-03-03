nul = [Spawn, Mode, TemplateNumber, [Parameters depending on mode],[Parameters depending on mode]] spawn fw_fnc_spawnTemplate;

## Description
Spawns a saved template with Various parameters passing it into UPSMON.

_! Note that the Mode you select often comes with different Parameters and Functions !_

## Parameters
### Patrol Mode
* `Spawn` as `String` - Spawn Point for the Unit (Markername).
* `Mode` as `String` - "PATROL"
* `TemplateNumber` as `Integer` - The number of the saved Template you want to spawn.
* `ParameterArray` as `Array` - [UPSMON Parameters](https://github.com/DextroNC/Framework/wiki/UPSMON.sqf#parameters) without `Leader`
   * UPSMON `Zone` (an area object)
   * UPSMON `Additional Parameters`

### Garrison Mode
* `Spawn` as `String` - Spawn Point for the Unit (Markername).
* `Mode` as `String` - "GARRISON"
* `TemplateNumber` as `Integer` - The number of the saved Template you want to spawn.
* `ParameterArray` as `Array` - [Zen_OccupyHouse Parameters](https://github.com/DextroNC/Framework/wiki/Zen_OccupyHouse.sqf#parameters) without `Position` and `Units`
   * Zen_OccupyHouse `Radius`
   * Zen_OccupyHouse `Roofs`
   * Zen_OccupyHouse `EvenDistribution`

### Vehicle Mode
* `Spawn` as `String` - Spawn Point for the Unit (Markername).
* `Mode` as `String` - "VEHICLE"
* `TemplateNumber` as `Integer` - The number of the saved Template you want to spawn.
* `ParameterArray` as `Array`
   * `Waypoint` as `String` - Vehicle will drive to Waypoint, dismount and will get passed to UPSMON.
   * `LimitedSpeed` as `Bool` - Vehicle will drive to Waypoint at limited Speed.
   * `UPSMON Array 1` - [UPSMON Parameters](https://github.com/DextroNC/Framework/wiki/UPSMON.sqf#parameters) without `Leader` this will apply for the entire crew on an unarmed vehicle and the Cargo on an armed vehicle.
      * UPSMON `Zone`
      * UPSMON `Additional Parameters`
   * Optional: `UPSMON Array 2` - [UPSMON Parameters](https://github.com/DextroNC/Framework/wiki/UPSMON.sqf#parameters) without `Leader` this will apply for the Cargo of an armed vehicle.
      * UPSMON `Zone`
      * UPSMON `Additional Parameters`

### Air Mode
* `Spawn` as `String` - Spawn Point for the Unit (Markername).
* `Mode` as `String` - "AIR"
* `TemplateNumber` as `Integer` - The number of the saved Template you want to spawn.
* `Air Paramters` as `Array`
   * `WaypointPos` as `String` - Waypoint Position for the Aircraft (Markername).
   * `WaypointType` as `String` - [Arma 3 Waypoint Types](https://community.bistudio.com/wiki/Waypoint_types), most likely ("SAD", "MOVE", "LOITER").
   * `Behavior` as `String` - [Arma 3 Behaviour](https://community.bistudio.com/wiki/Waypoint_types), most likely ("SAFE","AWARE").
   * Optional: `PatrolZone` as `String` - This will make the Aircraft Patrol an area and overwrite WaypointType and Behavior (Markername).

## Examples
### Patrol Mode
Default Patrol Parameters spawning Template 5 inside the Patrol Zone which they will Patrol:
````sqf
nul=["a1","PATROL",5,["a1","SAFE","LIMITED","NOFOLLOW"]] spawn fw_fnc_spawnTemplate;
````
Infantry Counter Attack spawned outside of Patrol Zone with forced Waypoint, using Template Unit 7:
````sqf
nul=["is1","PATROL",7,["a0","AWARE","FULL"],true] spawn fw_fnc_spawnTemplate;
````
### Garrison Mode
Equal Spreading with Rooftops over 200m Radius from Spawn Location for Template 3:
````sqf
nul=["a1","GARRISON",3,[200,true,true]] spawn fw_fnc_spawnTemplate;
````
Closest Building from spawn location for Template 4 without Rooftops and Equal Spreading:
````sqf
nul=["a2","GARRISON",4,[-1,false,false]] spawn fw_fnc_spawnTemplate;
````
### Vehicle Mode
Default Vehicle Parameters spawning Template 9:
````sqf
nul=["vs1","VEHICLE",9,["is1",false,["a1","SAFE"]]] spawn fw_fnc_spawnTemplate;
````
Vehicle Parameters spawning Template 11 with an mixed Vehicle and Optional Parameter for Cargo Group:
````sqf
nul=["vs2","VEHICLE",11,["is2",false,["a2","SAFE"],["a2","SAFE","LIMITED","NOFOLLOW"]]] spawn fw_fnc_spawnTemplate;
````
### Air Mode
Enemy on the Hunt:
````sqf
nul=["a1","AIR",5,["a1","SAD","AWARE"]] spawn fw_fnc_spawnTemplate;
````
Air Patrol:
````sqf
nul=["a1","AIR",5,["a1","SAD","AWARE","a1"]] spawn fw_fnc_spawnTemplate;
````