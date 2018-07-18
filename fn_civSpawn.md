nul = [Zone,[Classnames],Count,SuicideBombers,SleeperBomber,SleeperShooter] spawn fw_fnc_civSpawn;

This Function allows you to spawn both Civilians and Suicide Bombers. Either execute on a Trigger Activation or in the Mission Manager.  
Civilians will randomly do one out of following three things: Patrol randomly in the Zone, idle nearby of a road or randomly idle inside a building.  
Suicide Bombers will patrol until a player is close, then they will charge them, shout and blow up.

Parameters:
* Zone Markername as String
* Array of Civilian Classnames (Strings) as Array
* Amount of Civilians as Integer
* Optional: Amount of Suicide Bombers as Integer (default:0)

Example:  
````
// 10 Civilians without Suicide Bombers
nul=["a0",["CivilianClassname_01","CivilianClassname_02","CivilianClassname_03"],10] spawn fw_fnc_civSpawn;

// 12 Civilians and 2 Suicide Bombers
nul=["a1",["CivilianClassname_01","CivilianClassname_02","CivilianClassname_03"],8,2] spawn fw_fnc_civSpawn;
````





