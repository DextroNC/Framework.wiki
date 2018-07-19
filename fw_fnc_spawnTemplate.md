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
   * UPSMON `Zone`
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