To change the prices for vehicles, aircrafts, naval... you must change it in 2 places. The server and the client side.  

# Client side
In requisitions.hpp you must change the prices, this is what the client sees.  

# Server side
In fn_WL2_tablesSetUp.sqf You must change the numbers in the "BIS_WL2_costs" hashmap. This is the amount that will be taken from the player's CP. 
![CP Database](https://cdn.discordapp.com/attachments/492954339183165440/1163570217503436850/Desktop_Screenshot_2023.10.16_-_22.12.07.73.png?ex=65400e35&is=652d9935&hm=f4eff2d69d9f98b046f622cf10852cd26aa94d3eabe1a8284ecde5699cfad104&)