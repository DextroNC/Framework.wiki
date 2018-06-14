_/Mission Folder/7R/fn_missionManager.sqf_

The Mission Manager helps in spawning units in phases and organizing counter attacks. Usually it is called by a trigger. You can add as many addition cases.

To Execute: 

```sqf
nul = [/*case number*/] spawn fw_fnc_missionManager;
```

* Time Out => Use [sleep](https://community.bistudio.com/wiki/sleep) to pause during case
* Comments => Comment which cause does what `// Comment`
* No `nul =` required inside Mission Manager
* Variable Usage => You can variables and set them inside Mission Manager and have them as Trigger Condition
* Parameter Init => You can add Mission Manager wide variables below the Parameter Init before the Switch-Do-Loop

### Example
```sqf
/* .... */
params ["_nbr"];
_template = [1,2,3,4,5];

// Phase Case means Phase
switch (_nbr) do {
    //Counter Attack Phase 1
    case 1: {
	["a1", "PATROL", (selectRandom _template), ["a1", "AWARE", "FULL"]] spawn fw_fnc_spawnTemplate; 
    };
    //Counter Attack Phase 2
    case 2: {
	["a2", "PATROL", (selectRandom _template), ["a2", "AWARE", "FULL"]] spawn fw_fnc_spawnTemplate;

	sleep 5;

	["a2", "PATROL", (selectRandom _template), ["a2", "AWARE", "FULL"]] spawn fw_fnc_spawnTemplate;
    };
};
/* .... */
```

#### Executing on a trigger

```sqf
nul = [1] spawn fw_fnc_missionManager;
```
This will spawn a patrol in **case 1** and will select a random template from _template array.
For more on templates click [here](https://github.com/DextroNC/Framework/wiki/Unit-Template-Save-and-Spawn).

![](https://sigfriedsimages.b-cdn.net/arma3_x64_2018-06-14_21-19-35.png)
