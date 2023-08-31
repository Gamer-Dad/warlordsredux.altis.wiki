To change the prices for vehicles, aircrafts, naval... you must change it in 2 places. The server and the client side.  

# Client side
In requisitions.hpp you must change the prices, this is what the client sees.  

# Server side
In fn_WL2_tablesSetUp.sqf You must change the numbers in the "BIS_WL2_costs" hashmap. This is the amount that will be taken from the player's CP.