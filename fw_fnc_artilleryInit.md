nul = [Unit, Ammunition, Range, Cooldown, FlareOnly] spawn fw_fnc_artilleryInit;

## Description
Provides Artillery Support to AI units. 

Integrated into the Patrol Script with that only available to units under the patrol script. It supports in theory varius different Artillery Types, although optimized for vanilla Mortars.

## Parameters
* `Unit` as `Object` - The Mortar Vehicle operated by AI.
* `Ammunition` as `Integer` - Ammunition the Mortar Unit will have.  
* `Range` as `Integer` - Range in meters of the Mortar.
* `Cooldown` as `Integer` - Delay between fire-missions.
* Optional (default: false): `FlareOnly` as `Boolean` - Mortar will only fire Flares.

## Examples:
Basic Mortar (execute on Mortar Vehicle Init Line):
```sqf
nul = [this, 30, 1200, 60] spawn fw_fnc_artilleryInit;
```
Only Flare Mortar (execute on Mortar Vehicle Init Line):
```sqf
nul = [this, 30, 1200, 60, true] spawn fw_fnc_artilleryInit;
```
