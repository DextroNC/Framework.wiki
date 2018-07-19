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

## Examples