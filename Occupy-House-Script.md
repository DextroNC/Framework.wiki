_/Mission Folder/scripts/Zen_OccupyHouse.sqf_

* Randomly puts units into surrounding buildings
* Units will remain in their position
* Always execute on Group Leader Init Line

Parameters:
* Position as Position => getPosATL this (for use the Group Leader as reference)
* Units as Array => units group this
* Range as Integer => -1 means closest building incl. Bunkers, else range
* Optional put Units on Rooftops as Boolean (default: false)
* Optional evenly distribution as Boolean (default: false)

Examples:
```` 
// Closest Building with using rooftops (reference position Group Leader)
Nul = [getPosATL this, units group this, -1, true] execVM "scripts\Zen_OccupyHouse.sqf";

// 200m Range with even distribution and without using rooftops
Nul = [getPosATL this, units group this, 200, false, true] execVM "scripts\Zen_OccupyHouse.sqf";

// Bunker (reference position Group Leader, place them close to the Bunker)
Nul = [getPosATL this, units group this, -1] execVM "scripts\Zen_OccupyHouse.sqf";
````
