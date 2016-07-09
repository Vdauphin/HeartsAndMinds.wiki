## Change MAP of Hearts and Minds :
- extract mission from the zip file download here [=BTC=co@30_Hearts_and_Minds.Altis.pbo.zip](https://github.com/Vdauphin/HeartsAndMinds/releases)
- extract the .pbo file with your favorite [pbo software](http://www.armaholic.com/page.php?id=16369).
- replace folder name [=BTC=co@30_Hearts_and_Minds.Altis](https://github.com/Vdauphin/HeartsAndMinds/releases) by [=BTC=co@30_Hearts_and_Minds.Takistan](https://github.com/Vdauphin/HeartsAndMinds/releases) (or .Stratis etc).
- Edit the mission with Arma editor to place correctly the base.
- repack the .pbo from the [=BTC=co@30_Hearts_and_Minds.Takistan](https://github.com/Vdauphin/HeartsAndMinds/releases) folder
- Send your [=BTC=co@30_Hearts_and_Minds.Takistan.pbo](https://github.com/Vdauphin/HeartsAndMinds/releases) to your server
- Enjoy !

## Prevent AI from spawning near the base :

@guiallustio implemented it by two way, the simpler, for me, is explain here:
- in arma editor create a marker next to your base name for exemple : YOUR_MARKER_AREA
- open with your text editor file core/fnc/city/init.sqf , uncomment (remove `/*` and `*/` command) line 36:

`    /*
    if you want a safe area
    if (_position distance getMarkerPos "YOUR_MARKER_AREA" < 500) exitWith {};
    */`

## Guide to rearming :

Admin need actually to add the ACE3 rearm module in editor (mission.sqm). This only works if rearming is setting on entire magazine or amount based on caliber (not for entire vehicle setting).

Here is your vehicle with low ammo : 
![107410_20160709102349_1](https://cloud.githubusercontent.com/assets/14364400/16706929/48a6c0e0-45bf-11e6-83b6-1dc709d50c20.png)

Select on logistic point red box your vehicle type and the corresponding caliber : 
![107410_20160709102032_1](https://cloud.githubusercontent.com/assets/14364400/16706931/4bc04e4a-45bf-11e6-8f9f-792b27b0484d.png)

Take ammo in your hands (important), interact with the vehicle and select rearm option :
![107410_20160709102204_1](https://cloud.githubusercontent.com/assets/14364400/16706934/5a67e37c-45bf-11e6-8fc5-addea77f06ba.png)

Wait : 
![107410_20160709102210_1](https://cloud.githubusercontent.com/assets/14364400/16706932/4dfdd524-45bf-11e6-8561-1693fb7b52d1.png)

Done !
![107410_20160709102244_1](https://cloud.githubusercontent.com/assets/14364400/16706940/7c55b090-45bf-11e6-93b4-209d28e2fa71.png)




## For developer/tester :
- master_stable (https://github.com/Vdauphin/HeartsAndMinds/tree/master_stable) : only FIX and new released coming from master_daily (when branch are stable enough)
- master_daily (https://github.com/Vdauphin/HeartsAndMinds/tree/master_daily)  receiving pull request including new functionality.

[Current development](https://github.com/Vdauphin/HeartsAndMinds/milestones)
 
## For Hardcore gamer :
Here is my personal H&M branch for VVV veni.vidi.vici server.
- [=BTC= co@30 Hearts & Minds Altis](https://github.com/Vdauphin/HeartsAndMinds/archive/VVV-Altis.zip)
- [=BTC= co@30 Hearts & Minds Takistan](https://github.com/Vdauphin/HeartsAndMinds/archive/VVV-Takistan.zip)
- [=BTC= co@30 Hearts & Minds Tanoa](https://github.com/Vdauphin/HeartsAndMinds/archive/VVV-Tanoa.zip)
