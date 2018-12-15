A general purpose checklist before giving a mission for review or uploading it to the server. Make sure all these points are tested and working as they should!

* The entire task structure works. Tasks create, complete, fail and change when the right conditions are met.
* Every case in the missionmanager is tested and confirmed to trigger at the right time and spawn every enemy at the right position (test every case thoroughly!).
* Make sure it is impossible to see any enemies spawn troughout the entire mission.
* A briefing is present including the friendly forces, enemy forces, insertion method, **reinsertion method**, means of movement and any special mission specific gear necessary (laptops, explosives, incendiary grenades, rally tents, parachutes, EOD loadout, etc).
* A mission area is marked using the AO Marker composition and a "cover map" module (found under systems).
* Check the number of available supply drops, artillery rounds, CAS rounds and fortification supplies in the 7R/fn_systemInit.sqf file.
* Check whether the alpha of the spawn zones is at 0% (they should all be invisble).
* Check whether the means of insertion work, either confirm the paradrop / teleport works or make sure enough vehicles with enough seats are available, **including a vehicle spawn for spawning additional vehicles (regardless of the number of vehicles already placed!).**
* Call in a supply drop and confirm that the appropriate gear is present in the appropriate quantities.
* Check your spawn templates for large amounts of autocannons / grenade launchers. Some are fine, but overuse quickly leads to a mission where squads are wiped regardless of their performance in the field!
* Check whether any mission specific equipment is present (laptop, explosives, incendiary grenades, rally tents, parachutes, etc)
* The environment settings are set (keep atleast 10-20% fog to limit visibility somewhat)


