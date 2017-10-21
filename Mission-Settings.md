All Mission Settings can be found in the Eden Editor _>>Attributes_

# General Settings
_>>Attributes>>General_

* Titel => Mission Name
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
* Respawn - Ruleset => Select: ace_spectator & Show Respawn Counter
* Respawn - Delay => 30 seconds
* Respawn - Show Scoreboard => disabled
* Respawn - Allow Manual Respawn => enabled

# Performance Settings
_>>Attributes>>Performance_

Garbage Collection:
* Minimum Distance = 10

Character Corpses:
* Mode = All Scenario Objects
* Limit = 15
* Min Delay = 5 minutes
* Max Delay = 5 minutes

Vehicle Wrecks:
* Mode = None

# Environment Settings
_>>Attributes>>Environment_

Select what you desire. Usually we use at least 5-15% fog just to limit view distance a little by nature.
Use Manual Overwrite especially for Wind.

Tip: 

Select Weather last. Building a Night Mission in the Editor is visually annoying. Just set the weather last and test it with an Editor preview.

# Framework Settings
_/Mission Folder/7R/fn_systemInit.sqf_

* SR_Night (true/false) => Select wether it is a Night Mission or not. It will allow Players Night Gear if you select that option (default: false)
* ace_medical_poisonKit (true/false) => Defines if a Player receives an Atropine when equipping his Gasmask for the first time or not (default: true)
* ExfilHeloLock (true/false) => If true it locks the Exfil Helicopter, result: no Exfil available (default: false)
* SupplyDropAmmo (number) => Amount of Supply Drops available (default: 8)
* ArtilleryCallAmmo (number) => Amount of Artillery Rounds available (default: 0 or 30)
* ace_trenches_trenchSupplies (number) => Amount of Trench Construction Supplies available (default: 0 or 100)

**Additional Variable Init:**

Whenever you need a public variable for trigger conditions, define and initialize it here. 

Examples:

phase = 0;

wave = true;
