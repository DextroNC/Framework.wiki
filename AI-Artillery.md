# AI Artillery
nul = [Unit, Ammunition, Range, Cooldown] spawn fw_fnc_artilleryInit;

Provides Artillery Support to AI units. 

Integrated into the Patrol Script with that only available to units under the patrol script. It supports in theory varius different Artillery Types, although optimized for vanilla Mortars.

Parameters:
* Unit as Object 
* Ammunition as Integer
* Range as Integer
* Cooldown between Fire Missions as Integer

Examples:
```sqf
// Basic Mortar (execute on Mortar Vehicle Init Line):
nul = [this, 30, 1200, 60] spawn fw_fnc_artilleryInit;
```
