UPSMON Patrol Script is used to Control the AI. It is essential providing our signature experience. It is based on Marker Areas which resemble Patrol Zones.
* Basic Areal Patrol Zone Marker Size: 500x500
* Basic Patrol Unit Size: 3-6
* Always on Group Leader or Vehicle Init Line (if group is inside Vehicle)

# Basic Settings
_/Mission Folder/scripts/Init_UPSMON.sqf_

* Changes are not required on default
* UPSMON_sharedist => To be adjusted if using larger than regular Areal Patrol Zone
* UPSMON_ARTILLERY_SIDE_FIRE => To be set true if using AI controlled Artillery
* UPSMON_SURRENDER => If you do not want them surrender use UPSMON_ROGUE=100 instead

# Patrol
Always on Group Leader or Vehicle Init Line (if group is inside Vehicle)

UPSMON Parameters:
* Pointer to Leader or Vehicle => this
* Patrol Zone Marker Name as String
* Additional Parameters:
  * Group will only move when Enemies have been spotted in the Area => "NOWP"
  * Group will only move when Members have been wounded or killed => "NOWP2"
  * Group will not move => "NOWP3"
  * Behavior as String => "CARELESS", "SAFE", "AWARE", "COMBAT", "STEALTH"
  * Speed as String => "LIMITED" , "FULL"
  * Formations as String => "LINE" , "STAG COLUMN", "COLUMN", "VEE", "WEDGE"
  * Group will not leave Patrol Zone => "NOFOLLOW"
  * Group will only Patrol on Roads => "ONROAD"
  * Group will respawn 3x at spawn location when killed => "RESPAWN:", 3

Examples:
```` 
// Default Areal Patrol
nul = [this,"p0","SAFE","LIMITED","NOFOLLOW"] execVM "scripts\UPSMON.sqf";

// Unit waypoint for enemies to be spotted (sort of Reaction Force) respawning 2 times
nul = [this,"p0","NOWP","RESPAWN:", 2] execVM "scripts\UPSMON.sqf";
````

# Fortifying Units
* Filling Editor placed Bunkers (USE INSTEAD: occupation script with -1 range)
* For other AI Occupation use the Occupation Script
* Place Group that Bunker is the closest Building

UPSMON Parameters:
* Pointer to Leader or Vehicle => this
* Patrol Zone Marker Name as String
* Fortify Parameter => "FORTIFY"

Examples:
```` 
// Default Fortify
nul = [this,"p0","FORTIFY"] execVM "scripts\UPSMON.sqf";
````

# Overwatch
* Unit will search for a position to overwatch the marker position (250 range)
* Once at OW-Pos unit will enter stealth mode
* Unit will not receive additional Waypoints, but will be able to receive/share spotted enemies and call artillery

UPSMON Parameters:
* Pointer to Leader or Vehicle => this
* Overwatch-Marker Name as String
* Overwatch Parameter => "OW"

Examples:
```` 
// Default Overwatch
nul = [this,"roadblock","OW"] execVM "scripts\UPSMON.sqf";
````

# Artillery

**Outdated and unreliable: Use 7R AI Artillery**

* Activate Artillery either in Init_UPSMON or on a Trigger

UPSMON Parameters:
* Pointer to Leader or Vehicle => this
* Parameter Array:
  * Array of rounds with Ammunition Number => [FLARE,SMOKE,HE]
  * Disperion Area as Integer(default: 150)
  * Max Cadence between Shots as Integer in seconds
  * Min Cadence between Shots as Integer in seconds

Examples:
```` 
// Mortar with 5x Flare, 10x Smoke and 20x HE
nul = [this,[[5,10,20],150,10,5]] execVM
"scripts\UPSMON\MON_artillery_add.sqf";
````

# Fun Switch (Rampage)
It will make the AI in the area hunt the players (only players on the ground). This can be triggered globally and locally.

_/Mission Folder/scripts/Init_UPSMON.sqf_
* UPSMON_RAMPAGE (true/false) => Global switch. To be used at the end of the mission. Local switch is preferred.
* UPSMON_RAMPAGE_DISTANCE = 1000; => Distance of which the AI in Rampage mode will detect players to hunt.

Direct Unit Switch:
```` 
// Default Group Rampage on initialization
nul = [this,"p0","RP"] execVM "scripts\UPSMON.sqf";
````

Local Switch:
````
// On Trigger Activation (All OPFOR Units in Trigger Area will go on the Rampage
nul = [thisTrigger] spawn fw_fnc_rampageArea;
````