_/Mission Folder/7R/fn_missionManager.sqf_

The Mission Manager helps in spawning units in phases and organizing counter attacks. Usually it is called by a trigger. You can add as many addition cases.

To Execute: 

`nul = [case number] spawn fw_fnc_missionManager;`

* Time Out => Use [sleep](https://community.bistudio.com/wiki/sleep) to pause during case
* Comments => Comment which cause does what `// Comment`
* No `nul=` required inside Mission Manager
* Variable Usage => You can variables and set them inside Mission Manager and have them as Trigger Condition