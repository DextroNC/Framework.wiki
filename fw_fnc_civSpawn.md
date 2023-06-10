nul = [Zone,[Classnames],Count,SuicideBombers,SleeperBomber,SleeperShooter] spawn fw_fnc_civSpawn;

## Description
Spawns Civilians in an Area which will randomly patrol, occupy buildings or stand nearby roads. Further it allows to spawn in addition Suicide Bombers and Sleepers. Sleepers are Civilians which under conditions will turn hostile.

Use square zones whenever possible for this function. Because when defining a zone, only the "A" size is used in the script.

## Parameters
* `Zone` as `String` - Zone in which civilians spawn and operate (rectangle Area-Marker Name).
* `Classnames` as `Array of Strings` - Classnames of civilians on which the script randomly draws.
* `Count` as `Integer` - Amount of Civilians spawned ("real" Civilians only).
* Optional (default: 0): `SuicideBombers` as `Integer` - Amount of Suicide Bombers spawned in the area.
* Optional (default: 0): `SleeperBomber` as `Integer` - Amount of Sleeper Bombers spawned in the area.
* Optional (default: 0): `SleeperShooter` as `Integer` - Amount of Sleeper Shooters spawned in the area.

## Examples  

Only Civilians 7 in an Area:
````sqf
nul = ["p0",["LOP_CHR_Civ_Tak"],7] spawn fw_fnc_civSpawn;
````

5 Civilians and 2 Suicide Bombers in an Area:
````sqf
nul = ["p0",["LOP_CHR_Civ_Tak"],5,2] spawn fw_fnc_civSpawn;
````

9 Civilians and 0 Suicide Bombers, but 1 Sleeper each in an Area:
````sqf
nul = ["p0",["LOP_CHR_Civ_Tak"],9,0,1,1] spawn fw_fnc_civSpawn;
````







