# Get CP
This must be executed on the server or else it won't do anything.

_uid: The player uid of the unit you want to give CP to. See also: https://community.bistudio.com/wiki/getPlayerUID  
_amount: The amount yo uwan't to give the person.  
**Code:**  
`
_uid = getPlayerUID player;  
_amount call BIS_fnc_WL2_fundsDatabaseWrite;
`

# Kill all AAF units and vehicles
This must be executed on the server.  
**Code:**  
{_x setDamage 1} forEach (allUnits select {side _x == Independent && (alive _x)});  
