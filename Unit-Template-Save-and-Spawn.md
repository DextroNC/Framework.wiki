# Save Template
_/Mission Folder/7R/Template/fn_saveTemplate.sqf_
* Saves a group as a Template
* Each Template needs a unique Number
* For Infantry => Execute on Group Leader Unit Init Line `nul = [this, tempalte number] spawn fw_fnc_saveTemplate;`
* For Vehicles => Execute on Vehicle Init Line `nul = [this, tempalte number] spawn fw_fnc_saveTemplate;`
* Example: `nul = [this, 1] spawn fw_fnc_saveTemplate;` - Saves Group as Template 1

# Spawn Template
_/Mission Folder/7R/Template/fn_spawnTemplate.sqf_

* Spawns Template Group and passes it to Patrol Script
* It has multiple Modes depeding on what you want

## Garrison Mode
`nul=["spawn marker name","GARRISON",dispersion range number, template number,allow units on roofs (true/false), equal dispersion over area (true/false)] spawn fw_fnc_spawnTemplate;`

Examples:
```` 
// Equal Spreading with Rooftops over 200m Radius from Spawn Location for Template 3
nul=["a1","GARRISON",200,3,true,true] spawn fw_fnc_spawnTemplate;

// Closest Building from spawn location for Template 4 without Rooftops and Equal Spreading
nul=["a2","GARRISON",-1,4,false,false] spawn fw_fnc_spawnTemplate;
````

## Patrol Mode
`nul=["spawn marker name","PATROL",template number,[UPSMON PARAMETERS]] spawn fw_fnc_spawnTemplate;`

## Vehicle Mode