Recently we pushed a mod update which contains multiple sound effects and functions to make your mission cooler.
Here in this wiki, you will get to know those cool features! :)

## Tracers
**Parameters:**
1. **object**: this is where the tracers originate from
2. **color**: see below for available colors, default is red

Example:
```sqf
nul = [this, "green"] spawn SR_Ambient_fnc_showTracers;
```

![Same as above just with a picture](https://sigfriedsimages.b-cdn.net/arma3_x64_2018-06-14_21-00-55.png)

***

#### Executing in the mission manager
First of all name your invisible helipad. In this case I named it "my_tracers_1".

![Just an image where I show that variable name is my_tracers_1](https://sigfriedsimages.b-cdn.net/arma3_x64_2018-06-14_20-58-33.png)

And then it's easy as it can get. Just replace "this" with the variable name.
```sqf
[my_tracers_1, "yellow"] spawn SR_Ambient_fnc_showTracers;
```

***

#### Supported colors
- red _(is default)_
- green
- yellow

**NOTE:** don't capitalize the color name

## Artillery
These are just some flashes in on the ground

**Parameters:**
1. **object**: all artillery fire will appear inside the specified radius
2. **range**: default is 300

Example:
```sqf
nul = [this, 500] spawn SR_Ambient_fnc_showArtillery;
```

Example mission manager:
```sqf
[my_artillery_helipad] spawn SR_Ambient_fnc_showArtillery;
```

## Flaks
**IMPORTANT**: Place the helipad in the air otherwise the flaks will show on the ground.

**Parameters:**
1. **object**: all flaks will appear around the object

Example:
```sqf
nul = [this] spawn SR_Ambient_fnc_showFlaks;
```

Example mission manager:
```sqf
[my_flaks_helipad] spawn SR_Ambient_fnc_showFlaks;
```