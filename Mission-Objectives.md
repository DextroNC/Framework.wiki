# General
This is about Triggers to verify and evaluate Mission Objectives. 

**Note:**
All Trigger settings which are not specifically mentioned are the default settings!


***

# Area Cleared 1
Trigger Activation:
* Activation: OPFOR/Independed (Faction we are fighting)
* Activation Type: Present

Trigger Expression:
* Condition: ((count thisList) < 5)

Comment:
* Less than 5 enemies in the Area, makes it less predictable and more realistic 
* Zero enemies: ((count thisList) == 0)
* All inside Trigger Size

# Area Cleared 2
Trigger Activation:
* Activation: Seized by BLUFOR(or faction we're playing as)
* Activation Type: Present

Comment:
* If there's more BLUFOR then OPFOR in the area the trigger will activate.
* All inside Trigger Size


# Destroy Objects / Kill a Person
Trigger Expression:
* Condition: !alive target

Comment:
* target: Variable Name of Object or Unit
* Works for Units and Objects
* Object needs to be destructable (a lot are not)
* Objects mostly Ammo Boxes or Vehicles
* use in editor debug console: do3DENAction "ToggleMapIDs";

# Protect Objects / Protect a Person
Trigger Expression:
* Condition: alive target

Comment:
* target: Variable Name of Object or Unit
* Works for Units and Objects

# Destroy Buildings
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

# Incendiary Deployment
Trigger Expression:
* Condition: count (position thisTrigger nearObjects ["rhs_ammo_an_m14_th3", 3]) > 0

Comment:
* Inendiary Grenade Classname for Inventory: "rhs_mag_an_m14_th3"
* 3: distance from Trigger Position

# Hostages at Gunpoint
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

# Hostages as hidden Hostiles
Hostages who blow themselves up when being loaded into a vehicle if they have a Hand Grenade in their inventory.

Preparation:
* Hostage
    * Assign Variable Name (Example: vip1)
    * Add Hand Grenade to inventory (Init Line: if(isServer)then{this addItem "HandGrenade";};)
    * Hostage Init Line: this disableAI "ALL";

Trigger Condition:
* !(vehicle vip1 == vip1)

Trigger Expression:
* if (isServer) then {"M_PG_AT" createVehicle (position vip1);};

Comment:
* Add a timer to the Trigger

# HVT Arrest / Kill
* HVT
   * Assign Variable Name (Example: hvt)
   * Init Line: nul = [this,["f1","f2","f3","f4"],20,false] spawn fw_fnc_hvt;

Trigger Expression:
* Condition (he escaped): hvt getVariable ["SR_HVT_Escaped",false]
* Condition (he surrendered): hvt getVariable ["ace_captives_isSurrendering", false]
* Condition (he has been captured): hvt getVariable ["ace_captives_isHandcuffed", false]

Comment:
* "f1" to "f4": marker names, the path the hvt will flee
* 20: Minimum distance from Player for HVT to surrender
* Last Param in fw_fnc_hvt is vehicle use true/false

# Dogtag Collection
* Target
   * Assign Variable Name (Example: vip1)

Trigger Expression:
* Condition: ((vip1 getVariable "ace_dogtags_dogtagTaken") isEqualTo vip1)

# Intel Collection
* Intel Object
   * Assign Variable Name (Example: intel1)
   * Init Line: nul = [this, 3, "Collecting Intel..."] spawn fw_fnc_intelAction;

Trigger Expression:
* Condition: !alive intel1

# Investigation
* Investigation Object
   * Assign Variable Name (Example: intel1)
   * Init Line: nul = [this, 3, "Investigating...","Investigate",true] spawn fw_fnc_intelAction;

Trigger Expression:
* Condition: intel1 getVariable ["SR_Investigated",false]

# Rescue Wounded
* Wounded
   * Init Line: [this, true,6000,true] call ace_medical_fnc_setUnconscious;

More Info: https://github.com/acemod/ACE3/issues/2816

# Hacking

Preparation:
* Create a Trigger (size will be the Hack Area)
* Assign Variable Name (Example: hack)
* Ensure Laptop is available to Players (add this: "this additemcargoGlobal ["ARP_Objects_Laptop_M", 1];" to the init box of a container).
* Add Trigger Name to Array in MissionFolder/initPlayerLocal.sqf (SR_Hack_Area = [hack];)

Trigger Setup to assess success:
* Condition: hack getVariable ["SR_Hack",0] == 100

Comment:
* Multiple Hack Areas are possible (Example: SR_Hack_Area = [hack,hack2,hack3];)
* Example Trigger Name: hack
