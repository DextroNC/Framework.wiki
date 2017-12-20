# General
This is about Triggers to verify and evaluate Mission Objectives. 

**Note:**
All Trigger settings which are not specifically mentioned are the default settings!


***

# Area Cleared
Trigger Activation:
* Activation: OPFOR/Independed (Faction we are fighting)
* Activation Type: Present

Trigger Expression:
* Condition: ((count thisList) < 5)

Comment:
* Less than 5 enemies in the Area, makes it less predictable and more realistic 
* Zero enemies: ((count thisList) == 0)
* All inside Trigger Size


# Destroy Objects / Kill a Person
Trigger Expression:
* !alive target

Comment:
* target: Variable Name of Object or Unit
* Works for Units and Objects
* Object needs to be destructable (a lot are not)
* Objects mostly Ammo Boxes or Vehicles

# Protect Objects / Protect a Person
Trigger Expression:
* alive target

Comment:
* target: Variable Name of Object or Unit
* Works for Units and Objects

# Destroy Buildings


# Incendiary Deployment

# Hostages at Gunpoint

# HVT Arrest / Kill

# Dogtag Collection

# Intel Collection

# Investigation

# Rescue Wounded

