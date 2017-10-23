UPSMON Patrol Script is used to Control the AI. It is essential providing our signature experience. It is based on Marker Areas which resemble Patrol Zones.
* Basic Areal Patrol Zone Marker Size: 500x500
* Basic Patrol Unit Size: 3-6


# Basic Settings
_/Mission Folder/scripts/Init_UPSMON.sqf_

* Changes are not required on default
* UPSMON_sharedist => To be adjusted if using larger than regular Areal Patrol Zone
* UPSMON_ARTILLERY_SIDE_FIRE => To be set true if using AI controlled Artillery
* UPSMON_SURRENDER => If you do not want them surrender use UPSMON_ROGUE=100 instead

# Patrol
Always on Group Leader or Vehicle (if group is inside Vehicle)

UPSMON Parameters:
* Pointer to Leader or Vehicle => this
* Patrol Zone Marker Name as String
* Additional Parameters:
  * Behavior as String => "CARELESS", "SAFE", "AWARE", "COMBAT", "STEALTH"
  * Speed as String => "LIMITED" , "FULL"
  * Formations as String => "LINE" , "STAG COLUMN", "COLUMN", "VEE", "WEDGE"
  * Group will not leave Patrol Zone => "NOFOLLOW"
  * Group will only Patrol on Roads => "ONROAD"
  * Group will respawn 3x at spawn location when killed => "RESPAWN:", 3

