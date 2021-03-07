All Mission Settings can be found in the Eden Editor _>>Attributes_

# General Settings
_>>Attributes>>General_

* Titel => Mission Name e.g. "[7R] Holdfast"
* Overview Text / Loading Screen Text  => Short Description e.g. "Hostage Rescue - US SF"
* States - Debug Console => Available for Everyone
* Misc => Set up the Allegiances according to what you need for your Mission
* DO NOT Binarize Scenario File!

# Multiplayer Settings
_>>Attributes>>Multiplayer_

* Type => Select Gamemode and Number of Players (not essential)
* Lobby - Summary => Same as Overview Text (see above)
* Lobby - EnableAI => Disable
* Respawn => On Custom Position
* Respawn - Ruleset => Select: Show Respawn Counter
* Respawn - Delay => 30 seconds
* Respawn - Show Scoreboard => disabled
* Respawn - Allow Manual Respawn => enabled

# Environment Settings
_>>Attributes>>Environment_

Select what you desire. Usually we use at least 5-15% fog just to limit view distance a little by nature.
Use Manual Overwrite especially for Wind.

Tip: 

Select Weather last. Building a Night Mission in the Editor is visually annoying. Just set the weather last and test it with an Editor preview.

# Framework Settings
_/Mission Folder/7R/fn_systemInit.sqf_

The fn_systemInit allows you to set 7R Framework Mission Parameters. This sections will explain the various parameters and their function.

**SR_Unit_Cap (Integer)** - Cap of AI units allowed on the field. If unit count exceeds cap, no units will be spawned (Default: 200).

**SR_AI_NVG (STRING)** - Classname of NVG item to be equipped to all AI.

**SR_AI_removeNVG (Bool)** - 
If true it removes all NVGs from AI units spawned by fw_fnc_spawnTemplate (Defaul: "" e.g. no NVG added).

**SR_AI_addFlashlight (Bool)** -
If true it adds a flashlight to the guns of AI spawned by fw_fnc_spawnTemplate, requires SR_AI_removeNVG = true (Default: false).

**SR_AI_forceFlashlight (BOOL)** - Force turn flashlight of AI on (Default: false).

**SR_Respawn_Max (Integer)** - Set the max respawn timer (Default: 600, e.g. 600s/5min)

**SR_Wave_Size (Integer)** - Count of dead players to trigger a respawn wave (Default: 2)

**SR_Spawn_Height (Integer)** - Height adjustment for respawning on carries (Default: 0, no adjustment)

**SR_Night (Bool)** - 
If true players receive night gear from the loadouts. Depending on the loadouts itself this may include NVGs and Flares (Defaul: false).

**SR_Camo_Coef (Float between 0 and 1)** - 
If SR_Night is true it will reduce the camoflage coefficient of all standard infantry units enabling the AI to spot them easier especially during low light conditions. This feature is meant to compensate for the AI unlike the players not having NVGs (Default: 0.75).

**ace_medical_poisonKit** - 
If true players receive one atropine upon equipping a gasmask for the first time during a life (Default: true).

**ace_medical_gasMask (Classname as String)** - 
Classname for the Gaskmask faceware, please only use gasmask models for immersion (Default: "Mask_M50").

**SR_Vehicle_Drop (ARRAY)** - Array for dynamic vehicle drop (["diplay text","classname",vehicle loadout number]). 

**ExfilHelolock (Bool)** - 
If true it locks the Exfil helicopter e.g. it will not be available (Default: false).

**ReifLock (Bool)** - 
If true it locks the Reinf helicopter, e.g. they will not be available (Default: false).

**SupplyDropAmmo (Integer)** - 
Amount of Supply Drops available. Variable can be change during the mission, ensure synchronizing the value on all clients and the server. Highly recommend to adjust it based on your mission design.

**ArtilleryCallAmmo (Integer)** - 
Amount of Artillery Sheels available for support calls. Variable can be change during the mission, ensure synchronizing the value on all clients and the server. Highly recommend to adjust it based on your mission design.

**CASCallAmmo (Integer)** - 
Amount of CAS Strikes available for support calls. Variable can be change during the mission, ensure synchronizing the value on all clients and the server. Highly recommend to adjust it based on your mission design.

**ace_trenches_trenchSupplies (Integer)** - 
Amount of Construction Resources available for players. Variable can be change during the mission, ensure synchronizing the value on all clients and the server. Highly recommend to adjust it based on your mission design. Fortification Supply Drop can be called by players, once claimed it will add 100 resources for the players. More information can be found [here](https://github.com/DextroNC/Framework/wiki/Fortication-System).

**Additional Variable Init:**

Whenever you need a public variable for trigger conditions, define and initialize it here. 

Examples:
phase = 0;
wave = true;
