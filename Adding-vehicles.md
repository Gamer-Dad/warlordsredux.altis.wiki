# Client Side:
In the requisitions.hpp file you will see a list of all vehicles for both NATO and CSAT. To add vehicles or infantry or aircrafts simply get the classname of the vehicle and add it to the list like so:  

className: classname from: https://community.bistudio.com/wiki/Arma_3:_Assets or from your custom mod  
cost: The amount that will be shown the vehicle costs.  
requirements: "W","A","H" (Harbor, Airfield, Helipad).  
`class *className* {cost = *cost*; requirements[]={*requirements*};};`  

Example: `class B_Quadbike_01_F {cost =  20; requirements[]={};};` //Vehicle  
Example: `class B_Plane_Fighter_01_F {cost =  30000; requirements[]={"A"};};` //Aircraft  

![](https://media.discordapp.net/attachments/492954339183165440/1146758220275261581/Desktop_Screenshot_2023.08.31_-_12.12.42.32.png?width=711&height=935)

# Server Side:
Because we use a new security system for CP handling to stop cheaters you must also add these costs to the server file.
Go to Functions >> server >> fn-WL2_tablesSetUp.sqf where you will add the vehicle to the "BIS_WL2_costs" costs hashMap like so:  

className: classname from: https://community.bistudio.com/wiki/Arma_3:_Assets or from your custom mod  
cost: The amount that the vehicle costs.  
`["className", cost],`  

Example: `["B_Quadbike_01_F", 20],`

![](https://media.discordapp.net/attachments/492954339183165440/1146758220610801695/Desktop_Screenshot_2023.08.31_-_12.13.46.07.png?width=1598&height=935)