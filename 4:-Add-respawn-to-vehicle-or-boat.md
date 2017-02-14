You can add a new vehicle/boat to respawn system by : 
- in the editor, name it like **btc_helo_2** 
- in the [core/def/mission.sqf](https://github.com/Vdauphin/HeartsAndMinds/blob/master_stable/%3DBTC%3Dco%4030_Hearts_and_Minds.Altis/core/def/mission.sqf#L153) file line 141, add **btc_helo_2** to the list of btc_helo.

    like : btc_helo = [btc_helo_1,**btc_helo_2**];