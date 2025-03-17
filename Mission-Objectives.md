# General
This is about Triggers to verify and evaluate Mission Objectives. 

**Note:**
All Trigger settings which are not specifically mentioned are the default settings!


***

## Objectives

<details>
  <summary>Area Cleared 1</summary>

Trigger Activation:
* Activation: OPFOR/Independed (Faction we are fighting)
* Activation Type: Present

Trigger Expression:
* Condition: ((count thisList) < 5)

Comment:
* Less than 5 enemies in the Area, makes it less predictable and more realistic 
* Zero enemies: ((count thisList) == 0)
* All inside Trigger Size

</details>

<details>
  <summary>Area Cleared 2</summary>

Trigger Activation:
* Activation: Seized by BLUFOR(or faction we're playing as)
* Activation Type: Present

Comment:
* If there's more BLUFOR then OPFOR in the area the trigger will activate.
* All inside Trigger Size

</details>


<details>
  <summary>Destroy Object(s) / Kill a Person(s)</summary>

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

</details>

<details>
  <summary>Protect Objects / Protect a Person</summary>

Trigger Expression:
* Condition: alive target

Comment:
* target: Variable Name of Object or Unit
* Works for Units and Objects

</details>



<details>
  <summary>Destroy Buildings</summary>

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

</details>


<details>
  <summary>Incendiary Deployment</summary>
Trigger Expression:
* Condition: count (position thisTrigger nearObjects ["rhs_ammo_an_m14_th3", 3]) > 0

Comment:
* Inendiary Grenade Classname for Inventory: "rhs_mag_an_m14_th3"
* 3: distance from Trigger Position

</details>



<details>
  <summary>Hostages at Gunpoint</summary>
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

</details>

<details>
  <summary>Hostages as hidden hostiles</summary>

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

</details>

<details>
  <summary>HVT Arrest/Kill</summary>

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

</details>

<details>
  <summary>IED Defusal</summary>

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

</details>

<details>
  <summary>Dogtag Collection</summary>
* Target
   * Assign Variable Name (Example: vip1)

Trigger Expression:
* Condition: ((vip1 getVariable "ace_dogtags_dogtagTaken") isEqualTo vip1)

</details>

<details>
  <summary>Intel Collection</summary>

* Intel Object
   * Assign Variable Name (Example: intel1)
   * Init Line: nul = [this, 3, "Collecting Intel..."] spawn fw_fnc_intelAction;

Trigger Expression:
* Condition: !alive intel1

</details>

<details>
  <summary>Investigation</summary>

* Investigation Object
   * Assign Variable Name (Example: intel1)
   * Init Line: nul = [this, 3, "Investigating...","Investigate",true] spawn fw_fnc_intelAction;

Trigger Expression:
* Condition: intel1 getVariable ["SR_Investigated",false]

</details>

<details>
  <summary>Rescue Wounded</summary>

* Wounded
   * Init Line: [this, true,6000,true] call ace_medical_fnc_setUnconscious;

**May not work due to new ace!**

More Info: https://github.com/acemod/ACE3/issues/2816

</details>

<details>
  <summary>Hacking</summary>

Preparation:
* Create a Trigger (size will be the Hack Area)
* Assign Variable Name (Example: hack)
* Ensure Laptop is available to Players (add this: "this additemcargoGlobal ["SR_Laptop", 1];" to the init box of a container).
* Add Trigger Name to Array in MissionFolder/initPlayerLocal.sqf (SR_Hack_Area = [hack];
* Add "SR_Hack = [hack];" and "publicVariable "SR_Hack";" into phase 0 of Mission Manager.

Trigger Setup to assess success:
* Condition: hack getVariable ["SR_Hack",0] == 100

Comment:
* Multiple Hack Areas are possible _Example:_ SR_Hack_Area = [hack,hack2,hack3];
* Example Trigger Name: hack

</details>

<details>
  <summary>Convoy Ambush</summary>

Trigger Expression:
!alive target

Comment:
* target: Variable Name of a vehicle in the convoy that is to be destroyed.

Steps to create:
1. Add the following to your mission's init.sqf:
```sqf
// Convoy Function
TOV_fnc_SimpleConvoy = { 
	params ["_convoyGroup",["_convoySpeed",50],["_convoySeparation",50]];
	_convoyGroup setFormation "COLUMN";
	{(vehicle _x) limitSpeed _convoySpeed*1.15} forEach (units _convoyGroup);
	(vehicle leader _convoyGroup) limitSpeed _convoySpeed;
	while {sleep 10;true} do { 
		{
			(vehicle _x) setConvoySeparation _convoySeparation;
			if (speed vehicle _x < 5) then {
				(vehicle _x) doFollow (leader _convoyGroup);
			};	
		} forEach (units _convoyGroup)-(crew (vehicle (leader _convoyGroup)))-[player]; 
	}; 
};
```
2. Wherever you want the convoy to start, place down the vehicles starting with the lead vehicle. **Group each vehicle to the lead vehicle.**

3. Disable VCOM Formation Changes on **every driver in the convoy.** Add this to the init of every driver:
```sqf
this setVariable ["VCM_DisableForm",true]; 
```

4. On the front vehicle, under the group's attributes, set the formation to column and the behaviour to safe. Make sure the 'Combat Mode' is set to 'Open Fire, Keep Formation'. It's very important they're not allowed to change formation from column.

5. Call the convoy script on the lead vehicle's init (not the group init):
```sqf
convoyScript = [group this, convoySpeed, convoySeparation, pushThrough] spawn TOV_fnc_SimpleConvoy;
```
Comments:
* convoySpeed is the maximum speed (km/h) of each vehicle as an integer.
* convoySeparation is the distance (metres) between each vehicle as an integer. Don't take this value for gospel if the terrain is hilly or vehicles have different speed capabilities. A BTR will struggle more up hill than a GAZ.
* pushThrough is true/false - should the convoy push through contact? (true = yes)

6. Give the group some waypoints. Recommend starting with a 'hold' waypoint so the convoy doesn't move until it's supposed to. You can put this just in front of the lead vehicle. Also place down some 'move' waypoints along the convoy's route. It'll take the shortest path my default, so if you want it to take a specific route which is longer, put waypoints down that specific road.

Also try to avoid placing waypoints on corners or in spots where a vehicle in the convoy will be left on a different road to the lead, as they occasionally struggle rejoining the column then. They also may collide if one vehicle has bad brakes compared to the vehicle in front, so ensure you give more than 20m spacing between vehicles and don't try to make them do silly speeds

7. Give the convoy a trigger to move. They seem to ignore 'set waypoint activation' on the 'hold' waypoint, so I usually do the following:

Trigger condition: 
```sqf
["previous_task_id"] call BIS_fnc_taskState == "SUCCEEDED"
```

Trigger On Activation:
```sqf
deleteWaypoint [ConvoyGroup, 1]; 

```

This checks whether the previous task has been completed, and deletes the first waypoint in the convoy's waypoints (typically a hold marker)

Comments:
* convoyGroup is the variable name of the convoy's group
* 1 is the 'hold' waypoint's position in the group's waypoint array, being the first waypoint it has. The waypoints will be re-indexed after this is deleted, so waypoint 2 will become waypoint 1 and so on.

Convoy Script Source: https://forums.bohemia.net/forums/topic/226608-simple-convoy-script-release/

</details>
