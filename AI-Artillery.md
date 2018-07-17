nul = [Unit, Ammunition, Range, Cooldown] spawn fw_fnc_artilleryInit;

# Description
Provides Artillery Support to AI units. 

Integrated into the Patrol Script with that only available to units under the patrol script. It supports in theory varius different Artillery Types, although optimized for vanilla Mortars.

# Parameters
* `Unit` - `Object`
* `Ammunition` - `Integer`
* `Range` - `Integer`
* `Cooldown` - `Integer` describing time between Fire Missions 

# Examples:
```sqf
// Basic Mortar (execute on Mortar Vehicle Init Line):
nul = [this, 30, 1200, 60] spawn fw_fnc_artilleryInit;
```
