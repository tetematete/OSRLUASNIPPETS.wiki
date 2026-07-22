# Server Scripts
Server Scripts run on each client individually, and don't require any additional download. To use in your server, simply put the config into your CSP extra options box. The Scripts are made and tested mostly on [CSP](https://acstuff.club/patch/) version 3676 (0.3.0-preview140). 
They should be fine on most earlier versions, and I will likely update for compatibility as far back as 3465 (2.11). [CSP Online Script Wiki](https://github.com/ac-custom-shaders-patch/acc-extension-config/wiki/Misc-%E2%80%93-Server-extra-options#online-scripts)

Extra Options Can be found here using CM server:

<img width="725" height="201" alt="image" src="https://github.com/user-attachments/assets/40137707-9e79-4282-9908-056b4c5b428b" />


Or here using ACSM: (Make sure "Enable Extra Custom Shaders Patch Options" is enabled in server options!)

<img width="725" alt="image" src="https://github.com/user-attachments/assets/8c85d7c8-5fdb-40a2-8d3f-6a386751bb1f" />

All the Server Script links are formatted as github raw links to the files contained here: [Server Scripts](https://github.com/tetematete/OSRLUASNIPPETS/tree/main/Server%20Scripts). This is done so that I can update the scripts at any time. I will update these scripts at any time. If you wish to have a static version (and avoid some of the possible issues with github raw links), you are welcome to copy and host the code elsewhere. 

Additionally, there may be a problem with users on CSP versions between (not including) 2.12-preview1 3.0preview-140 using the "new menu". These versions have a bug with `ac.onOnlineWelcome`, which these scripts make heavy use of to parse configs.