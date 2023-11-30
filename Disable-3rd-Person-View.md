# How To Disable 3rd Person View 
2 Files must be updated for this: 

## Code file 
..\Scripts\MRTM\fn_settingsMenu.fsm  
Edit line 108: Remove: *&& {(profileNamespace getVariable ["", false])}*  
![Before:](https://cdn.discordapp.com/attachments/492954339183165440/1179840069461360690/Desktop_Screenshot_2023.11.30_-_18.32.46.38.png?ex=657b3eb0&is=6568c9b0&hm=5d896d2219630a96c94697f588a94c7237777a04e26ce5571af1c2631acc87bf&)  
![After:](https://cdn.discordapp.com/attachments/492954339183165440/1179840078118387822/Desktop_Screenshot_2023.11.30_-_18.33.00.06.png?ex=657b3eb2&is=6568c9b2&hm=bd039b905c25c59902a38b23701f9f8daa9075ad23408e1440ea372bb7022049&) 

## UI file (Optional) 
..\UI\controls.hpp 
add: *onLoad =  "(_this # 0) ctrlEnable false;";* to the display child *MRTMOtherButton1*.  
![Before:](https://cdn.discordapp.com/attachments/492954339183165440/1179840690474201281/Desktop_Screenshot_2023.11.30_-_18.44.25.03.png?ex=657b3f44&is=6568ca44&hm=16468635769886aea22742ecd38b571fbe6937eb3de0dff0b4562e635b58d683&)  
![After:](https://cdn.discordapp.com/attachments/492954339183165440/1179840690776182784/Desktop_Screenshot_2023.11.30_-_18.44.34.85.png?ex=657b3f45&is=6568ca45&hm=a3abe3e06b285aaf2499829f8b2184e1af3d139fd726f2e07855a8aa069666d0&) 