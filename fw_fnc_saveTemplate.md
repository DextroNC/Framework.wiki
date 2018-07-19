nul = [Leader, TemplateNumber] spawn fw_fnc_saveTemplate;

## Description
Save a Group or Vehicle as a Template to be spawned by `fw_fnc_spawnTemplate`.

## Parameters
* `Leader` as `Object` - For Infantry use the Group Leader init, for Vehicles use the Vehicle init.
* `TemplateNumber` as `Integer` - Unique Template Number it will be saved under.

## Examples
Default (on Infantry Group Leader init line):
````sqf
nul = [this, 1] spawn fw_fnc_saveTemplate;
````