nul = [this,"Marker","Parameters"] execVM "scripts\UPSMON.sqf";

## Description
AI Patrol Script. AI will patrol an area and will react to hostile forces spotted by other AI-units.

## Parameters
* `Leader` as `Object` - AI Group Leader.
* `Area-Marker` as `String` - Name of the Patrol Area (only rectangle area markers work).

### Additional Optional Parameters:
* `Behavior` as `String` - AI Behavior when out of combat ("SAFE","AWARE","COMBAT","STEALTH","CARELESS").
* `Speed` as `String` - AI Group Speed Mode ("LIMITED","FULL").
* `Formation` as `String` - AI Group Formation ("LINE","STAG COLUMN","COLUMN","VEE","WEDGE").
* `NoFollow` as `String` - AI Group will not leave the assigned Patrol Area ("NOFOLLOW").
* `OnRoad` as `String` - AI Group will only patrol on roads ("ONROAD").
* `Respawn` as `String` - AI Group will respawn at starting position when wiped ("Respawn:", RespawnAmount).
* `NoWP` as `String` - AI will not patrol, but will react to spotted hostiles ("NOWP").
* `NoWP2` as `String` - AI will not move unless it has wounded or casulties ("NOWP2").
* `NoWP3` as `String` - AI will never receive a waypoint ("NOWP3").
* `Fortify` as `String` - AI will seek cover like buildings or others and hold position ("FORTIFY").
* `Overwatch` as `String` - AI will take a position overwatching the Area-Marker position which in this case can be a non-area-marker ("OW").
* `Rampage` as `String` - AI will hunt players in proximity while being super aggressive ("RP").

## Examples:

Default Areal Patrol
```sqf
nul = [this,"p0","SAFE","LIMITED","NOFOLLOW"] execVM "scripts\UPSMON.sqf";
```

Unit waypoint for enemies to be spotted (sort of Reaction Force) respawning 2 times
```sqf
nul = [this,"p0","NOWP","RESPAWN:", 2] execVM "scripts\UPSMON.sqf";
```

Non Moving Unit
```sqf
nul = [this,"p0","NOWP3"] execVM "scripts\UPSMON.sqf";
```

Default Fortify
```sqf
nul = [this,"p0","FORTIFY"] execVM "scripts\UPSMON.sqf";
```

Default Overwatch
```sqf
nul = [this,"roadblock","OW"] execVM "scripts\UPSMON.sqf";
```

Default Rampage
```sqf
nul = [this,"p0","RP"] execVM "scripts\UPSMON.sqf";
```
