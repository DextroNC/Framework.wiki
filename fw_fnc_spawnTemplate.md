nul = [Spawn, Mode, TemplateNumber, [Parameters depending on mode],[Parameters depending on mode]] spawn fw_fnc_spawnTemplate;

## Description
Spawns a saved template with Various parameters passing it into our Patrol Script.

When you provide instead of a template number an array of template numbers, it will select a random template out of the provided array.

_! Note that the Mode you select often comes with different Parameters and Functions !_

## Parameters
### Patrol Mode
* `Spawn` as `String` - Spawn Point for the Unit (Markername).
* `Mode` as `String` - "PATROL"
* `TemplateNumber` as `Integer` - The number of the saved Template you want to spawn.
* `ParameterArray` as `Array` - [Patrol Parameters](https://github.com/DextroNC/Framework/wiki/fw_fnc_patrol#parameters) without `Leader`
   * `Zone` (an area object)
   * `Mode` (Optional, default: "P")
   * `Parameters`

### Garrison Mode
* `Spawn` as `String` - Spawn Point for the Unit (Markername).
* `Mode` as `String` - "GARRISON"
* `TemplateNumber` as `Integer/Array` - The number of the saved Template you want to spawn.
* `ParameterArray` as `Array` - [Patrol Parameters](https://github.com/DextroNC/Framework/wiki/fw_fnc_garrison#parameters) without `Position` and `Units`
   * `Radius`
   * `Optional: Mode`

### Garrison Mode (ZEI)
* `Spawn` as `String` - Spawn Point for the Unit (Markername).
* `Mode` as `String` - "ZEI"
* `TemplateNumber` as `Integer/Array` - The number of the saved Template you want to spawn.

### Bunker Mode (ZEI)
* `Spawn` as `String` - Spawn Point for the Unit (Markername).
* `Mode` as `String` - "BUNKER"
* `TemplateNumber` as `Integer/Array` - The number of the saved Template you want to spawn.
* `ParameterArray` as `Array` (Optional)
   * `Radius` as `Integer`


### Vehicle Mode
* `Spawn` as `String` - Spawn Point for the Unit (Markername).
* `Mode` as `String` - "VEHICLE"
* `TemplateNumber` as `Integer/Array` - The number of the saved Template you want to spawn.
* `ParameterArray` as `Array`
   * `Waypoint` as `String` - Vehicle will drive to Waypoint, dismount and will get passed to our Patrol Script.
   * `LimitedSpeed` as `Bool` - Vehicle will drive to Waypoint at limited Speed.
   * `Patrol Array` - [Patrol Parameters](https://github.com/DextroNC/Framework/wiki/fw_fnc_patrol#parameters) without `Leader` this will apply for the entire crew on an unarmed vehicle and the Cargo on an armed vehicle.
      * `Zone`
      * `Mode`
      * `Optional: Parameters`
   * Optional: `Cargo Patrol Array` - alternate patrol parameters for the the cargo on an armed vehicle.
      * `Zone`
      * `Mode`
      * `Optional: Parameters`
   * Optional: `Split` as `Integer` (default: 4) - Group will split up in smaller Groups.

### Air Mode
* `Spawn` as `String` - Spawn Point for the Unit (Markername).
* `Mode` as `String` - "AIR"
* `TemplateNumber` as `Integer/Array` - The number of the saved Template you want to spawn.
* `Air Paramters` as `Array`
   * `WaypointPos` as `String` - Waypoint Position for the Aircraft (Markername).
   * `WaypointType` as `String` - [Arma 3 Waypoint Types](https://community.bistudio.com/wiki/Waypoint_types), most likely ("SAD", "MOVE", "LOITER").
   * `Behavior` as `String` - [Arma 3 Behaviour](https://community.bistudio.com/wiki/Waypoint_types), most likely ("SAFE","AWARE").
   * Optional: `PatrolZone` as `String` - This will make the Aircraft Patrol an area and overwrite WaypointType and Behavior (Markername).

## Examples
### Patrol Mode
Default Patrol Parameters spawning Template 5 inside the Patrol Zone which they will Patrol:
```sqf
["a1", "PATROL", 5, ["a1", "P"]] spawn fw_fnc_spawnTemplate;
```
Infantry Counter Attack spawned outside of Patrol Zone with forced Waypoint, using Template Unit 7:
```sqf
["is1", "PATROL", 7, ["a0", "R"]] spawn fw_fnc_spawnTemplate;
```
### Garrison Mode
Equal Spreading with Rooftops over 200m Radius from Spawn Location for Template 3:
```sqf
["a1", "GARRISON", 3, [200]] spawn fw_fnc_spawnTemplate;
```
Bunker (Bunker is closest Building to Spawn Position):
```sqf
["a2", "GARRISON", 4, [5, 1]] spawn fw_fnc_spawnTemplate;
```

### Garrison Mode (ZEI)
ZEI Garrison of closest Building:
```sqf
["o1", "ZEI", 4] spawn fw_fnc_spawnTemplate;
```

### Vehicle Mode
Default Vehicle Parameters spawning Template 9:
```sqf
["vs1", "VEHICLE", 9, ["is1", false, ["a1", "R"]]] spawn fw_fnc_spawnTemplate;
```
Vehicle Parameters spawning Template 11 with split-group-size 6:
```sqf
["vs2", "VEHICLE", 11, ["is2", false, ["a2", "R"], 6]] spawn fw_fnc_spawnTemplate;
```
### Air Mode
Enemy on the Hunt:
```sqf
["a1", "AIR", 5, ["a1", "SAD", "AWARE"]] spawn fw_fnc_spawnTemplate;
```
Air Patrol:
```sqf
["a1", "AIR", 5, ["a1", "SAD", "AWARE", "a1"]] spawn fw_fnc_spawnTemplate;
```