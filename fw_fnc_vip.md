nul = [Unit, Animation, Sleeper] spawn fw_fnc_hvt;

## Description
VIP will stay at location and display an ambient animation. VIP will not be removed by the auto corpse removal. VIP can be set up as a sleeper, meaning a hostile pretending to be a civilian (suicide bomber or gunman).

## Parameters
* `Unit` as `Object` - The VIP.
* `Animation` as `Integer` (default: 32) - [Animation Options](https://github.com/DextroNC/Framework/wiki/fw_fnc_ambientAnimation)
* Optional (default: false): `Sleeper` as `Integer` - 1: Suicide Bomber; 2: Gunman [Sleeper Function](https://github.com/DextroNC/Framework/wiki/fw_fnc_civSleeper)

## Additional Information
The VIP will receive the eventhandler for monitoring civilian casulties.

## Examples
Default  but with hiding civilian animation:
````sqf
nul = [this,30] spawn fw_fnc_vip;
````
Hidden suicide bomber:
````sqf
nul = [this,32,1] spawn fw_fnc_vip;
````