# Betterflags
Better flag implementation! Adds Meatball Flag, No-overtake zones, and Slow Car Ahead flag from ACC. Can display them all in parallel.

If you open the "Chat" app, and click the lightbulb, you can preview and move the flags anywhere on screen.

Put the following into your AC server CSP EXTRA OPTIONS:
```ini
[SCRIPT_...]
SCRIPT = "https://raw.githubusercontent.com/tetematete/OSRLUASNIPPETS/refs/heads/main/Server%20Scripts/betterflags.lua"

[BETTERFLAGS]
NO_OVERTAKE=(|0.2=1|0.3=0|0.5=1|0.6=0|) ;No Overtake Zone LUT, (|0-1 track progress=1 on, 0 off|)
;Above example turns on at 0.2 track progress, off at 0.3, on at 0.5, off at 0.6
;Use the track coordinates app from the ingame App Shelf app to quickly find the track coordinates.
MEATBALL_THRESHOLD=0.10 ;Suspension Damage Threshold to display meatball flag. Value from 0-1. Lower = more sensitive.
SLOW_CAR_WARN_DISTANCE=500,100 ;how far in front and behind to enable slow car. (500,100 means slow car flag would be active 500m before and 100m after slow car)
SLOW_CAR_PENALTY=-1,5 ; -1 for no penalty (white flag) , 0 for chat message (code60 flag), anything above will be laps to serve drive through (code60 flag). 
;optional second value is how long people have to slow down to 60kmh. 
ENABLE_PHYSICS_FLAGS=1 ;experimental, activates ac yellow under slow car conditions.
```