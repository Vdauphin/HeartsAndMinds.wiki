# Civilian spawn : 

You can tweak civilian spawn in town by modify file : [core/fnc/city/activate.sqf L75](https://github.com/Vdauphin/HeartsAndMinds/blob/master_stable/%3DBTC%3Dco%4030_Hearts_and_Minds.Altis/core/fnc/city/activate.sqf#L75)

You can change spawn factor of city by type (capital, village ...) or globally : `_n = 3 * _factor;` (change `3` to more or less). 
You can check city type by launching the H&M in debug mode in mission parameter and read the type of city show by debug.

Note : if the factor is too high you can have performance issue.

# Civilian traffic :

Here you can tweak the max number of vehicle : https://github.com/Vdauphin/HeartsAndMinds/blob/master_stable/%3DBTC%3Dco%4030_Hearts_and_Minds.Altis/core/def/mission.sqf#L203

Here you can tweak probability of spawn of vehicle : https://github.com/Vdauphin/HeartsAndMinds/blob/master_stable/%3DBTC%3Dco%4030_Hearts_and_Minds.Altis/core/fnc/city/activate.sqf#L173
