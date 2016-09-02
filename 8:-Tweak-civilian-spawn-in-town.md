
You can tweak civilian spawn in town by modify file : [core/fnc/city/activate.sqf L75](https://github.com/Vdauphin/HeartsAndMinds/blob/master_stable/%3DBTC%3Dco%4030_Hearts_and_Minds.Altis/core/fnc/city/activate.sqf#L75)

You can change spawn factor of city by type (capital, village ...) or globally : `_n = 3 * _factor;` (change `3` to more or less)

Note : if the factor is too high you can have performance issue.