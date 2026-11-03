# Tyre Blankies
Overrides the AC tyre blanket temps. As of 1.1 can be set per car and per tyre
```ini
[SCRIPT_0_BLANKIES]
SCRIPT = "https://raw.githubusercontent.com/tetematete/OSRLUASNIPPETS/refs/heads/main/Server%20Scripts/tyreblankies.lua"

[BLANKIES_...] ;adding _... should automatically index sections. Add a new section for each per-car(s) set of temperatures to apply.
CAR_FOLDER=ks_car1, ks_car2 ; Folder names of cars this section applies to, separated by comma
TEMP_DEGC=70,70 ; Tyre Temps in Degrees C
;TEMP_DEGC=70 ;1 Value Applies to all Tyres
;TEMP_DEGC=70, 60 ;2 Values is Front and Rear Respectively.
;TEMP_DEGC=70,60,20,30 ;4 Values is FL, FR, RL, RR Temps individually.

[BLANKIES_...]
;Omitting car folder acts as "other", applies to all cars not already defined with CAR_FOLDER. If having different penalties is not neccessary, neither is CAR_FOLDER.  
TEMP_DEGC=70,60,20,30
```