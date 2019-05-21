/7R/AI/PatrolModule/fn_patrolInit.sqf

# Description
Following Parameters can be adjusted by the Mission Maker to influence AI Patrol Behaviour. Do not change any Parameter not mentioned here.

# Parameters
* `SR_Debug` as `Bool` (Default: false) - Enables Debug Mode for Partol Function.
* `SR_Flee` as `Integer` (Default: 10, Min: 0, Max: 100) - Chance of a Group deciding to flee after suffering losses.
* `SR_Surrender` as `Integer` (Default: 10, Min: 0, Max: 100) - Chance of a Group deciding to surrender after suffering losses.
* `SR_Charge` as `Integer` (Default: 10, Min: 0, Max: 100) - Chance of a Group deciding to charge after suffering losses.
* `SR_RAMPAGE_DISTANCE` as `Integer` (Default: 2000) - Longest distance for Group to hunt Players e.g. in order for the Unit to hunt, a Player must be within this range.