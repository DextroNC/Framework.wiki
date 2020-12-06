nul = [Unit,AnimationType,CombatReady] spawn fw_fnc_ambientAnimation;

## Description
Adds an ambient animation to an AI unit.

## Parameters
* `Unit` as `Object` - The unit which should execute the animation.
* `AnimationType` as `Number` - See below for the available options.
* Optional (default: false): `CombatReady` as `Boolean` - AI will stop animation and transition into combat when combat is nearby.

## Animation Types

| Number        | Animation     |
| :-------------: |-------------|
| 0 |Stop Animation|
| 1 |Sit on Floor|
| 2 |Sit on Floor (Armed)|
| 3 |Squat|
| 4 |Squat (Armed)|
| 5 |Lean on Wall|
| 6 |Watch|
| 7 |Stand Idle|
| 8 |Stand Idle (No Weapon)|
| 9 |Stand Idle (Pistol)|
| 10|Guard|
| 11|Guard (Kneel)|
| 12|Listen To Briefing|
| 13|Briefing|
| 14|Briefing (Interactive)|
| 15|Listening Civilian|
| 16|Talking Civilian|
| 17|Listen To Radio|
| 18|Shield From Sun|
| 19|Navigate Aircraft|
| 20|Showing A Vehicle The Way|
| 21|Treat Wounded|
| 22|Wounded|
| 22|Wounded (General)|
| 24|Wounded (Leaning)|
| 25| Wounded (Head)|
| 26|Wounded (Chest)|
| 27|Wounded (Arm)|
| 28|Wounded (Leg)|
| 29|Shocked Civilian|
| 30|Hiding Civilian|
| 31 |Surrender|
| 32 |Sit Captured|
| 33 |Repair Vehicle (Stand)|
| 34 |Repair Vehicle (Kneel)|
| 35 |Repair Vehicle (Prone)|
| 36 |Dead|
| 37 |Dead (Leaning)|
| 38 |Dead (Sitting)|
| 39 |Lean On Table|
| 40 |Look Through Binoculars|
| 41 |Salute|


## Examples  

Unit init line in Editor:
````sqf
nul = [this, 1] spawn fw_fnc_ambientAnimation;
````