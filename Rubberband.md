# Rubberband
finished up an old script I had laying around. For less serious races where having fun is the priority. Automatically applies restrictor/ballast based on gap to leader.
```ini
[SCRIPT_...]
SCRIPT="https://raw.githubusercontent.com/tetematete/OSRLUASNIPPETS/refs/heads/main/Server%20Scripts/rubberband.lua"

[RUBBERBAND]
BALLAST=(|0=100|5=50|10=-200|) ;Linear Lookup Table Format (|secondsToLeader=ballast|)
;Max Ballast 5000kg, going past negative 500 bad for game and bad for handling.
RESTRICTOR=(|0=200|10=0|) ;(|secondsToLeader=restrictor%|)
;Max Restrictor 400%, doesnt support negatives afaik
ACTIVE_ON_LAP=0 ;Activate when leader is on this lap. 0 is active from start.
ACTIVE_PQR=0,0,1 ;What session types to activate rubberbanding. P/Q untested. 
;0,0,1 is disabled in practice, quali; enabled in race
SEC_PER_UPDATE=0.5 ;Performance is mildly worse than I expected so turn this up if there are issues. 0 runs every frame.
;BALLAST_AS_PERCENT=1 ;Set 1 to change ballast from KG to %of car mass
```