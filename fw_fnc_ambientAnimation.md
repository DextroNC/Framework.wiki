nul = [Unit,AnimationType,CombatReady] spawn fw_fnc_civSpawn;

## Description
Adds an ambient animation to an AI unit.

## Parameters
* `Unit` as `Object` - The unit which should execute the animation.
* `AnimationType` as `Number` - See below for the available options.
* Optional (default: false): `CombatReady` as `Boolean` - AI will stop animation and transition into combat when combat is nearby.

## Animation Types

| Number        | Animation     |
| :-------------: |:-------------:|
| 1      | right-aligned |
| 2      | centered      |
| 3 | are neat      |

## Examples  

Unit init line in Editor:
````sqf
nul = [this, 1] spawn fw_fnc_ambientAnimation;
````