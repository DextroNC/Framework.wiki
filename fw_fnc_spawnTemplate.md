nul = [Marker, Mode, TemplateNumber, [Parameters depending on mode],[Parameters depending on mode]] spawn fw_fnc_spawnTemplate;

## Description
Spawns a saved template with Various parameters passing it into UPSMON.

_! Note that the Mode you select often comes with different Parameters and Functions !_

## Parameters
### Patrol Mode
* `Marker` as `String` - Spawn Point for the Unit (Markername).
* `Mode` as `String` - "PATROL"
* `TemplateNumber` as `Integer` - The number of the saved Template you want to spawn.
* `ParameterArray` as `Array` - [UPSMON Parameters](https://github.com/DextroNC/Framework/wiki/UPSMON.sqf#parameters) without `Leader`
   * UPSMON `Zone`
   * UPSMON `Additional Parameters`

## Garrison Mode
* `Marker` as `String` - Spawn Point for the Unit (Markername).
* `Mode` as `String` - "GARRISON"
* `TemplateNumber` as `Integer` - The number of the saved Template you want to spawn.
* `ParameterArray` as `Array` - [Zen_OccupyHouse Parameters](https://github.com/DextroNC/Framework/wiki/Zen_OccupyHouse.sqf#parameters) without `Position` and `Units`
   * Zen_OccupyHouse `Radius`
   * Zen_OccupyHouse `Roofs`
   * Zen_OccupyHouse `EvenDistribution`

## Vehicle Mode
* `Marker` as `String` - Spawn Point for the Unit (Markername).
* `Mode` as `String` - "GARRISON"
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





## Examples