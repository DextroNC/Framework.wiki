Nul = [Position, Units, Radius, Roofs, EvenDistribution] execVM "scripts\Zen_OccupyHouse.sqf";

## Description
Teleports the given Units into buildings with in the Radius of the Position. They will hold position and keep the buildings occupies. This also works for Bunkers (Buildings before Bunkers).

## Parameters
* `Position` as `Array` - Position from which the Units will get distributed. Center of the Radius.
* `Units` as `Array` - All Units which will be distributed.
* `Radius` as `Integer` - Radius from the Position with in Buildings and Bunkers will be occupies.

## Examples
Default to evenly populate area (Group Leader init line):
````sqf
Nul = [getPos this, units group this, 100] execVM "scripts\Zen_OccupyHouse.sqf";
````
Bunker Occupation (Group Leader init line, units placed close to Bunker):
````sqf
Nul = [getPos this, units group this, 20] execVM "scripts\Zen_OccupyHouse.sqf";
````