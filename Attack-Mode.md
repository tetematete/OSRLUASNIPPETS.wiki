# Attackmode
Attack mode! This implements the attack mode from formula E into the game, works with any Push-To-Pass enabled car, but obviously made with the VRC Formula Lithium 2023 In mind.

Easily add attack mode arrows that activate p2p upon driving through them. Server scripts can't directly disallow KERS, only disable the button input, so if KERS is activated externally, like via an app, when its not allowed, the driver's clutch will be locked to 50% for the duration of the attack mode as punishment.

When adjusting the hitbox, keep in mind the car's "hitbox" is a single point at the center of the car, so set it generously.

I'll let this demo video do the rest of the explaining :)
https://youtu.be/dSbHR5Fc_Mg

```ini
[SCRIPT_...]
SCRIPT = "https://raw.githubusercontent.com/tetematete/OSRLUASNIPPETS/refs/heads/main/Server%20Scripts/attackmode.lua"

[ATTACKMODE]
SIZE=1 ;Don't try to set these manually
HITBOX=2 ;The script comes with a tool
DIST=1 ;You need to join the server as admin to access it
POINT_0=1,1,1 ;settting these manually is stupid
```