# General
This is about Triggers to verify and evaluate Mission Objectives. 

**Note:**
All Trigger settings which are not specifically mentioned are the default settings!


***

## Objectives

* [[Area Cleared](https://github.com/DextroNC/Framework/wiki/Mission-Objectives/_edit#area-cleared)](#area-cleared)
* [[Destroy Object(s) / Kill a Person(s)](https://github.com/DextroNC/Framework/wiki/Mission-Objectives/_edit#destroy-objects--kill-a-persons)](#destroy-objects--kill-a-persons)
* [[Protect Objects / Protect a Person](https://github.com/DextroNC/Framework/wiki/Mission-Objectives/_edit#protect-objects--protect-a-person)](#protect-objects--protect-a-person)
* [[Destroy Buildings](https://github.com/DextroNC/Framework/wiki/Mission-Objectives/_edit#destroy-buildings)](#destroy-buildings)
* [[Incendiary Deployment](https://github.com/DextroNC/Framework/wiki/Mission-Objectives/_edit#incendiary-deployment)](#incendiary-deployment)
* [[Hostages at Gunpoint](https://github.com/DextroNC/Framework/wiki/Mission-Objectives/_edit#hostages-at-gunpoint)](#hostages-at-gunpoint)
* [[Hostages as hidden hostiles](https://github.com/DextroNC/Framework/wiki/Mission-Objectives/_edit#hostages-as-hidden-hostiles)](#hostages-as-hidden-hostiles)
* [[HVT Arrest/Kill](https://github.com/DextroNC/Framework/wiki/Mission-Objectives/_edit#hvt-arrestkill)](#hvt-arrestkill)
* [[IED Defusal](https://github.com/DextroNC/Framework/wiki/Mission-Objectives/_edit#ied-defusal)](#ied-defusal)
* [[Dogtag Collection](https://github.com/DextroNC/Framework/wiki/Mission-Objectives/_edit#dogtag-collection)](#dogtag-collection)
* [[Intel Collection](https://github.com/DextroNC/Framework/wiki/Mission-Objectives/_edit#intel-collection)](#intel-collection)
* [[Investigation](https://github.com/DextroNC/Framework/wiki/Mission-Objectives/_edit#investigation)](#investigation)
* [[Rescue Wounded](https://github.com/DextroNC/Framework/wiki/Mission-Objectives/_edit#rescue-wounded)](#rescue-wounded)
* [[Hacking](https://github.com/DextroNC/Framework/wiki/Mission-Objectives/_edit#hacking)](#hacking)
* [[Convoy Ambush](https://github.com/DextroNC/Framework/wiki/Mission-Objectives/_edit#convoy-ambush)](#convoy-ambush)

***

### Area Cleared

Trigger Activation:
* Activation: Seized by BLUFOR(or faction we're playing as)
* Activation Type: Present

Comment:
* Activated when the BLUFOR is in control of the area. Strength matters, which means one enemy tank can be in control of an area while ten players are still present.
* All inside Trigger Size


### Destroy Object(s) / Kill a Person(s)

Trigger Expression:
* Condition: !alive target

For multiple targets:
* Condition: !alive target1 && !alive target2

Comment:
* target: Variable Name of Object or Unit
* Works for Units and Objects
* Object needs to be destructable (a lot are not)
* Objects mostly Ammo Boxes or Vehicles
* use in editor debug console: do3DENAction "ToggleMapIDs";


### Protect Objects / Protect a Person

Trigger Expression:
* Condition: alive target

Comment:
* target: Variable Name of Object or Unit
* Works for Units and Objects


### Destroy Buildings

Preparation:
* Find Building ID
   * Open Debug Console in Editor (Tools>Debug Console...)
   * Enter: do3DENAction "ToggleMapIDs"
   * Local EXEC
   * Find Building ID on the Map in Editor (small numers on buildings)

Trigger Expression:
* Condition: !alive ((position thisTrigger) nearestObject 75838)

Comment:
* Example ID: 75838
* Trigger needs to be at the Building location

**Alternate Solution:**

Preparation:
* Place a trigger near the building (hardcoded max range for nearestObject is 50 in 3d space)

Trigger Expression:
* Condition: !alive nearestObject [thisTrigger,"Building"]

Comment:
* You might have to remove the "Building" parameter from the nearestObject command when the building you are targeting is not actually classified as a building, in these szenarios you need to find the class type of the object. This should not be used without the class type parameter.


### Incendiary Deployment

Trigger Expression:
* Condition: count (position thisTrigger nearObjects ["rhs_ammo_an_m14_th3", 3]) > 0

Comment:
* Inendiary Grenade Classname for Inventory: "rhs_mag_an_m14_th3"
* 3: distance from Trigger Position


### Hostages at Gunpoint

Hostages are not being engaged by Guards. Once the Trigger triggers, Hostages will be engaged by guards.

Preparation:
* Guards
   * May place few Guards individually in Editor
   * Group all Guards in one group
   * Each Guard Init Line: dostop this; this setVariable ["asr_ai_exclude", true];
* Hostages
   * Assign Variable Name (Example: vip1)
   * Group all Hostages in one group (Hostages side should be Civilian)
   * Each Hostage Init Line: this disableAI "ALL";

Trigger Activation:
* Activation: AnyPlayer
* Activation Type: Present

Trigger Expression:
* On Activation: vipGroup = createGroup resistance; {[_x] joinSilent vipGroup;} forEach [vip1,vip2,vip3];

Comment:
* Example includes 3 Hostages
* Example assumption is Resistance faction is hostile to Guard's faction
* Trigger: Timer Countdown advisable giving players more time


### Hostages as hidden hostiles

Hostages who blow themselves up when being loaded into a vehicle if they have a Hand Grenade in their inventory or pull out a gun.

Preparation:
  * Spawn a civilian and add to his init:
    * this disableAI "ALL";
    * nul = [this, 1] spawn fw_fnc_civSleeper;

Alternatively
  * nul = [this, 2] spawn fw_fnc_civSleeper;

Comment:
* 1 gives HVT grenade for suicide bombing.
* 2 gives HVT pistol and enabled him to break his zip tie. 


### HVT Arrest/Kill

* HVT
   * Assign Variable Name (Example: hvt)
   * Init Line: nul = [this,["f1","f2","f3","f4"],20,false] spawn fw_fnc_hvt;

Trigger Expression:
* Condition (he escaped):
```hvt getVariable ["SR_HVT_Escaped",false]```
* Condition (he surrendered):
```hvt getVariable ["ace_captives_isSurrendering", false]```
* Condition (he has been captured):
```hvt getVariable ["ace_captives_isHandcuffed", false]```
* Condition (he has been killed): 
```!alive hvt```

Comment:
* "f1" to "f4": marker names, the path the hvt will flee
* 20: Minimum distance from Player for HVT to surrender
* Last Param in fw_fnc_hvt is vehicle use true/false


### IED Defusal

* IED
   * Object: Use the explosives found in Props (Yellow Objects tab) > IEDD Notebock > IEDs
   * Assign Variable Name (Example: ied)

Trigger Expression:
* Condition (IED Defused):
```!(ied getVariable "iedd_ied_bomb")```
* Condition (IED Exploded):
```!alive ied```

Comment:
* In the object attributes, you should set the chance of dud/fake to 0% for IEDs the player must defuse
* Chance of failure is quite high with this objective, consider the possibility that it does not get defused


### Dogtag Collection

* Target
   * Assign Variable Name (Example: vip1)

Trigger Expression:
* Condition: ((vip1 getVariable "ace_dogtags_dogtagTaken") isEqualTo vip1)


### Intel Collection

* Intel Object
   * Assign Variable Name (Example: intel1)
   * Init Line: nul = [this, 3, "Collecting Intel..."] spawn fw_fnc_intelAction;

Trigger Expression:
* Condition: !alive intel1


### Investigation

* Investigation Object
   * Assign Variable Name (Example: intel1)
   * Init Line: nul = [this, 3, "Investigating...","Investigate",true] spawn fw_fnc_intelAction;

Trigger Expression:
* Condition: intel1 getVariable ["SR_Investigated",false]


### Rescue Wounded

* Wounded
   * Init Line: [this, true,6000,true] call ace_medical_fnc_setUnconscious;

**May not work due to new ace!**

More Info: https://github.com/acemod/ACE3/issues/2816


### Hacking

Preparation:
* Create a Trigger (size will be the Hack Area)
* Assign Variable Name (Example: `hack`)
* Ensure Laptop is available to Players (add `this additemcargoGlobal ["SR_Laptop", 1];` to `MissionFolder/loadouts/_big_box.sqf`).
* Add Trigger Name to Array in `MissionFolder/initPlayerLocal.sqf` (SR_Hack = [hack];
* Add `SR_Hack = [hack];` and `publicVariable "SR_Hack";` into phase 0 of Mission Manager.

Trigger Setup to assess success:
* Condition: `hack getVariable ["SR_Hack",0] == 100`

Comment:
* Multiple Hack Areas are possible _Example:_ `SR_Hack_Area = [hack,hack2,hack3];`
* Example Trigger Name: `hack`


### Convoy Ambush

Trigger Expression:
* Condition (Convoy has been ambushed):
```sqf
((SR_Convoy getVariable ["leadVic",objNull]) getVariable ["convoy_terminate", false]) &&
!((SR_Convoy getVariable ["leadVic",objNull]) getVariable ["convoy_arrived", false])
```
* Condition (Convoy has lost "x" amount of vehicles):
```sqf
({!alive _x || (damage _x > 0.8)} count (SR_Convoy getVariable ["convVehicles",[]])) >= <number of disabled vics for obj to succeed>
```
* Condition (Convoy has reached its destination):
```sqf
(SR_Convoy getVariable ["leadVic",objNull]) getVariable ["convoy_arrived", false]
```

Comment:
* SR_Convoy: Variable assigned when creating the convoy through the mission manager.

Steps to create:
1. Define vehicle templates through fw_fnc_saveTemplate (same as you would for any other mission).
2. Place down marker where the convoy will start from and give it a variable name (e.g. "convoy_spawn")
3. Place down a series of empty markers representing the path the convoy will take and give them variable names (e.g. "wp_0", "wp_1", etc.)
4. In a mission manager case, call fw_fnc_initConvoy:
```sqf
private _startMarker = "convoy_spawn"; // Marker name where convoy will spawn
private _vehicleTemplates = [6,5,4,3,2,6]; // List of vehicle templates for the convoy, the order in the array corresponds to the spawn order
private _convoyWaypoints = ["wp_0","wp_1","wp_2"]; // List of waypoints for the convoy to follow, the order in the array corresponds to the waypoint sequence

SR_Convoy = [
	_startMarker,
	_vehicleTemplates,
	_convoyWaypoints
] call fw_fnc_initConvoy;

publicVariable "SR_Convoy"; // Broadcast convoy information to all clients
```
Comments:
* It is __CRITICAL__ that you include the `publicVariable "SR_Convoy";` line, otherwise the triggers for the relevant objectives will fail. This issue cannot be identified during local testing and will only be found while testing on the server.
* While _startMarker can be an area marker, it's __HIGHLY SUGGESTED__ that you use an empty marker.
* Vehicles will spawn along the road behind _startMarker and try to follow the lead vehicles path closely. Place the _startMarker on a long enough road and avoid paths with many tight corners, as vehicles may try to cut corners and get stuck.
* As with any other functionality involving AI path, generally speaking the less waypoints given, the smoother the journey. Avoid placing waypoints directly on intersections. Waypoints should be placed on roads whenever possible.
* The convoy will never move faster than the max speed of the slowest vehicles, keep that in mind when timing objectives.
* By default convoy vehicles will try to keep 35 m of separation and move at 60 kph. This can be changed using optional parameter like this:
```sqf
SR_Convoy = [_startMarker, _vehicleTemplates, _convoyWaypoints, _spacing, _speed] call fw_fnc_initConvoy;
```

[[Demo Video](https://www.youtube.com/watch?v=6WsfltkLOvM)](https://www.youtube.com/watch?v=6WsfltkLOvM)

Convoy system inspired by Naga's [[Better Convoy](https://steamcommunity.com/workshop/filedetails/?id=2801179774)](https://steamcommunity.com/workshop/filedetails/?id=2801179774) mod.

Read the [[function page](https://github.com/DextroNC/Framework/wiki/fw_fnc_initConvoy)](https://github.com/DextroNC/Framework/wiki/fw_fnc_initConvoy) for more information on parameters and other functionality.