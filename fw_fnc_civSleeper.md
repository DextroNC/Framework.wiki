nul = [Unit, Mode] spawn fw_fnc_civSleeper;

## Description
Makes a Civilian Unit as Sleeper. A Sleeper would under conditions based of player interaction become a hostile.

## Parameters
* `Unit` as `Object` - The Unit which should be a Sleeper.
* `Mode` as `Integer` - Mode 1: Sleeper is a Suicide Bomber; Mode 2: Sleeper is a Shooter.

## Examples
Unit is a Sleeper Bomber (Code in Unit init line):
````sqf
nul = [this, 1] spawn fw_fnc_civSleeper;