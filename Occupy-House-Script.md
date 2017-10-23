_/Mission Folder/scripts/Zen_OccupyHouse.sqf_

* Randomly puts units into surrounding buildings
* Units will remain in their position
* Always execute on Group Leader Init Line

Parameters:
* Position as Position => getPosATL this (for use the Group Leader as reference)
* Units as Array => units group this
* Range as Integer => -1 means closest building, else range
* Optional put Units on Rooftops as Boolean (default: false)
* Optional evenly distribution as Boolean (default: false)

