# Enemy  spawn : 

You can tweak enemy spawn by increase or decrease hideout number in Mission Parameter.

OR

You can tweak enemy spawn in town by modify file : [core/fnc/city/activate.sqf L61](https://github.com/Vdauphin/HeartsAndMinds/blob/master_stable/%3DBTC%3Dco%4030_Hearts_and_Minds.Altis/core/fnc/city/activate.sqf#L61)

You can change spawn factor of city by type (capital, village ...) or globally : `_n = random 3;` (change `3` to more or less). 
You can check city type by launching the H&M in debug mode in mission parameter and read the type of city show by debug.

# Enemy patrol :

Here you can tweak the max number of vehicle : https://github.com/Vdauphin/HeartsAndMinds/blob/master_stable/%3DBTC%3Dco%4030_Hearts_and_Minds.Altis/core/def/mission.sqf#L113

Here you can tweak probability of spawn of vehicle : https://github.com/Vdauphin/HeartsAndMinds/blob/master_stable/%3DBTC%3Dco%4030_Hearts_and_Minds.Altis/core/fnc/city/activate.sqf#L158