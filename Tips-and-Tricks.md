The following page is a collection of some tips and tricks as well as some A3 quirks to consider in mission making:

1. If you use ```allPlayers``` ([Link](https://community.bistudio.com/wiki/allPlayers)) consider that it also counts the headless clients as players. Combine it with ```sqf hasInterface``` ([Link](https://community.bistudio.com/wiki/hasInterface)) to filter out headless clients which do not have an interface. Example: ```{hasInterface _x} count allPlayers```.

2. If you modify buildings in the editor to destroy them. Hide the destroyed building. Otherwise it will load a destroyed building and the none destroyed version, leaving you with both in your mission.

3. Remember, less ai means more intelligent and formidable ai given less load on the server and HC means the hardware can "think" better.

4. With ```BIS_fnc_ambientFlyby``` ([Link](https://community.bistudio.com/wiki/BIS_fnc_ambientFlyby)) you can create ambient effects for atmosphere in your mission.

5. If you wrap your activation code with the syntax below you can use 'sleep' for example: sleep 5;
    ```sqf
handle = [] spawn {
       btr1 setDamage 1;
       sleep 3;
       btr2 setFuel 1;
};
```